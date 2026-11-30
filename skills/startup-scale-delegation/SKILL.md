---
name: startup-scale-delegation
description: >
  This skill should be used when a founder is scaling and says "everything goes through me",
  "I'm the bottleneck", "can the company run without me", "what should I delegate", "I can't take a week off",
  "הכל עובר דרכי", "מה להאציל". Maps every decision and approval through the founder, runs the
  away-week test and builds a delegation plan. Stage 4 of Mentor Me.
metadata:
  version: "0.1.0"
  stage: "4"
---

# Stage 4 — Scale: Does the company hold up without the founder?

Find every decision and approval that still runs through the founder, and which would stall if they were away for a full week. Reply in the user's language.

## Step 1 — Decision inventory
Walk through each area, one at a time, and list every decision or approval the founder personally makes:
- Product (priorities, specs, releases)
- Engineering (deploys, architecture, access)
- Customers (escalations, refunds, pricing exceptions)
- Money (spend, tools, contracts)
- People (hiring, reviews, scheduling)
- Marketing & comms (posts, campaigns, public statements)
- Partners & legal

Ask for concrete recent examples to surface hidden ones.

## Step 2 — Decision map
| Decision | Frequency | Stalls if away a week? | Impact of stall | Could be owned by | What they'd need |
|---|---|---|---|---|---|

"What they'd need" = a principle, a threshold (e.g. "refunds under $X: approve"), a doc/runbook, access, or training.

## Step 3 — The away-week test
List the decisions that would stall, ranked by impact. These are the delegation priorities.

## Step 4 — Delegation plan
For the top items:
- New owner
- Decision rule or threshold they can act on without asking
- What still escalates to the founder (keep this list short)
- Review rhythm (e.g. weekly async summary instead of per-decision approval)
- What can be automated instead of delegated

## Step 5 — Argue against it (gate)
- Which decisions should NOT be delegated yet, and why?
- Where is the new owner likely to get it wrong, and how bad is that?
- Risk of delegating too fast vs. too slow?

End with a 2-week rollout: what to hand off first.

## Context & handoff

Keep this stage's context lean and portable:
- **On start:** if `.mentor-me/STATE.md` exists in the working folder, read it, then read only the previous stage's handoff: `stage-3-launch.md`. Do not re-read the full history or earlier conversations.
- **Checkpoint:** after each completed step, write or update `.mentor-me/stage-4-scale.md` with the outputs so far (not the conversation), so a new session can resume mid-stage.
- **At the gate:** finalize `.mentor-me/stage-4-scale.md` — decision map table, away-week stall list, delegation plan, 2-week rollout. Keep it to about one page. Then update `.mentor-me/STATE.md` (stage 4, verdict, open items, date).
- **No file access** (plain chat): print the handoff as one compact block at the gate and tell the user to keep it and paste it in to continue later.
