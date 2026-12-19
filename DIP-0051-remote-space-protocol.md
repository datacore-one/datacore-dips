# DIP-0051: Space Sync & Remote Space Protocol

| Field | Value |
|-------|-------|
| **DIP** | 0051 |
| **Title** | Space Sync & Remote Space Protocol |
| **Author** | Datacore Team |
| **Type** | Protocol |
| **Status** | Draft |
| **Created** | 2026-12-14 |
| **Updated** | 2026-12-19 |
| **Tags** | `sync`, `git`, `remote-space`, `oidc`, `protocol` |
| **Depends** | [DIP-0034](DIP-0034-event-ledger-substrate.md), [DIP-0015](DIP-0015-semantic-organization.md) |
| **Relates to** | [DIP-0044](DIP-0044-actor-identity.md) (Actor Identity) |
| **Affects** | `.datacore/lib/gitsync.py`, `.datacore/lib/algos/sync_fsm.py`, `.datacore/lib/algos/org_tree_merge.py`, `.datacore/lib/spaces.py`, `.datacore/lib/remote_space.py` |
| **Specs** | `.datacore/lib/gitsync.py`, `.datacore/lib/algos/sync_fsm.py`, `.datacore/lib/algos/org_tree_merge.py`, `.datacore/lib/spaces.py`, `.datacore/lib/remote_space.py` |

## Summary

This Protocol DIP specifies both space-transport mechanisms in Datacore 3.0:

1. **Git Space Sync (`gitsync.py` + `algos/sync_fsm.py`)** — deterministic state-machine synchronization for local Git-backed spaces with append-only shrink guards, `Layer: LOCAL` leak refusal, shared-lock nightshift coordination, 24-hour stranded-branch reporting, and honest exit/status reporting.
2. **Remote HTTP Space Protocol (`remote_space.py` + `spaces.py`)** — a minimal, vendor-neutral HTTP protocol and recursive hierarchy model for **remote Datacore spaces**. A remote space is mounted locally via a lightweight `.datacore/config.yaml` pointer (`type: remote`, `backend: http`) with no local Git clone and no credentials stored on disk in space configuration. Clients authenticate via OIDC device flow (RFC 8628), discover space metadata and authorized child subspaces through `GET /.well-known/datacore-space`, and interact with the space through six focused REST endpoints under `/api/space/v1/`.

## Git Space Sync Protocol (`gitsync.py` + `algos/sync_fsm.py`)

Local Git-backed spaces synchronize through one explicit finite-state machine (`algos/sync_fsm.py`) driven by `gitsync.py`:

1. **Preflight invariants (fail-closed before any commit or push):**
   - Refuse staging any composed context file (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) carrying `<!-- AUTO-GENERATED` and `Layer: LOCAL` (`SPC-3`), scanned across full file contents rather than a prefix window, and hold `*.local.*` filenames.
   - Refuse pushing any append-only ledger/log file (`ledger/*.jsonl`, `log/*/*.jsonl`) that shrank locally compared to `HEAD` (`MEM-61`).
   - Hold all local deletions (never auto-commit deletions), hold locally truncated tracked files (`>= 50` lines cut to `<= 20%`), and guard incoming remote merges against mass loss (`LOSS_FILES=10`, `LOSS_LINES=50`, `LOSS_KEEP=0.2`).
   - Check `~/.datacore/state/nightshift-run.lock` with a non-blocking shared lock (`LOCK_SH | LOCK_NB`) before syncing code repos (`MEM-65`), while spaces coordinate on a per-repo exclusive `datacore-sync.lock` (`LOCK_EX | LOCK_NB`).
2. **Deterministic conflict recovery:**
   - Ledger file conflicts resolve by keeping the published copy and re-appending unpublished local events with fresh transport envelopes (DIP-0034 §6).
   - Org-file conflicts resolve deterministically via three-way structural merge (`algos/org_tree_merge.py`).
3. **Honest status & stranded-branch reporting:**
   - Any repository ending in a failure state (`FAILURE_STATES = {"blocked", "offline", "unreachable", "refused"}`) writes `FAIL` to `sync-status.txt` and exits non-zero (`SYN-6`); transient `offline` states suppress alert dispatch while still reporting `FAIL`.
   - Unpushed local branches aged `>= 24h` are reported explicitly so work never sits stranded silently (`SYN-5`).
   - Alerts route through `.datacore/lib/alert_route.py`, independent of job verification.

## Motivation

Local Git-backed spaces work well for personal data and small trusted teams where every member clones the entire repository. Larger organizations, cross-company collaborations, and department-scoped workspaces need a different access boundary:

1. **Least-privilege visibility.** An organization root (`org`) may contain department subspaces (`sales`, `engineering`, `finance`) and nested project spaces. A contributor in `sales` should discover and access `org` and `sales` without cloning `finance` or seeing unauthorized subspaces.
2. **Instant revocation.** Once a team member or contractor loses access, revoking their OIDC session must immediately cut off API access and purge ephemeral local caches, rather than leaving a full historical Git clone behind on disk.
3. **Zero credentials in configuration.** Space markers (`.datacore/config.yaml`) are configuration metadata, often synced or inspected by discovery tools. Embedding bearer tokens, passwords, or API keys in space config violates Datacore's credential hygiene rules.
4. **Unified recursive hierarchy.** Local nested spaces and remote hierarchical spaces should share one `parent` / `children` model so tooling (`spaces.py`, briefings, delegation, knowledge search) traverses local and remote trees uniformly.

## Space Configuration (`.datacore/config.yaml`)

A remote space is declared by a standard space marker `.datacore/config.yaml` containing `type: remote`, `backend: http`, and a `remote:` block:

```yaml
space:
  name: acme-sales
  type: remote
  backend: http
  parent: acme
remote:
  url: https://space.acme.example/sales
  auth: oidc
  cache_ttl_seconds: 300
```

### Configuration Rules

- `space.type`: MUST be `"remote"`.
- `space.backend`: Defaults to `"http"` when `space.type == "remote"`. Local spaces default to `"local"`.
- `space.parent`: Optional logical parent space name. For directory-nested spaces (e.g., `acme/sales`), discovery computes `parent` automatically from the nearest enclosing discovered space when not explicitly overridden.
- `remote.url`: Base HTTPS URL of the remote space (HTTP is permitted only for loopback development/testing). MUST NOT embed userinfo (`user:pass@host`).
- `remote.auth`: Authentication mechanism identifier; `"oidc"` is the standard profile defined by this DIP.
- `remote.cache_ttl_seconds`: Non-negative integer controlling ephemeral read-only response caching. `0` disables caching.
- **No credentials in config (MUST).** Discovery loaders (`spaces.py`) MUST reject any remote space configuration containing credential-bearing keys (such as `token`, `access_token`, `refresh_token`, `password`, `secret`, `client_secret`, `api_key`, `private_key`, `authorization`, `cookie`) or URL-embedded userinfo.

## Recursive Space Hierarchy

Spaces form a directed tree via `parent` and `children`:

```
acme (org root — https://space.acme.example)
├── sales (department subspace — https://space.acme.example/sales)
│   └── enterprise (nested remote subspace — https://space.acme.example/sales/enterprise)
└── engineering (department subspace — https://space.acme.example/engineering)
```

### Local vs. Remote Resolution

- **Local spaces:** When a discovered space's directory path lies inside another discovered space's directory path, `spaces.py` sets `Space.parent` to the nearest enclosing space's canonical `name`. `space_tree()` returns `{space_name: [child_Space, ...]}`.
- **Remote spaces:** A remote space advertises its `parent` name and its direct `children` in the discovery manifest (`GET /.well-known/datacore-space`).
- **Authorization-filtered `children`:** The server MUST filter the `children` array in `/.well-known/datacore-space` strictly by the authenticated caller's authorization. Unauthorized subspaces MUST be omitted (never listed as stub entries that leak department or project names).

## Discovery Manifest (`GET /.well-known/datacore-space`)

Every remote space server exposes a JSON discovery document at:

```
GET /.well-known/datacore-space
Authorization: Bearer <access_token>   # optional for public OIDC bootstrap; required for authorized children
```

### Response Schema (`200 OK`, `application/json`)

```json
{
  "protocol_version": "1.0",
  "space": {
    "name": "acme",
    "type": "remote",
    "title": "Acme Organization",
    "description": "Shared operational workspace for Acme",
    "parent": null
  },
  "children": [
    {
      "name": "sales",
      "type": "remote",
      "title": "Sales",
      "url": "https://space.acme.example/sales",
      "capabilities": ["briefing", "tasks", "decisions", "knowledge", "artifacts", "delegate", "ledger"]
    }
  ],
  "oidc": {
    "issuer": "https://id.acme.example",
    "client_id": "datacore-cli",
    "scopes": ["openid", "profile", "space:read", "space:write"]
  },
  "memory": {
    "url": "https://memory.acme.example/v1",
    "scopes": ["org:acme", "dept:sales"]
  },
  "capabilities": [
    "briefing",
    "tasks",
    "decisions",
    "knowledge",
    "artifacts",
    "delegate",
    "ledger"
  ]
}
```

### Manifest Fields

| Field | Required | Description |
|-------|----------|-------------|
| `protocol_version` | Yes | Protocol version string (`"1.0"`). |
| `space` | Yes | Canonical metadata for this space (`name`, `type`, optional `title`, `description`, `parent`). |
| `children` | Yes | List of direct child subspaces the authenticated caller is authorized to access (may be `[]`). |
| `oidc` | Yes | OIDC configuration (`issuer`, `client_id`, optional `scopes`). Clients resolve device authorization and token endpoints via `<issuer>/.well-known/openid-configuration`. |
| `memory` | No | Optional remote engram / shared memory endpoint (`url`, `scopes`). |
| `capabilities` | Yes | List of enabled `/api/space/v1/` capability names. |

## REST API Surface (`/api/space/v1/`)

All endpoints below require `Authorization: Bearer <access_token>` and use `application/json` unless otherwise specified. Every error response uses standard HTTP status codes (`401`, `403`, `404`, `409`, `412`, `422`, `500`) with a JSON body `{"error": "...", "detail": "..."}`.

### 1. Daily Briefing

```
GET /api/space/v1/briefing?date=YYYY-MM-DD
```

Returns the space's structured briefing for the requested ISO date (defaults to the space's current date if `date` is omitted).

Response (`200 OK`):
```json
{
  "space": "sales",
  "date": "2026-12-14",
  "summary": "3 open proposals, 1 decision awaiting sign-off.",
  "sections": [
    {"id": "priorities", "title": "Priorities", "items": ["Review Q4 enterprise quote"]}
  ]
}
```

### 2. Tasks & Decisions

#### Tasks

```
GET /api/space/v1/tasks
POST /api/space/v1/tasks
```

- `GET` returns `{"tasks": [...]}` containing tasks visible to the caller in DIP-0009 canonical states (`TODO`, `NEXT`, `WAITING`, `REVIEW`, `DONE`, `DEFERRED`, `CANCELLED`).
- `POST` creates a task from a JSON payload (`title`, optional `state`, `priority`, `tags`, `assignee`, `due`, `body`) and returns `201 Created` with the created task object including its server-assigned `id`.

#### Decisions

```
GET /api/space/v1/decisions
POST /api/space/v1/decisions
```

- `GET` returns `{"decisions": [...]}` listing recorded space decisions.
- `POST` records a new decision (`title`, `decision`, optional `rationale`, `status`, `owners`, `references`) and returns `201 Created` with the persisted decision record.

### 3. Knowledge Search & Retrieval

```
GET /api/space/v1/knowledge/search?q=<query>
GET /api/space/v1/knowledge/{id}
```

- `GET /api/space/v1/knowledge/search?q=...` performs semantic and/or keyword search across the space's knowledge base and returns `{"query": "...", "results": [{"id": "...", "title": "...", "snippet": "...", "score": 0.92}]}`.
- `GET /api/space/v1/knowledge/{id}` retrieves a single knowledge document by ID, returning `{"id": "...", "title": "...", "content": "...", "tags": [...], "updated_at": "..."}`.

### 4. Artifacts with Optimistic Concurrency

```
GET /api/space/v1/artifacts/{id}
PUT /api/space/v1/artifacts/{id}
```

- `GET` returns the artifact payload along with an HTTP `ETag` header computed as the SHA-256 digest of the artifact bytes (e.g., `ETag: "sha256:<64-hex>"` or `"<64-hex>"`).
- `PUT` updates or creates the artifact. When updating an existing artifact, the client SHOULD supply `If-Match: <etag>` from the prior `GET`.
- If `If-Match` does not match the current server `ETag`, the server MUST reject the write with **`412 Precondition Failed`** without modifying the artifact. The client raises `RemoteConflictError` so callers can merge or re-fetch rather than silently clobbering concurrent edits.
- On success (`200 OK` or `201 Created`), the server returns the updated `ETag` header.

### 5. Task Delegation

```
POST /api/space/v1/delegate
```

Submits a bounded delegation request to an agent or role operating inside the remote space.

Request body:
```json
{
  "task": "Draft Q4 territory summary from closed deals",
  "target_role": "sales-analyst",
  "context_ids": ["kn-2026-041"],
  "priority": "B"
}
```

Response (`202 Accepted` or `201 Created`):
```json
{
  "delegation_id": "del-0001",
  "status": "queued",
  "space": "sales"
}
```

### 6. Ledger Events

```
GET /api/space/v1/ledger/events?since=<cursor-or-iso-timestamp>
```

Returns append-only canonical ledger events (DIP-0034) scoped to the space and authorized for the caller.

Response (`200 OK`):
```json
{
  "events": [
    {
      "id": "evt-0001",
      "ts": "2026-12-14T10:00:00Z",
      "actor": "alice@acme.example",
      "type": "task.created",
      "payload": {"task_id": "tsk-101"}
    }
  ],
  "next_cursor": "evt-0001"
}
```

## Authentication, Caching, and Revocation

### OIDC Device Flow (RFC 8628)

1. The client fetches `GET /.well-known/datacore-space` (unauthenticated or with an existing token) to read `oidc.issuer`, `oidc.client_id`, and `oidc.scopes`.
2. When no valid token is available, the client initiates the OIDC Device Authorization Grant (`RFC 8628`) against the issuer's `device_authorization_endpoint`, displaying the verification URI and user code for browser login.
3. Access and refresh tokens are stored exclusively in the host's credential broker or OS keyring — **never** inside `.datacore/config.yaml`, `.env`, or space directories.
4. Client libraries accept a runtime `token_provider` callable rather than reading environment files directly.

### Ephemeral Read-Only Cache

- Clients MAY cache `GET` responses under `.datacore/cache/remote/<space-key>/` for at most `remote.cache_ttl_seconds`.
- The cache is strictly **ephemeral and read-only**: mutations (`POST`, `PUT`) always go directly to the remote server and invalidate affected cache entries on success.
- Cache directories are excluded from Git tracking and backups.

### Instant Revocation Semantics

- When ANY request to a remote space returns HTTP **`401 Unauthorized`** or **`403 Forbidden`**:
  1. The client MUST immediately call `clear_cache()` to purge every cached response for that remote space from `.datacore/cache/remote/`.
  2. The client MUST raise a typed `RemoteAuthError` and MUST NOT fall back to cached data.
  3. The credential provider SHOULD discard the rejected access token and require re-authentication before further calls.
- Because no local Git clone exists and the ephemeral cache is wiped on first auth rejection, revoking a user's OIDC grant or subspace membership terminates visibility cleanly and immediately.

## Security Considerations

- **HTTPS required in production:** Remote URLs MUST use TLS (`https://`) outside loopback testing.
- **No secret persistence in markers:** `spaces.py` refuses remote space markers containing credential keys or URL userinfo.
- **Authorization-enforced discovery:** `children` lists are filtered server-side per caller identity so subspace enumeration cannot leak confidential org structure.
- **Optimistic concurrency:** `ETag` / `If-Match` prevents silent overwrites on shared artifacts.
- **Auditability:** All mutations SHOULD emit canonical ledger events (DIP-0034) attributed to the authenticated OIDC principal (DIP-0044) and exposed through `GET /api/space/v1/ledger/events`.

## Reference Implementation

- Space discovery & recursive tree helpers: `.datacore/lib/spaces.py` (`Space.parent`, `Space.backend`, `Space.remote_url`, `space_tree()`).
- Standard-library HTTP client & ephemeral cache: `.datacore/lib/remote_space.py` (`RemoteSpaceClient`, `RemoteAuthError`, `RemoteConflictError`, `RemoteSpaceError`).
