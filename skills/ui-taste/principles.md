# UI taste · Principles

The 45 principles UI taste applies to screens: a Figma file, a Claude Design page, HTML or React code, or a screenshot (list only).

Each principle has a **Rule**, a **Why** and where it comes **From**, plus:
- **Check:** how to spot it on a screen
- **Fix:** what to change when it fails

Most fixes are edits to the screen. A few principles are about flows and behaviour (undo, response time, endings). A static screen can't always show those, so their fix is to add the missing piece when it's in scope, or to list it as a suggestion.

45 principles in 8 groups.

---

## 1. Perception (Gestalt)

### 1.1 Proximity
- **Rule:** Things that belong together sit closer to each other than to anything else.
- **Why:** People read spacing as grouping before they read a single word.
- **From:** Gestalt psychology, 1920s
- **Check:** For each group (label and field, heading and content, icon and text), compare the gap inside the group with the gaps around it.
- **Fix:** Shrink the inner gap or grow the outer gap until each group is clearly closer to itself than to its neighbours.

### 1.2 Similarity
- **Rule:** Things that look alike should act alike, and things that act differently should look different.
- **Why:** People guess what's clickable from how it looks.
- **From:** Gestalt psychology, 1920s
- **Check:** Find non-clickable text styled like links or buttons, and clickable items that look like plain text.
- **Fix:** Give clickable items the link or button style and remove that style from everything else.

### 1.3 Common region
- **Rule:** A shared container groups its contents, even when spacing is the same.
- **Why:** Boxes and backgrounds are the strongest grouping signal.
- **From:** Gestalt, later work by Stephen Palmer, 1992
- **Check:** Find sets of related content (a plan, a product, a setting group) floating without a container, and containers that hold unrelated things.
- **Fix:** Put each related set in its own card or background. Split containers that mix unrelated content.

### 1.4 Figure and ground
- **Rule:** The thing in focus must clearly sit in front of everything else.
- **Why:** Without a clear foreground, people don't know where to look.
- **From:** Gestalt psychology, Edgar Rubin, 1915
- **Check:** Find dialogs, sheets and popovers over a page at full brightness, or without a shadow or edge.
- **Fix:** Add a scrim behind dialogs and a shadow or border on floating layers.

### 1.5 Continuity
- **Rule:** The eye follows lines and paths, so steps that follow each other should sit on one line.
- **Why:** A straight path reads as a sequence; a broken one reads as separate things.
- **From:** Gestalt psychology, 1920s
- **Check:** Find steppers, timelines and step lists whose items sit at different heights or offsets.
- **Fix:** Put the steps on one straight line, evenly spaced.

### 1.6 Closure
- **Rule:** A partly visible item tells people there's more to see.
- **Why:** The brain fills in the missing part and wants to see it.
- **From:** Gestalt psychology, 1920s
- **Check:** Find horizontal scrollers and carousels whose items fit the width exactly, so nothing hints at more.
- **Fix:** Size the items so the next one peeks in from the edge.

---

## 2. Hierarchy and layout

### 2.1 Visual hierarchy
- **Rule:** Every screen has one clear starting point, then a second level, then the rest.
- **Why:** People scan before they read. Hierarchy tells them where to start.
- **From:** Graphic design tradition
- **Check:** Blur or squint at the screen. Flag screens where two or more things compete for first place, or nothing does.
- **Fix:** Make the starting point clearly bigger or bolder, and turn down the things competing with it.

### 2.2 Alignment
- **Rule:** Elements share edges. Fewer edges means a calmer screen.
- **Why:** Aligned edges create invisible lines the eye can follow.
- **From:** Grid systems, Swiss design, 1950s
- **Check:** List the left edges of blocks in each column. Flag edges a few pixels off a neighbour, and centred items inside left-aligned content.
- **Fix:** Snap elements to the shared edge.

### 2.3 Spacing rhythm
- **Rule:** Spacing comes from a small set of steps (4, 8, 16, 24, 32), not random numbers.
- **Why:** Repeated steps make a layout feel planned, even when people can't say why.
- **From:** Grid systems; 4 and 8 point grids in modern design systems
- **Check:** List paddings and gaps. Flag values off the step set (7, 13, 22).
- **Fix:** Move each value to the nearest step, using the file's spacing tokens when it has them.

### 2.4 White space
- **Rule:** Empty space is part of the layout, not leftover room.
- **Why:** Space separates ideas and makes content easier to take in.
- **From:** Graphic design tradition
- **Check:** Find text close to or touching container edges, and sections packed with no breathing room.
- **Fix:** Increase padding and the space between sections to the next step up.

### 2.5 Isolation effect
- **Rule:** The one thing that looks different gets noticed. Use it for one thing only.
- **Why:** Difference draws attention, and too many differences cancel out.
- **From:** Hedwig von Restorff, 1933
- **Check:** Count highlighted items (badges, coloured cards, accent borders) in a set. Flag more than one.
- **Fix:** Keep the highlight on the single most important item and remove it from the rest.

---

## 3. Typography

### 3.1 Line length
- **Rule:** Body text runs about 45 to 75 characters per line.
- **Why:** Long lines make it hard to find the next line. Short lines break reading rhythm.
- **From:** Typographic tradition (Robert Bringhurst, The Elements of Typographic Style)
- **Check:** Measure characters per line in paragraphs.
- **Fix:** Set a max width on the text block (about 600 to 680px for 16px text).

### 3.2 Line height
- **Rule:** Body text has a line height of about 1.4 to 1.6 times its size.
- **Why:** Tight lines blur together; loose lines fall apart.
- **From:** Typographic tradition
- **Check:** Divide line height by font size for body text styles.
- **Fix:** Set line height inside the range (16/24, 14/20).

### 3.3 Type scale contrast
- **Rule:** Sizes in a hierarchy differ enough to be seen, about 1.25 times or more.
- **Why:** Sizes that are almost the same look like a mistake.
- **From:** Modular scales in typography
- **Check:** Compare each heading size with the text under it. Flag ratios below 1.25.
- **Fix:** Raise the heading to a size at least 1.25 times the text, using the file's type styles.

### 3.4 Few typefaces
- **Rule:** One or two typefaces. Use weight and size for variety.
- **Why:** Each new typeface adds noise without adding meaning.
- **From:** Typographic tradition
- **Check:** Count font families on the screen.
- **Fix:** Move extra families to the main one, using weight or size for the difference.

### 3.5 Readable size
- **Rule:** Body text is at least 14px in product UI and 16px for reading.
- **Why:** Small text costs everyone effort and locks some people out.
- **From:** Accessibility and platform guidelines (Apple, Material)
- **Check:** Find body text below 14px in product UI, or below 16px in long-form reading.
- **Fix:** Raise to the minimum size.

### 3.6 Left-aligned body text
- **Rule:** Paragraphs are left-aligned. Centre only short lines, like a headline.
- **Why:** A ragged left edge makes every line start in a new place.
- **From:** Typographic tradition
- **Check:** Find centred text longer than about two lines.
- **Fix:** Left-align it.

---

## 4. Colour and contrast

### 4.1 Contrast
- **Rule:** Text has at least 4.5:1 contrast with its background (3:1 for large text).
- **Why:** Low contrast fails in sunlight, on cheap screens and for anyone with low vision.
- **From:** WCAG 2.x
- **Check:** Measure the contrast ratio of every text colour against what sits behind it.
- **Fix:** Darken or lighten the text to the nearest colour in the file's palette that passes.

### 4.2 Not by colour alone
- **Rule:** Colour never carries meaning on its own. Add an icon, text or shape.
- **Why:** About 1 in 12 men has some colour blindness, and grayscale screens exist.
- **From:** WCAG 2.x (Use of colour)
- **Check:** View the screen in grayscale. Flag errors, statuses and selections that disappear.
- **Fix:** Add a message, label or icon next to the colour.

### 4.3 Semantic colour
- **Rule:** Colours keep their meaning: red is danger, green is success, and so on.
- **Why:** People bring these meanings with them. Breaking them causes mistakes.
- **From:** Convention, design systems
- **Check:** Find red on safe actions, green on risky ones, and status colours used as decoration.
- **Fix:** Use the accent colour for normal actions, red for destructive ones, and status colours only for status.

### 4.4 Colour restraint
- **Rule:** One accent colour for actions. Most of the screen is neutral.
- **Why:** When colour is rare, it points to what matters.
- **From:** The 60-30-10 rule from interior design
- **Check:** Count accent colours outside status colours. Flag more than one.
- **Fix:** Move the extra accents to neutrals, keeping the main accent for actions.

---

## 5. Usability heuristics

### 5.1 Show what's happening
- **Rule:** The system always tells people what it's doing.
- **Why:** Silence makes people click again, wait, or leave.
- **From:** Jakob Nielsen, 10 usability heuristics, 1994
- **Check:** For each action that takes time (save, send, upload, load), look for a loading, progress or done state.
- **Fix:** Add the missing state (for example the button turns into "Saving..." with a spinner), or list it when the state belongs on a screen not in scope.

### 5.2 Speak the user's language
- **Rule:** Use words people use, not system words.
- **Why:** People shouldn't have to translate.
- **From:** Nielsen, 1994
- **Check:** Find error codes, technical terms and internal names in visible text.
- **Fix:** Rewrite in plain words that say what happened and what to do.

### 5.3 Let people undo
- **Rule:** Give an easy way back from any action.
- **Why:** People explore more when mistakes are cheap.
- **From:** Nielsen, 1994
- **Check:** Find actions that remove, archive or change things with no undo and no message.
- **Fix:** Add a toast with Undo after the action, or list it as a suggestion when the flow is not in scope.

### 5.4 Consistency
- **Rule:** The same thing has the same name, look and place everywhere.
- **Why:** People learn a pattern once and reuse it.
- **From:** Nielsen, 1994
- **Check:** Compare names, styles and positions of the same action or object across the screens in scope.
- **Fix:** Use the most common name, style and place everywhere.

### 5.5 Prevent errors
- **Rule:** Stop mistakes before they happen rather than reporting them after.
- **Why:** The best error message is the one nobody sees.
- **From:** Nielsen, 1994
- **Check:** Find inputs that accept values they'll reject later (past dates, too many characters, wrong formats).
- **Fix:** Disable or hide invalid options, add input limits or formatting, or show the rule before people type.

### 5.6 Show, don't make them remember
- **Rule:** Show options and recent items instead of making people recall them.
- **Why:** Recognising is far easier than remembering.
- **From:** Nielsen, 1994
- **Check:** Find empty search fields, free-text fields for known values, and steps that ask for something shown earlier.
- **Fix:** Add recent items, suggestions or a picker, or carry the earlier value forward.

### 5.7 Keep only what matters
- **Rule:** Every extra element competes with the ones that matter.
- **Why:** Less to read means faster decisions.
- **From:** Nielsen, 1994
- **Check:** Find cards, rows and headers carrying more lines or elements than the decision needs.
- **Fix:** List what could go and suggest it. Remove content only when the person agrees, since content is a product decision.

### 5.8 Help people recover
- **Rule:** Error messages say what went wrong and how to fix it.
- **Why:** A vague error is a dead end.
- **From:** Nielsen, 1994
- **Check:** Find errors like "Invalid input" or "Something went wrong".
- **Fix:** Rewrite to name the problem and the fix, next to the field it's about.

---

## 6. UX laws

### 6.1 Fitts's law
- **Rule:** Important targets are big and close to where people already are.
- **Why:** Small, far targets take longer to hit and get missed.
- **From:** Paul Fitts, 1954
- **Check:** Measure the main actions. Flag targets under 44px on touch screens and main actions far from the content they act on.
- **Fix:** Enlarge the target and move it next to the content it belongs to.

### 6.2 Hick's law
- **Rule:** More choices mean slower decisions. Cut or group them.
- **Why:** Every option adds time and doubt.
- **From:** Hick and Hyman, 1952
- **Check:** Count options in menus, choice lists and toolbars. Flag long flat lists.
- **Fix:** Group the options, or show the common ones and tuck the rest behind "More".

### 6.3 Chunking
- **Rule:** Break long strings and lists into small groups.
- **Why:** Short-term memory holds only a few items at once.
- **From:** George Miller, 1956
- **Check:** Find long numbers and codes shown as one run (phone, card, account numbers) and long ungrouped lists.
- **Fix:** Space numbers into groups and split long lists under headings.

### 6.4 Jakob's law
- **Rule:** People spend most of their time in other products. Work the way those do.
- **Why:** Familiar patterns need no learning.
- **From:** Jakob Nielsen, 2000
- **Check:** Find common elements in unusual places or with custom symbols (cart, search, profile, close).
- **Fix:** Move them to their usual place and use the usual icon.

### 6.5 Tesler's law
- **Rule:** Some complexity can't be removed. The product should carry it, not the user.
- **Why:** One engineer handling it once beats a million users handling it daily.
- **From:** Larry Tesler, 1980s
- **Check:** Find fields asking for things the product could work out (card brand, city from postcode, time zone).
- **Fix:** Remove the field and show the detected value, or list it as a suggestion when it needs engineering.

### 6.6 Doherty threshold
- **Rule:** Respond within about 400ms, or show progress right away.
- **Why:** Fast feedback keeps people in flow.
- **From:** Doherty and Thadani, IBM, 1982
- **Check:** In code or prototypes, find actions that wait for the server before showing any change.
- **Fix:** Show the change at once (optimistic update) or show progress right away. On static screens, list it.

### 6.7 Peak-end rule
- **Rule:** People judge an experience by its best moment and its end.
- **Why:** Endings shape memory more than the middle does.
- **From:** Daniel Kahneman and colleagues, 1993
- **Check:** Look at the last screen of each flow. Flag plain "Done" screens with no result and no next step.
- **Fix:** Confirm what was achieved and offer the next step.

### 6.8 Goal gradient
- **Rule:** People speed up as they see the finish line. Show progress.
- **Why:** Visible progress keeps people going.
- **From:** Clark Hull, 1932
- **Check:** Find multi-step flows without a step count or progress bar.
- **Fix:** Add "Step 2 of 3" or a progress bar.

---

## 7. Words and actions

### 7.1 Buttons say what they do
- **Rule:** Button labels name the action, not "OK" or "Yes".
- **Why:** People should know the result before they click.
- **From:** Platform guidelines (Apple, Microsoft, Material)
- **Check:** Find buttons labelled OK, Yes, No, Submit or Confirm.
- **Fix:** Rename with the action and its object ("Delete project").

### 7.2 One primary action
- **Rule:** Each view has one main action that looks like one.
- **Why:** When everything is primary, nothing is.
- **From:** Design system convention
- **Check:** Count filled (primary) buttons in each view.
- **Fix:** Keep the main action filled and turn the rest into secondary or text buttons.

### 7.3 Labels outside the field
- **Rule:** Field labels stay visible. Placeholders are hints, not labels.
- **Why:** A placeholder label disappears the moment people start typing.
- **From:** Form usability research (Nielsen Norman Group)
- **Check:** Find fields whose only label is placeholder text.
- **Fix:** Add a visible label above the field.

### 7.4 Empty states teach
- **Rule:** An empty screen explains what goes here and how to start.
- **Why:** Empty is the first thing new users see.
- **From:** Product design practice
- **Check:** Find lists, tables and dashboards with nothing in them and no message.
- **Fix:** Add a line on what goes here and a button to create the first item.

---

## 8. Good design (Dieter Rams)

### 8.1 As little design as possible
- **Rule:** Use one way to separate things, not three.
- **Why:** Every decoration has to earn its place.
- **From:** Dieter Rams, ten principles of good design
- **Check:** Find elements using several separators at once (border, shadow and gradient on one card).
- **Fix:** Keep one separator and remove the rest.

### 8.2 Honest design
- **Rule:** Don't trick people into choices.
- **Why:** Trust lost to a dark pattern doesn't come back.
- **From:** Dieter Rams; dark patterns work by Harry Brignull
- **Check:** Find guilt-trip wording, hidden opt-outs, pre-ticked consent boxes and decline options styled to disappear.
- **Fix:** Give the decline option plain wording and equal visibility, and untick consent boxes.

### 8.3 Unobtrusive
- **Rule:** The interface stays out of the way of the content.
- **Why:** People came for the content, not the chrome.
- **From:** Dieter Rams
- **Check:** Find toolbars, banners and controls covering the main content.
- **Fix:** Move controls out of the content or make them appear on demand.

### 8.4 Thorough down to the last detail
- **Rule:** Small details (truncation, alignment of icons, numbers) are part of the design.
- **Why:** Small details are what people mean when they say it feels well made.
- **From:** Dieter Rams
- **Check:** Look for left-aligned numbers in tables, text cut off without an ellipsis, and icons off-centre from their text.
- **Fix:** Right-align numbers with tabular figures, add ellipses, and centre icons on their text line.
