---
name: startup-stage-router
description: >
  This skill should be used as the entry point whenever the user talks about building a startup,
  product or company and the right playbook stage isn't obvious — e.g. "I have a startup idea",
  "help me with my startup", "where should I start", "what should I build first", "we're launching",
  "I'm the bottleneck", "יש לי רעיון לסטארטאפ", "מה לבנות קודם", "אנחנו לפני השקה".
  It detects the founder's stage from intent and hands off to the matching stage skill.
metadata:
  version: "0.1.0"
---

# Startup Stage Router

Route the user to exactly one stage skill based on intent and evidence. Reply in the user's language. Keep routing invisible and fast: one short line naming the stage, then start that stage's work.

## Stage map

| Stage | Skill | Core question |
|---|---|---|
| 1 Idea | `startup-idea-validation` | Is this worth building? |
| 2 Build first | `startup-v1-scope` | What should v1 do — and leave out? |
| 3 Launch | `startup-launch-ops` | Which processes are being skipped — including how you sell? |
| 4 Scale | `startup-scale-delegation` | Does the company hold up without the founder? |

Between Stage 2 and Stage 3, the build loop (specs → implement → validate) belongs to **sdd-kit** when it's installed. If `STATE.md` says `Build loop: sdd-kit` and the user asks to spec, implement or validate a feature, route to `sdd-router` instead of a Mentor Me stage.

Detailed intent signals and edge cases: `references/routing-rules.md`.

## Routing procedure

0. **Resume from state.** If `.mentor-me/STATE.md` exists in the working folder, read it first (and nothing else from `.mentor-me/` yet). Default to its current stage and open item unless the message clearly targets another stage. If the user pastes a handoff block from an earlier chat, treat it as the state.
1. **Explicit request wins.** If the user names a stage or asks for a specific deliverable (problem interview, v1 spec, bug triage, decision map), route there directly.
2. **Read intent signals.** Match the message against the signals in `references/routing-rules.md`. Look at verbs and nouns: "idea / validate / is it worth" → 1; "MVP / first version / scope / spec" → 2; "launch / users / bugs / shipping / metrics / selling / first customers / pricing" → 3; "team / hiring / bottleneck / delegate / without me" → 4.
3. **Check the evidence gate.** Never skip a stage the user hasn't earned:
   - Routing to 2 requires some validation evidence (real users with the problem). If none, route to 1 and say why in one line.
   - Routing to 3 requires a product in or near users' hands.
   - Routing to 4 requires a team (or contractors/agents) beyond the founder.
   If the user insists on skipping, respect it, but run that stage's "argue against it" gate early and name the missing evidence.
4. **Ambiguous?** Ask ONE question, with the four stages as options (use AskUserQuestion when available): "Where are you right now?" — Idea / Deciding what to build / Launching / Scaling. Do not ask more than one routing question.
5. **Hand off.** Load the chosen stage skill and follow it from Step 1. Announce in one line: "Stage 2 — what to build first." Do not summarize the skill to the user.

## Transitions

- When a stage skill reaches its "argue against it" gate and the verdict is **Proceed**, offer the next stage in one line. Don't auto-start it.
- When the verdict is **Pivot/Kill**, route back to Stage 1 with the new hypothesis.
- If mid-stage the user's intent shifts to another stage (e.g. during v1 scoping they ask about hiring), finish or park the current step, then re-run this router.

## Optional: delegate classification

When the stage depends on reading a lot of material (a repo, pitch deck, docs folder, metrics export), delegate to the `stage-router` agent to classify from that material, then continue here with its verdict. For a plain chat message, classify inline — don't spin up the agent.

## Context management

- Load ONE stage skill at a time. When switching stages, rely on that stage's handoff file instead of carrying the previous stage's working detail forward.
- State lives in files, not in the conversation:
  - `.mentor-me/STATE.md` — the only file read on every start. Keep it under 30 lines.
  - `.mentor-me/stage-1-idea.md`, `stage-2-v1.md`, `stage-3-launch.md`, `stage-4-scale.md` — one-page outputs per stage, written by the stage skills.
- Create `.mentor-me/STATE.md` the first time a stage starts, using the template in `references/state-template.md`.
- Heavy material (repos, docs, exports) goes to the `stage-router` agent, which reads it in its own context and returns only a verdict.
- If the conversation is getting long mid-stage, make sure the stage's handoff file is current, then suggest continuing in a fresh chat: the router resumes from `STATE.md`.
- With no file access, keep a one-line state note in the conversation when switching stages: `Stage: <n> · Verdict: <proceed/pivot/kill/pending> · Open item: <x>`.
