---
name: unslop-ui
description: Cut AI tells from user interfaces. Use when building, changing, or reviewing any UI.
---

# Unslop UI

Build the plain version of a UI that already exists, then delete from it.

## Process

1. **Study real apps.** Most UI you need already exists. Before designing, look at how two or three real products solve the same screen, and follow the pattern they share.
2. **Build** to the rules below.
3. **Critique it, then delete more.** Look at the rendered screen and ask of every element: is this really necessary? Four cards across the top, filters on a list that doesn't need them, and subheadings usually fail. Repeat until every element left has a job you can name.

## Text

- **Delete extra text.** A heading stands alone: "Account", with no "Choose the account you would like to use" under it.
- **Write plain copy.** Name the thing and state the fact: "Storage, 42GB of 100GB used", not "Room to breathe, 42GB of 100GB used".

## Visuals

- **No colored left borders** on cards, callouts, or rows. Group with spacing and headings.
- **Badges are for exceptions.** If a delivery can be on time, delayed, or delivered, only "Delayed" gets a badge.

## Behavior

- **Make the full row clickable**, not only the text or an icon in it.
- **Never nest modals.** When a modal needs another step, change its content in place or move the flow to a page.
- **No layout shift.** Reserve space for anything that loads, appears, or changes on hover or selection.
- **Use one skeleton** per view, shaped like the loaded content. When you change that content, update the skeleton in the same change. When you touch an existing view, check that its skeleton still matches.
