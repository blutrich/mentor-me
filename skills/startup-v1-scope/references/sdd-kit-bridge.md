# Bridge: Mentor Me Stage 2 → sdd-kit

[sdd-kit](https://github.com/blutrich/sdd-kit) is a Spec-Driven Development harness (Constitution + Plan/Implement/Validate/Replan loop, with hooks that refuse code without an approved spec). When it is installed, Mentor Me decides WHAT v1 is and WHY; sdd-kit owns HOW it gets specified, built and proven.

## Detect sdd-kit

Treat sdd-kit as available if any of these is true:
- The `sdd-router` skill or the `/sdd-kit:sdd-plan` (or `/sdd-plan`) command is listed in the session
- The project has a specs directory (`${SDD_SPECS_DIR:-specs}`) containing `domain-spec.md`, `engineering-spec.md` or `roadmap.md`

If none is true, stay in Mentor Me and write the spec yourself (Step 5). Mention once that sdd-kit can take over the build loop: `/plugin marketplace add blutrich/mentor-me` then `/plugin install sdd-kit@mentor-me`.

## Field mapping

| Mentor Me output | sdd-kit destination |
|---|---|
| Stage 1 problem card (WHO, FREQUENCY, PAIN, WORKAROUND) | `specs/domain-spec.md` — users, problem, domain context |
| Stage 1 test results / user evidence | `domain-spec.md` evidence notes; real captured artifacts → feature `samples/` as grounding |
| v1 job sentence | `specs/roadmap.md` — Phase 1 goal sentence |
| IN list | Phase 1 deliverables → feature `requirements.md` → **Deliverables** |
| OUT list | `requirements.md` → **Out of Scope** |
| OUT "revisit when" | Later phases in `roadmap.md` |
| Success metric | `requirements.md` → **Success Criteria** |
| Decisions made during scoping and the gate | `requirements.md` → **Decisions** |
| Stack / infrastructure | Not covered by Mentor Me — left to `engineering-spec.md` via `constitution-author` |

## Hand-off procedure

1. Finish Stage 2 Steps 1–4 and run the Step 6 gate on the scope. Do NOT write the Step 5 spec — sdd-kit writes the specs.
2. Finalize `.mentor-me/stage-2-v1.md` and update `.mentor-me/STATE.md` with `Build loop: sdd-kit`.
3. No Constitution yet → run `/sdd-constitution`, passing `.mentor-me/stage-1-idea.md` and `.mentor-me/stage-2-v1.md` as the source for domain-spec and roadmap.
4. Constitution exists → run `/sdd-plan` for the first roadmap phase, passing `.mentor-me/stage-2-v1.md` for Deliverables, Out of Scope, Decisions and Success Criteria.
5. Stop here. sdd-kit's router owns implement → validate → replan. Mentor Me resumes at Stage 3 when v1 is live or near-live.

## Coming back

When the router sees `Build loop: sdd-kit` in STATE and the user talks about features, specs, implementing or validating, route to `sdd-router`, not to a Mentor Me stage. Route back to Mentor Me when the question is about users, launch operations, the team, or whether to keep going.
