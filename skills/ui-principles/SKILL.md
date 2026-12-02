---
name: ui-principles
description: Apply 45 classic design principles (Gestalt, hierarchy, typography, colour and contrast, Nielsen heuristics, UX laws, UX writing, Dieter Rams) to UI screens and fix what breaks them, in a Figma file, a Claude Design page, HTML, CSS or React code. Use when someone asks to apply UI principles, polish, clean up or fix the design of screens, or to check or review screens against design principles (check mode lists findings without editing). Screenshots and images get a list of fixes only.
---

# UI principles

UI principles goes through the screens someone points it at, checks them against the 45 principles in [principles.md](principles.md), and fixes what breaks them, right where the design lives.

## Two modes

- **Apply** (default): check every principle, make the fixes, then report what changed.
- **Check**: the same review, but only a list. Use it when the person says check, review, audit, "don't change anything", or "look first". Never edit in check mode.

Screenshots and images always get check mode, because there is nothing to edit.

## Steps

### 1. Set the scope
Work only on the screens, frames, pages or files the person named. If they named none and the target holds many screens, ask which ones, or say which you'll take ("all 6 frames on the Checkout page"). Never touch other pages, versions or files.

### 2. Read principles.md
Read [principles.md](principles.md) in full before looking at any screen. Every finding must name one principle by its number and name (for example "1.1 Proximity").

### 3. Look and measure
For each screen, look at it (screenshot or render) and read its structure (layers, CSS, components) so you work from real values, not guesses: spacing, sizes, font sizes and line heights, colours, contrast ratios, alignment edges, button styles, labels and copy.

Go through all 8 groups in order on every screen. Contrast is a number: compute it (WCAG relative luminance) rather than judging by eye.

### 4. Fix (apply mode only)
Follow these rules for every fix:

- **Smallest change that works.** Keep the layout structure, brand, content and meaning of the copy. It polishes, it does not redesign.
- **Use what the file already has.** Pick values from the file's own type styles, colour tokens, spacing tokens and components. If no existing value fits, use a value that passes the principle and say so in the report. If the file has no tokens or styles at all, use the same few values everywhere and list them in the report, so the team can turn them into tokens.
- **Missing variants.** When a fix needs a version of a component the file doesn't have (a secondary or destructive button), add it as a variant of that same local component, keeping the existing one linked so its copies don't break. Never detach copies or draw a one-off.
- **Don't invent facts in copy.** Labels, button names and error messages are part of the fix (7.1, 7.3, 5.8). But when the real reason or rule isn't known, write clearly marked placeholder copy ("[Say what's wrong and how to fix it]") instead of guessing, and flag it in the report.
- **Fix the source, not one copy.** When a problem comes from a shared component, style, token or CSS class, fix it there so every copy updates, then check that no copy keeps an override with the old value.
- **Content and flows are suggestions.** Removing content (5.7) or adding behaviour a static screen can't show (5.1, 5.3, 5.6, 6.5, 6.6, 6.7, 6.8) is listed as a suggestion unless the person asked for it or the missing piece clearly belongs on a screen in scope (for example adding "Step 2 of 3" to a step screen).
- **When principles pull against each other**, follow the one that protects people first: contrast, readable size and honest design (4.1, 3.5, 8.2) win over looks.

### 5. Check your work
After fixing a screen, look at it again: nothing clipped, overlapping, cut off or pushed out of line by a fix. Measure again too: controls in one row should still share one height after padding or border changes (in Figma, keep strokes out of the layout so a border doesn't add height). Fix anything the fix broke before moving on.

### 6. Report
End with a short report, grouped by screen:

```
Screen name
- 1.1 Proximity: label gap 16px → 4px above its field
- 4.1 Contrast: helper text #A0A0A0 (2.6:1) → #6B6B6B (5.3:1)
- 7.1 Buttons say what they do: "OK" → "Delete project"

Not changed
- 5.3 Let people undo: archiving has no undo. Suggest a toast with Undo.
- Button component comes from a shared library: change its padding in the library file.
```

In check mode, use the same format with "Should change" in place of the arrows' right side.

## Working in each place

### Figma
- Use the Figma tools available in the session (for example the Figma MCP server). Load any Figma skill it requires before editing.
- Get a screenshot of each frame in scope, then read its layers for exact values.
- Edit local main components and styles rather than instances. Components from a published library can't be edited from this file: list those fixes for the library owner.
- Bind fixed values to the file's variables and styles where they exist, instead of raw numbers or hex codes.
- If no Figma editing tool is available, say so and switch to check mode.

### Claude Design, HTML, CSS and React
- Edit the source the page is built from. Prefer changing CSS variables, design tokens, shared classes or shared components over inline styles on one element.
- Render the page before and after (preview, browser or artifact) and compare.
- For a published artifact, update it in place so its link stays the same.

### Screenshots and images
List the findings with what to change and the target values. Don't recreate the screen unless asked.

## Tone of the report
Plain words, short lines, the principle first. No praise, no filler. If a screen already follows every principle, say so in one line.
