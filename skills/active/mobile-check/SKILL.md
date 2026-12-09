---
name: mobile-check
description: Read-only mobile UI review of pages touched in the current branch or PR at iPhone SE size, with screenshots and a short list of confirmed issues.
---

# Mobile check

Inspect touched screens on a phone viewport and report confirmed layout or usability problems with screenshots. Stay read-only until the user asks for fixes.

## Setup

- Find the affected pages, dialogs, and shared UI components from the current branch or PR diff, or use the area the user named.
- Follow the repo's browser and UI conventions if present.
- Resize the browser to **375 x 667** for iPhone SE unless the user asks for another size.
- Do not edit code or modify records. List states that need writes, sends, or external devices as manual checks.

## Check screens

Open each touched page and its interactive states: menus, filters, popups, dropdowns, expanded rows, and form editors. Watch for:

- Overlapping elements, covered buttons, or clipped text and controls
- Horizontal overflow or dropdowns and panels wider than the viewport
- Primary actions hidden inside overflow menus or pushed off-screen
- Cramped multi-column forms or awkward inline table editing

Take a screenshot of each reviewed state and every confirmed problem. Report only real issues. If nothing looks worth fixing, say so.

## Output

- Build a simple HTML gallery with screenshots and a short caption per card and show it to the user, or link a checklist page when covering many screens.
- Give a short prioritized table of confirmed issues with the page, problem, and suggested fix, plus any manual-check states.
- Confirm that no code or data changed. If the user asks to fix selected items afterward, change only those items and show after screenshots at the same viewport.
