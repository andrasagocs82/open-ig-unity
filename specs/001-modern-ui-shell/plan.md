# Implementation Plan: Modern UI Shell, HUD & Core Boundary

**Branch**: `001-modern-ui-shell` | **Date**: 2026-12-13 | **Spec**: [spec.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/spec.md)

**Input**: Feature specification from `/specs/001-modern-ui-shell/spec.md`

## Summary

Replace Open-IG's legacy Swing/Java2D presentation shell in-process (Option 3) with a hardware-accelerated **libGDX** (LWJGL3 desktop backend) 2D UI layer while keeping Open-IG's existing `model`, `mechanics`, and `scripting` simulation intact. For this `001-modern-ui-shell` vertical slice, we decouple the simulation timer and a small set of Swing/AWT leaks out of `hu.openig.model` / `hu.openig.mechanics` behind a headless `SimulationHost` boundary, build the resolution-independent hybrid HUD shell (persistent status bar, screen menu with clear placeholders for `002`–`010`, notifications, objectives, tooltips, settings/accessibility/keybindings), wire minimal session entry into one live Starmap view, and establish headless JUnit 5 verification.

## Technical Context

**Language/Version**: Java 11 (matching existing toolchain in [build.gradle](file:///home/andrasagocs/Projects/open-ig/build.gradle))

**Primary Dependencies**: libGDX (LWJGL3 desktop backend + `gdx-freetype` for scalable FreeType fonts; concrete versions pinned in `build.gradle`) alongside Open-IG's existing JDK/vendored `jogg` + `jorbis` modules

**Storage**: File-based (`open-ig-config.xml` via `Configuration` + profile/keymap preferences and Open-IG save files)

**Testing**: JUnit 5 headless unit and contract tests in `test/` (new; repo currently has zero automated tests)

**Target Platform**: Linux and Windows desktops (macOS best-effort)

**Project Type**: Desktop strategy game (single Gradle project preserving legacy `Startup` while adding `ModernStartup` / `runModern` entry point)

**Performance Goals**: Fluid 60 FPS UI/viewport rendering across `1024x640` through 4K/ultrawide displays; `< 0.5s` screen/placeholder transitions without dropped simulation ticks

**Constraints**: Zero hard-coded asset copies inside new UI packages (Principle IV); zero Swing/AWT dependencies inside `hu.openig.host` or `hu.openig.modern` presentation logic; minimum usable viewport `1024x640`; hybrid widescreen edge-anchored HUD + 4:3 aspect-locked framing helper

**Scale/Scope**: Vertical slice covering 1 live strategic screen + persistent HUD + 4 drawers/dialogs (`ScreenMenu`, `NotificationHistory`, `Objectives`, `Settings`) + standardized placeholders for unmigrated `Screens` (`002`–`010`)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Pre-Phase 0 Gate Assessment
- **I. Build on Open-IG, Never From Scratch**: **PASS** — Reuses `hu.openig.model`, `hu.openig.mechanics`, and `hu.openig.scripting` directly in-process.
- **II. Gameplay and Aesthetic Fidelity**: **PASS** — Simulation rules untouched; hybrid viewport preserves aspect ratio for fixed-ratio art/FMV while expanding strategic maps cleanly.
- **III. Strict Separation of UI and Game Core**: **PASS** — Plan explicitly extracts `SimulationHost` and removes Swing leaks from `Allocator`, `Profile`, and `World` (`TextRenderer` color constants).
- **IV. Licensing and Asset Isolation (NON-NEGOTIABLE)**: **PASS** — All new UI code lives in `hu.openig.modern.*` and resolves `data/`, `images/`, `audio/`, `dlc/` via `AssetLocator` without bundling assets.
- **V. Solo-Hobby Simplicity and Incremental Validation**: **PASS** — Option 3 eliminates IPC/C# porting; `001-modern-ui-shell` is scoped strictly as an end-to-end vertical slice before `002`–`010`.
- **Workflow & Quality Gates**: **PASS** — Codebase discovery completed; JUnit 5 suite addresses the 0-test baseline.

### Post-Phase 1 Design Re-Check
- `data-model.md` and `contracts/` (`simulation-host-contract.md`, `ui-shell-screen-contract.md`) cleanly separate `SimulationHost` state from libGDX `ModernScreen` rendering, keep `MainThreadDispatcher` UI-toolkit-agnostic, enforce `AssetLocator` isolation, and leave all existing Swing entry points (`Startup`) intact for safe regression comparison. **No violations.**

## Project Structure

### Documentation (this feature)

```text
specs/001-modern-ui-shell/
├── plan.md                                  # This file
├── research.md                              # Phase 0 architectural & stack decisions
├── data-model.md                            # Phase 1 state & preference entities
├── quickstart.md                            # Phase 1 build & validation guide
├── contracts/
│   ├── simulation-host-contract.md          # Headless core & asset boundary contract
│   └── ui-shell-screen-contract.md          # Screen lifecycle, HUD, layout & input contract
├── checklists/
│   └── requirements.md                      # Spec quality checklist (16/16 passing)
└── tasks.md                                 # Phase 2 output (/speckit-tasks - not created here)
```

### Source Code (repository root)

```text
build.gradle                                 # Existing Java 11 Gradle build (+ libGDX, JUnit 5, runModern task)
data/, images/, audio/, dlc/                 # Isolated Open-IG game assets (unchanged)

src/hu/openig/
├── Startup.java                             # Legacy Swing entry point (preserved)
├── GameWindow.java                          # Legacy Swing window (preserved during migration)
├── core/                                    # Existing core types + new MainThreadDispatcher & color constants
├── model/                                   # Existing world/config/profile (SwingUtilities & TextRenderer leaks removed)
├── mechanics/                               # Existing Simulator/Radar/Allocator (SwingUtilities leak removed)
├── scripting/                               # Existing campaign scripts
├── host/                                    # NEW: Swing-free SimulationHost, WorldSnapshot, AssetLocator
├── modern/                                  # NEW: libGDX shell (ModernStartup, ViewportManager, HUD, Settings, Starmap slice, Placeholders)
├── screen/                                  # Legacy Swing screens (untouched except shared references if needed)
├── music/, sound/                           # Existing audio/Ogg playback
└── utils/, ui/, render/, gfx/               # Existing utilities & legacy Swing helpers

test/hu/openig/                              # NEW: JUnit 5 headless test suite
├── host/                                    # SimulationHost lifecycle, tick parity, MainThreadDispatcher tests
├── model/                                   # Configuration / UserPreferences & keybinding persistence tests
└── modern/                                  # ViewportProfile clamping/hybrid layout & LabelResolver fallback tests
```

**Structure Decision**: Preserve Open-IG's flat `src/hu/openig/*` Gradle source layout (as configured in [build.gradle](file:///home/andrasagocs/Projects/open-ig/build.gradle)) while introducing isolated `hu.openig.host` (headless core boundary), `hu.openig.modern` (libGDX UI shell), and a `test/` Gradle source set for headless JUnit 5 verification. This keeps the legacy Swing build working side-by-side while cleanly isolating new UI code from original assets and legacy Swing screens.

## Complexity Tracking

No Constitution Check violations require justification.
