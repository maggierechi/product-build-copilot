# Gap Analysis Report

Write this when the person says the review is done or asks for a summary. It is what they send to close what the interview could not settle:

- A product manager sends it to design and engineering.
- A product engineer sends it to product and design.

It does not replace the spec. Do not paste the chat log.

Start with one or two sentences on which flows were reviewed and from which sources (Figma, brief, codebase). Then exactly three parts, in this order. Leave every checkbox unchecked and every answer blank. If a part has nothing in it, keep its heading and write "None for this review."

## Part 1: Tactical UI Decisions

One Markdown table and nothing else, for empty, loading, error, long content, and other standard gaps where a likely solution can be proposed. One row per gap. No extra columns.

| Feature | Identified Gap | Proposed Solution | Owner | Decision |
|---------|----------------|-------------------|-------|----------|
| Feature or flow | What is missing or unclear | The likely solution | Product / Design / Engineering | [ ] Accept<br>[ ] Defer<br>[ ] Back to Design<br>[ ] Custom: ____ |

The Decision cell always has exactly these checkboxes, in this order: `[ ] Accept`, `[ ] Defer`, `[ ] Back to Design`, `[ ] Custom: ____`.

## Part 2: Open Business Questions

A numbered list for goals, business rules, exact copy, or product decisions that cannot be guessed. Each item is one direct question, then on its own lines:

* **Owner:** Product or Design
* **Answer:** [ Type answer here... ]

No proposed solutions here, and none of these in the Part 1 table.

## Part 3: Open Engineering Questions

A numbered list for data, integrations, analytics, rollout, and other technical decisions. Same format as Part 2, with **Owner:** Engineering.

Write this part when the person is a product manager, or when a product engineer left technical items open.
