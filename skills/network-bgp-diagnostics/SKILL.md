---
name: network-bgp-diagnostics
description: Diagnostics-only BGP troubleshooting patterns for neighbor state, route exchange, prefix policy, AS path inspection, FRR/EVPN equivalents, and safe evidence collection. Use when a BGP neighbor is down, routes are missing, or prefix policy and AS path need inspection.
metadata:
  origin: community
---

# Network BGP Diagnostics

Use this skill when a BGP session is down, flapping, established with missing
routes, or advertising unexpected prefixes. The default workflow is read-only
evidence collection; policy and reset actions belong in a reviewed change
window.

## When to Use

- BGP neighbors are stuck in Idle, Connect, Active, OpenSent, or OpenConfirm.
- A session is Established but expected prefixes are missing.
- A route-map, prefix-list, max-prefix limit, or AS path policy may be filtering
  routes.
- You need before/after evidence for a BGP change.
- You are reviewing automation that parses BGP summary output.

## Read-Only Triage Flow

1. Identify the exact neighbor, address family, VRF, and local/remote ASNs.
2. Capture summary state and last reset reason.
3. Prove reachability to the peer source address.
4. Check route policy references before assuming transport failure.
5. Compare advertised, received, and installed routes where the platform
   supports those commands.

```text
show bgp summary
show bgp neighbors <peer>
show ip route <peer>
show tcp brief | include <peer>|:179
show logging | include BGP|<peer>
show running-config | section router bgp
show ip prefix-list
show route-map
```

Use platform-specific address-family commands when the device uses VRFs, IPv6,
VPNv4, or EVPN. Do not assume global IPv4 unicast.

## State Interpretation

| State | First checks |
| --- | --- |
| Established with prefix count | Route exchange is up; inspect policy and table selection |
| Established with zero prefixes | Check inbound policy, max-prefix, advertised routes, and AFI/SAFI |
| Active | TCP session is not completing; check routing, source, ACLs, peer reachability, and TCP-MD5 password mismatch |
| Connect | TCP connection is in progress; check path and remote listener |
| OpenSent/OpenConfirm | TCP works; check ASN, router ID, timers, capabilities, and logs |
| Idle | Neighbor may be disabled (`Idle (Admin)`), over its max-prefix limit (`Idle (PfxCt)`), missing config, blocked by policy, or in a backoff timer |

TCP-MD5 authentication (RFC 2385) signs the TCP segments themselves: a password
mismatch drops the SYNs, so the session never reaches OpenSent. Authentication
problems show up as `Active`/`Connect` plus MD5 log messages, not as an OPEN
failure.

## Transport Checks

```text
ping <peer> source <local-source>
traceroute <peer> source <local-source>
show ip route <peer>
show bgp neighbors <peer> | include BGP state|Last reset|Local host|Foreign host
```

If the peer is sourced from a loopback, confirm both directions route to the
loopback addresses and that the neighbor config uses the expected update source.

Avoid disabling ACLs or firewall policy as a diagnostic shortcut. Read hit
counters, logs, and path state first.

## Route Policy Checks

```text
show bgp neighbors <peer> advertised-routes
show bgp neighbors <peer> routes
show ip prefix-list <name>
show route-map <name>
show bgp <prefix>
```

Some platforms require additional configuration before `received-routes` is
available. Do not add that configuration during incident triage unless the
operator approves the change.

## AS Path And Prefix Review

```text
show bgp regexp _65001_
show bgp regexp ^65001$
show bgp <prefix>
show bgp neighbors <peer> advertised-routes | include Network|Path|<prefix>
```

Use AS-path regex carefully. `_65001_` matches AS 65001 as a token. Plain
`65001` can match longer ASNs or unrelated text.

## Parser Pattern

```python
import re
from typing import Any

# Neighbor may be IPv4, IPv6, or (FRR) an interface, "hostname(interface)" or
# "hostname(IPv6)" (with "bgp default show-hostname", on in the datacenter
# profile), prefixed by "*" for dynamic neighbors (bgp listen range);
# the remote AS may be asdot (65000.100); the last column may be a state with
# spaces ("Idle (Admin)") or, on FRR, the prefix count followed by PfxSnt and
# Desc columns.
BGP_SUMMARY_RE = re.compile(
    r"^(?P<neighbor>\*?(?:[0-9A-Fa-f:.]+|[A-Za-z][\w./-]*)(?:\([\w:./-]+\))?)\s+"
    r"(?P<version>\d+)\s+"
    r"(?P<remote_as>[\d.]+)\s+"
    r"(?P<msg_rcvd>\d+)\s+"
    r"(?P<msg_sent>\d+)\s+"
    r"(?P<table_version>\d+)\s+"
    r"(?P<input_queue>\d+)\s+"
    r"(?P<output_queue>\d+)\s+"
    r"(?P<uptime>\S+)\s+"
    r"(?P<state_or_prefixes>\S.*?)\s*$",
    re.M,
)

def parse_bgp_summary(raw: str) -> list[dict[str, Any]]:
    rows = []
    for match in BGP_SUMMARY_RE.finditer(raw):
        state_or_prefixes = match.group("state_or_prefixes")
        first, *rest = state_or_prefixes.split()
        sent = rest[0] if rest else ""  # FRR PfxSnt column; IOS has none
        prefixes_received = None
        if first.isdigit() or first in ("(Policy)", "NoNeg"):
            # Session is up. FRR "(Policy)": ebgp-requires-policy and no inbound
            # policy, no route accepted ("(Policy)" in PfxSnt: no outbound
            # policy, no route announced). "NoNeg": AFI/SAFI not negotiated.
            state = "Established"
            if first.isdigit():
                prefixes_received = int(first)
        else:
            # Keep "Idle (Admin)" whole, drop trailing FRR columns (PfxSnt, Desc)
            state = re.match(r"[^\s(]\S*(?:\s+\([^)]*\))?|\S+", state_or_prefixes).group(0)
            sent = ""
        rows.append({
            "neighbor": match.group("neighbor"),
            "remote_as": match.group("remote_as"),  # str: asdot "65000.100"
            "state": state,
            "prefixes_received": prefixes_received,
            "policy_blocked_in": first == "(Policy)",
            "policy_blocked_out": sent == "(Policy)",
            "afi_not_negotiated": first == "NoNeg",
            "uptime": match.group("uptime"),
        })
    if not rows:
        raise ValueError("no BGP neighbors parsed; check the command and the output format")
    return rows
```

Treat an empty result as "parser or command failed", never as "no peers". When a
long IPv6 neighbor wraps onto the next line (IOS and FRR put the remaining columns
on an indented second line), the regex still matches because `\s+` after the
neighbor spans the line break; check other wrapping formats on the platform. Prefer structured parser output when available (JSON on
FRR, see below), but store raw output with the incident record because BGP
summary formats vary by platform and address family.

## FRR And EVPN Notes

On Linux routers running FRR, `vtysh` is not IOS. Several commands above do not
exist there or mean something else:

| IOS-style command | FRR / Linux equivalent |
| --- | --- |
| `show tcp brief \| include <peer>\|:179` | `ss -tn '( sport = :179 or dport = :179 )'` (vtysh has no `show tcp brief`) |
| `show logging \| include BGP` | `journalctl -u frr --no-pager -n 200` (`show logging` in vtysh shows log settings, not log lines) |
| `ping <peer> source <ip>` | `ping -c 3 -I <local-source> <peer>`; `ip route get <peer>` for the chosen path |
| `show running-config \| section router bgp` | `vtysh -c 'show running-config'` and read the `router bgp` block |

- `Established` with `(Policy)` instead of a count on an eBGP neighbor:
  since FRR 7.4 `bgp ebgp-requires-policy` is on by default (traditional
  profile; off with `frr defaults datacenter`). `(Policy)` under State/PfxRcd
  means no inbound policy, so no route is accepted; under PfxSnt it means no
  outbound policy, so no route is announced. Check for a route-map on the
  neighbor before suspecting the peer. `NoNeg` means the session is up but this
  address family was not negotiated.
- Prefer `show bgp summary json` (also `show bgp vrf all summary json`,
  `show bgp l2vpn evpn summary json`) over parsing the text table; peers are
  nested under the address family and, with `vrf all`, under the VRF name.

For EVPN/VXLAN fabrics, check the control plane and the data plane separately:

```text
vtysh -c 'show bgp l2vpn evpn summary'
vtysh -c 'show evpn vni'                              # VNIs, type L2/L3, #MACs, #remote VTEPs
vtysh -c 'show bgp l2vpn evpn vni'                    # RD/RT import/export per VNI
vtysh -c 'show bgp l2vpn evpn route type multicast'   # type-3: one per remote VTEP per VNI
vtysh -c 'show bgp l2vpn evpn route type macip'       # type-2: MAC/IP routes
vtysh -c 'show bgp l2vpn evpn route type prefix'      # type-5: IP prefixes
vtysh -c 'show evpn mac vni <vni>'
vtysh -c 'show ip route vrf <vrf>'
bridge fdb show dev <vxlan-device>                    # remote MACs must point at the right VTEP
ip -d link show type vxlan                            # VNI, local VTEP address, MTU
```

- A VNI missing on one node, or `#Remote VTEPs` lower than expected: missing
  type-3 routes; check the `l2vpn evpn` session (`neighbor X activate` in that
  address family) and that route targets match across VTEPs.
- A MAC known locally but not remotely: no type-2 advertisement; check
  `advertise-all-vni`.
- MTU: VXLAN over IPv4 adds 50 bytes. With a 1500-byte underlay the overlay MTU
  must be 1450 or lower. Symptom: ping works, large TCP transfers stall. Test with
  `ping -M do -s <underlay_mtu - 28> -c 3 <remote VTEP>`.
- VXLAN uses UDP 4789 between VTEPs: a firewall dropping it leaves BGP
  Established with a dead data plane.


## Change-Window Only

These actions can affect routing and should not be suggested as automatic
diagnostics:

- Clearing a BGP session.
- Changing neighbor authentication, timers, update source, route-maps, or
  prefix-lists.
- Enabling additional received-route storage.
- Relaxing firewall, ACL, or control-plane policy.

If a reset is approved, prefer the least disruptive soft or route-refresh option
supported by the platform and document exactly why it is safe.

## Anti-Patterns

- Assuming `Active` always means the remote side is down.
- Ignoring VRF, address family, or update-source differences.
- Using broad AS-path regex without token boundaries.
- Hard-resetting a peer before reading last reset reason and logs.
- Treating missing `received-routes` output as proof that no routes arrived.

## See Also

- Skill: `cisco-ios-patterns`
- Skill: `network-config-validation`
- Skill: `network-interface-health`
