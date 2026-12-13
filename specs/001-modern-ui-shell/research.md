# Phase 0 Research: Modern UI Shell, HUD & Core Boundary (`001-modern-ui-shell`)

**Date**: 2026-12-13 | **Spec**: [spec.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/spec.md)

## 1. Java 2D Presentation Stack Selection (Option 3)

- **Decision**: Adopt **libGDX** (LWJGL3 desktop backend, with `gdx-freetype` for scalable font rendering) as the in-process Java 2D presentation layer for the modernized UI shell.
- **Rationale**:
  - **Hybrid Widescreen & HiDPI Support (`FR-001`)**: libGDX provides first-class `ScreenViewport` / `ExtendViewport` (for responsive edge-anchored HUDs and expanding strategic maps) alongside `FitViewport` (for aspect-locked 4:3 FMV/walkthrough frames), with hardware-accelerated rendering on Linux and Windows desktops (and macOS best-effort).
  - **High-Throughput 2D Rendering (`SC-001`, `SC-002`)**: Hardware-accelerated sprite batching and texture atlasing cleanly handle future high-density screens (`PlanetScreen`, `SpacewarScreen`, `StarmapScreen`) at 60 FPS without Swing/Java2D CPU blitting bottlenecks.
  - **Accessible Text & Input (`FR-003`, `FR-007`)**: `gdx-freetype` generates crisp fonts at arbitrary UI scale factors (`uiScale`), supporting high-legibility font overrides, localized character sets across Open-IG's 6 languages, keyboard focus traversal in `Scene2D` menus/dialogs, and remappable `InputProcessor` bindings.
  - **FMV & Audio Compatibility**: Open-IG already decodes `.ani` video frames (`RawAnimation` / `VideoRenderer`) and Ogg Vorbis audio (`jogg` / `jorbis`) in pure Java, so libGDX can upload decoded frames to GPU textures and play audio via `AudioDevice` without native video-codec dependencies.
  - **Gradle Integration**: [build.gradle](file:///home/andrasagocs/Projects/open-ig/build.gradle) already uses Java 11 and Gradle, allowing incremental addition of libGDX and JUnit 5 dependencies with zero cross-language IPC overhead.
- **Alternatives Considered**:
  - **JavaFX**: Strong for standard desktop forms, but weaker ergonomics for 60 FPS tilemap/real-time tactical canvases, heavier native module packaging across Linux/Windows, and less natural game-loop control.
  - **Enhanced Swing / Java2D**: Minimal dependency change, but retains `Graphics2D` CPU scaling limits, inconsistent HiDPI behavior across Linux/Windows window managers, and legacy AWT event-dispatch coupling.
  - **Unity + Headless Java Bridge / C# Port**: Rejected in codebase discovery due to cross-language protocol overhead or high regression risk across ~53k lines of untested Java simulation code.

## 2. Decoupling Open-IG's Simulation Core from Swing/AWT

- **Decision**: Extract a Swing-free **headless simulation host** (`SimulationHost`) in `hu.openig` that owns the simulation loop, `World`, `Simulator`, `Radar`, `Allocator`, `Profile`, `Labels`, `Configuration`, and save/load operations, replacing `CommonResources.SimulationTimer` and `GameWindow`'s orchestration duties.
- **Rationale**:
  - Codebase analysis shows `hu.openig.mechanics` (33 files, 14,894 lines) has **zero** imports from `screen`, `render`, `ui`, `sound`, or `music`, and only one Swing call (`SwingUtilities.invokeLater` in [Allocator.java](file:///home/andrasagocs/Projects/open-ig/src/hu/openig/mechanics/Allocator.java#L151)).
  - `hu.openig.model` (171 files, 28,146 lines) has only three small UI leaks:
    1. [World.java](file:///home/andrasagocs/Projects/open-ig/src/hu/openig/model/World.java#L24) imports `hu.openig.render.TextRenderer` solely for 6 RGB color constants.
    2. [Profile.java](file:///home/andrasagocs/Projects/open-ig/src/hu/openig/model/Profile.java#L20) uses `SwingUtilities` for dispatching completion callbacks.
    3. 33 model/data classes store `BufferedImage` fields populated by `ResourceLocator` (using `Graphics2D`/`GraphicsEnvironment`), alongside AWT geometry types (`Point`, `Rectangle`, `Dimension`, `Polygon`).
  - Replacing `SwingUtilities.invokeLater` with an injected `Runnable` main-thread dispatcher interface and extracting the 6 color constants out of `TextRenderer` makes `mechanics` and `model` simulation logic completely runnable without Swing or an active `JFrame`.
  - Asset-loading separation allows legacy Swing screens to keep running via `Startup` during incremental migration while the new libGDX shell loads textures from Open-IG's isolated asset paths (`data/`, `images/`, `audio/`, `dlc/`) via raw image streams or shared `ResourceLocator` metadata.
- **Alternatives Considered**:
  - **Big-bang refactor of all 33 `BufferedImage` fields in `model`**: Deferred for `001`; keeping `ResourceLocator` decoupled at the UI adapter boundary lets `StarmapScreen` / `Simulator` run unchanged in the vertical slice without risky mass edits to `model` data classes.

## 3. Vertical Slice Scope & Entry Strategy (`001-modern-ui-shell`)

- **Decision**: Prove the full architecture in `001-modern-ui-shell` using a **minimal session launcher** (start default/new session or load most recent save) entering a **single live Starmap strategic canvas** wrapped by the new persistent HUD, screen-switcher menu (with clear "Coming soon / Not yet migrated" placeholders for unbuilt screens `002`–`010`), notification toast + history drawer, objectives drawer, contextual tooltips, and settings dialog (display, scaling, accessibility, audio, language, keybindings).
- **Rationale**:
  - Directly satisfies Handover §7 step 4, Constitution Principle V (Vertical Slice Gate), and Clarification Q5.
  - Keeps the legacy Swing launcher (`hu.openig.Startup`) intact while introducing a parallel entry point for the modernized shell (`ModernStartup` or `--modern` flag) so nothing breaks existing upstream compatibility.
- **Alternatives Considered**:
  - **Rewiring `GameWindow` in-place**: High risk of breaking all 30+ legacy screens before the new shell is proven.

## 4. Automated Testing & Parity Verification Strategy

- **Decision**: Introduce **JUnit 5** (`test/` source root in [build.gradle](file:///home/andrasagocs/Projects/open-ig/build.gradle)) for headless unit and contract tests covering simulation stepping, `Configuration` / keybinding persistence, notification/objective state mapping, hybrid viewport math, and colorblind-safe/fallback label resolution.
- **Rationale**:
  - Open-IG currently has **zero** automated tests. Adding headless JUnit 5 tests satisfies Constitution Quality Gate ("Parity and Boundary Verification") and prevents regressions when decoupling `Simulator` / `Allocator` / `World` from Swing.
- **Alternatives Considered**:
  - **Manual-only UI testing**: Insufficient for verifying headless decoupling and preference persistence across Linux/Windows.

## 5. Asset & Licensing Isolation Strategy

- **Decision**: Keep all newly authored Java 2D UI code in a cleanly separated package namespace (e.g., `hu.openig.modern.*`) that references Open-IG assets (`images/`, `audio/`, `data/`, `dlc/`) solely by logical resource paths at runtime—never embedding, copying, or modifying original Digital Reality assets inside new UI source directories.
- **Rationale**: Satisfies Constitution Principle IV (`Licensing and Asset Isolation`) and leaves licensing choices for the new UI package flexible within Open-IG's LGPL framework while preserving clean upstream mergeability.
