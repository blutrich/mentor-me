---
name: startup-launch-ops
description: >
  This skill should be used at or near launch when the user asks "which processes am I skipping",
  "set up our release process", "how should we triage bugs", "build a weekly metrics report",
  "spec template for Claude Code", "תהליך שחרור", "דוח מדדים שבועי". Designs a lightweight operating
  system: shipping cadence, spec definition-of-ready, bug triage, weekly metrics. Stage 3 of Mentor Me.
metadata:
  version: "0.1.0"
  stage: "3"
---

# Stage 3 — Launch: Which processes are being skipped?

Design the lightest system that lets a small team run the product reliably. Each process fits on half a page. Reply in the user's language.

## Step 1 — Quick audit
Ask: team size, who ships code (people and/or Claude Code), current release habit, how bugs arrive, what numbers are tracked. List the processes being skipped.

## Step 2 — Design the four processes

**1. Shipping cadence**
- How often to ship (e.g. daily small / weekly batch)
- Who approves a release, what gets checked before it goes out
- Rollback rule

**2. Spec definition-of-ready (before Claude Code builds a feature)**
If sdd-kit is installed or the project has a `specs/` Constitution, don't invent a new template: adopt sdd-kit's gates and its requirements / plan / validation templates as the definition-of-ready, and spend this step only on who approves specs and how fast. Otherwise, a feature can't start until the spec has:
- Problem + user it serves
- Acceptance criteria (testable)
- Non-goals
- Data / API changes
- How we'll know it worked (metric or check)
Provide a reusable spec template.

**3. Bug triage**
- Single intake channel
- Severity levels (e.g. P0 down/data loss → now; P1 core flow broken → 24h; P2 → next cycle; P3 → backlog)
- Owner and review rhythm

**4. Weekly metrics report**
Template with 5–7 numbers max: acquisition, activation, retention/repeat use, revenue (if any), reliability (incidents/bugs), one qualitative insight, next week's focus. Flag which can be automated.

## Step 3 — Argue against it (gate)
- Which of these is overhead at the current team size? Cut or simplify it.
- What breaks first if usage 10x's?
- What's still missing that will hurt in the next 30 days?

Deliver the final trimmed operating system as one compact page. When a team beyond the founder is running it, offer Stage 4 (`startup-scale-delegation`) in one line.

## Context & handoff

Keep this stage's context lean and portable:
- **On start:** if `.mentor-me/STATE.md` exists in the working folder, read it, then read only the previous stage's handoff: `stage-2-v1.md` (skim `stage-1-idea.md` only if the problem definition is needed). Do not re-read the full history or earlier conversations.
- **Checkpoint:** after each completed step, write or update `.mentor-me/stage-3-launch.md` with the outputs so far (not the conversation), so a new session can resume mid-stage.
- **At the gate:** finalize `.mentor-me/stage-3-launch.md` — the one-page operating system: cadence, spec template, triage levels, metrics report template, what was cut. Keep it to about one page. Then update `.mentor-me/STATE.md` (stage 3, verdict, open items, date).
- **No file access** (plain chat): print the handoff as one compact block at the gate and tell the user to keep it and paste it in to continue later.
