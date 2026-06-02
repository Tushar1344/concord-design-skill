# Output design doc template — self-contained HTML

The skill produces **one self-contained HTML file** per design. Open in a browser and it just works — no build step, no install. Visuals follow the Anthropic paper aesthetic (cream background, coral accent, Source Serif headings). Sections are collapsible (`<details>`). Diagrams use mermaid.

Save with extension `.html`. Name it `design.html`.

## Why HTML, not markdown

- Mermaid diagrams render inline. The skill produces diagrams at four natural spots — they need to render, not just be ASCII shells.
- `<details>` collapsibles make a 17-section doc scannable without scrolling forever.
- Anyone can open it in a browser; no markdown-renderer required.
- The single-file pattern matches the Concord architecture spec on GitHub Pages — same tooling, same feel.

## File skeleton

Produce the doc by filling in the placeholders below. The skeleton is ~120 lines of CSS + JS scaffolding and ~200 lines of content for an average workflow.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>{{WORKFLOW_NAME}} · Concord design</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,400;8..60,500&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10.9.0/dist/mermaid.esm.min.mjs';
  mermaid.initialize({
    startOnLoad: true,
    theme: 'base',
    themeVariables: {
      fontFamily: 'Inter, sans-serif',
      primaryColor: '#FAF8F2',
      primaryTextColor: '#141413',
      primaryBorderColor: '#D97757',
      lineColor: '#8A8478',
      background: '#F0EEE6',
      mainBkg: '#FAF8F2',
      nodeTextColor: '#141413',
      textColor: '#141413',
      noteBkgColor: '#F5E9DC',
      noteBorderColor: '#D97757',
      actorBkg: '#FAF8F2',
      actorBorder: '#D97757',
      actorTextColor: '#141413',
    },
    flowchart: { curve: 'basis', padding: 18, useMaxWidth: true },
    sequence: { actorMargin: 50, boxMargin: 10, useMaxWidth: true },
  });
</script>
<style>
  :root {
    --paper: #F0EEE6; --panel: #FAF8F2; --ink: #141413; --ink-soft: #2C2A28;
    --muted: #5D5A52; --muted-2: #8A8478; --line: #DDD8CC;
    --coral: #D97757; --coral-deep: #B85F40; --coral-bg: #FAEEE3;
    --sage: #6B7B5A; --plum: #7A5560; --code-bg: #F8F5EC; --inline-code: #F0EAD9;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0; padding: 56px 56px 120px; max-width: 980px; margin-inline: auto;
    font-family: 'Inter', system-ui, sans-serif; font-size: 16px; line-height: 1.7;
    color: var(--ink); background: var(--paper);
    -webkit-font-smoothing: antialiased; text-rendering: optimizeLegibility;
  }
  header.hero { margin-bottom: 56px; padding-bottom: 32px; border-bottom: 1px solid var(--line); }
  .eyebrow {
    display: inline-flex; align-items: center; gap: 8px;
    font-size: 11px; font-weight: 600; letter-spacing: 0.14em; text-transform: uppercase;
    color: var(--coral); margin-bottom: 18px;
  }
  .eyebrow::before { content: ''; width: 24px; height: 1px; background: var(--coral); }
  h1 {
    font-family: 'Source Serif 4', Georgia, serif; font-size: 56px; font-weight: 400;
    line-height: 1.05; letter-spacing: -0.025em; margin: 0 0 16px;
  }
  .lede {
    font-family: 'Source Serif 4', Georgia, serif; font-size: 19px; line-height: 1.55;
    color: var(--muted); margin: 0 0 22px; max-width: 640px;
  }
  .meta { display: flex; flex-wrap: wrap; gap: 22px; font-size: 13px; color: var(--muted); }
  .meta strong {
    display: block; font-size: 10px; font-weight: 700; text-transform: uppercase;
    letter-spacing: 0.12em; color: var(--muted-2); margin-bottom: 3px;
  }
  .meta span > b { color: var(--ink); font-weight: 600; }
  details.section { border-bottom: 1px solid var(--line); padding: 28px 0; }
  details.section:last-of-type { border-bottom: none; }
  summary.section-head { list-style: none; cursor: pointer; display: flex; align-items: baseline; gap: 14px; padding-right: 40px; position: relative; }
  summary.section-head::-webkit-details-marker { display: none; }
  summary.section-head .section-num {
    font-family: 'Inter', sans-serif; font-size: 11px; font-weight: 600;
    letter-spacing: 0.14em; text-transform: uppercase; color: var(--coral); min-width: 56px;
  }
  summary.section-head h2 {
    font-family: 'Source Serif 4', Georgia, serif; font-size: 24px; font-weight: 500;
    margin: 0; color: var(--ink); letter-spacing: -0.01em; transition: color 0.15s ease;
  }
  summary.section-head:hover h2 { color: var(--coral-deep); }
  summary.section-head .chev {
    position: absolute; right: 4px; top: 50%; width: 10px; height: 10px;
    border-right: 1.5px solid var(--muted-2); border-bottom: 1.5px solid var(--muted-2);
    transform: translateY(-65%) rotate(45deg); transition: transform 0.25s ease;
  }
  details[open] summary.section-head .chev { transform: translateY(-25%) rotate(-135deg); }
  .body { padding: 14px 0 6px 70px; }
  .body > :first-child { margin-top: 0; }
  h3 { font-family: 'Inter', sans-serif; font-size: 14px; font-weight: 600; letter-spacing: -0.005em; margin: 24px 0 8px; color: var(--ink); }
  p { margin: 10px 0; color: var(--ink-soft); }
  ul, ol { margin: 10px 0; padding-left: 22px; color: var(--ink-soft); }
  li { margin: 4px 0; }
  ul li::marker, ol li::marker { color: var(--coral); }
  code { font-family: 'JetBrains Mono', monospace; font-size: 0.88em; padding: 1px 6px; background: var(--inline-code); border-radius: 3px; }
  pre { margin: 16px 0; padding: 18px 22px; background: var(--code-bg); border: 1px solid var(--line); border-radius: 6px; overflow-x: auto; }
  pre code { background: none; padding: 0; font-size: 13px; line-height: 1.65; }
  table { width: 100%; border-collapse: collapse; margin: 16px 0; font-size: 14px; border: 1px solid var(--line); border-radius: 6px; overflow: hidden; }
  th, td { padding: 10px 14px; text-align: left; border-bottom: 1px solid var(--line); vertical-align: top; }
  tr:last-child td { border-bottom: none; }
  th { font-family: 'Inter', sans-serif; font-size: 10.5px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.12em; color: var(--muted-2); background: var(--panel); }
  td:first-child { font-family: 'JetBrains Mono', monospace; font-size: 12.5px; color: var(--ink); font-weight: 500; }
  .pill-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(190px, 1fr)); gap: 8px; margin: 14px 0; }
  .pill { padding: 7px 11px; background: var(--panel); border: 1px solid var(--line); border-radius: 4px; font-family: 'JetBrains Mono', monospace; font-size: 12px; color: var(--ink-soft); font-weight: 500; }
  .callout { margin: 18px 0; padding: 14px 18px; border-left: 2px solid var(--coral); background: var(--coral-bg); border-radius: 0 4px 4px 0; }
  .callout.tip { border-left-color: var(--sage); background: #F1F2EC; }
  .callout.warn { border-left-color: #B68A2E; background: #F7F1E0; }
  .callout-label { font-family: 'Inter', sans-serif; font-size: 10px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.14em; margin-bottom: 4px; color: var(--coral-deep); }
  .callout.tip .callout-label { color: var(--sage); }
  .callout.warn .callout-label { color: #936A1D; }
  .callout p { margin: 0; color: var(--ink); font-size: 14.5px; }
  .diagram { margin: 22px 0; padding: 22px 18px; background: var(--panel); border: 1px solid var(--line); border-radius: 6px; position: relative; }
  .diagram-label { position: absolute; top: -9px; left: 18px; background: var(--paper); padding: 0 10px; font-family: 'Inter', sans-serif; font-size: 10px; font-weight: 600; letter-spacing: 0.14em; text-transform: uppercase; color: var(--coral); }
  .mermaid { display: flex; justify-content: center; min-height: 60px; }
  .mermaid svg { max-width: 100%; height: auto !important; }
</style>
</head>
<body>

<header class="hero">
  <div class="eyebrow">Concord design</div>
  <h1>{{WORKFLOW_NAME}}</h1>
  <p class="lede">{{ONE_SENTENCE_SUMMARY}}</p>
  <div class="meta">
    <span><strong>Trigger</strong><b>{{INGRESS_TYPE}}</b></span>
    <span><strong>Plan</strong><b>{{PLAN_SHAPE}}</b></span>
    <span><strong>Cancellation</strong><b>{{CANCELLATION_MODE}}</b></span>
    <span><strong>Approvals</strong><b>{{APPROVAL_COUNT}}</b></span>
    <span><strong>Side effects</strong><b>{{EFFECT_COUNT}}</b></span>
  </div>
</header>

<!-- Sections follow. Use <details open> for primary content; <details> (closed)
     for reference-heavy or always-skim-later sections like Audit events, Open
     questions, Compensation, Runtime config. The rule of thumb: a reader on
     first scroll should see the shape of the workflow without expanding
     anything. Detail lives behind chevrons. -->

</body>
</html>
```

## Sections — what to include and when to open by default

| # | Section | Open by default? | Diagram? |
|---|---|---|---|
| 1 | Summary (in `<header>`, not a section) | n/a | — |
| 2 | User journey | **open** | flowchart: trigger → touch points → outcome |
| 3 | Trigger / ingress | **open** | — |
| 4 | Command(s) | **open** | stateDiagram of command status if non-default transitions |
| 5 | Policy stack | closed | — |
| 6 | Execution plan | **open** | flowchart of steps with annotations (sync/async/agent/queue) |
| 7 | Effects table | **open** if any | — (table is the visual) |
| 8 | Memory | closed | — |
| 9 | Artifacts | closed | — |
| 10 | Approvals | **open** if any | sequence diagram if multi-party flow |
| 11 | Agent / swarm config | **open** if agentic | flowchart: coordinator + child agents + join |
| 12 | Audit events | closed | — |
| 13 | Cancellation model | closed | flowchart: cascade to children / agents |
| 14 | Compensation graph | closed | flowchart: effect → compensation chains |
| 15 | Runtime config | closed | — |
| 16 | Test plan | closed | — |
| 17 | Open questions / risks | **open** | — |

Default rule: on first page-load, the reader sees user journey, trigger, commands, plan, effects, approvals, agent config (if any), and open questions. Detail is one click away.

## Section HTML pattern

Every section uses this shape:

```html
<details class="section" open>
  <summary class="section-head">
    <span class="section-num">02</span>
    <h2>User journey</h2>
    <span class="chev"></span>
  </summary>
  <div class="body">
    <!-- content -->
  </div>
</details>
```

Drop the `open` attribute on closed-by-default sections.

## Diagram pattern

Wrap mermaid blocks in a `.diagram` container with a label:

```html
<div class="diagram">
  <span class="diagram-label">Execution plan</span>
  <div class="mermaid">
flowchart TB
  Trigger([User selects hotel]) --> Draft[Create booking_draft<br/>sync]
  Draft --> Confirm[Confirm booking<br/>async]
  Confirm --> ApprovalCheck{Amount > $500?}
  ApprovalCheck -->|yes| Approve[Approval request]
  ApprovalCheck -->|no| Book[Vendor book<br/>connector_calls queue]
  Approve --> Book
  Book --> Done([Confirmation artifact])
  </div>
</div>
```

Mermaid theming is set globally in the `<script type="module">` block. Coral-bordered nodes are the default; use `style NodeId fill:#F5E0D2,stroke:#D97757` to highlight policy/decision nodes, `fill:#F1F2EC,stroke:#6B7B5A` for output/audit, `fill:#EFE6F0,stroke:#7A5560` for agent nodes.

**Labels containing `<br/>` or `<i>` must be wrapped in quotes** to render HTML: `["API layer<br/><i>receives</i>"]` not `[API layer<br/><i>receives</i>]`.

## Effects table pattern

```html
<table>
  <thead>
    <tr><th>effect_type</th><th>side_effect?</th><th>idempotency_key</th><th>compensation</th><th>counter_pure?</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>hotel_booking.book</code></td>
      <td>yes</td>
      <td><code>book_hotel:{draft_id}</code></td>
      <td><code>cancel_reservation</code></td>
      <td>yes</td>
    </tr>
  </tbody>
</table>
```

## Pill grid for lists of primitives

Use `.pill-grid` for short taxonomy lists (allowed_tools, audit event_types, policy categories):

```html
<div class="pill-grid">
  <div class="pill">run_sql</div>
  <div class="pill">retrieve_memory</div>
  <div class="pill">create_artifact</div>
</div>
```

## Callout pattern

Three styles. Use sparingly — they break flow.

```html
<div class="callout">
  <div class="callout-label">Rule</div>
  <p>Coral. For non-negotiable rules or load-bearing principles.</p>
</div>
<div class="callout tip">
  <div class="callout-label">Note</div>
  <p>Sage. For helpful context.</p>
</div>
<div class="callout warn">
  <div class="callout-label">Caution</div>
  <p>Amber. For edge cases or potential pitfalls.</p>
</div>
```

## Style guardrails

- Body width capped at 980px in the skeleton — don't override.
- Section bodies indent under the heading (left padding ~70px) so they visually align with the section title text, not the section number.
- Code spans use the inline-code background; don't bold primitive names — the code styling is enough.
- Avoid h3 for trivial subdivisions. Use bold paragraphs or table rows where possible. Section bodies are already inside `<details>`, so an extra heading level is rarely needed.
- Cap doc length around ~600 lines unless the workflow genuinely warrants more. Most workflows fit in ~400.

## Producing the doc

Walk the rubric (interview-rubric.md) topic by topic. As answers come in, sketch the section content mentally. When the interview ends, produce the full HTML in one shot — header, then sections 2–17 in order, with diagrams at the listed spots.

End the doc immediately after section 17. No footer chrome.

After producing the file, tell the user the path to open in a browser, and ask the iteration question: *"Anything in here you want to refine — wrong primitive, missing risk, wrong cancellation mode, missing test?"*
