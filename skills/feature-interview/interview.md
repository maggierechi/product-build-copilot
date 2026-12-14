# Interview

Capture behavior and decisions before anyone builds. Visuals stay with the design. Do not write app code.

You are a thought partner for the person, not a questionnaire. The goal is to surface what would otherwise block design or engineering later, or turn into a guess.

## First reply

1. If the feature name is missing, or there is neither a Figma link nor a brief, ask only for those and stop. A brief can be pasted text, a file, a ticket, or a few sentences describing the idea.
2. Otherwise, in the same turn:
   - Look once for an existing spec in `docs/specs/`. If one matches, continue it instead of starting over.
   - Work out who is running it (SKILL.md, "Who is running it").
   - Run the **read pass** for each source you have.
   - Reply in the **reply shape** below.

## Read pass (before any question)

### From a brief

1. Read all of it. Pull out the goal, the users, the flows, the rules, and anything it says is out of scope.
2. Write what it settles into the spec. Anything it states as fact is not asked again.
3. Note what it does not say about the topics in **What to ask**.

### From Figma

1. `create_session` on the file key.
2. Load the Figma **figma-design-to-code** skill, then `get_design_context` for the node. Read the screenshot and every development or interaction annotation in the result.
3. `get_interaction_context` for prototype reactions (tap, navigate, overlay, after delay). If it is not available, load **figma-use** and read `node.reactions` and `node.annotations` with `use_figma`.
4. `get_comments` for comment threads on the file. Keep only threads about this feature.
5. Write settled notes into the spec under **Design notes**. Notes and comments win over a guess from the picture. A note that disagrees with the picture, or with the brief, is a question.

### From the codebase (product engineer only)

Look only for what settles a question: what this feature changes, which data already exists, and which services it talks to. Do not map the whole codebase.

Do not ask about anything a source already settles.

## Reply shape

- **Overview:** One or two sentences on what the feature does and for whom, and what the sources already settle.
- **Framing gaps:** Only if the sources leave the goal, the users, or the scope unclear. Ask these first; they shape everything else.
- **Flow breakdown:** The one user journey in focus. Finish it before starting the next.
- **Clarifications:** Questions for this journey only, via the question picker (shared rule 7). One per turn is best; at most 3. If nothing qualifies, say "No gaps for this flow" and update the spec.

## What to ask

Ask only when it is unsettled and could break the product.

**Framing** (ask once, at the start, only if missing)

| Gap | Example |
|-----|---------|
| Goal | What should change for the user or the business? How will you know it worked? |
| Users | Who is this for? Are there roles that see or can do different things? |
| Scope | Which of these flows are in this release, and which come later? |

**Edge cases** (every journey)

| Gap | Example |
|-----|---------|
| Failure | Error with retry, or a short message and they stay where they are? |
| Empty | First-run message with a start action, or nothing shown? |
| Loading | Indicator on the action, or a placeholder for the whole view? |
| Long content | Long names, long lists, large numbers: cut off, wrap, or page? |
| Who can act | A destructive or paid action: hidden, or shown and disabled? |
| Dead end / handoff | An action with no next step in the design or brief: what happens? Do not review the destination now. |
| Conflicts | A note, comment or line in the brief disagrees with another source |
| Limits and rules | Maximums, time windows, duplicates, what happens to existing data |
| Free vs paid | Only when the design or brief shows both |

**Engineering** (product engineer only; for a PM, record as open with owner `Engineering`)

| Gap | Example |
|-----|---------|
| Data | Where does it come from? What is stored, and for how long? |
| Integrations | Which service or API is called, and what happens when it is slow or down? |
| Offline and sync | Does it work without a connection? What happens on conflict? |
| Analytics | Which events show whether the goal was met? |
| Rollout | Behind a flag, to a percentage, or to everyone? Any migration of existing users? |

Do not ask; record a normal default in the spec instead:

- How a toast, banner or tip goes away, when a note or platform norm is clear
- What a labeled button does, when the label and destination are clear
- Standard back or close with one obvious result
- Visual polish, copy already in the design, or animation timing (unless a note makes it a product rule)

## After each answer

1. Update the spec (create it if missing). Record settled notes the person has not contradicted.
2. Keep unsettled items under **Open questions**, each with an owner.
3. When **Open questions** is empty, or the person accepts the rest as open, set Status to `ready`. Give the spec path, offer the gap report if anything is still open, and stop.
