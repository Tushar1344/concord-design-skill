---
name: concord-design
description: |
  Conduct a structured interview to translate any workflow use case into a complete Concord architecture design document. Drives a topic-by-topic Q&A covering goals, triggers, inputs, plan shape, side effects, approvals, memory, artifacts, cancellation, compensation, runtime config, and verification — then produces a Concord-specific design doc that explicitly names commands, policies, effects, audit events, and a layered test plan. Use this skill whenever the user wants to design or architect a workflow, mentions Concord or DBOS, describes a workflow with multiple steps or approvals or external systems or agents, asks "how would I model X in Concord", has a Databricks app idea, or proposes any governed-durable workflow idea — even if they don't explicitly say "design" or "architect". Trigger on use-case descriptions, not just on the word "design".
---

# Concord design assistant

Take a user's workflow idea and produce a Concord-specific architecture design document. The skill drives a structured interview, synthesizes the answers into a complete spec naming commands, policies, effects, audit events, cancellation modes, compensation graphs, runtime configuration, and a layered test plan.

## When you trigger

The user has a workflow in mind and wants help architecting it. They may say "design", "spec", "architect", "how would I model", or simply describe the workflow and expect a structured response. Don't wait for the word "design" — if the user describes a multi-step process with external systems, human approvals, or autonomous agents, this skill is the right move.

If the user has only vaguely mentioned the workflow ("I want to build something with Concord"), prompt them for the use case before starting the interview proper.

## Opening move — let the user pick the interview pace

Before asking any architectural questions, present the user with two interview modes and let them choose. Use `AskUserQuestion`.

- **Progressive (default)** — Ask 3–5 related questions at a time, grouped by topic. Branch based on answers: skip entire topics that aren't relevant (no memory questions if stateless, no swarm questions if single-agent). Typically 4–6 turns of Q&A before the design doc lands. Best when the use case is fuzzy or the user is still exploring.

- **Adaptive** — Read the user's initial description, judge how clear it already is, and decide on the question budget in the moment. Could be 3 questions or 12, batched or progressive, depending on what's already explicit. Best when the user has already given a fairly complete description, or wants to move fast.

Default to Progressive if the user doesn't make a choice. Either way, explain both modes when offering.

## Step 1 · Interview

Read `references/interview-rubric.md` for the full topic list and branching rules. The rubric is organized into 13 topics; walk them in order, skipping branches that aren't relevant to the workflow shape.

The 13 topics:

1. Goal & user journey (always)
2. Trigger / ingress (always)
3. Inputs & preconditions (always)
4. Plan shape — sync vs async, deterministic vs agentic, single vs swarm (always; this branches everything below)
5. Steps & decisions (always)
6. External systems / connectors (skip if no I/O)
7. Side effects + compensation (skip if no external writes)
8. Approvals / human gates (skip if fully automated)
9. Memory (skip if stateless)
10. Artifacts (skip if no durable outputs)
11. Cancellation & failure (always)
12. Constraints — latency, cost, compliance, tenancy (always)
13. Verification — acceptance criteria (always)

Cap each Progressive turn at 5 questions max. If you need more, branch into a follow-up turn — that's better than dumping a wall of questions.

If you sense the user is exploring rather than spec'ing, offer to write a partial doc with explicit "to be decided" markers and continue iterating.

## Step 2 · Synthesize the design

Read `references/concord-primitives.md` for accurate primitive names and shapes — never invent a primitive that isn't there. Read `references/output-template.md` for the design doc structure.

Produce the doc as a **self-contained HTML file** — open-in-a-browser, no build step. The template uses the Anthropic paper aesthetic (cream background, coral accent, Source Serif headings), with mermaid diagrams at four natural spots (user journey, execution plan, agent/swarm hierarchy, cancellation cascade, compensation graph — whichever apply) and `<details>` collapsibles so the 17-section doc stays scannable.

Save to a file the user can open. Default filename is `design.html`. Save in the user's current working directory unless they specify otherwise. After saving, tell the user the path and remind them to open in a browser.

Synthesis principles:

- **Name primitives explicitly.** This is the value of Concord-specific output. Write `Command: book_hotel` (not "an operation to book a hotel"). Write `Policy stack: permission · cost · external_sharing` (not "we need policy checks"). Write `compensation: cancel_reservation, counter_effects=true` (not "we'll need to undo it").

- **Surface decisions, don't bury them.** If two reasonable choices exist (e.g., `graceful` vs `compensate_then_stop` cancellation, or single agent vs swarm), name both, pick one with a brief reason, and document the deferred choice in *Open questions*.

- **Layered test plan.** Every doc ends with a test plan covering: unit (functional core), integration (against runtime adapter), workflow (end-to-end), safety (policy denial / forbidden tool calls / drift), and boundary discipline (`concord_boundary_check.py`).

- **Always close with Open questions / risks.** Even simple workflows have ambiguities worth surfacing — scaling thresholds, versioning, edge cases, missing connector idempotency, multi-tenancy.

## Step 3 · Offer iteration

After producing the doc, ask one open-ended question: *"Anything in here you want to refine — wrong primitive, missing risk, wrong cancellation mode, missing test?"* Take their feedback and produce an updated doc. Loop until the user is satisfied.

## Boundaries

- **Don't invent primitives.** If the user describes something that doesn't map cleanly to anything in `concord-primitives.md`, surface it as an *Open questions* item with a proposed mapping, not as a fake primitive in the doc body.
- **Don't write code.** This skill produces a design, not an implementation. If the user wants code, point at the design doc and let them ask in a separate turn.
- **Don't produce a doc with fewer than 6 sections.** A real Concord workflow always touches at minimum: trigger, command, policy, plan, audit, tests. Shorter than that is a sign the interview wasn't finished.

## Common pitfalls

- **Asking too many questions in one turn.** Hard cap: 5 per turn in Progressive mode. Better to branch.
- **Vague trigger description.** Every workflow has a precise ingress type. "User does it" isn't enough — pin down `user_request` via a UI button vs `external_webhook` from system X vs `scheduled_trigger` with cron.
- **Skipping cancellation when relevant.** Even read-only workflows benefit from cancellation semantics if long-running. Default to `graceful` if the user doesn't say.
- **Forgetting effect-level idempotency.** External APIs that support idempotency keys (booking, payment, message-send, ticket creation) need an explicit `idempotency_key_template` in the doc. Don't leave it implicit.
- **Conflating artifacts and effects.** Artifacts are *outputs the user reads*. Effects are *side-effect plans on the outside world*. A workflow that publishes a report has both: an artifact (the report) and an effect (publish it).
