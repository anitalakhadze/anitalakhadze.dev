---
layout: post
title: On Designing a Visual Game
author: Ani Talakhadze
summary: What happens when you keep classic 9x9 Sudoku rules intact and replace numbers 1-9 with hand-drawn doodles? Here is what changes for your brain, how pencilmarks work, and the strict readability rules behind every Edoku doodle pack.
preview_image: https://media.anitalakhadze.dev/site/edoku-ios-banner.png
last_modified_at: 2026-12-02
project: edoku
related_articles:
  - title: On How Edoku Was Born
    url: /on-how-edoku-was-born/
  - title: Constraints Shape the Product
    url: /building-an-offline-ad-free-puzzle-app/
  - title: On How Grainient Was Born
    url: /on-grainient-origin/
doodle_packs:
  - src: https://media.anitalakhadze.dev/edoku-visual/01-shapes-pack-board.jpg
    alt: Edoku Easy board using Shapes, the first hand-drawn doodle pack drawn by Anita
    caption: Shapes - the first doodle pack I drew myself, built around distinct silhouettes and clear color separation.
  - src: https://media.anitalakhadze.dev/edoku-visual/02-garden-pack-pencilmarks.jpg
    alt: Edoku Expert board using the Garden doodle pack with miniature doodle pencilmarks in 3x3 candidate grids
    caption: Garden on an Expert board - miniature doodle pencilmarks in action, plus Hide Used Drawings filtering the selector strip.
  - src: https://media.anitalakhadze.dev/edoku-visual/03-early-clean-finish-garden.jpg
    alt: Early Edoku Clean Finish completion sheet over a completed Expert Garden board with a butterfly stamp
    caption: Early completion sheet ("Clean Finish!") over a finished Expert Garden board with a custom completion stamp.
daily_and_leaderboard:
  - src: https://media.anitalakhadze.dev/edoku-visual/04-daily-doodles-monochrome-test.jpg
    alt: Early Edoku 2026 activity calendar testing monochrome green outline daily doodles
    caption: Early Daily Grid activity calendar test - experimenting with monochrome green outline doodles across the 2026 grid.
  - src: https://media.anitalakhadze.dev/edoku-visual/05-daily-doodles-colored-test.jpg
    alt: Early Edoku 2026 activity calendar testing multi-colored outline daily doodles
    caption: Second style test for the Daily Grid calendar - comparing multi-colored outline doodles for density and visual rhythm.
  - src: https://media.anitalakhadze.dev/edoku-visual/06-early-leaderboard-prototype.png
    alt: Early Edoku Fastest Solve Time leaderboard prototype with hand-drawn notebook side tabs
    caption: Early leaderboard prototype - carrying the same hand-drawn notebook tabs and handwritten type into competitive solve times.
---

[Edoku](https://edoku.app/) is a 9×9 Sudoku app for iPhone and iPad played with hand-drawn doodles instead of numbers. Underneath the artwork, the math is completely standard Sudoku: every row, column, and 3×3 box must contain all nine doodles exactly once, and internally each symbol still maps to a stable ID from `1` to `9`.

You would think swapping digits for pictures is just a coat of paint. It is not. The moment numbers disappear from a 9×9 grid, both how you *solve* the puzzle and how you have to *design* the game change more than I expected.

## Is visual Sudoku easier or harder than number Sudoku?

Neither - it uses a different habit in your brain.

When you play traditional Sudoku, you rely heavily on sequence memory. You have spent your whole life counting `1, 2, 3, 4, 5, 6, 7, 8, 9` in order, so when you scan a row with eight digits filled in, your brain almost automatically chants the sequence until the missing number jumps out.

With hand-drawn doodles - a butterfly, a watering can, a clover, a pumpkin, a bee - **there is no natural order.** You cannot count from *mushroom* to *butterfly*. Instead, you scan by silhouette, color, and spatial pattern.

For the first two or three boards, that usually slows experienced Sudoku players down a bit. Your brain reaches for the usual `1–9` shortcut and finds nothing there. Then something nice happens: pattern recognition takes over. You stop doing mental roll-call and start seeing missing shapes and colors across boxes directly. If you spend eight hours a day staring at code, logs, or spreadsheets, playing a real logic puzzle without looking at a single digit feels surprisingly refreshing.

## Why drawing doodles for a puzzle is harder than drawing illustrations

Early on, I learned that a doodle that looks great on an iPad canvas can fail completely on a 9×9 Sudoku board.

Sudoku is a scanning game. Your eyes jump across 81 cells constantly. If two doodles in the same pack share a similar silhouette or color weight, your brain hesitates for half a second every single time you look at them - and across a Hard or Expert board, that friction adds up fast.

So starting with **Shapes** (the very first pack I drew myself) and then **Garden**, every doodle pack in Edoku ended up following a strict set of readability rules:

- **Distinct silhouettes first.** You should be able to tell all nine doodles apart from their outline alone. If two drawings start reading too similarly at a glance, one of them gets redrawn.
- **No fine details required for recognition.** Every doodle is drawn on a 1024×1024 sRGB canvas, kept inside a consistent 760–820 px safe area with medium-bold strokes and typically one to three colors.
- **Zero baked-in UI effects.** No shadows, frames, or backgrounds inside the artwork itself. The app controls selection states, given-cell washes, conflict highlights, and light/dark appearance globally.
- **Zero text, letters, or hidden numbers.** If a player has to read a symbol, it stops being visual Sudoku.

Because every doodle maps to a stable internal ID (`1` through `9`), switching between packs like `Shapes`, `Garden`, `Fruit Basket`, `Sunny Grove`, or `Ocean` changes the visual mood of the board without altering the puzzle logic, difficulty rating, or scoring rules.

## How do pencilmarks work without numbers?

This is the first question regular Sudoku players ask, and it is also the toughest stress test for any visual Sudoku app.

In Edoku, pencilmarks sit in a clean 3×3 candidate grid inside each empty cell - miniature versions of the doodles themselves. That single feature is the main reason medium-bold strokes and distinct silhouettes are non-negotiable. A detailed illustration that looks lovely in a full cell will turn into an unreadable smudge at candidate size. Every doodle has to survive shrinking down to a ninth of a cell and still read cleanly in both light and dark mode.

{% include carousel.html items=page.doodle_packs label="Shapes and Garden hand-drawn doodle packs" variant="phone" %}

## Designing scanning aids without dumbing down the puzzle

Removing `1–9` ordering also taught me which gameplay helpers actually matter in visual Sudoku - and which ones get in the way.

- **Given vs. player placements:** Both use the exact same visual size so the board stays calm and balanced, while given cells carry a subtle background wash so you always know which placements are fixed and which ones are yours.
- **Highlight Identical Drawings:** Tap any doodle on the board and every matching doodle lights up. When you cannot mentally count through `1–9`, being able to isolate one symbol across all nine boxes makes scanning dramatically cleaner.
- **Hide Used Drawings:** Optionally filters the selector strip to hide doodles already used in the selected cell's 3×3 box, cutting down visual clutter while you narrow candidates.
- **Mistake Feedback:** Checks conflicts across row, column, and 3×3 box as you place doodles or pencilmarks, and can be toggled off anytime if you prefer solving completely blind.
- **Board-aware hints and clean undo:** Hints do not just reveal whichever cell you happen to have tapped. If you made a mistake earlier, a hint catches and fixes that first; otherwise it picks a logical step that unlocks progress (and avoids spoiling cells where you already worked out pencilmarks). Undo reverses your own moves and intentionally skips hinted placements.

Most importantly, **difficulty controls only the puzzle logic** (Easy, Medium, Hard, Expert). None of these ergonomics are locked behind difficulty tiers, and none of the assistance toggles change how many XP you earn for finishing a grid.

## Turning daily solves into a visual record

Once every doodle in the app was hand-drawn, something else opened up naturally: **Daily Grids**.

Instead of a daily puzzle just incrementing a streak counter by one, each calendar date in Edoku has its own hand-drawn doodle to collect when you solve that day's grid. Getting the style of that 2026 activity grid right took plenty of experimenting - comparing monochrome green outlines against multi-colored doodles to see what stayed readable once dozens of days filled up, while keeping the same hand-drawn visual language consistent all the way into the early leaderboard prototypes too:

{% include carousel.html items=page.daily_and_leaderboard label="Daily Grid doodle style tests and early leaderboard prototype" variant="phone" %}

Over weeks and months, your activity calendar turns into an actual visual record of the days you played - which fits a drawn puzzle game far better than another gray heatmap of squares.

If you have never tried playing 9×9 Sudoku without numbers, you can test a quick playable board in your browser at [edoku.app](https://edoku.app/) or download Edoku on the [App Store](https://edoku.app/ios) for iPhone and iPad.

Cheers,

🤸🏻‍♀️
