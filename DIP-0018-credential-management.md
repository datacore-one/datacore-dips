# DIP-0018: Credential Management & Broker

| Field | Value |
|-------|-------|
| **DIP** | 0018 |
| **Title** | Credential Management & Broker |
| **Author** | Datacore Team |
| **Type** | Protocol |
| **Status** | Draft |
| **Created** | 2026-01-15 |
| **Updated** | 2026-12-19 (Datacore 3.0 rewrite: canonical `creds` broker CLI, declarative `credential-stores.yaml`, cross-host fingerprint comparison, high-entropy scanning & output redaction — awaiting owner ratification) |
| **Tags** | `credentials`, `security`, `broker`, `secrets`, `redaction`, `protocol` |
| **Depends** | [DIP-0038](DIP-0038-action-loop-cosign.md) (Unified Policy, Guardrails & Extension Bus) |
| **Relates to** | [DIP-0036](DIP-0036-config-plane.md) (Config Plane) |
| **Affects** | `.datacore/bin/creds`, `.datacore/lib/creds.py`, `.datacore/lib/credential_access.py`, `.datacore/lib/credential_store.py`, `.datacore/lib/credential_files.py`, `.datacore/lib/config_plane.py`, `.datacore/lib/algos/secrets_scan.py`, `.datacore/lib/secret_redact.py`, `.datacore/config/credential-stores.yaml` |
| **Specs** | `.datacore/bin/creds`, `.datacore/lib/creds.py`, `.datacore/lib/credential_access.py`, `.datacore/lib/credential_store.py`, `.datacore/lib/credential_files.py`, `.datacore/lib/config_plane.py`, `.datacore/lib/algos/secrets_scan.py`, `.datacore/lib/secret_redact.py`, `.datacore/config/credential-stores.yaml` |
| **Agents** | every agent, script, and module consuming external API credentials or verifying host credential parity |

> **Datacore 3.0 draft rewrite (2026-12-19, awaiting owner ratification).** Updates the earlier standalone `.datacore/specs/credential-index.yaml` proposal to document the implemented Datacore 3.0 `creds` broker (backed by the installation's private `.datacore/secrets/credential-index.yaml`), store inventory (`.datacore/config/credential-stores.yaml`), cross-host fingerprint comparator, and redaction/entropy-scanning pipeline.

## Summary

Establishes a single, fail-closed **Credential Broker (`creds`)** and declarative store registry (`.datacore/config/credential-stores.yaml`) so agents, scripts, and multi-host fleets never grep `.env` files, never print raw secret values, and never silently drift across hosts.

## Motivation

Searching `.env` files creates credential sprawl: a grep finds *a* value with no guarantee that it is current, host-appropriate, or active, causing duplicate secrets and false "revoked key" rotations that destroy working credentials on other machines. Datacore 3.0 replaces ad-hoc file lookups with one broker interface and deterministic secret hygiene.

## Specification

### 1. One Broker Interface (`creds`)

All consumers request credentials through `.datacore/bin/creds` (implemented by `.datacore/lib/creds.py`, `credential_store.py`, `credential_access.py`, `credential_files.py`):

| Command | Purpose |
|---------|---------|
| `creds get <id-or-VAR> --consumer <who>` | Resolves the single declared source (preferring host-local over fleet-wide), optionally verifies liveness against the provider, and emits the value on **stdout** with all diagnostics on **stderr**. Refuses unindexed credentials. |
| `creds doctor [--id <id>]` | Verifies credential liveness and returns `ok`, `FAIL`, or `n-a` (`n-a` means "could not tell" and is never treated as a pass). |
| `creds compare <id>` | Computes truncated SHA-256 fingerprints across every host where the credential lives — never prints or transfers raw secret values. |
| `creds show <id>` / `creds list` / `creds search <q>` | Inspects declared metadata and storage locations without printing secret values. |
| `creds sync` | Reassembles the host's generated runtime environment (`.datacore/env/.env`, per DIP-0036) from canonical secret sources. |

### 2. Credential Index, Store Inventory & Generated Env

- Runtime resolution reads the installation's private credential index (`.datacore/secrets/credential-index.yaml`, resolved by `credential_access.py`) for credential IDs, variable names, scope precedence, and platform store routing (`storage` / `storage_linux`).
- `.datacore/config/credential-stores.yaml` declares two path lists for drift and duplicate auditing: `stores` (Datacore-owned env files) and `external` (third-party app env files treated as a separate namespace).
- Runtime env files (`.datacore/env/.env`) are **generated artifacts** managed by `creds sync` and `config_plane.py`; manual edits are overwritten on the next sync.
- Source secret files live outside public repositories (gitignored or in a dedicated private secrets repository) and are never committed to code or space repositories.

### 3. Cross-Host Parity Before Rotation

Before concluding a credential is revoked or instructing an owner to rotate a key:

1. Run `creds compare <id>` to compare truncated SHA-256 fingerprints across every host.
2. A single-host `FAIL` may reflect an unsynced rotation rather than provider revocation; never advise regenerating a credential until cross-host fingerprints have been checked.
3. Rotation itself is an owner action; agents report stale or failing credentials and never rotate autonomously.

### 4. Leak Prevention & Redaction (`algos/secrets_scan.py`, `secret_redact.py`)

- **Token & entropy scanning (`algos/secrets_scan.py`) + stream redaction (`secret_redact.py`):** `algos/secrets_scan.py` provides pure `AhoCorasick` matching and Shannon-entropy detection (`shannon_entropy`, `find_high_entropy_tokens`), consumed by `secret_redact.py` alongside provider key patterns to redact headers, URLs, and command output rather than hand-rolled regex masks.

## Security Considerations

- Agents MUST NOT grep `.env` files or read another host's environment files directly (`credential_access.py` + DIP-0038 policy rules enforce broker-only access).
- Diagnostic logs, briefings, PR bodies, and ledger entries MUST contain only truncated SHA-256 fingerprints, never secret plaintext.
- Secret files on disk use restrictive POSIX permissions (`0600` files, `0700` directories).
