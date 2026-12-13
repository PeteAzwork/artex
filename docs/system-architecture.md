# ARTEX system architecture (runtime, data, security and experience views)

The README's [Architecture](../README.md#architecture) section has the component diagram.
[ARCHITECTURE.md](ARCHITECTURE.md) is the code-level map: packages, the goal-to-finding
flow and the decisions behind them. This document describes the system as it is deployed
and used: what runs where, on which networks, where each class of data lives, which
controls apply by default, and how an operator interacts with it.

It was written from the source tree at commit `e847595` by reading code and deployment
manifests. Nothing here was measured on a running instance. File references point at the
code that implements each statement. This is a description of design and defaults, not a
security assessment; to report a vulnerability follow [SECURITY.md](../SECURITY.md).

## 1. System context

| Actor or system | Interaction | Direction |
| --- | --- | --- |
| Operator | Web console on port 8787; optional Telegram chat bridge; optional browser extension | Inbound to the panel |
| IDE or MCP client | `cmd/artex-mcp-server`, a stdio shim that calls the HTTP API with the operator's session token | Inbound to the panel |
| LLM providers | Anthropic, OpenAI-compatible endpoints or a local Ollama, configured as profiles | Outbound from the panel |
| Targets | Systems inside a task's approved scope | Outbound from the per-task egress proxy and from the panel |
| Notification services | Email, webhook, Telegram, Slack, Microsoft Teams, Feishu, DingTalk, WeCom | Outbound from the panel |
| Object storage | Optional S3 bucket for task archives | Outbound from the panel |

ARTEX has one operator account. Routes carry one of two permissions, public or
authenticated (`server/perm/perm.go`), so every signed-in session has full authority.

## 2. Runtime topology

The default deployment is `docker-compose.yml`: three long-running services and, for each
task, a worker and an egress proxy that the runner creates on demand.

```mermaid
flowchart TB
  OP["Operator<br/>console · extension · Telegram"]
  LLM["LLM providers"]
  NT["Notification services"]
  TG["Targets in scope"]

  subgraph HOST["Docker host"]
    PANEL["Panel (artex)<br/>API · console · agent loops · file tools<br/>WebFetch · HTTP tools · recording proxy<br/>holds keys, database and LLM credentials"]
    PG[("PostgreSQL")]
    RUN["Runner<br/>holds the container engine socket"]
    subgraph TASK["Created per task"]
      WK["Worker<br/>Bash · custom tools · stdio MCP<br/>uid 10001 · read-only · no capabilities"]
      EP["Egress proxy<br/>scope allowlist · never-list<br/>HTTP CONNECT and SOCKS5"]
    end
  end

  OP -->|"HTTP, bearer token"| PANEL
  PANEL -->|prompts| LLM
  PANEL -->|findings| NT
  PANEL --> PG
  PANEL -->|"command, env, scope"| RUN
  RUN -->|"creates and runs"| TASK
  WK --> EP
  EP -->|"direct when capture is off"| TG
  EP -.->|"through the recorder when capture is on"| PANEL
  PANEL -->|"panel tools and recorded traffic"| TG
```

| Component | Runs as | Networks | Holds |
| --- | --- | --- | --- |
| Panel (`artex`) | Root with `no-new-privileges`; agent processes it starts drop to the executor uid | `default`, `runner-net`, `capture-net`. Publishes 8787 on `${ARTEX_BIND_ADDR:-127.0.0.1}` and 8788 on loopback | `secret.key`, `jwt.key`, database password, LLM keys, runner token, MITM CA key |
| PostgreSQL | Image default | `default`; no published port | All relational state |
| Runner (`artex-runner`) | Root with only `CHOWN` | `runner-net` (internal); unpublished | The container engine socket |
| Worker (`artex-worker-<id>`) | uid 10001, read-only root filesystem, all capabilities dropped, 512 processes, 2 GiB, 2 CPUs | The internal network `artex-task-<id>` only | The task workspace, mounted at `/workspace` |
| Egress proxy (`artex-egress-<id>`) | Unprivileged | Task network and `egress-net`; `capture-net` while capture is chained | The task's scope allowlist; writes the egress audit log |

The worker specification is in `sandbox/docker.go`. The panel never mounts the engine
socket, and the key directory is not mounted into the runner.

### Panel to runner

Every runner endpoint requires `Authorization: Bearer $ARTEX_RUNNER_TOKEN`
(`sandbox/runner.go`). A request carries a command line, working directory, environment,
timeout, scope and deny rules (`ExecRequest` in `sandbox/types.go`). Image, mounts, user
and capabilities are runner constants or runner configuration; a request cannot set them.
Environment names are filtered and the working directory is confined
(`sandbox/validate.go`).

### Worker egress

The worker has no route out of its task network. Its only path is the egress proxy, which
accepts HTTP CONNECT on 3128 and SOCKS5 CONNECT on 1080, resolves names itself and dials
the addresses it checked (`sandbox/policy.go`, `sandbox/proxy.go`). The allowlist is the
task's operator-approved scope; everything else is refused. The runner computes a
never-list from the live Docker networks (loopback, link-local, metadata endpoints, the
egress, capture and task subnets, every bridge gateway) and passes it to the proxy, so no
scope opens those addresses. `nmap` on the worker path is `cmd/artex-nmap`, a connect
scanner that goes through the proxy. Details are in [SANDBOX.md](SANDBOX.md).

## 3. What runs where

The container boundary covers commands the agent starts. Several agent capabilities run
inside the panel process.

| Activity | Runs in | Network control |
| --- | --- | --- |
| Bash, custom command and script tools, stdio MCP servers | Worker | Egress proxy |
| `nmap` | Worker, through the proxy-backed scanner | Egress proxy |
| WebFetch, HTTP tools, asset enrichment | Panel | `sandbox.EgressPolicy` built from the task scope (`agent/sandbox.go`), target gate, `intercept.PinnedDialer` |
| Recording MITM proxy on 8788 | Panel | Makes the outbound connection for worker traffic while capture is on (`traffic/capture.go`) |
| Shared browser (opt-in, `ARTEX_SHARED_BROWSER`) | Panel | URLs passed as tool arguments are checked (`server/sharedbrowser_guard.go`) |
| File tools: Read, Write, Edit, MultiEdit, LS, Glob, Grep | Panel, under the executor identity and confined with `os.Root` | Not applicable |
| Planner, worker, main-agent and chat model loops; LLM calls | Panel | LLM endpoint policy (`ARTEX_LLM_PRIVATE_ENDPOINTS`) |

With `ARTEX_SANDBOX=required` (the default) there is no local fallback: if the runner is
unreachable, tasks do not start and running tasks pause (`sandbox/types.go`,
`agent/sandbox.go`).

## 4. Deployment shapes

| Shape | Sandbox backend | Notes |
| --- | --- | --- |
| Docker Compose (`docker-compose.yml`, `docker-compose.ghcr.yml`) | Docker, through the runner | The default. `docker-compose.desktop.yml` swaps bind mounts for named volumes on Docker Desktop |
| Kubernetes (`deploy/helm/artex`) | Kubernetes pods, through the runner's namespaced Role | Default-deny NetworkPolicies, ValidatingAdmissionPolicies that pin the task pod specification, panel and runner on read-only root filesystems, one panel replica with a `Recreate` strategy |
| systemd or bare binary (`docs/examples/artex.service`) | None; there is no runner | The server runs as a non-root user, so the executor privilege drop does not apply. `server/isolation.go` fails closed on a failed isolation self-test unless `ARTEX_ALLOW_UNISOLATED=1` is set, and tasks need `ARTEX_SANDBOX=off` |

Optional overlays: `docker-compose.egress.yml` (`egress-guard`, a host-network filter for
the panel's network), `docker-compose.ghidra.yml` (a Ghidra sidecar on its own internal
network) and `docker-compose.selinux.yml` (labels for the panel's bind mounts).

## 5. Solution view

ARCHITECTURE.md covers the two graphs, the package map and the execution flow. The roles
and what bounds each one:

| Role | Job | Tools | Guard |
| --- | --- | --- | --- |
| Goals | Turns the brief into goals, constraints and proposed scope | `set_goals`, `set_constraints`, `add_task_scope` | No shell; eight turns |
| Planner | Sole author of intents | Graph tools, Bash, file tools, WebFetch | Built-in deny rules and the target gate (`guard.NewTargetOnly`) |
| Worker, N per task | Executes one claimed intent and writes facts, assets and findings back | Domain tools, Bash, file tools, WebFetch, custom, MCP and skill tools | Full guard |
| Main agent | Conversation with the operator about a task | Orchestration tools only | Target gate |
| Chat agent | Platform management on request | Skill, custom-tool and MCP management tools | Persistence approvals |

Every role runs the Norma runtime with `PermissionMode: ModeBypass`. All gating is done
by the `PreToolUse` hook that `guard` registers, so the guard is the single enforcement
point for rules, the judge, the target gate and approvals. Norma is required as
`github.com/Autumn-27/norma` and replaced in `go.mod` by `github.com/BaaRai/Norma`.

Engine state (planner loop, worker goroutines, steering queues, the SSE broadcaster) is
held in memory in the panel process. A restart restores eligible tasks from the database.

## 6. Data architecture

### Stores

| Data class | Store | Protection at rest |
| --- | --- | --- |
| LLM keys, proxy credentials, MCP environment, task credential passwords, notification and chat-bridge configuration, rewrite rules, evidence request and response heads | PostgreSQL | AES-256-GCM per value, with `table.column` as authenticated data (`db/secrets.go`) |
| Asset and exploration graphs, findings, activity, approval history, LLM usage and optional raw LLM records, server logs | PostgreSQL | Database access control |
| Live traffic: request and response heads, bodies up to 256 KiB, full-text index | SQLite at `data/traffic/_index/index.sqlite` | File permissions |
| Traffic bodies over 256 KiB | `data/traffic/_blobs`, content-addressed | File permissions (`0600`) |
| Evidence bodies | The evidence store, content-addressed and re-hashed on read (`evidence/store.go`) | File permissions |
| Task workspaces, transcripts, command-output spills | `data/tasks`, `data/transcripts`, `data/spill` | File ownership and the executor layout described in SECURITY.md |
| MITM CA key | `data/traffic/_ca` | `0600`, created exclusively (`traffic/ca.go`) |
| `jwt.key`, `secret.key` | The key directory (`ARTEX_JWT_KEY_DIR`), outside `data/` | `0600` in a `0700` directory |
| Task archives | `data/archives` or S3 (`archivestore/`) | On S3, server-side encryption and HTTPS |

The sealing key comes from `ARTEX_SECRET_KEY` or `secret.key`. The server refuses to
start when sealed rows exist and no usable key is available.

### Tenancy

Tables carry no owner or tenant column. A company groups assets and tasks. Recorded
traffic is keyed by host, so company views filter by a host list. One installation is one
trust domain; separation between engagements is by deployment.

### Schema management

`db.Open` takes a PostgreSQL advisory lock, runs the idempotent `db/schema.sql`, then
applies numbered migrations from `db/migrations/`, recording each name and SHA-256 in
`schema_migrations` (`db/db.go`, `db/migrate.go`). Migrations are forward-only, and an
older binary refuses a database with a migration it does not ship. The traffic index has
its own inline schema in `traffic/traffic.go`. The application therefore needs DDL rights
at every start.

### Retention and deletion

- Traffic retention is `traffic_retention_days`; `0`, the default, keeps everything.
- Evidence is copied into its own store, so bound findings keep their snapshots after the
  raw capture is pruned.
- Task deletion stages files and traffic, commits the database change, then finalises;
  blobs are reclaimed by reference count.
- Deleting a company clears the company reference on its tasks. Findings keep a nullable
  task reference.

### Backup units

A consistent backup has three parts: the PostgreSQL dump, the `data/` directory (which
includes the SQLite traffic index, evidence blobs and the MITM CA key) and the key
directory. `scripts/backup.sh` produces the first, and the second with `--with-data`.
The key directory is backed up separately; see [OPS.md](OPS.md).

## 7. Security architecture

### Controls and their defaults

| Control | Where | Default |
| --- | --- | --- |
| Worker container and egress proxy | `sandbox/` | On (`ARTEX_SANDBOX=required`); proxy denies anything outside approved scope |
| Executor privilege drop and confined file tools | `server/execpriv_unix.go`, `agent/filetools_identity.go` | On when the server runs as root; startup self-test fails closed |
| Route permissions | `server/routes.go`, `server/perm` | A route registered without a permission returns 403 |
| Secret sealing | `db/secrets.go` | On |
| Intercept rules: deny, ask, allow | `intercept/`, built-in rules seeded in `db/db.go` | A call that matches no rule is allowed unless the judge is enabled |
| LLM judge | `intercept/closed_judge.go` | Off; when on, the closed mode turns every failure into an ask |
| Target gate | `intercept/target_gate.go` | On for tasks created with a scope, off for unscoped tasks (`db/tasks.go`) |
| Dial-time pinning and redirect checks | `intercept/target_dial.go`, `intercept/target_redirect.go` | On for clients the platform owns |
| Persistence approvals for custom tools, MCP servers and skills | `intercept/persistence.go` | Human-only ask, also in Turbo mode |
| Untrusted-output framing | Norma, toggled in `agent/untrusted_boundary.go` | On |
| Turbo mode (auto-accepts asks that are not human-only) | `intercept/intercept.go` | Off, per task |
| Token and turn budgets | `agent/budget.go` | Unlimited unless set |
| Noise governor | `egress/` | Off |

Allow rules match one simple Bash command with an exact literal prefix. Deny and ask
rules also walk pipelines, wrappers and nested shells (`intercept/argv.go`,
`intercept/argv_compound.go`). The target gate reads targets from the declared text of a
call; the egress proxy is what constrains connections a command actually makes.

Agents cannot widen their own scope: scope rows proposed by an agent are not
operator-approved (`db/task_scope.go`), and approving a target does not widen egress.

### Identity and sessions

- One account, created through `/setup` with a one-time token printed to stderr at
  startup.
- Passwords are bcrypt hashes. There is no MFA, SSO or OIDC.
- Sessions are HS256 JWTs with a seven-day lifetime, each backed by a server-side session
  row that logout and password change revoke (`server/auth.go`).
- The token travels only in `Authorization: Bearer`; cookies are never a session, and
  event streams use `fetch` so the token stays out of URLs (`web/src/lib/sse.ts`).
- The console keeps the token in `localStorage`. The browser extension and the MCP shim
  use the same session token.
- Login attempts are limited per client IP; `ARTEX_TRUSTED_PROXIES` controls which
  forwarded addresses are believed (`server/login_limit.go`).
- Approvals record the session subject, source and decision; history is served from
  `/api/intercept/history`.

### Transport

The server speaks plain HTTP and is designed to sit behind a TLS-terminating reverse
proxy (README, "Reverse proxy deployment"). The Compose default binds the console to
loopback, connects to PostgreSQL with `sslmode=disable` on the Compose network, and
reaches the runner over an internal network.

### Response headers

`server/security_headers.go` sets `X-Content-Type-Options`, `Referrer-Policy`,
`X-Frame-Options` and a Content-Security-Policy with `frame-ancestors 'self'` and an
`img-src` restricted to same-origin, `data:` and `blob:`. HSTS is added when the request
arrived over HTTPS.

## 8. Experience architecture

### Channels

| Channel | Carries |
| --- | --- |
| Web console | Everything |
| Telegram chat bridge (opt-in, long-poll, allow-list by chat and user) | Task selection, messages to the main agent, pause and resume, Allow or Block on approvals |
| Notifications | Finding events |
| Browser extension | Captures the active tab's traffic through the debugger API and posts it to `/api/traffic/ingest` |

### Console map

The console is a Next.js static export (`web/`), embedded in the binary with
`-tags embedui`. Routes under `web/src/app`:

| Journey | Routes |
| --- | --- |
| First run and sign-in | `(auth)/setup`, `(auth)/login` |
| Configure | `system/llm`, `system/agents`, `system/skills`, `system/tools`, `system/mcp`, `system/settings`, `system/notify`, `system/chat-bridge` |
| Define scope | `function/assets`, `function/sync`, `system/intercept`, `system/intercept/assets` |
| Launch and watch | `function/tasks`, `function/tasks/detail`, `dashboard`, `chat` |
| Decide | `system/intercept/approvals`, the Interception tab in task detail, inline cards in the transcript |
| Review | `function/findings`, `function/traffic`, `function/browser`, `function/commands`, `function/llm-records`, `function/workspace`, `system/logs` |
| Report | The Report tab in task detail; findings and HAR export from their pages |

### Requests to the operator

Three mechanisms ask the operator for something:

| Request | Raised by | Appears in |
| --- | --- | --- |
| Tool approval | An ask rule, the judge or the target gate | Approvals page, task Interception tab, inline transcript card, dashboard card, sidebar badge; Telegram when the bridge is on |
| Scope approval | Scope proposed by an agent | Banner in task detail |
| `ask_operator` | A worker that needs an OTP, a captcha answer or a decision (`server/ask_operator.go`) | A message in that worker's transcript; the intent pauses |

Rule asks carry a per-rule timeout and action. Judge asks default to 300 seconds, then
deny. Console pollers pause while the browser tab is hidden (`web/src/lib/polling.ts`).

### Rendering untrusted content

The console displays target-controlled text throughout. Markdown is rendered with
`react-markdown` without raw HTML, off-origin images are turned into links
(`web/src/components/markdown.tsx`), SVG files are shown as source, and no captured
response is rendered in a frame.

### Front-end structure

- **State.** Page-level reducers in `_state` folders, two small stores (preferences and
  the selected company), and TanStack Query, introduced on `system/mcp`
  (`web/src/lib/query`).
- **Live updates.** Server-sent events for task activity, side questions, the shared
  browser and logs; interval polling elsewhere.
- **API types.** Hand-written in `web/src/lib/types.ts`.
- **Localisation.** English source strings plus five dictionaries (`fr`, `pt-BR`, `tr`,
  `vi`, `zh-CN`); `web/scripts/check-i18n.mjs` enforces key parity in CI.
- **Checks.** Biome, `tsc` and node unit tests for reducers and libraries.

## 9. Integrations

| Integration | Direction | Notes |
| --- | --- | --- |
| LLM providers | Outbound from the panel | Profile chains with failover and optional per-intent rotation (`llmpool`); `llmrec` can record raw exchanges when enabled |
| MCP servers | stdio in the worker; HTTP and SSE from the panel (`mcphttp`) | Environment sealed at rest; registration is a persistence approval |
| Notifications (`notify`) | Outbound | Destination checks at connection time; credentials masked on read-back |
| Telegram bridge (`chatbridge`) | Outbound long-poll | No inbound endpoint |
| S3 archives (`archivestore`) | Outbound | Server-side encryption required |
| Scanner ingest (`ingest_bbot`, `ingest_scan_output`) | File read inside the workspace | The scanner's scope verdict is trusted; see SECURITY.md |
| Traffic tamper hooks (`traffic/hookvm`) | In-process | Opt-in; an interpreter for a Go subset with a closed import list and step, memory and time budgets |

## 10. Delivery and operations

- **CI** (`.github/workflows/ci.yml`): gofmt, build, cross-compiles, vet, race tests
  against PostgreSQL, permission tests under root, govulncheck, shellcheck, the web checks
  and Python unit tests. Actions are pinned by commit.
- **Images**: base images are pinned by digest and `sandbox/dockerfile_pins_test.go`
  enforces it; tool binaries are checked against SHA-256 values in the Dockerfile.
- **Release** (`.github/workflows/release.yml`): archives with SHA-256 sums, a CycloneDX
  SBOM and build-provenance attestations; multi-architecture images on GHCR.
- **Availability**: one panel replica. The traffic index is a local SQLite file and
  engine state is in memory, so an upgrade restarts the panel and running tasks pause.
- **Health**: `/api/health` and `/api/ready`. There are no metrics or tracing endpoints;
  logs go to the process output and to the console's log viewer.
- **Configuration, backup, key rotation**: see [OPS.md](OPS.md).

## 11. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md): packages, execution flow, trust boundaries, decisions.
- [SANDBOX.md](SANDBOX.md): runner API, per-task network, egress proxy.
- [OPS.md](OPS.md): startup, configuration precedence, backup, key rotation.
- [managed-execution-scope-and-audit.md](managed-execution-scope-and-audit.md): scope and approval audit.
- [chat-bridge.md](chat-bridge.md): the Telegram bridge.
- [task-archive-storage.md](task-archive-storage.md): archives and S3.
- [SECURITY.md](../SECURITY.md): reporting, trusted inputs, isolation residuals.
