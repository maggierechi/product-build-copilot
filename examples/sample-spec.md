# Feature: Saved Items

> Example of a `ready` spec, written by a product engineer from a short brief, a Figma flow and the existing codebase. Not from a real project.

| Field | Value |
|-------|-------|
| Status | ready |
| Kind | new |
| Sources | Figma `https://www.figma.com/design/<file>/<name>?node-id=<node>` · Brief (pasted) · Codebase |
| Platforms | iOS, Android, web |
| Related specs | item-detail |
| Last updated | 2026-01-15 |

## Goal

Let people keep items they want to come back to, so more of them return within a week. Success: 20% of weekly active users save at least one item within a month of launch.

## Users and roles

- Signed-in users can save, view and remove their own items.
- Signed-out users see the save button; tapping it asks them to sign in, then saves the item.

## Scope

**In this release:**

- Save and unsave from item detail
- A "Saved" tab with the list of saved items

**Later / not planned:**

- Folders or collections
- Sharing a saved list

## User journeys

### Save an item

1. On item detail, the user taps the bookmark button.
2. The button fills in and a message says "Saved", with a "View" action that opens the Saved tab.
3. Tapping the button again removes the item from Saved.

### Browse saved items

1. The user opens the Saved tab.
2. Items appear newest first, each with its picture, title and the date it was saved.
3. Tapping an item opens its detail.
4. Swiping an item left removes it and shows "Removed" with Undo.

## Design notes

- The "Saved" message hides after 3 seconds (Figma note).
- The empty state uses the illustration drawn in the design.

## Rules and limits

- Up to 500 saved items. At 500, saving shows "You've reached 500 saved items. Remove some to save more."
- If an item is deleted by its owner, it disappears from Saved without a message.

## Content extremes

- Titles wrap to two lines, then end with an ellipsis.
- The list loads more as the user scrolls.

## States

| State | What the user sees | When |
|-------|--------------------|------|
| Default | The list of saved items | At least one item saved |
| Loading | Placeholder rows | First load only, not when returning to the tab |
| Empty | Illustration, "Nothing saved yet", and a "Browse" button that opens Home | No saved items |
| Error | "Couldn't load your saved items" with Retry | Load fails; items already shown stay visible |
| Disabled / gated | Sign-in prompt | Signed-out user taps save |

## Data and integrations

- Saved items are stored on the user's account, so they sync across devices.
- New endpoints: save, unsave, and a paged list of saved items. The item detail screen already loads the item, so it only needs the saved flag added to its response.
- Saving is optimistic: the button fills in at once and reverts with "Couldn't save. Try again." if the request fails.
- No offline saving in this release; the button shows the error message when there is no connection.

## Analytics and success measures

- `item_saved`, `item_unsaved`, `saved_tab_opened`
- Weekly share of active users with at least one saved item

## Rollout

- Behind a flag, to 10% of users for one week, then everyone.

## Out of scope / unchanged

- Item detail works as today apart from the new bookmark button.

## Open questions

- [x] Should removing an item ask for confirmation? → No, Undo is enough (Product, 2026-01-14).
- [x] Do saved items sync across devices? → Yes, stored on the account (Engineering, 2026-01-15).
- [x] Can the item service tell us when an item is deleted? → Yes, it sends an event; we drop the saved row (Item service team, 2026-01-15).
