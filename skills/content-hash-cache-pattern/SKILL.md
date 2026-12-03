---
name: content-hash-cache-pattern
description: Cache expensive file processing results using SHA-256 content hashes plus a processor version — path-independent, invalidated by content or code changes, written atomically, with service layer separation. Use when repeated file processing is slow and results should be cached and invalidated by content rather than path.
metadata:
  origin: ECC
---

# Content-Hash File Cache Pattern

Cache expensive file processing results (PDF parsing, text extraction, image analysis) using SHA-256 content hashes as cache keys. Unlike path-based caching, this approach survives file moves/renames and auto-invalidates when content changes.

Content alone is not enough: the result also depends on the code and options that produced it. The key must include a processor version and the relevant parameters, otherwise a fixed bug or a changed option keeps serving old results.

## When to Activate

- Building file processing pipelines (PDF, images, text extraction)
- Processing cost is high and same files are processed repeatedly
- Need a `--cache/--no-cache` CLI option
- Want to add caching to existing pure functions without modifying them

## Core Pattern

### 1. Content-Hash Based Cache Key

Use file content (not path) as the basis of the cache key, combined with a processor version and the parameters:

```python
import hashlib
import json
from pathlib import Path

_HASH_CHUNK_SIZE = 65536  # 64KB chunks for large files

# Bump whenever the extractor's output can change (code fix, library upgrade, new fields).
EXTRACTOR_VERSION = "1"

def compute_file_hash(path: Path) -> str:
    """SHA-256 of file contents (chunked for large files)."""
    if not path.is_file():
        raise FileNotFoundError(f"File not found: {path}")
    sha256 = hashlib.sha256()
    with open(path, "rb") as f:
        while True:
            chunk = f.read(_HASH_CHUNK_SIZE)
            if not chunk:
                break
            sha256.update(chunk)
    return sha256.hexdigest()

def cache_key(file_hash: str, params: dict) -> str:
    """Combine content, code version and options into one key."""
    material = json.dumps(
        {"file": file_hash, "v": EXTRACTOR_VERSION, "params": params},
        sort_keys=True, separators=(",", ":"),
    )
    return hashlib.sha256(material.encode()).hexdigest()
```

**Why content hash?** File rename/move = cache hit. Content change = automatic invalidation. No index file needed.
**Why version and params?** A code fix or a different option = new key, so stale results are never returned.

### 2. Frozen Dataclass for Cache Entry

```python
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class CacheEntry:
    key: str
    file_hash: str
    source_path: str
    document: ExtractedDocument  # The cached result
```

### 3. File-Based Cache Storage

Each cache entry is stored as `{key}.json` — O(1) lookup by key, no index file required. Writes go to a temporary file in the same directory and are renamed into place, so a crash or a concurrent writer never leaves a half-written entry.

```python
import os
import tempfile

def write_cache(cache_dir: Path, entry: CacheEntry) -> None:
    cache_dir.mkdir(parents=True, exist_ok=True)
    target = cache_dir / f"{entry.key}.json"
    data = json.dumps(serialize_entry(entry), ensure_ascii=False)
    fd, tmp = tempfile.mkstemp(dir=cache_dir, suffix=".tmp")
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            f.write(data)
        os.replace(tmp, target)  # atomic rename on the same filesystem
    except BaseException:
        os.unlink(tmp)
        raise

def read_cache(cache_dir: Path, key: str) -> CacheEntry | None:
    cache_file = cache_dir / f"{key}.json"
    if not cache_file.is_file():
        return None
    try:
        raw = cache_file.read_text(encoding="utf-8")
        data = json.loads(raw)
        return deserialize_entry(data)
    except (json.JSONDecodeError, ValueError, KeyError):
        return None  # Treat corruption as cache miss
```

### 4. Service Layer Wrapper (SRP)

Keep the processing function pure. Add caching as a separate service layer.

```python
def extract_with_cache(
    file_path: Path,
    params: dict,
    *,
    cache_enabled: bool = True,
    cache_dir: Path = Path(".cache"),
) -> ExtractedDocument:
    """Service layer: cache check -> extraction -> cache write."""
    if not cache_enabled:
        return extract_text(file_path, **params)  # Pure function, no cache knowledge

    file_hash = compute_file_hash(file_path)
    key = cache_key(file_hash, params)

    # Check cache
    cached = read_cache(cache_dir, key)
    if cached is not None:
        logger.info("Cache hit: %s (key=%s)", file_path.name, key[:12])
        return cached.document

    # Cache miss -> extract -> store
    logger.info("Cache miss: %s (key=%s)", file_path.name, key[:12])
    doc = extract_text(file_path, **params)
    entry = CacheEntry(key=key, file_hash=file_hash, source_path=str(file_path), document=doc)
    write_cache(cache_dir, entry)
    return doc
```

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| SHA-256 content hash | Path-independent, auto-invalidates on content change |
| Version + params in the key | Code fixes and option changes never serve stale results |
| `{key}.json` file naming | O(1) lookup, no index file needed |
| Temp file + `os.replace` | Atomic entries under crashes and concurrent writers |
| Service layer wrapper | SRP: extraction stays pure, cache is a separate concern |
| Manual JSON serialization | `dataclasses.asdict` serializes nested dataclasses but cannot rebuild them; explicit `serialize_entry`/`deserialize_entry` return real typed objects |
| Corruption returns `None` | Graceful degradation, re-processes on next run |
| `cache_dir.mkdir(parents=True)` | Lazy directory creation on first write |

## Best Practices

- **Hash content, not paths** — paths change, content identity doesn't; include the processor version and parameters too
- **Chunk large files** when hashing — avoid loading entire files into memory
- **Keep processing functions pure** — they should know nothing about caching
- **Log cache hit/miss** with truncated hashes for debugging
- **Handle corruption gracefully** — treat invalid cache entries as misses, never crash

## Anti-Patterns to Avoid

```python
# BAD: Path-based caching (breaks on file move/rename)
cache = {"/path/to/file.pdf": result}

# BAD: Key on content only (a fixed extractor keeps returning old, wrong output)
key = compute_file_hash(path)

# BAD: Non-atomic write (a crash leaves a truncated entry)
(cache_dir / f"{key}.json").write_text(data)

# BAD: Adding cache logic inside the processing function (SRP violation)
def extract_text(path, *, cache_enabled=False, cache_dir=None):
    if cache_enabled:  # Now this function has two responsibilities
        ...
```

## When to Use

- File processing pipelines (PDF parsing, OCR, text extraction, image analysis)
- CLI tools that benefit from `--cache/--no-cache` options
- Batch processing where the same files appear across runs
- Adding caching to existing pure functions without modifying them

## When NOT to Use

- Data that must always be fresh (real-time feeds)
- Cache entries that would be extremely large (consider streaming instead)
- Results that depend on external state not captured in the key (remote APIs, time, database contents)
