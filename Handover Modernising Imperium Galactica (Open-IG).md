# Handover: Modernising Imperium Galactica (Open-IG)

*Prepared on 13 December 2026 for another LLM taking over this conversation. Updated after repository discovery and architectural pivot to Option 3.*

## 1. Who you are helping

An experienced software engineer (staff level, full-stack systems work). English is not his first language, but it is very good, so there is no need to simplify. He has decided to start a solo hobby project and plans to build it with AI assistance, so expect to do hands-on work with him.

## 2. The plan

Build on Open-IG (https://github.com/akarnokd/open-ig) instead of rewriting Imperium Galactica from scratch. The goal is to redo the game UI to modern standards while keeping the gameplay and aesthetics as close to the original as possible.

- **Chosen direction (Option 3):** Stay in Java and replace the Swing/Java2D UI layer with a modern Java 2D framework (such as libGDX or JavaFX; exact framework to be selected during planning).
- One hobby contributor: him (working in fork `https://github.com/andrasagocs82/open-ig-unity` — note the repository name retains `open-ig-unity` from before the discovery pivot).
- Take the game files from Open-IG and modernize incrementally, using AI and Spec Kit (`specs/001`–`010`).
- Free and open source; the licence for newly authored UI code is still to be decided (within Open-IG's LGPL obligations).

The earlier ideas (a GoFundMe-funded from-scratch Unity rewrite, and later a Unity front end over Open-IG) were both dropped after codebase discovery.

## 3. What has been established

**The original game.** Developed by Digital Reality, published by GT Interactive, released in 1997 (DOS/Windows). It is a single-player 4X game with real-time space and ground combat and full-motion video (FMV). As far as I know, the original source code was never released. I did not verify this beyond general knowledge.

**Open-IG already exists (verified against local repository).**

- A Java reimplementation by Dávid Karnok: https://github.com/akarnokd/open-ig
- LGPL licensed. Builds with Gradle targeting Java 11 with zero external Gradle dependencies (vendored `jogg`/`jorbis` source).
- **575 Java files (~170,869 lines total):** `hu.openig.screen` (72 files, 54,234 lines), `hu.openig.model` (171 files, 28,146 lines), `hu.openig.mechanics` (33 files, 14,894 lines), `hu.openig.scripting` (32 files, 10,204 lines), `hu.openig.editors` (48 files, 13,832 lines), `hu.openig.tools` (60 files, 12,040 lines), `hu.openig.ui` + `render` + `gfx` (40 files, 7,118 lines), root entry points (3 files, 2,955 lines), `hu.openig.core` (40 files, 1,780 lines), `hu.openig.music` + `sound` (4 files, 1,589 lines).
- **Actively maintained upstream:** releases up to `v0.95.267` (November 2026) and active commits through late November 2026.
- **Test coverage:** Zero automated unit or integration tests exist in the repository.
- It is **standalone**. Early versions (up to 0.72) needed the original game files, but from 0.8 onwards it does not.
- It ships the original assets **with permission from Digital Reality**, according to the project’s own README. Staying in Java/Open-IG avoids cross-engine redistribution ambiguity, though asset isolation and trademark ownership still merit verification.
- It already goes beyond the original: new trade screen, AI improvements, higher quality graphics, random galaxy generation, a campaign editor, big display support. Its wiki says it does not aim to be a pixel-perfect or behaviour-perfect replica.
- Run via `./gradlew run` (main class `hu.openig.Startup`) or `open-ig-launcher.jar` (`java -jar open-ig-launcher.jar`).

## 4. Architecture & coupling findings (verified)

Codebase discovery eliminated the need for a Unity/C# port or IPC bridge:

- **`hu.openig.mechanics` (14.9k lines)** is nearly 100% headless-clean: zero imports from `screen`, `render`, `ui`, `sound`, `music`, or `BufferedImage` (only `java.awt.Point`/`geom` and one `SwingUtilities.invokeLater` in `Allocator.java`).
- **`hu.openig.model` (28.1k lines)** has only light UI/AWT coupling: `World.java` imports `TextRenderer` for 6 color constants, `Profile.java` uses `SwingUtilities`, and 33 model classes hold `BufferedImage` / `GraphicsEnvironment` sprite references plus AWT geometry types.
- **`hu.openig.scripting` (10.2k lines)** only touches Swing in debug/helper dialogs (`MainCampaignScripting.java`, `EmptyScripting.java`).
- **Real coupling hotspot (`hu.openig.screen` + `GameWindow`):** `CommonResources.SimulationTimer` (inside `screen`) currently drives the `Simulator.compute` / `Radar.compute` / `Allocator.compute` loop on a Swing `Timer`, and large screens (`PlanetScreen`, `SpacewarScreen`, `StarmapScreen`) mix `Graphics2D` rendering with direct `World`/`Planet`/`Fleet` mutations.

**Architecture decision:** **Option 3 selected** — stay in Java, decouple the simulation loop and `World` command boundary from Swing/AWT, and replace the UI with a modern Java 2D framework (e.g., libGDX or JavaFX). Option 1 (Unity + Java IPC bridge) and Option 2 (full C# port of ~53k untested Java lines) were rejected due to cross-language boundary/testing cost.

## 5. Corrections to earlier statements

1. I first said the videos and assets were a legal blocker. For Open-IG itself that is wrong: Digital Reality gave permission.
2. I first described Open-IG as reading the original data files. That was true only of early versions.
3. Initial web estimates (`0.95.211`, unknown activity) were outdated: upstream is active at `v0.95.267` (Nov 2026).

## 6. Resolved & open questions

**Resolved:**
- **Architecture:** Option 3 — stay in Java and replace the UI layer in-process with a modern Java 2D framework.
- **Target platforms & modern UI standards (captured in `specs/001-modern-ui-shell/spec.md`):**
  - **Platforms:** Linux and Windows desktops primary (macOS best-effort); mobile/handheld/console out of scope for v1.
  - **Widescreen layout:** Hybrid — responsive edge-anchored HUD on maps/menus, aspect-locked framing for fixed-ratio FMV and painted rooms.
  - **Input:** Mouse and keyboard hotkeys primary, plus keyboard focus navigation in menus and dialogs.
  - **Accessibility:** UI/font scaling, high-legibility font option, subtitles, colorblind-safe status indicators (icons/labels alongside color), and remappable hotkeys.
  - **Vertical slice:** Minimal start/load entry into one live strategic screen with persistent HUD, speed/pause, alerts, settings, and placeholder links for unbuilt screens.

**Still open:**
- **Specific Java 2D framework:** libGDX vs. JavaFX (to be evaluated in `/speckit-plan` for `001-modern-ui-shell`, especially around FMV video playback, HiDPI/windowing, and Swing decoupling).
- **Licensing & IP:** Open-IG is LGPL. Verify whether new UI modules should also be LGPL or dual/separately licensed while keeping Digital Reality-permitted assets isolated, and check current Imperium Galactica trademark ownership.
- **Upstream collaboration:** Whether Dávid Karnok would welcome upstream contributions (e.g., decoupling the simulation loop from `CommonResources`/Swing) or prefers a standalone fork.

## 7. Completed & next steps

1. ~~Read the Open-IG repository (package structure, coupling, module sizes, test coverage).~~ **Done.**
2. ~~List every screen and define feature specifications.~~ **Done** (`specs/001` through `010`, with `001-modern-ui-shell` clarified).
3. ~~Check recent commit activity and project health.~~ **Done** (active upstream at `v0.95.267`).
4. **Next:** Run `/speckit-plan` on `001-modern-ui-shell` to pick the Java 2D framework, design the decoupled simulation/render boundary, and plan the end-to-end vertical slice.
5. Implement the `001-modern-ui-shell` vertical slice (`/speckit-tasks` → `/speckit-implement`) and produce a revised effort estimate from what the slice shows.
6. Verify the licensing/trademark situation and upstream collaboration options before public distribution.

## 8. Caveats

Codebase figures (file/line counts, `v0.95.267`, Gradle/Java 11 setup, coupling scan) were verified directly against the local repository on 13 December 2026. Legal/trademark status and runtime performance benchmarks remain unverified.
