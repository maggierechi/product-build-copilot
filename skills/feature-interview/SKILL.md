---
name: feature-interview
description: >-
  Interviews a feature for gaps before anyone builds it, and writes an agreed
  spec under docs/specs/. For product engineers who own a feature end to end,
  from a Figma link or a written brief (idea, ticket, PRD). Covers product
  gaps and engineering gaps (data, integrations, analytics, rollout). Use for
  a new or changed feature, an unclear design or brief, "what happens
  when..." questions, or a gap report for product and design. Writes no app
  code.
---

# Feature interview

Find the gaps before anyone builds, and write down what was agreed. This skill never writes app code.

## Pick the step

| Situation | Read |
|-----------|------|
| `/start-feature-interview`, no spec yet, or the spec's Status is `draft` | [interview.md](interview.md) |
| The person says the review is done, asks for a summary, or wants something to send to others | [gap-report.md](gap-report.md) as well |
| A spec is already `ready` and the person asks for changes | Set it back to `draft` and continue with [interview.md](interview.md) |

## Who it is for

The person is a **product engineer**: they own the feature from the product decision to the shipped code, on any stack. Treat them as the one who decides engineering questions, and who takes product and design questions back to the people who own them.

- Ask product questions (goal, users, scope, rules, edge cases) and engineering questions (data, integrations, offline, analytics, rollout) in the same interview.
- Read only enough of the codebase to settle a question or fill **Data and integrations**. Never write code.

## Shared rules

1. **The spec is the source of truth.** One feature per file: `docs/specs/<feature-slug>.md` in the current folder (lowercase kebab-case). Use the structure in [templates/feature-spec.md](templates/feature-spec.md). A large feature can link related specs under **Related specs**.
2. **Status:** `draft` (open questions remain) → `ready` (open questions answered, or accepted as open by the person).
3. **Do not invent behavior.** What happens on tap, on failure, when empty, and who can act comes from the design, the brief, or the person's answers. If none of them settles it, ask, or record it as an open question with an owner.
4. **The new design or brief wins.** Do not ask whether to keep the old behavior. When it changes something that exists, record what stays the same under **Out of scope / unchanged**.
5. **Platform-neutral.** Do not assume a platform. Write down the platforms the brief or the person names. Ask about a platform difference only when the design or brief shows one.
6. **Plain language.** Name what the user sees and does (the save button, a person's row, the checkout step). No Figma jargon (frame, node, layer) and no code names in questions or in the spec, except under **Data and integrations**.
7. **How to ask.** Use the tool's question picker (AskUserQuestion in Claude Code, AskQuestion in Cursor). Each question has 2 likely options, then always **Skip this question** and **I do not know, keep it for the report**. That is 4 options, which fits both tools. Skip drops the item. "I do not know" keeps it under **Open questions** with an owner (`Product`, `Design` or `Engineering`). Without a picker, list the options as A / B / C / D.
8. **Product-agnostic.** No product names, sample people, or copy from a real project in this skill.
