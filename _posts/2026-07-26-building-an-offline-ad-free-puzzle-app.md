---
layout: post
title: Building an Offline-First, Ad-Free, One-Time-Purchase Puzzle App
author: Ani Talakhadze
summary: Why Edoku is built to work completely offline with zero ads, a single one-time unlock instead of a subscription, and minimal anonymous analytics.
preview_image: https://media.anitalakhadze.dev/site/edoku-ios-banner.png
last_modified_at: 2026-12-02
project: edoku
related_articles:
  - title: On How Edoku Was Born
    url: /on-how-edoku-was-born/
  - title: "Sudoku Without Numbers: Designing a Visual Logic Game Around Doodles"
    url: /sudoku-without-numbers/
subway_play:
  - src: https://media.anitalakhadze.dev/edoku-offline/01-playing-edoku-on-subway.jpg
    alt: Playing an Expert Edoku puzzle offline on the subway
    caption: Playing Edoku underground on the subway - zero signal needed.
  - src: https://media.anitalakhadze.dev/edoku-offline/02-edoku-expert-board-subway-closeup.jpg
    alt: Close-up of an Expert Edoku board with Fruit Basket doodles and pencilmarks played offline on the subway
    caption: Mid-solve on an Expert board during the ride, with pencilmarks and zero loading spinners.
---

[Edoku](https://edoku.app/) is an offline, ad-free 9×9 hand-drawn Sudoku app for iPhone and iPad with a single one-time purchase instead of a subscription.

Those were not afterthoughts bolted onto the App Store description - they were the core constraints I wanted the app to respect from day one.

| | How Edoku works |
| --- | --- |
| **Offline play** | Full gameplay, Daily Grids, and saved sessions work with zero internet. |
| **Ads** | None, free or unlocked. |
| **Pricing** | Free Easy puzzles and Daily Grid tries, then a single one-time Full Access unlock. |
| **Account** | Not required (Game Center leaderboards are optional). |
| **Analytics** | Fixed set of anonymous product events via PostHog EU - no user profiles or ad trackers. |

## Offline-first by design

Most mobile puzzle apps either fetch boards from a server (which breaks on subways, flights, or bad connections) or generate puzzles live on the device (which can stall or produce uneven difficulty).

Edoku does neither. Puzzles are pre-generated, checked for unique solutions, graded by actual solving logic, and bundled directly into the app before release. Starting a grid is instant, saved games stay local, and underground rides or airplane mode do not break anything.

{% include carousel.html items=page.subway_play label="Playing Edoku offline on the subway" variant="phone" %}

## One-time unlock instead of ads or subscriptions

Subscriptions make sense when an app pays ongoing server or AI costs every month. An offline Sudoku game does not. Renting back a puzzle app every week or interrupting boards with 30-second video ads kills the exact focus people open a logic game for.

With Apple's StoreKit, Easy puzzles and initial Daily Grids stay free so you can see whether doodle Sudoku clicks for you. Full Access is one payment that unlocks Medium, Hard, Expert, unlimited Daily Grids, and included drawing packs permanently - cached on device so it keeps working offline too. Difficulty changes only the puzzle itself, never basic ergonomics like undo or hints.

## Minimal, privacy-first analytics

Building offline does create one blind spot: without *any* telemetry, you cannot tell whether players finish puzzles or get stuck at the purchase screen.

At the same time, I had zero interest in ad SDKs, tracking prompts, or player profiling. So Edoku sends only a fixed set of anonymous product events to **PostHog EU Cloud** - app opens, puzzle starts and completions, return activity, and purchase outcomes. No puzzle contents, no scores or XP, no Game Center identities, and no personal info (all spelled out in the [privacy policy](/edoku/privacy/)).

## Native Apple tools instead of a custom backend

Skipping a custom backend did not mean giving up platform features:

- **Game Center** handles optional leaderboards and lifetime XP, queuing submissions automatically if you finish a board offline.
- **Local notifications** handle optional Daily Grid reminders right on your device, with no push server required.

Less infrastructure means fewer things to break, zero server bills pushing you toward dark patterns, and a puzzle app that stays out of your way.

You can try a browser preview at [edoku.app](https://edoku.app/) or download Edoku on the [App Store](https://edoku.app/ios).

Cheers,

🤸🏻‍♀️
