# Mentor Me

A founder playbook plugin for Claude. It splits building a startup into four stages, each with something to prove before moving on — and at every stage, before committing to the next step, Claude argues against it.

## How it works

Talk about your startup naturally. The **router** detects which stage you're in from your intent (English or Hebrew) and loads the matching stage skill. It won't let you skip a stage without evidence — if you ask to build an MVP before validating the problem, it'll say so and route you back (or run the "argue against it" gate early if you insist).

```
           ┌──────────────────────────┐
 message → │  startup-stage-router    │ ── reads intent + evidence gate
           └────────────┬─────────────┘
       ┌───────────┬────┴──────┬───────────────┐
       ▼           ▼           ▼               ▼
   1 Idea     2 Build first  3 Launch       4 Scale
   validate   v1 scope+spec  ops system     delegation
       └──── each ends with "argue against it" gate ────┘
```

## Components

| Component | Type | Purpose |
|---|---|---|
| `startup-stage-router` | Skill | Entry point. Classifies stage by intent, enforces evidence gates, hands off |
| `startup-idea-validation` | Skill | Stage 1 — problem interview, one-feature prototype, test plan, verdict |
| `startup-v1-scope` | Skill | Stage 2 — v1 job, in/out list, success metric, spec before code |
| `startup-launch-ops` | Skill | Stage 3 — shipping cadence, spec definition-of-ready, bug triage, weekly metrics |
| `startup-scale-delegation` | Skill | Stage 4 — decision map, away-week test, delegation plan |
| `stage-router` | Agent | Classifies stage from material (repo, docs, metrics) and returns a verdict. Read-only |

## Routing spec

- **Explicit request wins** (named stage or deliverable).
- **Intent signals** per stage: see `skills/startup-stage-router/references/routing-rules.md`.
- **Evidence gates:** Stage 2 needs validation evidence; Stage 3 needs a live/near-live product; Stage 4 needs a team beyond the founder.
- **Ambiguous:** one question with four options, never more.
- **Transitions:** Proceed → offer next stage; Pivot/Kill → back to Stage 1.
- **Agent use:** only when classification requires reading files; plain chat is classified inline.

## Usage examples

- "I have an idea for an app for climbing gyms" → Stage 1
- "Talked to 8 physios, 6 want it — what do I build first?" → Stage 2
- "We launched last week and bugs are everywhere" → Stage 3
- "אנחנו 5 אנשים וכל אישור עובר דרכי" → Stage 4

## Setup

No connectors or environment variables required.

## Credits

Based on Anthropic's founder's playbook for building with Claude.
