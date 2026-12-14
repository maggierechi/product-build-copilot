# Product Build Copilot

A Claude Code / Cursor plugin for **product managers and product engineers**. It interviews a feature before anyone builds it: it reads the Figma design or your written brief, asks you about everything they leave out, and writes the answers into one spec that design and engineering can work from.

It never writes app code.

One command: `/start-feature-interview`. It produces `docs/specs/<feature>.md`, and a gap report to send to whoever has to answer what you couldn't.

## Why

Designs and briefs usually cover the happy path. What happens on error, when a list is empty, who is allowed to delete, what to do at the limit, and how success is measured often get decided mid-build, by whoever hits the question first. Then someone guesses, or the work stops while they ask.

The interview moves those questions to before the work starts, sends each open one to its owner, and keeps every answer in one spec.

## How it works

```mermaid
flowchart LR
  IN["Figma link<br/>and/or written brief"] --> INT["/start-feature-interview<br/>reads sources, asks about gaps"]
  INT --> SPEC[("docs/specs/#lt;feature#gt;.md<br/>draft → ready")]
  INT --> GAP["Gap report<br/>for product, design, engineering"]
  GAP -. "answers" .-> SPEC
```

## Who it adapts to

| | Product manager | Product engineer |
|---|---|---|
| Asks about | Goals, users, scope, flows, rules, edge cases | The same, plus data, integrations, offline, analytics, rollout |
| Codebase | Not read | Read only to settle a question |
| Technical gaps | Left open, owned by Engineering | Asked during the interview |

It works out which one you are from your first message and the folder you're in, and asks if it can't tell.

## Using it

1. Run `/start-feature-interview` and give the feature name plus a Figma link (file + node), a brief, or both. A brief can be pasted text, a file, a ticket, or a few sentences.
2. It plays back what it understood and what the sources already settle. If the goal, users or scope are unclear, it asks about those first.
3. Then it goes journey by journey and asks only about gaps: failure, empty, loading, long content, who can act, limits, dead ends, and conflicts between sources.
4. Answer with the picker. **Skip this question** drops it. **I do not know, keep it for the report** leaves it open with an owner.
5. The spec in `docs/specs/` is updated after every answer.
6. Say "the review is done" to get a **Gap Analysis Report**: UI decisions to accept or reject, business questions, and engineering questions, each with an owner. Put their answers back in the spec.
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
| `skills/feature-interview/SKILL.md` | Shared rules, and how it adapts to a PM or an engineer |
| `skills/feature-interview/interview.md` | The interview: read pass, what to ask, when the spec is ready |
| `skills/feature-interview/gap-report.md` | Gap Analysis Report format |
| `skills/feature-interview/templates/feature-spec.md` | Spec template |
| `examples/sample-spec.md` | A finished spec |

## Related

[App Build Copilot](https://github.com/maggierechi/app-build-copilot) runs a screen-level interview for Android developers and then builds the screen from the spec.

## Contributing

Change behavior in one place only: shared rules and the PM/engineer split in `SKILL.md`, interview steps in `interview.md`, report format in `gap-report.md`. Bump the version in both plugin manifests and add a line to [CHANGELOG.md](CHANGELOG.md).
