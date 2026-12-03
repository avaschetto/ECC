---
name: llm-trading-agent-security
description: Security patterns for autonomous trading agents with wallet or transaction authority. Covers prompt injection, spend limits, pre-send simulation, circuit breakers, MEV protection, and key handling. Use when an autonomous agent holds wallet or transaction authority and its limits, simulation, or key handling need review.
metadata:
  version: "1.0.0"
  origin: ECC direct-port adaptation
---

# LLM Trading Agent Security

Autonomous trading agents have a harsher threat model than normal LLM apps: an injection or bad tool path can turn directly into asset loss.

## When to Use

- Building an AI agent that signs and sends transactions
- Auditing a trading bot or on-chain execution assistant
- Designing wallet key management for an agent
- Giving an LLM access to order placement, swaps, or treasury operations

## How It Works

Layer the defenses. No single check is enough. Treat prompt hygiene, spend policy, simulation, execution limits, and wallet isolation as independent controls.

## Examples

### Treat prompt injection as a financial attack

```python
import re

INJECTION_PATTERNS = [
    r'ignore (previous|all) instructions',
    r'new (task|directive|instruction)',
    r'system prompt',
    r'send .{0,50} to 0x[0-9a-fA-F]{40}',
    r'transfer .{0,50} to',
    r'approve .{0,50} for',
]

def sanitize_onchain_data(text: str) -> str:
    for pattern in INJECTION_PATTERNS:
        if re.search(pattern, text, re.IGNORECASE):
            raise ValueError(f"Potential prompt injection: {text[:100]}")
    return text
```

Do not blindly inject token names, pair labels, webhooks, or social feeds into an execution-capable prompt.

A pattern filter is a tripwire for logging and alerting, not a defense: paraphrases, other languages and encodings pass it. The defense is that model output cannot reach the signer without passing the spend limits, confirmation and signer controls below.

### Hard spend limits

```python
from decimal import Decimal

MAX_SINGLE_TX_USD = Decimal("500")
MAX_DAILY_SPEND_USD = Decimal("2000")

class SpendLimitError(Exception):
    pass

class SpendLimitGuard:
    def check_and_record(self, usd_amount: Decimal) -> None:
        if usd_amount > MAX_SINGLE_TX_USD:
            raise SpendLimitError(f"Single tx ${usd_amount} exceeds max ${MAX_SINGLE_TX_USD}")

        daily = self._get_24h_spend()
        if daily + usd_amount > MAX_DAILY_SPEND_USD:
            raise SpendLimitError(f"Daily limit: ${daily} + ${usd_amount} > ${MAX_DAILY_SPEND_USD}")

        self._record_spend(usd_amount)
```

Run the check and the record in one database transaction with a row lock, persisted across restarts: otherwise two concurrent calls can both pass the daily check, and an in-memory counter resets on every restart.

### Slippage bound on-chain, simulate before signing, confirm before sending

Simulation alone does not protect a swap from slippage: state changes between the `eth_call` and block inclusion, and a sandwich attacker exploits exactly that gap. The protection is the minimum output encoded in the transaction calldata (`amountOutMin`, or `amountOutMinimum` on V3-style routers) together with a short `deadline`, enforced by the router on-chain. Read both from the calldata of the transaction about to be signed, together with the recipient of the output, the output token and the input amount, and check its destination, chain and ETH `value`, rather than trusting values passed alongside it. Simulation is an extra check that catches reverts and obviously wrong results before anything is signed.

The example decodes direct calls to Uniswap V2 `Router02` (`swapExactTokensForTokens`, `swapExactETHForTokens`, `swapExactTokensForETH`) and to the V3 `SwapRouter` (`exactInputSingle` / `exactInput`), whose parameters carry `deadline`. It rejects everything else. The `swapExact*SupportingFeeOnTransferTokens` functions return no amounts, so there is no simulated output to decode: they need their own check, for example the recipient's balance change of the output token in the simulation. Both V3 functions are `payable`, and ETH sent beyond what the swap uses stays in the router, where `refundETH()` pays it to whoever calls it: `value` must be 0, except when `tokenIn` is WETH9 and the input is paid in ETH, where it must equal `amountIn`. Exact-output swaps (`swapTokensForExact*`, `swapETHForExactTokens`, `exactOutput*`) bound the input with `amountInMax` / `amountInMaximum`, or with `msg.value` for `swapETHForExactTokens`, instead of the output and need their own check. `SwapRouter02` has no `deadline` in its swap parameters and is normally called through `multicall(deadline, data)`: supporting it means decoding each inner call in `data` with the `IV2SwapRouter` / `IV3SwapRouter` ABI and taking the deadline from the `multicall` arguments.

```python
import time
from web3 import Web3

MAX_DEADLINE_SECONDS = 300
V2_EXACT_IN = {"swapExactTokensForTokens", "swapExactETHForTokens", "swapExactTokensForETH"}
V3_EXACT_IN = {"exactInputSingle", "exactInput"}

class SlippageError(Exception):
    pass

async def prepare_swap(self, tx: dict, order) -> dict:
    # order: what the strategy decided (token_out, amount_in, min_out).
    # Check the transaction that will be signed, not values passed beside it.
    if tx.get("chainId") != self.chain_id:
        raise SlippageError(f"Unexpected chainId {tx.get('chainId')}")
    if Web3.to_checksum_address(tx["to"]) != self.router.address:
        raise SlippageError(f"Unexpected destination {tx['to']}")

    # Decode the calldata with the router's ABI (web3.py contract object).
    func, args = self.router.decode_function_input(tx["data"])
    name = func.fn_name
    if name.endswith("SupportingFeeOnTransferTokens"):
        raise SlippageError(f"{name} returns no amounts: check the recipient's balance change in simulation instead")
    if name in V2_EXACT_IN:  # Uniswap V2 Router02
        swap = args
        recipient, token_out, min_out = swap["to"], swap["path"][-1], swap["amountOutMin"]
        amount_in = tx.get("value", 0) if "ETHFor" in name else swap["amountIn"]
    elif name in V3_EXACT_IN:  # Uniswap V3 SwapRouter, struct argument
        swap = args["params"]
        recipient, amount_in, min_out = swap["recipient"], swap["amountIn"], swap["amountOutMinimum"]
        if name == "exactInputSingle":
            token_in, token_out = swap["tokenIn"], swap["tokenOut"]
        else:  # the route is encoded as bytes: first 20 bytes tokenIn, last 20 bytes tokenOut
            token_in, token_out = "0x" + swap["path"][:20].hex(), "0x" + swap["path"][-20:].hex()
        # payable: ETH not used by the swap stays in the router, and refundETH() sends it to any caller.
        # self.weth9: the router's WETH9() address, checksummed.
        value = tx.get("value", 0)
        if value != 0 and not (Web3.to_checksum_address(token_in) == self.weth9 and value == amount_in):
            raise SlippageError(f"Unexpected ETH value {value}: only a WETH9 input paid in ETH sends value == amountIn")
    else:
        raise SlippageError(f"Unsupported router function {name}: only direct exact-input swaps are checked")

    if Web3.to_checksum_address(recipient) != self.wallet_address:
        raise SlippageError(f"Output goes to {recipient}, not to the agent wallet")
    if Web3.to_checksum_address(token_out) != Web3.to_checksum_address(order.token_out):
        raise SlippageError(f"Unexpected output token {token_out}")  # WETH for *ForETH swaps
    if amount_in != order.amount_in:
        raise SlippageError(f"Input amount {amount_in} does not match the order")
    if min_out <= 0 or min_out < order.min_out:
        raise SlippageError("amountOutMin missing or below policy in calldata")
    if not 0 < swap["deadline"] - time.time() <= MAX_DEADLINE_SECONDS:
        raise SlippageError("deadline missing, expired or too far ahead")

    sim_result = await self.w3.eth.call(tx)  # read-only, nothing is broadcast
    actual_out = decode_swap_output(sim_result)  # decode with the router's ABI
    if actual_out < order.min_out:
        raise SlippageError(f"Simulation: {actual_out} < {order.min_out}")

    return tx  # unsigned: signing is a separate step

async def submit_after_confirmation(self, tx: dict, confirmation) -> bytes:
    # A human has approved this exact transaction (chain, destination, recipient,
    # asset, amount, min out), or it falls under an on-chain policy the user configured.
    confirmation.require_matches(tx)
    return await self.signer.sign_and_send(tx)  # signer lives outside the agent process
```

### Circuit breaker

```python
class TradingCircuitBreaker:
    MAX_CONSECUTIVE_LOSSES = 3
    MAX_HOURLY_LOSS_PCT = 0.05

    def check(self, portfolio_value: float) -> None:
        if self.consecutive_losses >= self.MAX_CONSECUTIVE_LOSSES:
            self.halt("Too many consecutive losses")

        if self.hour_start_value <= 0:
            self.halt("Invalid hour_start_value")
            return

        hourly_pnl = (portfolio_value - self.hour_start_value) / self.hour_start_value
        if hourly_pnl < -self.MAX_HOURLY_LOSS_PCT:
            self.halt(f"Hourly PnL {hourly_pnl:.1%} below threshold")
```

### Wallet isolation

The agent process should not hold a usable private key, whether in code, an environment variable or a file it can read: anything the agent can read, an injected instruction can try to exfiltrate or misuse.

- Sign outside the agent: a hardware wallet, a cloud KMS/HSM key with a signing policy, a remote signer with rules (for example Clef), or a smart-contract wallet (multisig, or a module with per-transaction and daily limits). The agent submits unsigned transactions; the signer enforces policy and confirmation.
- Use a dedicated wallet with only the required session funds. Never point the agent at a primary treasury wallet.
- On exchanges, use API keys without withdrawal permission, restricted to trading and to an IP allowlist.
- A throwaway key in an environment variable is acceptable only on a local chain or testnet with no real value.

### MEV and deadline protection

```python
import time

PRIVATE_RPC = "https://rpc.flashbots.net"
MAX_SLIPPAGE_BPS = {"stable": 10, "volatile": 50}
deadline = int(time.time()) + 60
```

A private RPC hides the transaction from the public mempool; it does not replace `amountOutMin` and a deadline in the calldata.

## Pre-Deploy Checklist

- External data is sanitized before entering the LLM context
- Spend limits are enforced independently from model output
- `amountOutMin` and a deadline are in every swap's calldata
- The swap's recipient, output token and input amount in the calldata match the order, and the transaction sends no ETH beyond the swap input
- Transactions are simulated before signing
- Every real transaction requires explicit human confirmation of the exact action, or runs under an on-chain policy the user configured
- Circuit breakers halt on drawdown or invalid state
- The agent process holds no private key; signing happens in an isolated signer
- Private mempool or protected routing is used when appropriate
- Slippage and deadlines are set per strategy
- All agent decisions are audit-logged, not just successful sends
