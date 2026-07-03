# SnapKitty GitBucket

> Git as WORM, JSON as Query, Prolog as Truth

Deterministic memory layer for sovereign compute stacks. Every git commit produces an immutable, WORM-sealed memory bucket with cryptographic provenance.

## Architecture

```
┌─────────────────────────────────────────────────┐
│  Agent Query Interface (query.pl)               │
│  "When was authentication introduced?"          │
├─────────────────────────────────────────────────┤
│  Multi-Dimensional Index (index.pl)             │
│  file | entity | topic | agent | time | type    │
├─────────────────────────────────────────────────┤
│  Extraction Pipeline (extractors/*.pl)          │
│  commit_message → diff → entities → trust       │
├─────────────────────────────────────────────────┤
│  WORM Storage (buckets/*.json + seals/*.sig)    │
│  Git commits → JSON → Ed25519 sealed            │
└─────────────────────────────────────────────────┘
```

## Quick Start

```bash
# Build
cargo build --release

# Extract buckets from current repo
gitbucket extract --repo .

# Verify all seals
gitbucket verify

# Query by topic
gitbucket query --field topic --value scheduler

# Generate keypair
gitbucket keygen
```

## Memory Bucket Schema

Every commit produces one bucket:

```json
{
  "id": "mem_000001",
  "git_hash": "a8d72e4f...",
  "parent_hash": "19fd33a1...",
  "timestamp": "2026-07-02T18:45:00Z",
  "author": { "id": "SnapKitty", "pubkey": "ed25519:..." },
  "branch": "main",
  "type": "implementation",
  "summary": "add Ed25519 verification",
  "keywords": ["ed25519", "verification"],
  "entities": ["seal", "auth"],
  "files": [{ "path": "src/seal.rs", "role": "core", "diff_hash": "..." }],
  "related": ["issue_42"],
  "trust": "verified",
  "immutable": true,
  "worm_seal": {
    "algorithm": "Ed25519",
    "signature": "...",
    "signer": "Plasma_Gate",
    "audit_ref": "uuid"
  }
}
```

## Extractors

| Extractor | Input | Output |
|-----------|-------|--------|
| `commit_message_parser.pl` | Git commit message | type, summary, keywords, related, trust |
| `diff_analyzer.pl` | `git diff --stat` | files[], roles, diff_hash |
| `entity_linker.pl` | Files + summary | entities[], relationships |
| `trust_evaluator.pl` | Author + branch + seal | trust level |

**Invariant**: Same input + same extractor version = bit-identical JSON.

## Query Examples

```prolog
% When was authentication introduced?
?- query_by_topic(authentication, Buckets).

% What files did agent X change?
?- query_by_agent("SnapKitty", Buckets).

% Show all architecture decisions
?- query_by_type(architecture, Buckets).

% What happened between these dates?
?- query_by_time("2026-01-01", "2026-07-01", Buckets).
```

## Trust Model

| Level | Meaning |
|-------|---------|
| `verified` | Signed by trusted key, main branch, no breaking changes |
| `pending` | Untrusted branch OR breaking change requires review |
| `disputed` | Signature mismatch OR revoked key |

## Integration

| System | Hook |
|--------|------|
| WORM Chain | Every bucket seal → Bifrost block anchor |
| Council IDE | "Show memory for this function" → `assemble_context` |
| LEDGE SDK | `idx_entity(Ledger, ID)` → instant ledger-history |
| Sovereign OS | Fiscal decisions auto-tagged as `type: fiscal_decision` |

## Prolog Runtime

Requires SWI-Prolog for the extractor and index modules:

```bash
# Install SWI-Prolog
# Ubuntu: sudo apt install swi-prolog
# macOS: brew install swi-prolog
# Windows: https://www.swi-prolog.org/download/stable

# Compile extractors
swipl -g "compile_extractors" -t halt
```

## Invariants

1. **Determinism**: Same commit + same extractor version → bit-identical JSON
2. **Immutability**: Once sealed, buckets cannot be modified
3. **Tamper-evidence**: SHA-256 chain links every bucket to its predecessor
4. **Non-repudiation**: Ed25519 signatures prove authorship
5. **Auditability**: Every read/write leaves a Decision Seal

## License

MIT OR Apache-2.0

---

```
╔══════════════════════════════════════╗
║     SNAPKITTY GITBUCKET              ║
║   DETERMINISTIC MEMORY LAYER         ║
╠══════════════════════════════════════╣
║  GIT: WORM                           ║
║  JSON: QUERY                         ║
║  PROLOG: TRUTH                       ║
║  SEAL: Ed25519                        ║
╚══════════════════════════════════════╝
```
