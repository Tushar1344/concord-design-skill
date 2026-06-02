# Concord primitives · quick reference

Used during synthesis. Each item names the architecture-spec section it comes from. Never invent a primitive that isn't here — if the user describes something unmapped, surface it as an *Open question* instead.

## Commands (§4.2, §13.1)

A command is durable intent. Each row carries:

- `command_id`, `command_type`, `requested_by`, `ingress`
- `payload`, `context` (workspace_id, user_id, trace_id, …)
- `status` — Concord *domain* state, separate from runtime workflow state
- `cancellation_mode` ∈ `{graceful, compensate_then_stop}`
- `idempotency_key` (unique, sparse) — for ingress-level dedup
- `dbos_workflow_id` — joins to the runtime adapter's workflow

Status machine: `created → validated → queued → running → succeeded | failed | cancelled | compensated | expired`. Customize the path for the workflow if needed but stay within these states.

## Command dependencies (§13.4)

Fan-in join table `command_dependencies`. A child sits in `blocked` until every parent reaches its `required_status` (default `succeeded`). `propagate_cancellation` (default true) propagates parent cancel down to the child.

## Policy decisions (§21)

Allowed decision values: `allow` · `deny` · `require_approval` · `require_more_input` · `route_sync` · `route_async` · `redact` · `escalate`.

Standard policy categories to compose:

- `permission` — RBAC / capability check
- `cost` — budget cap
- `data_safety` — PII / regulated data
- `external_sharing` — exposes data outside the org
- `destructive_action` — irreversible side effect
- `memory_consent` — write to user-scoped memory
- `connector_scope` — allowed connector operations
- `agent_risk` — agentic decision boundaries
- `rate_limit` — bucket caps
- `approval_requirement` — explicit human gate

## Plan & execution (§4.4)

Execution modes: `sync_function`, `async_task`, `connector_call`, `agent_tool_call`, `human_task`, `external_job`.

Each task run records: status, attempt, claimed_by, lease_until, started_at, completed_at, result, error.

## Effects (§13.5, §24)

`CoreEffect(effect_type, payload, idempotency_key, declared_compensation, counter_effects)`.

Lifecycle: `planned → executing → succeeded | failed`. Inserted as `domain_effects` rows upfront from `CoreResult.effects`; the runtime adapter transitions them.

Distinct from artifacts: artifacts are *outputs the user reads*; effects are *side-effect plans on the outside world*.

## Domain events (§25)

Single append-only table, three purposes — disambiguated by `purpose` column:

- `event` — business stream
- `audit` — compliance trail
- `agent_step` — agent observability (carries step_index, tool_name, latency_ms, token_usage, cost_units)

## Approval (§22)

First-class durable record, never just a Slack message. The `review_packet` should include: requested action, requester, reason, affected data/artifact, triggering policy, expected outcome, risk level, expiration. Statuses: `pending · approved · rejected · expired · cancelled`.

## Memory (§23)

Semantics in Concord; storage backend is a swappable `MemoryStore` connector (Postgres + optional pgvector default; Pinecone, Weaviate, custom alternates).

Scopes: `user · team · organization · app · workflow · connector · dataset · project`.

Types: `preference · instruction · constraint · fact · negative_preference · approval_preference · connector_preference · format_preference`.

Writes are *candidates* first; require policy + consent before commit.

## Artifact (§24)

Durable outputs. Types: `report · file · table · query_result · dashboard · notebook · agent_answer · approval_packet · connector_snapshot · model_output · memory_summary`.

Statuses: `draft · created · validated · published · archived · deleted · failed`.

Stored as Postgres pointers; large blobs live in object storage with a `location` reference.

## Cancellation (§30)

Two modes:

- `graceful` (default) — finish current step, exit cleanly. Transitions: `running → cancelling → cancelled`. Runtime's hard `workflow.cancel()` is *not* called; each step's prelude checks the cancellation flag.
- `compensate_then_stop` — walk effects in reverse, run declared compensations, exit. Transitions: `running → cancelling → compensating → compensated → cancelled`.

`immediate` and `checkpoint_then_stop` exist as future modes but are not in scope today.

## Compensation (§31) — three-layer design

1. **Manifest at registration.** Each operation declares its `produces` effects + `requires_compensation`. Each compensation declares `of=<operation>`, `produces` (inverse effects), and `counter_effects=true|false`.
2. **Graph validator at startup.** Concord rejects: missing compensations for required operations, chain depth > N, cycles, `counter_effects=true` declarations whose produced effects aren't inverses, and runtimes that don't declare the required capabilities.
3. **Runtime drift detector.** Compensation steps are wrapped; emitted effects compared against declared. Drift writes a `compensation_drift` row.

## Agent run / Swarm run (Part II)

`AgentRun` — one execution of one agent role. Carries `goal`, `allowed_tools`, `allowed_connectors`, `memory_scope`, `context_scope`, `max_steps`, `spawn_depth`.

`SwarmRun` — coordinated multi-agent execution. Carries `objective`, coordinator AgentRun, `execution_mode` (parallel/sequential/competitive/review/hierarchical), `join_strategy`, `max_agents`, `max_depth`, `max_total_steps`, `max_cost_units`.

Subagent scoping rule: `child_scope ⊆ parent_scope` for tools, connectors, and memory.

Join strategies: `all_success · first_success · quorum · coordinator_synthesis · evaluator_selection · human_review · best_of_n · map_reduce · consensus · ranked_review`.

## Connectors

Examples: `postgres · databricks · slack · gmail · google_drive · github · salesforce · snowflake · s3 · llm_provider · vector_db · notification_provider · internal_http`.

Each connector declares: capabilities, auth mode, rate limits, idempotency support.

## Runtime (DurableRuntime protocol, §41)

Concord declares contracts; the runtime adapter executes mechanics. Default adapter: DBOS. Future: Temporal (native sagas + workflow versioning).

`DurableRuntime` protocol surface: `submit_workflow`, `wait_for_result`, `cancel`, `enqueue_step`, `schedule`, `signal`.

Adapter capabilities (used by registration validator): `DURABLE_WORKFLOWS · DURABLE_STEPS · QUEUES · SCHEDULES · SIGNALS · SUBWORKFLOWS · EFFECT_INTERCEPTION · SAGA_COMPENSATION_NATIVE · WORKFLOW_VERSIONING`.

When the catalog needs `SAGA_COMPENSATION_NATIVE` and DBOS doesn't declare it, recommend Temporal — DBOS still runs compensation chains via Concord-orchestrated sub-workflows, but without native saga atomicity.

## Standard queue names

`connector_calls · agent_runs · swarm_children · notifications · scheduled_maintenance · high_risk_operations · primitiveflow_default`

Queue choice is a planning outcome — Concord declares the name, the runtime owns the mechanics.

## Error taxonomy (§32, §33)

Classes: `validation_error · policy_denied · approval_rejected · transient_connector_error · permanent_connector_error · rate_limited · timeout · cancelled · agent_failed · human_input_missing · unknown_error`.

Per-operation `RetryPolicy(operation, retryable, max_attempts, backoff_seconds, requires_idempotency_key)`. Wired to the runtime via `compile_policy(operation) -> dict` returning step retry kwargs.

Retryable by default: `transient_connector_error`, `rate_limited`, `timeout`, transient database errors.
Not retryable by default: `validation_error`, `policy_denied`, `approval_rejected`, `permission_denied`.

## Test categories (§47)

- **Unit** — functional core (pure functions over typed dataclasses)
- **Integration** — Postgres + runtime adapter
- **Workflow** — end-to-end
- **Safety** — policy denial, forbidden tool calls, memory consent, compensation drift
- **Boundary discipline** — `concord_boundary_check.py` rejects `dbos`/`temporalio` imports outside the runtime adapter file
