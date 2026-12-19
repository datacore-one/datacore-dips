# DIP-0038: Unified Policy, Guardrails & Extension Bus

| Field | Value |
|-------|-------|
| **DIP** | 0038 |
| **Title** | Unified Policy, Guardrails & Extension Bus |
| **Author** | Datacore Team |
| **Type** | Protocol |
| **Status** | Ratified |
| **Created** | 2026-07-30 |
| **Updated** | 2026-12-19 (Datacore 3.0 rewrite whole: unifies declarative policy engine, AST shell classification, capability tokens, egress attestation, and extension hooks; replaces legacy `briefing/actions.py` and `ledger/policy.py` — awaiting owner ratification of 3.0 rewrite) |
| **Tags** | `policy`, `guardrails`, `co-sign`, `capability`, `egress`, `hooks`, `protocol` |
| **Depends** | [DIP-0034](DIP-0034-event-ledger-substrate.md) (Ledger) |
| **Affects** | `.datacore/lib/policy/policy_engine.py`, `.datacore/lib/policy/loader.py`, `.datacore/lib/policy/shell_ast.py`, `.datacore/lib/policy/cli.py`, `.datacore/lib/algos/capability.py`, `.datacore/lib/algos/storage.py`, `.datacore/lib/tool_policy.py`, `.datacore/lib/approvals_policy.py`, `.datacore/lib/tool_containment.py`, `.datacore/lib/actor_identity.py`, `.datacore/lib/datacore/ledger.py`, `.datacore/lib/ledger_attest.py`, `.datacore/config/approvals_policy.yaml`, `.datacore/config/tool_effects.yaml`, `.datacore/docs/hooks.md` |
| **Specs** | `.datacore/lib/policy/policy_engine.py`, `.datacore/lib/policy/shell_ast.py`, `.datacore/lib/algos/capability.py`, `.datacore/lib/algos/storage.py`, `.datacore/lib/tool_policy.py`, `.datacore/lib/approvals_policy.py`, `.datacore/lib/tool_containment.py`, `.datacore/lib/datacore/ledger.py`, `.datacore/docs/hooks.md` |
| **Agents** | every agent and tool runner subject to pre-execution policy checks, egress attestation, and co-sign approval gates |
| **Relates to** | [DIP-0018](DIP-0018-credential-management.md), [DIP-0024](DIP-0024-reactive-hooks-infrastructure.md), [DIP-0032](DIP-0032-egress-enforcement.md), [DIP-0041](DIP-0041-executor-adapters.md), [DIP-0044](DIP-0044-actor-identity.md), [DIP-0047](DIP-0047-egress-attestation.md) |

> **Datacore 3.0 rewrite note (2026-12-19, awaiting owner ratification).** The v2 modules `.datacore/lib/briefing/actions.py` and `.datacore/lib/ledger/policy.py` were removed during the Datacore 3.0 rewrite. This document specifies the live 3.0 unified policy engine, capability grants, shell AST classifier, egress attestation wrapper, and extension-hook contract.

## Summary

Datacore 3.0 consolidates scattered guardrail hooks and ad-hoc approval checks into one **Unified Policy, Guardrails & Extension Bus**:

1. **Declarative Policy Engine (`policy/policy_engine.py`, `policy/loader.py`, `policy/cli.py`)** — evaluates ordered `DENY > ASK > ALLOW` rules with fail-closed defaults, paired with `tool_policy.py` decision kinds (`allow | never | cosign | granted`).
2. **AST-based Shell & Effect Classifier (`policy/shell_ast.py`, `tool_policy.py`, `.datacore/config/tool_effects.yaml`)** — parses shell pipelines, subshells, and wrappers into structured command invocations, mapping actions onto canonical effects (`email.send`, `message.send`, `public.post`, `code.merge`, `payment`, `prod.deploy`, `secret.search`, `credential.rotate`, etc.).
3. **Co-Signed Capability Grants (`algos/capability.py`, `approvals_policy.py`, `algos/storage.py`)** — HMAC/Ed25519-verifiable, time-bounded, single-use capability tokens (`CapabilityClaims`) backed by a pluggable `NonceStore` (`NonceRegistry` SQLite store by default; injectable enterprise store for multi-host fleets).
4. **Containment & Identity (`tool_containment.py`, `actor_identity.py`, `datacore/ledger.py`, `ledger_attest.py`)** — binds every tool call to a resolved principal, confines writes to authorized workspaces, and records every outbound side effect via `@attests` (`datacore/ledger.py`) and `attest(...)` (`ledger_attest.py`) into the DIP-0034 log.
5. **Extension Hook Bus (`.datacore/docs/hooks.md`)** — clean separation between safety guardrails (enforced by the policy engine) and domain extension hooks (where modules plug into workflows such as `/today` or `/wrap-up`).

## Specification

### 1. Precedence and Fail-Closed Evaluation

Policy evaluation follows strict deterministic precedence:

```
DENY  >  ASK  >  ALLOW    (policy_engine.py: EFFECT_RANK = {"DENY": 3, "ASK": 2, "ALLOW": 1})
```

And `tool_policy.decide(...)` returns structured decisions with `kind` in `{"allow", "never", "cosign", "granted"}`:

- **Unknown principal:** refused (`ValueError` -> `deny`). An unlisted actor never inherits permissive defaults.
- **Unreadable or invalid policy file:** refused (`PolicyError` -> `deny`).
- **Missing co-sign grant for a gated effect:** paused (`allow=False, kind="cosign"`), never silently executed.
- **No self-approval:** an agent cannot grant its own co-sign token or merge its own pull request.

### 2. Effect Classification (`tool_effects.yaml` + `shell_ast.py`)

Every tool call (including `Bash` commands) is normalized and decomposed:

- `policy/shell_ast.py` parses chained commands (`&&`, `||`, `;`, `|`, `$()`), wrapper commands (`sudo`, `env`, `timeout`, `exec`, `xargs`, `command`, `nohup`, `time`, `eval`, and `sh`/`bash`/`zsh`/`dash -c`), and argument vectors so dangerous invocations cannot hide behind shell quoting or chaining.
- `.datacore/config/tool_effects.yaml` maps normalized tool names and command patterns (via `tool_policy.py`) to semantic effects (including `python3 -m cos send` / `-m cos.send` -> `message.send` and public posting tools -> `public.post`).
- `.datacore/config/approvals_policy.yaml` (plus optional local overlay `approvals_policy.local.yaml`) declares per-principal `never_effects` and `cosign_effects` sets.

### 3. Single-Use Capability Grants & Pluggable `NonceStore`

Side-effecting actions that require human approval use signed, scoped capability grants (`algos/capability.py`):

- Each `CapabilityClaims` record binds `actor`, `action_hash`, `scope`, `expires_at` (TTL), and a unique `nonce`.
- Verification consumes `nonce` atomically through `NonceStore.consume(nonce: str) -> None` (`algos/storage.py`), preventing replay even across concurrent processes.
- Solo installs use the default local SQLite `NonceRegistry` (`algos/capability.py`); multi-host deployments inject a shared `NonceStore` implementation without modifying policy logic.

### 4. Egress Attestation & Containment

- Every outbound sender (Telegram, email, X/social APIs, external webhooks) wraps its send path with `@attests` (`datacore/ledger.py`, setting `__datacore_egress__`) or records receipts through `ledger_attest.attest(...)`, writing an immutable receipt to the DIP-0034 log on actual delivery (never recording refused or failed HTTP calls as sent).
- `tool_containment.py` enforces filesystem workspace boundaries so unattended runners cannot modify unauthorized repositories or credentials.

### 5. Guardrails vs. Extension Hooks (`.datacore/docs/hooks.md`)

- **Guardrails** live in the policy engine (`policy/` + `approvals_policy.yaml` + `tool_effects.yaml`) and are fail-closed, auditable, and uniform across all modules.
- **Extension hooks** allow modules to contribute workflow sections (for example, adding a briefing block to `/today`) without bypassing or duplicating safety enforcement.

## Security Considerations

- In a solo installation sharing an OS user account, policy hooks are cooperative application controls; strong multi-tenant isolation requires separate OS/container principals plus external key custody and a shared `NonceStore`.
- Policy files (`approvals_policy.yaml`, `tool_effects.yaml`) and policy code are protected judge files: unattended repair agents are prohibited from weakening them.

## Backwards Compatibility

- Legacy `tool_policy.decide(...)` and `approvals_policy.load_policy(...)` remain supported entry points backed by the 3.0 classifier and policy engine.
- Legacy `briefing/actions.py` and `ledger/policy.py` are retired; callers route directly through `taskledger` (DIP-0034) and `tool_policy`/`policy_engine`.
