---
layout: post
title: Twenty Releases With an AI Partner
author: Ani Talakhadze
summary: What actually happens when a software engineer ships nearly twenty releases of a native SwiftUI iOS app with Codex over six months - what held up past v1.0, and what I still had to handle myself.
preview_image: https://media.anitalakhadze.dev/site/edoku-ios-banner.png
last_modified_at: 2026-12-07
project: edoku
related_articles:
  - title: On How Edoku Was Born
    url: /on-how-edoku-was-born/
  - title: Constraints Shape the Product
    url: /building-an-offline-ad-free-puzzle-app/
  - title: Marketing Without the Treadmill
    url: /marketing-without-the-treadmill/
ui_mockups:
  - src: https://media.anitalakhadze.dev/edoku-releases/mockup-01-app-icon-arrangements.png
    alt: Interactive browser tool comparing four Edoku app icon doodle arrangements in light and dark mode with inset, grayscale, and blur controls
    caption: App icon workbench - comparing four doodle arrangements in light and dark mode with live inset, grayscale, and blur toggles.
  - src: https://media.anitalakhadze.dev/edoku-releases/mockup-02-onboarding-rule.png
    alt: "Three side-by-side HTML mockups testing ways to explain Edoku rules during onboarding: One board, Three views, and Spot the repeat"
    caption: Onboarding rule screen - testing three ways to explain the row, column, and box rule before building the single-board version in SwiftUI.
  - src: https://media.anitalakhadze.dev/edoku-releases/mockup-03-settings-selection.png
    alt: Side-by-side browser mockup comparing outline selection against a checkmark badge for Edoku App Icon and Doodle Set pickers
    caption: Settings selection states - comparing an outline treatment against a checkmark badge for app icons and doodle sets.
  - src: https://media.anitalakhadze.dev/edoku-releases/mockup-04-whats-new-sheets.png
    alt: "Three HTML sheet mockups comparing release note layouts for Edoku 1.16: Native feature list, iCloud spotlight, and a shorter text update"
    caption: What's New sheet for Edoku 1.16 - comparing three layouts for the same release notes before picking the native feature list.
release_evolution:
  - src: https://media.anitalakhadze.dev/edoku-releases/01-early-shapes-gameplay.jpg
    alt: Early Edoku Easy gameplay screen using the hand-drawn Shapes pack
    caption: Early release - basic Shapes gameplay before progression, daily collectibles, and visual polish.
  - src: https://media.anitalakhadze.dev/edoku-releases/02-daily-grid-well-played.jpg
    alt: Edoku Daily Grid completion sheet showing Level 15, score, XP, top 20 percent rank, and strawberry stamp
    caption: Later release - Daily Grid scoring, XP, player levels, ranking callouts, and custom completion stamps.
  - src: https://media.anitalakhadze.dev/edoku-releases/04-app-store-daily-calendar.jpg
    alt: App Store preview screenshot showing 149 collected Daily Grid doodles across the 2026 calendar
    caption: App Store preview showcasing the full 2026 Daily Grid doodle calendar.
  - src: https://media.anitalakhadze.dev/edoku-releases/05-first-app-store-review.jpg
    alt: Early App Store 5.0 rating and first player review for Edoku
    caption: Seeing the first 5.0 ratings and real player reviews land on the App Store.
  - src: https://media.anitalakhadze.dev/edoku-releases/06-threads-app-store-reviews.jpg
    alt: Threads post sharing five-star App Store reviews for Edoku from players in the Philippines, United Kingdom, and United States
    caption: More five-star reviews coming in from players around the world who specifically appreciated solving with doodles instead of numbers.
---

The internet has plenty of *"I built an iOS app in a weekend with AI"* posts. Most of them end right at `v1.0`, usually with a landing page screenshot and a waitlist link.

Almost nobody writes about **version 1.19**.

Professionally, I am a software engineer. Over the last six months, I have built and shipped nearly twenty App Store releases of [Edoku](https://edoku.app/) - a native SwiftUI Sudoku app for iPhone and iPad - working alongside Codex across more than a hundred sessions. Getting the first version running took less than two weeks, while maintaining and evolving a real app for half a year turned out to be a completely different experience.

## Keeping the project manageable past v1.0

In the first week, you can describe what you want in chat and watch SwiftUI screens appear. By release ten, that breaks down fast. Context drifts, an agent fixes one bug while breaking an older rule, or a layout change leaves behind a subtle navigation issue.

What actually kept the workflow reliable across twenty releases was pretty standard engineering hygiene:

- **Short, living docs in the repo.** Instead of repeating constraints in every thread, gameplay rules, architecture boundaries, sync contracts, and release checklists live in markdown files right next to the code. Every new session starts by reading them.
- **Concrete verification checks.** "It built" is never enough. Meaningful changes go through the same baseline: Swift engine unit tests, localization checks across all supported languages, a simulator build, and `git diff --check`.
- **Focused, isolated commits.** Working across parallel branches taught me never to let an agent stage everything blindly. Scoped commits and reversible diffs matter even more when code moves quickly.

## Mocking up UI before writing SwiftUI

One habit saved me hours of throwaway work: **when a UI direction is uncertain, compare mockups before touching SwiftUI.**

Whether I was testing app icon arrangements, onboarding screens, Settings selection states, What's New sheets, or iOS 26 Liquid Glass tints (`2.5%` vs. `5%` vs. `10%`), having Codex generate quick interactive HTML mockups in a browser let me compare real options side by side in minutes. Only after picking one did we change the actual iOS code.

{% include carousel.html items=page.ui_mockups label="Interactive HTML mockups created in a browser before SwiftUI implementation" %}

That kept the Xcode project clean instead of filling it with half-reverted visual experiments.

## How the app changed across those releases

Looking back at screenshots from the first few releases next to later ones is the best reminder of how much incremental work goes into an app after launch - Daily Grid scoring, XP and levels, custom completion stamps, the full 2026 doodle calendar, and seeing the first real player reviews show up on the App Store:

{% include carousel.html items=page.release_evolution label="Edoku evolution across releases and early App Store reviews" variant="phone" %}

## Parts I still had to handle myself

Even with clear docs and strong models, a lot of mobile work still cannot be handed off completely:

- **Physical-device feel.** A browser mockup or simulator recording cannot tell you whether a haptic pulse lands on the exact downward fall of a solved doodle, or whether a folded iPhone Duo screen actually feels centered in your hand. You still have to put builds on real hardware.
- **Platform APIs behaving differently from mocks.** Unit tests only check your assumptions about Apple's services. While debugging cross-device Game Center avatar sync, our tests passed and `GKLeaderboard.submitScore` returned zero errors, yet two real devices kept reading back stale metadata for minutes.
- **Product judgment and shipping details.** Managing App Store Connect metadata across 37 locales, deciding which features to skip, noticing when an animation feels sluggish, and keeping visual taste consistent across every screen still sit on the human side.

## What carried over from day-job engineering

Working with an AI coding partner made core software engineering habits *more* useful, not less. Drawing clean boundaries, keeping state ownership clear, questioning a passing test, and asking for real evidence instead of confident guesses all transferred directly into shipping SwiftUI.

What AI actually changed for me was removing the platform barrier - letting me take an idea all the way from puzzle generation pipelines to a native iOS app people play every day.

Cheers,

🤸🏻‍♀️
