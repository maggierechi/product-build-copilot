# Product Build Copilot

> **🚧 Work in progress.** This plugin is still being built and tested. Behavior, commands and the spec format may change.

A Claude Code / Cursor plugin for **product engineers**: engineers who own a feature from the product decision to the shipped code, on any stack. Before you build, it reads the Figma design, your written brief and your codebase, asks you about everything they leave out (product and engineering), and writes the answers into one spec you build from.

It never writes app code.

One command: `/start-feature-interview`. It produces `docs/specs/<feature>.md`, and a gap report for product, design or other teams on whatever you can't answer yourself.

## Why

As a product engineer you sit between the product decision and the code. Designs and briefs usually cover the happy path. What happens on error, when a list is empty, who is allowed to delete, what to do at the limit, where the data lives and how success is measured often get decided mid-build. Then you guess, or the work stops while you chase someone for an answer.

The interview moves those questions to before you write code. You answer the engineering ones on the spot, the rest go to their owners in one report, and every answer ends up in one spec.

## How it works

```mermaid
flowchart LR
  IN["Figma link and/or brief<br/>+ your codebase"] --> INT["/start-feature-interview<br/>reads sources, asks about gaps"]
  INT --> SPEC[("docs/specs/#lt;feature#gt;.md<br/>draft → ready")]
  INT --> GAP["Gap report<br/>for product, design, other teams"]
  GAP -. "answers" .-> SPEC
```

## What it asks about

- **Product:** goal and success measure, users and roles, scope for this release, business rules and limits.
- **Every journey:** failure, empty, loading, long content, who can act, dead ends, conflicts between the design and the brief.
- **Engineering:** data and storage, integrations and what happens when they fail, offline and sync, analytics events, rollout and migration.

It reads your codebase only to settle a question (what exists today, which data is already there). It never writes code.

## Using it

1. Run `/start-feature-interview` and give the feature name plus a Figma link (file + node), a brief, or both. A brief can be pasted text, a file, a ticket, or a few sentences.
2. It plays back what it understood and what the sources already settle. If the goal, users or scope are unclear, it asks about those first.
3. Then it goes journey by journey and asks only about gaps, product and engineering together.
4. Answer with the picker. **Skip this question** drops it. **I do not know, keep it for the report** leaves it open with an owner.
5. The spec in `docs/specs/` is updated after every answer.
6. Say "the review is done" to get a **Gap Analysis Report**: UI decisions to accept or reject, business questions for product and design, and technical questions for other teams, each with an owner. Put their answers back in the spec.
7. When nothing is left open, the spec becomes `ready`.

See [examples/sample-spec.md](examples/sample-spec.md) for what a ready spec looks like.

## Install

Figma is optional. To work from designs, connect the **Figma MCP** and sign in.

### Claude Code

```text
/plugin marketplace add maggierechi/product-build-copilot
/plugin install product-build-copilot@product-build-copilot
```

Connect Figma if needed: `claude mcp add --transport http figma https://mcp.figma.com/mcp`, then restart Claude Code. Update later with `/plugin marketplace update product-build-copilot`.

### Cursor

Clone or symlink this repo to `~/.cursor/plugins/local/product-build-copilot`, turn on **Allow Local Plugin Imports** if needed, then run **Developer: Reload Window**. `feature-interview` should appear under Customize.

## What's inside

| Path | Role |
|------|------|
| `commands/start-feature-interview.md` | Entry point |
| `skills/feature-interview/SKILL.md` | Who it's for and the shared rules |
| `skills/feature-interview/interview.md` | The interview: read pass, what to ask, when the spec is ready |
| `skills/feature-interview/gap-report.md` | Gap Analysis Report format |
| `skills/feature-interview/templates/feature-spec.md` | Spec template |
| `examples/sample-spec.md` | A finished spec |

## Related

[App Build Copilot](https://github.com/maggierechi/app-build-copilot) runs a screen-level interview for Android developers and then builds the screen from the spec.

## Contributing

Change behavior in one place only: shared rules in `SKILL.md`, interview steps in `interview.md`, report format in `gap-report.md`. Bump the version in both plugin manifests and add a line to [CHANGELOG.md](CHANGELOG.md).
