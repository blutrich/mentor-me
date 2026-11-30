# Mentor Me

**Website:** https://claude-mentor-me.base44.app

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
| `startup-launch-ops` | Skill | Stage 3 — shipping cadence, spec definition-of-ready, bug triage, weekly metrics, first-customers sales motion |
| `startup-scale-delegation` | Skill | Stage 4 — decision map, away-week test, delegation plan |
| `stage-router` | Agent | Classifies stage from material (repo, docs, metrics) and returns a verdict. Read-only |

## Routing spec

- **Explicit request wins** (named stage or deliverable).
- **Intent signals** per stage: see `skills/startup-stage-router/references/routing-rules.md`.
- **Evidence gates:** Stage 2 needs validation evidence; Stage 3 needs a live/near-live product; Stage 4 needs a team beyond the founder.
- **Ambiguous:** one question with four options, never more.
- **Transitions:** Proceed → offer next stage; Pivot/Kill → back to Stage 1.
- **Agent use:** only when classification requires reading files; plain chat is classified inline.

## Context management

- Only skill descriptions sit in context permanently; a stage's full instructions load only when that stage runs, and routing details load on demand.
- One stage is active at a time. Each stage writes a one-page handoff to `.mentor-me/stage-N-*.md` and updates `.mentor-me/STATE.md`.
- New sessions resume from `STATE.md` plus the previous stage's handoff, never from full history.
- Heavy material is read by the `stage-router` agent in its own context, which returns only a verdict.
- In plain chat without file access, each stage prints a compact handoff block to paste into the next chat.

## Works with sdd-kit

[sdd-kit](https://github.com/blutrich/sdd-kit) is a Spec-Driven Development harness. Mentor Me decides **what** v1 is and **why**; sdd-kit owns **how** it gets specified, built and proven.

- Stage 2 ends by handing the v1 scope to `/sdd-constitution` and `/sdd-plan` (IN list → Deliverables, OUT list → Out of Scope, success metric → Success Criteria).
- Stage 3 adopts sdd-kit's gates as the definition-of-ready instead of inventing a template.
- Both install from this repo's marketplace (sdd-kit pinned to v0.5.0):

```
/plugin marketplace add blutrich/mentor-me
/plugin install mentor-me@mentor-me
/plugin install sdd-kit@mentor-me
```

sdd-kit is optional. Without it, Stage 2 writes the spec itself.

## Usage examples

- "I have an idea for an app for climbing gyms" → Stage 1
- "Talked to 8 physios, 6 want it — what do I build first?" → Stage 2
- "We launched last week and bugs are everywhere" → Stage 3
- "I have paying users. How do I sell this to more?" → Stage 3
- "אנחנו 5 אנשים וכל אישור עובר דרכי" → Stage 4

## Setup

No connectors or environment variables required.

## Privacy

Mentor Me collects, sends and stores no data anywhere except your own working folder. It has no MCP servers, hooks or network calls. Stage outputs are written only to `.mentor-me/` in the folder you work in, which you control and can delete at any time.

## Support

Open an issue at https://github.com/blutrich/mentor-me/issues.

## Credits

Based on Anthropic's founder's playbook for building with Claude.
