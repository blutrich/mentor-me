---
name: startup-v1-scope
description: >
  This skill should be used after an idea is validated, when the user asks "what should I build first",
  "scope my MVP", "define v1", "write the spec before Claude Code builds", "מה לבנות קודם", "אפיון ל-MVP".
  Defines v1's single job, an explicit in/out list, a success metric and a spec before any code.
  Stage 2 of Mentor Me.
metadata:
  version: "0.1.0"
  stage: "2"
---

# Stage 2 — What should I build first?

Agree in conversation what v1 does and what it deliberately leaves out — BEFORE Claude Code (or anyone) builds any of it. Spec first, then code. Reply in the user's language.

## Step 1 — Inputs
Ask for (or read) the validated problem statement and what the prototype test showed. If there's no validation evidence, say so in one line and offer `startup-idea-validation` first.

## Step 2 — The v1 job
One sentence: **[one user type] can [one job] so that [one outcome].** If it needs "and", it's too big.

## Step 3 — In / Out list
| IN v1 | Why it's essential to the core loop |
|---|---|

| OUT of v1 (deliberately) | Why it's excluded | Revisit when |
|---|---|---|

The OUT list matters as much as the IN list. Common OUT candidates: teams/multi-user, settings, integrations, admin panels, payments (if manual works), edge cases, polish.

## Step 4 — Success metric
One metric that shows v1 works (activation or repeat use, not signups), with a target and a time window.

## Step 5 — v1 spec
**If sdd-kit is available** (see `references/sdd-kit-bridge.md`), skip this step: run the Step 6 gate on the scope, then hand off to sdd-kit using the bridge procedure. sdd-kit writes the specs and owns the build loop.

Otherwise, write a concise spec ready for Claude Code:
- User flow (numbered steps, happy path only)
- Screens / endpoints / data entities
- Acceptance criteria per IN item
- Explicit non-goals (copy the OUT list)

Do not start building until the user approves the spec.

## Step 6 — Argue against it (gate)
Before approval, challenge the scope:
- What in IN is actually nice-to-have?
- What missing piece would break the core loop?
- Is there a cheaper way to learn the same thing (manual, concierge, no-code)?

Then give the final recommended scope. Once v1 is live or near-live, offer Stage 3 (`startup-launch-ops`) in one line.

## Context & handoff

Keep this stage's context lean and portable:
- **On start:** if `.mentor-me/STATE.md` exists in the working folder, read it, then read only the previous stage's handoff: `stage-1-idea.md`. Do not re-read the full history or earlier conversations.
- **Checkpoint:** after each completed step, write or update `.mentor-me/stage-2-v1.md` with the outputs so far (not the conversation), so a new session can resume mid-stage.
- **At the gate:** finalize `.mentor-me/stage-2-v1.md` — v1 job sentence, IN/OUT tables, success metric, approved spec (or link to the spec file), gate notes. Keep it to about one page. Then update `.mentor-me/STATE.md` (stage 2, verdict, open items, date).
- **No file access** (plain chat): print the handoff as one compact block at the gate and tell the user to keep it and paste it in to continue later.
