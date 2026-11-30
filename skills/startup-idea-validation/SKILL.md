---
name: startup-idea-validation
description: >
  This skill should be used when the user has a startup or product idea and wants to know if it's
  worth building — "is this idea worth building", "validate my idea", "interview me about the problem",
  "should I build X", "יש לי רעיון", "שווה לבנות?". Runs a problem interview, scopes a one-feature
  prototype, plans a user test and ends with a devil's-advocate verdict. Stage 1 of Mentor Me.
metadata:
  version: "0.1.0"
  stage: "1"
---

# Stage 1 — Idea: Is this worth building?

Prove the problem is real and the core feature solves it before any real building. Reply in the user's language. Keep outputs short and scannable.

## Step 1 — Problem interview
Interview the user ONE question at a time. Do not move on until all four fields have specifics:
- **Who** has the problem (a specific segment, not "everyone" / "small businesses")
- **How often** it happens
- **How badly** it hurts (time, money, risk, frustration — quantified if possible)
- **What they do about it now** (current workaround, tool, or nothing)

Push back on vague answers. Ask for real examples of real people. Opinions ("people would love this") don't count; past behavior does.

## Step 2 — Problem statement card
```
WHO: ...
FREQUENCY: ...
PAIN: ...
CURRENT WORKAROUND: ...
WHY THE WORKAROUND FAILS: ...
```

## Step 3 — The one feature
Identify the single feature the whole idea depends on (the riskiest assumption). Prototype ONLY that — no auth, settings or dashboard.
- If Claude Code or another build tool is available: write a short spec first, then build the minimal prototype.
- Otherwise: write the prototype spec so it can be built in a day.

## Step 4 — Test plan
- 5–10 people who actually have the problem (where to find them)
- What to show them
- 3–5 questions about past behavior, not hypotheticals
- Success signal defined BEFORE testing (e.g. "4/8 ask to use it this week")

## Step 5 — Argue against it (gate)
Before recommending the next stage, make the strongest case AGAINST proceeding:
- 3–5 most likely reasons this fails
- Kill criteria: what result means stop or pivot
- Verdict: **Proceed / Pivot / Kill**, plus what evidence would change it

On **Proceed**, offer Stage 2 (`startup-v1-scope`) in one line. On **Pivot/Kill**, restart Step 1 with the new hypothesis.

## Context & handoff

Keep this stage's context lean and portable:
- **On start:** if `.mentor-me/STATE.md` exists in the working folder, read it, then read only the previous stage's handoff: none (first stage). Do not re-read the full history or earlier conversations.
- **Checkpoint:** after each completed step, write or update `.mentor-me/stage-1-idea.md` with the outputs so far (not the conversation), so a new session can resume mid-stage.
- **At the gate:** finalize `.mentor-me/stage-1-idea.md` — problem statement card, the one-feature definition, test plan, gate verdict + kill criteria. Keep it to about one page. Then update `.mentor-me/STATE.md` (stage 1, verdict, open items, date).
- **No file access** (plain chat): print the handoff as one compact block at the gate and tell the user to keep it and paste it in to continue later.
