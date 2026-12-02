---
layout: post
title: On How Edoku Was Born
author: Ani Talakhadze
summary: Edoku is my second iOS app - an offline, ad-free 9x9 Sudoku game for iPhone and iPad where every doodle and icon is hand-drawn. Here is how the idea started, how it evolved from sterile system shapes into a hand-crafted app, and what went into v1.0.
preview_image: https://media.anitalakhadze.dev/site/edoku-ios-banner.png
last_modified_at: 2026-12-01
project: edoku
related_articles:
  - title: On Designing a Visual Game
    url: /sudoku-without-numbers/
  - title: Constraints Shape the Product
    url: /building-an-offline-ad-free-puzzle-app/
  - title: On How Grainient Was Born
    url: /on-grainient-origin/
board_evolution:
  - src: https://media.anitalakhadze.dev/edoku-origin/01-early-monochrome-shapes.jpg
    alt: Earliest Edoku prototype using plain green system shapes on a 9x9 grid
    caption: Where it started - working 9x9 Sudoku with plain monochrome system shapes and default fonts.
  - src: https://media.anitalakhadze.dev/edoku-origin/03-first-hand-drawn-doodles-finish.jpg
    alt: Prototype Hard board testing temporary hand-drawn colorful doodles and an early Clean Finish card
    caption: Testing the feel with temporary hand-drawn doodles (not drawn by me yet), handwritten type, and an early Clean Finish card.
  - src: https://media.anitalakhadze.dev/edoku-origin/04-early-landscape-doodles.png
    alt: Early landscape gameplay layout testing temporary hand-drawn doodles
    caption: Early landscape gameplay testing with the same placeholder doodle set (including real UI papercuts like the truncated pencilmarks label).
early_app_screens:
  - src: https://media.anitalakhadze.dev/edoku-origin/06-early-settings-sf-symbols.png
    alt: Early Edoku Settings screen with theme, left-handed mode, and gameplay toggles
    caption: Early Settings layout - Theme, Left-Handed Mode, and gameplay toggles, before replacing the tab icons.
  - src: https://media.anitalakhadze.dev/edoku-origin/05-notebook-tabs-home-landscape.png
    alt: Early landscape home screen with notebook-style colored side tabs and Game Center banner
    caption: The notebook-divider side tabs taking shape on the home menu (still using temporary system icons).
  - src: https://media.anitalakhadze.dev/edoku-origin/07-early-about-edoku.jpg
    alt: Early About Edoku screen explaining rules, controls, pencilmarks, and hand-drawn drawing sets
    caption: Early About Edoku screen explaining the rules, pencilmarks, and drawing sets.
  - src: https://media.anitalakhadze.dev/edoku-origin/08-early-paywall-one-time-unlock.png
    alt: Early Unlock Edoku Full Access screen with one-time payment and no subscription
    caption: Early Full Access screen - straightforward one-time unlock, no subscription.
  - src: https://media.anitalakhadze.dev/edoku-origin/09-early-stats-activity-grid.png
    alt: Early Edoku Stats screen showing the 2026 activity dot grid, streaks, and perfect solves
    caption: Early Stats tab with the 2026 activity grid, current streak, and perfect solves.
  - src: https://media.anitalakhadze.dev/edoku-origin/10-early-stats-breakdown.png
    alt: Early Edoku Stats breakdown showing total time, average time, hints, mistakes, and solved counts by mode
    caption: Stats breakdown across time played, sessions, hints, mistakes, and solved puzzles by mode.
---

<figure>
    <img src="https://media.anitalakhadze.dev/site/edoku-ios-banner.png" alt="Edoku iOS App - Hand-Drawn Sudoku" style="width:100%">
    <figcaption style="text-align: center;">
        Edoku for iPhone and iPad<br>
    </figcaption>
</figure>

[Edoku](https://edoku.app/) is my second iOS app: a classic 9×9 Sudoku game for iPhone and iPad, played with hand-drawn doodles instead of numbers. It works completely offline, has zero ads, and uses a straightforward one-time unlock instead of a subscription.

The idea started from a simple itch. I enjoy classic 9×9 Sudoku logic, but most mobile Sudoku apps feel like spreadsheets with banner ads taped on top. I kept wondering: *what happens if you keep real Sudoku logic completely intact, but replace the digits 1 to 9 with original, hand-drawn doodles?*

The name came together almost immediately. In *Sudoku*, the *su* part stands for number. Swap *su* for *e* - picture or drawing - and you get **Edoku**: picture Sudoku, or drawn Sudoku. *(Finally, a project where I didn't spend three weeks overthinking the name.)*

## From generic shapes to hand-drawn doodles

Before writing a single line of Swift, I knew two traps I wanted to avoid.

First, I did not want another sterile grid with nine generic geometric shapes dropped in. Second, I did not want the artwork to get in the way of actually solving puzzles.

Because **Sudoku is a scanning game.** Your eyes jump across rows, columns, and 3×3 boxes constantly, checking what is placed and what candidates remain. If a doodle has too much detail, or if two doodles share a similar silhouette, your brain stalls. Every single doodle in a pack had to read cleanly at cell size *and* shrink down into pencilmarks without turning into visual noise.

You can see how dramatically that shift mattered in the earliest screenshots. The very first working build used plain green system shapes and default typography. Mechanically it was valid Sudoku - and visually it had zero warmth. Before sitting down to draw everything myself, I dropped in a temporary set of colorful hand-drawn doodles just to test how the grid actually felt to play. That quick experiment confirmed the whole direction immediately - once handwritten typography and colorful doodles were on the board, it finally clicked into what I had been picturing.

{% include carousel.html items=page.board_evolution label="Early Edoku board evolution" variant="phone" %}

## Hand-crafted down to the last icon

One thing I refused to compromise on was making Edoku feel genuinely hand-crafted, cared for, and loved - not assembled out of default UI templates.

Every single design decision went through my own hands. I examined everything I could get picky about - grid rhythm, spacing, notebook-divider tab colors, how settings are grouped, how landscape mode holds up, when a label truncates by two characters, and whether an animation feels natural or distracting. If something felt slightly off, it got reworked or thrown out (including a short-lived "doodle sprinkle" experiment on the home screen that lasted about five minutes before I reverted it).

That same rule ended up applying to the artwork too. **Every single doodle and icon in the app is hand-drawn.** Early builds still had standard system outline icons on the side tabs while I was wiring up navigation, stats, settings, and the paywall:

{% include carousel.html items=page.early_app_screens label="Early Edoku app screens" variant="phone" %}

Once the core screens settled, even those sidebar tab icons - the gear, the trophy, the stats bars - got replaced with hand-drawn versions to match the drawing sets (`Shapes`, `Garden`, `Fruit Basket`, and `Ocean`). You can see that shift immediately when you compare the early Settings tab above with the updated one below:

<figure class="post-figure-phone">
    <img src="https://media.anitalakhadze.dev/edoku-origin/11-hand-drawn-icons-and-drawing-sets.jpg" alt="Edoku Settings screen with hand-drawn sidebar tab icons and four hand-drawn drawing sets: Shapes, Garden, Fruit Basket, and Ocean">
    <figcaption style="text-align: center;">
        Even the sidebar tab icons became hand-drawn, alongside the Shapes, Garden, Fruit Basket, and Ocean sets<br>
    </figcaption>
</figure>

It is a subtle change on paper, and most players probably never stop to point at a settings gear icon and analyze it. Still, those are the exact details that make an app feel intentional instead of assembled in a rush.

## What went into v1.0

Unlike [Grainient](/on-grainient-origin/), which was basically one screen and a color shader, Edoku needed real game infrastructure underneath. I built it natively in SwiftUI with Codex as my coding partner, starting in late May and tagging `v1.0` on June 8.

The main pieces that shipped in that first version:

- **A dedicated Sudoku engine (`EdokuEngine`)** - with a solver, uniqueness verification, seeded generation, and a logical difficulty evaluator. Difficulty comes from the actual logic required to solve a board (Easy, Medium, Hard, Expert), not just from hiding more clues or locking away basic tools.
- **Bundled, offline-first puzzle packs** - puzzles are generated, audited, and shipped inside the app through a manifest pipeline. No server required, no loading spinners on a flight, and no account wall before you can play.
- **Daily Grid** - a date-based daily puzzle alongside the four standard difficulty modes.
- **Thoughtful gameplay ergonomics** - pencilmarks, undo (which skips hint placements instead of awkwardly undoing your own hint), logical hints, mistake feedback, light and dark themes, a focus mode, and a left-handed layout option.
- **Game Center leaderboards & local stats** - built on Apple's native stack, paired with StoreKit for a clean one-time Full Access unlock. No ads, no recurring subscription.

## Why bother building another Sudoku app?

The App Store definitely does not have a shortage of Sudoku apps. Nobody was sitting around waiting for one more 9×9 grid.

Still, almost every time I opened a typical mobile Sudoku app, I got hit with banner ads, pop-up videos between boards, subscription nags, or an interface that looked like a spreadsheet from 2011. I wanted a logic puzzle I genuinely liked opening - offline out of the box, zero ads, carefully thought through down to the smallest icon, where the visual craft changes how the game *feels* without dumbing down the rules.

Shipping `v1.0` is just the starting line. I already have a long list of things I want to build next - dedicated iPad layouts, new hand-drawn doodle packs, better stats and sharing, and plenty of gameplay polish. I plan to document that journey here as I go.

If you want to try Edoku, you can check it out on the [App Store](https://edoku.app/ios) or at [edoku.app](https://edoku.app/).

Cheers,

🤸🏻‍♀️

---

*Thanks to [**Tornike Onoprishvili**](https://www.linkedin.com/in/tornikeo/) for not reading any drafts of this either.*
