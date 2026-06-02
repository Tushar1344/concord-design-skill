# concord-design

A Claude skill that walks a user from "I have a workflow idea" to a complete **Concord architecture design document** through a structured interview. Output is a self-contained HTML file with mermaid diagrams, collapsible sections, and explicit naming of Concord primitives (commands, policy, effects, audit, approvals, cancellation modes, compensation graphs, runtime config).

## What it does

1. **Asks the user to pick a pace** — *Progressive* (3–5 questions per turn, branching) or *Adaptive* (Claude judges per use case).
2. **Conducts an interview** covering goals, trigger, inputs, plan shape, side effects, approvals, memory, artifacts, cancellation, constraints, and verification.
3. **Synthesizes a Concord design doc** — explicit command names, policy stack, effects table, compensation graph, runtime config, layered test plan.
4. **Offers iteration** on the produced design.

## Output

A single self-contained HTML file. Open in any browser — no build step. See three concrete examples produced by this skill:

- [hotel-booking · approval-gated flow with compensation](https://tushar1344.github.io/concord-architecture/examples/hotel-booking.html)
- [vendor-data-sync · scheduled deterministic flow](https://tushar1344.github.io/concord-architecture/examples/vendor-data-sync.html)
- [revenue-investigation-swarm · agentic flow with governance](https://tushar1344.github.io/concord-architecture/examples/revenue-investigation-swarm.html)

## Layout

```
concord-design/
├── SKILL.md                          # the skill itself
├── references/
│   ├── concord-primitives.md         # one-page reference of Concord primitives
│   ├── interview-rubric.md           # topic-by-topic Q&A with branching
│   └── output-template.md            # full HTML template + per-section patterns
└── evals/
    └── evals.json                    # 3 test prompts for skill evaluation
```

## Install

This is a Claude skill — drop the `concord-design/` directory into your Claude skills location and Claude will pick it up.

```bash
# example: into a Claude Code skills directory
cp -r concord-design ~/.claude/skills/
```

## When the skill triggers

Anytime the user wants to design or architect a workflow that touches multiple steps, external systems, human approvals, or autonomous agents — even if they don't explicitly say "design" or "architect". Triggers on phrases like "how would I model X in Concord", "I'm building Y for Databricks", "help me think through this workflow."

## Companion spec

The Concord architecture spec (and these worked examples as live pages) lives at:

**[https://tushar1344.github.io/concord-architecture/](https://tushar1344.github.io/concord-architecture/)**

## License

MIT
