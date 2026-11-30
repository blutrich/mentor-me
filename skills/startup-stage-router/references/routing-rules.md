# Routing Rules

## Intent signals per stage

### Stage 1 — Idea (`startup-idea-validation`)
- "I have an idea", "is this a good idea", "would people pay for", "validate", "problem", "customer discovery", "should I build X"
- Hebrew: "יש לי רעיון", "שווה לבנות", "לתקף", "האם יש ביקוש"
- Evidence state: no users talked to yet, or only friends' opinions
- Also route here after a Pivot/Kill verdict from any stage

### Stage 2 — Build first (`startup-v1-scope`)
- "MVP", "first version", "v1", "what features", "scope", "roadmap for launch", "write a spec", "what should Claude Code build"
- Hebrew: "מה לבנות קודם", "גרסה ראשונה", "MVP", "אפיון", "ספק"
- Evidence state: problem validated with real people; prototype tested or tested-ish

### Stage 3 — Launch (`startup-launch-ops`)
- "launching", "we have users", "bugs piling up", "how often should we ship", "release process", "metrics", "weekly report", "triage", "things are chaotic", "how do I sell this", "first customers", "which channel", "pricing", "sales calls"
- Hebrew: "השקה", "יש לנו משתמשים", "באגים", "תהליך שחרור", "דוח שבועי", "מדדים", "איך למכור", "לקוחות ראשונים", "תמחור"
- Evidence state: product live or about to be, users giving feedback

### Stage 4 — Scale (`startup-scale-delegation`)
- "I'm the bottleneck", "everything goes through me", "delegate", "hiring", "managers", "going on vacation", "company without me", "approvals"
- Hebrew: "הכל עובר דרכי", "צוואר בקבוק", "להאציל", "גיוס", "חופשה", "בלי שאני אהיה"
- Evidence state: team or contractors/agents beyond the founder

## Tie-breakers

1. Explicit deliverable beats vague stage words ("write a bug triage process" → 3, even if they say "early stage").
2. When two stages match, pick the EARLIER stage whose gate isn't passed yet.
3. "Argue against my idea/plan" with no stage context → Stage 1 if pre-product, otherwise the stage matching what the plan is about.
4. Feature-level engineering ("spec this feature", "implement the plan", "is it done") with sdd-kit installed → `sdd-router`. Without sdd-kit → Stage 2 if v1 isn't defined yet, else answer directly.
5. Off-topic (fundraising, legal entity setup, pitch deck design) → say it's outside the playbook in one line, help directly, and offer the nearest stage if relevant.

## Examples

| User says | Route | Why |
|---|---|---|
| "I want to build an app for climbing gyms to track routes" | 1 | Idea, no evidence mentioned |
| "Talked to 8 gym owners, 6 want it. What do I build first?" | 2 | Validated, asks about scope |
| "Let's build the MVP" (no validation mentioned) | Ask once, or 1 with note | Gate not passed |
| "We launched last week and bugs are everywhere" | 3 | Live product, process gap |
| "I have paying users. How do I sell this to more?" | 3 | Live product, sales motion (process 5) |
| "How do I sell this?" (no product, no validation) | 1 | Nothing to sell yet; the test plan in Stage 1 is the first sale |
| "I can't take a week off, everything stalls" | 4 | Founder bottleneck |
| "יש לי רעיון לאפליקציה לפיזיותרפיסטים" | 1 | Idea |
| "אנחנו 5 אנשים וכל אישור עובר דרכי" | 4 | Team + bottleneck |
