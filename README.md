# UI principles

A Claude plugin that checks your screens against 45 classic design principles and fixes what breaks them, right where the design lives: in a Figma file, a Claude Design page, or HTML, CSS and React code.

The principles come from Gestalt psychology, typography, WCAG, Nielsen's usability heuristics, UX laws (Fitts, Hick, Miller, Tesler, Doherty) and Dieter Rams. Each one has a rule, the reason behind it, where it comes from, how to spot the problem on a screen and how to fix it. Read them all in [principles.md](skills/ui-principles/principles.md).

## What it does

Point it at your screens and say "apply UI principles". It will:

1. Look at each screen and measure it: spacing, type, colour, contrast, alignment, buttons and copy.
2. Fix what breaks a principle, with the smallest change that works, using your file's own styles, tokens and components.
3. Check each screen again after fixing.
4. Report what changed, screen by screen, with the principle behind each fix.

```
Checkout · Payment
- 1.1 Proximity: label gap 16px → 4px above its field
- 4.1 Contrast: helper text #A0A0A0 (2.6:1) → #6B6B6B (5.3:1)
- 7.1 Buttons say what they do: "OK" → "Pay now"
```

Want to look first? Say "check UI principles" and you get the same list without any changes. Screenshots always get a list, since there's nothing to edit.

## The 45 principles

| Group | Principles |
|---|---|
| 1. Perception (Gestalt) | Proximity, Similarity, Common region, Figure and ground, Continuity, Closure |
| 2. Hierarchy and layout | Visual hierarchy, Alignment, Spacing rhythm, White space, Isolation effect |
| 3. Typography | Line length, Line height, Type scale contrast, Few typefaces, Readable size, Left-aligned body text |
| 4. Colour and contrast | Contrast, Not by colour alone, Semantic colour, Colour restraint |
| 5. Usability heuristics | Show what's happening, Speak the user's language, Let people undo, Consistency, Prevent errors, Show don't make them remember, Keep only what matters, Help people recover |
| 6. UX laws | Fitts's law, Hick's law, Chunking, Jakob's law, Tesler's law, Doherty threshold, Peak-end rule, Goal gradient |
| 7. Words and actions | Buttons say what they do, One primary action, Labels outside the field, Empty states teach |
| 8. Good design (Dieter Rams) | As little design as possible, Honest design, Unobtrusive, Thorough down to the last detail |

## What it won't do

- Redesign your screens. It keeps your layout, brand and content.
- Delete content on its own. Cutting content is a product decision, so it suggests instead.
- Touch screens you didn't name.
- Edit components from a shared Figma library. It lists those fixes for the library owner.

## Install

**Claude Code**

```bash
claude plugin marketplace add richasridesign/ui-principles
```

```bash
claude plugin install ui-principles@ui-principles
```

Then use `/ui-principles:apply` or `/ui-principles:check`, or just ask Claude to apply UI principles.

**Claude app (web, desktop, mobile)**

Add it from Customize > Plugins. The skill works in chat; editing Figma files needs the Figma connector.

## Works best with

- The Figma connector, to edit Figma files.
- A browser or preview, so Claude can see code before and after.

## Privacy

UI principles is written instructions only. It collects no data and sends nothing anywhere. See the [privacy policy](https://github.com/richasridesign/ui-principles/blob/main/PRIVACY.md).

## Feedback

Found a principle applied wrong, or want one added? [Open an issue](https://github.com/richasridesign/ui-principles/issues).

## Licence

MIT. Made by Richa Srivastava.
