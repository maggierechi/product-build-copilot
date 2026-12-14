---
name: feature-interview
description: >-
  Interviews a feature for gaps before anyone builds it, and writes an agreed
  spec under docs/specs/. Works for product managers and product engineers,
  from a Figma link or a written brief (idea, ticket, PRD). Use for a new or
  changed feature, an unclear design or brief, "what happens when..."
  questions, or a gap report for product, design and engineering. Writes no
  app code.
---

# Feature interview

Find the gaps before anyone builds, and write down what was agreed. This skill never writes app code.

## Pick the step

| Situation | Read |
|-----------|------|
| `/start-feature-interview`, no spec yet, or the spec's Status is `draft` | [interview.md](interview.md) |
| The person says the review is done, asks for a summary, or wants something to send to others | [gap-report.md](gap-report.md) as well |
| A spec is already `ready` and the person asks for changes | Set it back to `draft` and continue with [interview.md](interview.md) |

## Who is running it

The person is either a **product manager** or a **product engineer**. Work it out from the first message and the folder you are in: a code repo with app source suggests an engineer; a notes folder, a brief, or "I'm the PM" suggests a PM. If it is still unclear, ask once with the question picker. Record it in the spec's **Prepared by** field.

| | Product manager | Product engineer |
|---|---|---|
| Questions | Goals, users, rules, flows, edge cases | The same, plus data, APIs, analytics, rollout, and what existing code already does |
| Code | Never read the codebase unless asked | Read only enough of the codebase to settle a question or fill **Data and integrations**. Never write code |
| Technical gaps | Do not ask. Add them to **Open questions** with owner `Engineering` | Ask them |

## Shared rules

1. **The spec is the source of truth.** One feature per file: `docs/specs/<feature-slug>.md` in the current folder (lowercase kebab-case). Use the structure in [templates/feature-spec.md](templates/feature-spec.md). A large feature can link related specs under **Related specs**.
2. **Status:** `draft` (open questions remain) → `ready` (open questions answered, or accepted as open by the person).
3. **Do not invent behavior.** What happens on tap, on failure, when empty, and who can act comes from the design, the brief, or the person's answers. If none of them settles it, ask, or record it as an open question with an owner.
4. **The new design or brief wins.** Do not ask whether to keep the old behavior. When it changes something that exists, record what stays the same under **Out of scope / unchanged**.
5. **Platform-neutral.** Do not assume a platform. Write down the platforms the brief or the person names. Ask about a platform difference only when the design or brief shows one.
6. **Plain language.** Name what the user sees and does (the save button, a person's row, the checkout step). No Figma jargon (frame, node, layer) and no code names in questions or in the spec, except under **Data and integrations**.
7. **How to ask.** Use the tool's question picker (AskUserQuestion in Claude Code, AskQuestion in Cursor). Each question has 2 likely options, then always **Skip this question** and **I do not know, keep it for the report**. That is 4 options, which fits both tools. Skip drops the item. "I do not know" keeps it under **Open questions** with an owner (`Product`, `Design` or `Engineering`). Without a picker, list the options as A / B / C / D.
8. **Product-agnostic.** No product names, sample people, or copy from a real project in this skill.
