---
name: show-dont-tell
description: Cut the text on a UI screen and let colour, icons, shapes and patterns carry the meaning instead. Use when someone says a screen has too much text, information overload, is text-heavy, wordy, bloated or hard on the eyes, or asks for icons, colour or patterns instead of words. Also use before handing off a new mobile screen with more than about 25 words above the fold.
---

# Show, don't tell

A screen should be read at a glance. Words are for what can't be drawn. The aim is to cut the visible words sharply, often by about half, without losing any information.

If the project has a design system, load it first. Its tokens, components and rules still apply. Where this skill and the design system disagree, follow the design system.

## The process

### 1. Inventory the text

List every visible text layer on the screen with its parent and size. In Figma, walk the frame with the Figma tools. In code, read the rendered text. Sort each line into one of these kinds:

| Kind | Example | Usual fate |
|---|---|---|
| Overline label | MEMBERS, ABOUT, NEXT EVENT | Replace with an icon, or delete |
| Value | 2,140 · 8 am · London | Keep. Numbers are the content |
| Unit or qualifier | public, a week | Delete, or fold into an icon or colour |
| Explanation | "Sam, Maya and John are members" | Show it with a pattern (face pile), or delete |
| Repetition | "You finished 2nd" under a badge that already says 2nd | Delete |
| Design rationale shown to users | "Your groups stay as they are" | Delete, unless the user needs it to decide |
| Call to action | Join the club | Keep, short |

Never cut safety, legal, price, consent or error text to lower the word count.

Count the words before you change anything, so the report can say before and after.

### 2. Find the repetition

Read the screen top to bottom and mark anything said twice: by two texts, or by a text and a visual. Remove the weaker copy.

### 3. Look at real apps

Look for two things in a pattern library such as Mobbin, or in shipped apps:

- the screen type in its category, e.g. "fitness app club page before joining"
- the pattern you need, e.g. "event details with date badge and icon stats"

Look at the images, not only the descriptions. Pick two or three patterns to borrow and link each one in the report. If no library is available, say so and carry on. Don't invent references.

### 4. Map each line to a visual device

| Instead of text saying | Use | Example |
|---|---|---|
| A category | Tinted tag: the category colour at 16% behind an icon and one word | "Strength" tag with a barbell icon |
| How many people, and who | Face pile next to the number | Friends' faces + 2,140 |
| A status | Colour plus an icon | Green check + 4:12 pm |
| A place | Map pin + the place name | Pin + London |
| A date | Calendar tile: small day, large date | SAT / 22 |
| Progress | A bar or a filling shape | Bar at 1,140 of 2,140 |
| A kind of card (CHALLENGE, PLAN) | A 40 pt icon tile in the card's colour at 16% | Target, dumbbell |
| A day-by-day record | A row of marks, one per day | Red mark for the missed Sunday |
| Rank | A rank badge, not a sentence | 2nd on the badge; the headline says something new |
| "more" or "about" | One line, or move it to a sheet | "Strength training for busy people." |

Rules for the mapping:

- **Every card in a row starts with the same kind of thing.** If one card has a date tile, give the others an icon tile, so the row reads as a set and the heights match.
- **Give each colour one meaning and keep to it.** Write the meanings down before you start.
- **Never colour alone.** Pair it with an icon or a shape, for accessibility.
- **Keep the meaning for screen readers.** When an icon replaces a word, put that word in its accessible label.
- **One line per element** where possible. Keep values. Drop nouns an icon already says.
- **One headline.** Supporting lines are smaller and in the secondary colour.
- **Touch targets stay at least 44 pt** after anything shrinks.

### 5. Archive, then build

- Keep the old version. In Figma, clone the frame to an archive page and clear the clone's prototype links. Don't move the original to another page, because that can break the links pointing to it. In code, work on a branch.
- Use one icon set. Take icons from the project's library, or import official SVGs from a set such as Phosphor. Don't draw them by hand.
- In Figma, hide what you remove rather than deleting it, so it is easy to bring back.

Figma problems to watch for:

- **Tints vanish.** A paint bound to a variable can ignore `opacity`, so a 16% tint renders solid. Use an unbound paint with `opacity: 0.16`.
- **Icon colour resets.** Swapping an instance can drop colour overrides. Re-tint the icon's vectors after a swap.
- **Fonts.** Load every font in a text's ranges (`getRangeAllFontNames`) before changing its characters.
- **Uneven cards.** After changing cards in a row, set each to hug, take the tallest, then fix all of them to that height.
- **Workarounds show.** Change a component through its own properties and slots. Don't hide its icon and wedge another beside it.
- **Cloned variants lose property links.** Copy `componentPropertyReferences` from the source variant onto the clone's layers, then set the properties again.
- **Bound text.** Text tied to a component property has to be set with `setProperties` on the owning instance.
- **"Empty" containers.** Count plain rectangles and vectors as content before hiding one. Progress bars and QR codes are built from them.

### 6. Check

Take a screenshot and look at it:

- Is anything said twice?
- Does every icon read without its old label? If not, put the word back.
- Does any colour stand alone?
- Is there empty space left by removed text?
- Do links on cards and buttons still work?

Count the words again.

### 7. Report

- Give a before and after table, one row per change, with the word counts and reference links.
- List the screens in the same flow that no longer match. Offer to carry the change over; don't do it silently.
- If the project keeps a design decisions log, add a dated entry.

## Worked example

A community page for a fitness club, before joining:

- Four labelled stats and a sentence about friends become one facts row: face pile 2,140, green check 1,284 today, pin London.
- The About card becomes one line.
- The cards lead with icon or date tiles. The challenge shows a progress bar.
- The host line becomes a "Strength" tag and "by Alex".
