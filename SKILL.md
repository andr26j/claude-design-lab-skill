---
name: design-lab
description: 'Runs the user''s design review loop - one page showing each part as Now plus 2 to 3 real options with ranked bets and a "Copy picks" button, then applies the pasted picks and records them in DESIGN.md. Use for any visual redesign or look-and-feel choice in an app or site - "redesign this screen", "redesign the login page, take references from Mobbin", "show me options", "show me first", "mock up a few versions", "build batch 5", "design lab", "it looks dead", "I don''t like that one" - and whenever the user pastes picks back, such as "The eyes: C (Half-moons)". Use it before changing the look of anything the user hasn''t already picked. Not for a single exact change ("make the button 4px taller"), motion-only work, or building or rebuilding a whole marketing site (mobbin-taste).'
---

# Design lab

The user designs by choosing with their eyes, not by describing. Show real options next to what ships today, say which you'd bet on, let them pick, then build exactly that. Picks made this way have rarely needed a second round, and changes built without it have often been rebuilt.

Enter at the right step: a request starts at 1, pasted picks start at 4.

## 1. Scope

- Read `DESIGN.md`, the design tokens and the current component. A part already decided there is closed unless the user reopens it.
- Break the request into **parts**: one decision each ("Stat tiles", "Empty state"), usually 3 to 8 per batch. One small thing is a batch of one.
- Look at what ships now, running or in a screenshot. "Now" has to be the real thing, or the comparison is worthless.
- If the user named a reference, or asked for references first, show those before drawing. References are for craft, not for copying: take the idea, never the layout, characters or section order.

Ask a question only if the answer changes which options you'd draw.

## 2. Build the page

**Where:**

- **The project has a web dev server and reusable components:** an in-app `/lab` route that renders the real components with real tokens, outside production navigation. If the project already has a lab, add a batch to it and follow its pattern (SST: `apps/web/src/screens/Lab.tsx` plus `lab/batchN.tsx`).
- **Anything else** (native app, static site, icon, no project): copy `assets/lab.html`, which holds the layout, picking, notes and copy button already, and fill in its `LAB` object. Save it where the project keeps review pages, else in the working folder, and don't commit it unless asked.

**Every part shows Now / A / B / C** (Now plus two is fine; leave out Now only if nothing ships yet). For each:

- **Options differ in idea,** not tint: layout, density, hierarchy or personality. If two need a caption to tell apart, replace one.
- **Each could ship as drawn.** Real tokens, real product copy and plausible data, the states that matter, light and dark if the app has both, real device width for phone screens.
- **A name and one line** on what it changes and what it costs. Names are for talking: "B · Quiet row".
- **Include a restrained one.** The user often picks the calmer, on-brand option, or keeps Now.
- **Give every part a new, stable id** that includes the batch. Picks are stored by id, so a reused id brings back an old answer.

Before building a batch, run `git status --short`. If its file already exists and you didn't write it, another session has it: stop and say so. Two sessions once overwrote the same batch.

## 3. Check it and hand it over

Open the page and look at each part in both themes. Check that nothing is clipped, all options render, picking works and "Copy picks" gives the right text. In the app's browser pane, show the pane first, because a hidden pane freezes transitions.

Then give the link and your bets, ranked by how sure you are, with a reason that could be wrong:

| Part | My bet | Why |
|---|---|---|
| Stat tiles | B · White card | Keeps colour for status only |

Ask for the picks to be pasted back, and **stop**. The user reviews in their own browser, where you can't see what they clicked. Don't touch product code until the picks arrive.

## 4. Read the picks

Picks arrive as `Part: B (Name)`, sometimes with a note, sometimes loose ("A, A, C"). Map them to parts in page order.

- `—` or a missing part means undecided: leave it as it is and list it.
- "Now" means no change. It is a decision, so record it.
- A note beats the letter: "B but with A's header" is the spec.
- If two picks clash, or none was liked, build another round around what they leaned towards. Don't pick for them.
- Follow the pick, not your bet. Don't argue it again.

## 5. Apply

- Change the shared component or token so the pick lands everywhere that part appears, then search for leftovers of the old look.
- Build what was drawn. If real data or a platform limit forces a difference, say so.
- Check every affected screen in both themes, and run the project's `verify` skill or its usual checks.
- Commit only if the project's habit or the user's word allows it.

## 6. Record

`DESIGN.md` at the project root is the record, so later sessions don't reopen the question. Follow its existing format; if there is none, start with:

```markdown
| Part | Pick | Spec |
|---|---|---|
| Stat tiles | **B · White card** (2026-11-19) | `StatTile`: white card, 32px icon disc in status colour. Not A: tinted tiles looked dead. |
```

Put in the date, the component or token names, and what was turned down if the user said why. When a pick replaces an older one, edit that row rather than adding a rival. Keep specs here, not in memory.

Close with what changed, what stayed as Now, what is undecided, and which bets lost. The lost bets are the best guide to this user's taste, so use them in the next round.
