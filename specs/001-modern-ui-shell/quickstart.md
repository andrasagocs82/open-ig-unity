# Quickstart & Validation Guide: Modern UI Shell (`001-modern-ui-shell`)

**Date**: 2026-12-13 | **Spec**: [spec.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/spec.md)

## Prerequisites

- **Java Development Kit**: Java 11+ installed and available on `PATH` (see [build.gradle](file:///home/andrasagocs/Projects/open-ig/build.gradle)).
- **Operating System**: Linux or Windows desktop with hardware OpenGL support (macOS best-effort).
- **Assets**: Repository root contains Open-IG's existing `data/`, `images/`, `audio/`, and `dlc/` directories.
- **Gradle Wrapper**: Ensure executable permission if needed (`chmod +x gradlew`).

## Build & Headless Verification

```bash
# Run headless unit & contract tests (simulation host, viewport math, preferences, localization fallback)
./gradlew test

# Launch legacy Swing Open-IG (regression check that existing entry point stays intact)
./gradlew run

# Launch the modernized libGDX UI shell vertical slice
./gradlew runModern
```

## End-to-End Validation Scenarios

### 1. Vertical Slice Entry, Widescreen Scaling & HUD Navigation (`User Story 1`)
1. Run `./gradlew runModern` and trigger the minimal start/load entry into the live Starmap slice.
2. Resize the window across compact (`1024x640`), standard (`1920x1080`), and ultrawide (`2560x1080` / DPI-scaled) sizes, and toggle Windowed ↔ Borderless ↔ Fullscreen.
   - **Expected**: Edge-anchored top/bottom HUD bars stay crisp and unclipped; aspect-locked framing helper centers cleanly; shrinking below `1024x640` clamps cleanly.
3. Toggle `PAUSE`, `1x`, `2x`, `4x` speeds from the HUD.
   - **Expected**: Game clock and treasury/date readouts pause or advance immediately while UI interactions remain instant.
4. Open the Screen Navigation Menu (`M`) and click an unmigrated screen (e.g., Colony or Research).
   - **Expected**: Clear placeholder view opens and returns cleanly to the live Starmap without losing simulation state.

### 2. Notifications, Mission Objectives & Tooltips (`User Story 2`)
1. Advance simulation time until an event notification triggers (or raise a test notification).
2. Open the Notifications drawer (`N`) and Objectives drawer (`O`).
   - **Expected**: Timestamped alerts and active objectives show both icons and text labels (colorblind-safe), and clicking `ESC` closes the topmost drawer cleanly.
3. Hover or keyboard-focus HUD buttons and status icons.
   - **Expected**: Contextual tooltips appear within viewport bounds without covering adjacent critical readouts.

### 3. Settings, Accessibility, Localization & Persistence (`User Story 3`)
1. Open Settings (`F10`), adjust UI Scale (`125%`), toggle High-Legibility Font and Subtitles, adjust music/effect volumes, rebind a hotkey (e.g., `TOGGLE_OBJECTIVES`), and switch language (e.g., `en` → `hu` → `en`).
   - **Expected**: Live UI scale, audio output, labels, and rebound hotkey take effect immediately.
2. Restart `./gradlew runModern`.
   - **Expected**: All preferences persist accurately in `open-ig-config.xml` / keybinding config; invalid/missing translation keys fall back cleanly without crashing.
