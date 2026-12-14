# Changelog

Bump the version in both `.cursor-plugin/plugin.json` and `.claude-plugin/plugin.json` whenever a change affects how the interview behaves.

## 1.0.0

First release.

- One skill, `feature-interview`, started with `/start-feature-interview`. It writes no app code.
- For product engineers: one interview covers product gaps and engineering gaps (data, integrations, offline, analytics, rollout), and reads the codebase only to settle a question.
- Starts from a Figma link, a written brief (idea, ticket or PRD), or both.
- One spec per feature in `docs/specs/`, with Status `draft` → `ready`.
- Gap Analysis Report in three parts for product, design and other teams: UI decisions, business questions, and engineering questions for other teams, each with an owner.
