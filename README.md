# UI principles

A Claude plugin that checks your screens against 45 classic design principles and fixes what breaks them, right where the design lives: in a Figma file, a Claude Design page, or HTML, CSS and React code.

The principles come from Gestalt psychology, typography, WCAG, Nielsen's usability heuristics, UX laws (Fitts, Hick, Miller, Tesler, Doherty) and Dieter Rams. Each one has a rule, the reason behind it, where it comes from, how to spot the problem on a screen and how to fix it. Read them all in [principles.md](skills/ui-principles/principles.md).

## What it does

It works through your screens one by one:

1. Look at each screen and measure it: spacing, type, colour, contrast, alignment, buttons and copy.
2. Fix what breaks a principle, with the smallest change that works, using your file's own styles and components.
3. Check each screen again after fixing.
4. Report what changed, screen by screen, with the principle behind each fix.

It can also only list what it finds, without changing anything. Screenshots always get a list, since there's nothing to edit.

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

## Privacy

UI principles is written instructions only. It collects no data and sends nothing anywhere. See the [privacy policy](PRIVACY.md).

## Feedback

Found a principle applied wrong, or want one added? Open an issue in this plugin's repository.

## Licence

MIT. Made by Richa Srivastava.
