# Interview rubric

Walk topic-by-topic in order. Within each topic, ask only the questions not already answered by what the user has said. In Progressive mode, batch 3–5 related questions per turn. In Adaptive mode, judge per use case how many to ask.

## Topic 1 · Goal & user journey (always)

- Who triggers this workflow, and what outcome do they need?
- Walk me through the happy path from trigger to done.
- What does "done" feel like for the user — what do they see or receive?
- Is there a current manual or partial process this replaces or extends?

## Topic 2 · Trigger / ingress (always)

- What kind of trigger? Pick one of: `user_request` · `api_request` · `external_webhook` · `scheduled_trigger` · `file_event` · `table_event` · `connector_event` · `agent_action` · `approval_callback` · `system_event`
- How do we recognize a duplicate trigger? (this defines the `idempotency_key`)
  - Webhook → provider event id field
  - Scheduled → cron expression + time-window timestamp
  - User action → action id from the UI
  - File event → path + version hash
  - API request → client-supplied idempotency header

## Topic 3 · Inputs & preconditions (always)

- What inputs are required at trigger time? (payload schema — key fields + types)
- What context is implicit? (user_id, workspace_id, app_id, tenant)
- Does this workflow depend on another workflow completing first? (→ `command_dependencies` candidates)

## Topic 4 · Plan shape (always; this branches everything below)

- Sync (caller waits for the result) or async (caller gets a handle, polls or is notified later)?
- Deterministic (fixed steps coded in advance) or agentic (LLM chooses next action)?
- If agentic: single agent or swarm (multiple agents with a coordinator)?

Branching:

- **Agentic** → also ask: which tools may the agent call? Which connectors? What memory scope? What's the `max_steps` budget?
- **Swarm** → also ask: join strategy (all_success / coordinator_synthesis / best_of_n / human_review)? `max_agents`, `max_depth`?
- **Deterministic** → skip the agentic follow-ups.
- **Sync** → confirm latency budget; sync rules out agentic for most cases.

## Topic 5 · Steps & decisions (always)

- Walk me through the steps between trigger and done. Number them.
- Which steps are *decisions* (the workflow branches)?
- Which steps read external state (read-only) vs mutate it (side effects)?

## Topic 6 · External systems / connectors (skip if no I/O)

- Which external systems are involved? (postgres, databricks, slack, github, gmail, s3, salesforce, snowflake, llm provider, vector db, custom HTTP)
- For each: read-only or writes?
- Does the connector support idempotency keys natively? If yes, what's the naming convention?
- Rate limit or cost concerns per connector?

## Topic 7 · Side effects + compensation (skip if no external writes)

For each side effect, ask: **what's the inverse?**

Common patterns:

- Created record → delete or mark cancelled
- Published artifact → unpublish or unset published flag
- Sent notification → send correction
- Opened ticket/PR → close
- Granted access → revoke
- Charged payment → refund (this is a *different* operation, often complex)

Per compensation: pure-counter (only undoes the original) or complex (introduces new effects that themselves need compensation)?

## Topic 8 · Approvals / human gates (skip if fully automated)

- Where in the plan does a human need to approve?
- Who approves? (specific user, role, group, the requesting user themselves)
- What information does the approver need in the `review_packet` to decide? (requested action, requester, reason, affected data, triggering policy, expected outcome, risk level)
- Expiration policy if they don't respond?
- On rejection: terminate the command, or branch to an alternate path?

## Topic 9 · Memory (skip if stateless)

- Anything to remember across runs? (preferences, learned facts, constraints, user-specific tuning)
- Scope: user / team / workspace / app / connector / project?
- Memory type: preference / instruction / constraint / fact / negative_preference / approval_preference / connector_preference / format_preference?
- Sensitive enough to need explicit consent at write time?
- Conflict resolution: latest wins, supersede with audit, or ask human?

## Topic 10 · Artifacts (skip if no durable outputs)

- What does the workflow produce that a user later reads or downloads?
- Type: report / file / table / query_result / dashboard / notebook / agent_answer / approval_packet / connector_snapshot / model_output / memory_summary?
- Versioning policy? Archival?
- Where is the artifact stored — Postgres pointer + object storage (large), or all-in-Postgres (small)?

## Topic 11 · Cancellation & failure (always)

- If the user cancels mid-flight, what should happen? `graceful` (finish current step, exit) or `compensate_then_stop` (walk effects in reverse, undo)?
- What's the cost of a partial failure? (orphaned external records, wasted budget, user confusion)
- Are there safe checkpoints, or does any partial state require compensation?

## Topic 12 · Constraints (always)

- Latency target — user-perceptible (<500ms), in-session (<5s), background (minutes), batch (hours)?
- Cost/budget cap per run? Per day?
- Compliance — audit retention period? PII handling? Regulated data (HIPAA, SOX, GDPR)?
- Multi-tenant — must isolate by `workspace_id`?

## Topic 13 · Verification (always)

- How does the user or operator know the workflow worked?
- What's the acceptance test for a successful run?
- What's the most important failure case to catch in testing?
- Is there a metric that signals degradation (success rate, latency p99, approval backlog)?

## Sense-check before synthesizing

Once the interview is "complete enough," verify these required fields are answered. If any is missing, ask one more targeted question before producing the doc.

- Trigger type and idempotency strategy → both established
- Plan shape (sync/async/agentic) → established
- At least one terminal success criterion → established
- If side effects exist: compensation per side effect → established
- If approvals exist: review packet contents → established
- If agentic: `allowed_tools` + `memory_scope` + `max_steps` → established
- Cancellation mode → chosen
- Test acceptance criterion → at least one

If 2+ required fields are missing, finish the interview before producing the doc. If only 1 is missing and the user seems impatient, produce a partial doc with the missing field marked as **TBD** and a directly named question in *Open questions*.
