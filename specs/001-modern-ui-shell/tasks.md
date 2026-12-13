---

description: "Actionable, dependency-ordered task list for implementing 001-modern-ui-shell"
---

# Tasks: Modern UI Shell, HUD & Core Boundary

**Input**: Design documents from `specs/001-modern-ui-shell/`
**Prerequisites**: [plan.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/plan.md), [spec.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/spec.md), [research.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/research.md), [data-model.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/data-model.md), [simulation-host-contract.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/contracts/simulation-host-contract.md), [ui-shell-screen-contract.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/contracts/ui-shell-screen-contract.md)

**Tests**: Headless JUnit 5 unit and contract tests are included per [plan.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/plan.md) and the Constitution's Parity and Boundary Verification gate.

**Organization**: Tasks are grouped by user story (`US1`, `US2`, `US3`) so each story can be implemented and validated independently after the foundational core-decoupling phase.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story mapping (`[US1]`, `[US2]`, `[US3]`) — omitted for Setup, Foundational, and Polish phases
- Exact repository-relative file paths are included in every task

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Configure Gradle dependencies, source sets, and static analysis for the new headless host, libGDX UI shell, and JUnit 5 test suite while preserving the legacy Swing build.

- [ ] T001 Configure libGDX LWJGL3 desktop backend, `gdx-freetype`, JUnit 5 `test` source set, `checkstyle` plugin wiring, and `runModern` task (keeping existing `run` task intact) in `build.gradle`
- [ ] T002 [P] Create source and test directory layout under `src/hu/openig/host/`, `src/hu/openig/modern/`, and `test/hu/openig/`
- [ ] T003 [P] Verify and update static check rules in `checkstyle.xml` so `./gradlew check` validates `src/hu/openig/host/`, `src/hu/openig/modern/`, and `test/hu/openig/` cleanly without breaking legacy exclusions

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Extract a Swing-free headless simulation host and asset/localization boundary so the libGDX shell and tests never depend on Swing/AWT rendering.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T004 Create UI-toolkit-agnostic `MainThreadDispatcher` interface and synchronous test implementation in `src/hu/openig/core/MainThreadDispatcher.java` per `contracts/simulation-host-contract.md`
- [ ] T005 [P] Extract the 6 RGB text color constants into `src/hu/openig/core/GameColors.java` and replace the `hu.openig.render.TextRenderer` import in `src/hu/openig/model/World.java`
- [ ] T006 [P] Replace direct `javax.swing.SwingUtilities.invokeLater` calls with `MainThreadDispatcher` injection in `src/hu/openig/model/Profile.java` and `src/hu/openig/mechanics/Allocator.java`
- [ ] T007 Implement Swing/AWT-free `AssetLocator` resolving isolated `data/`, `images/`, `audio/`, and `dlc/` raw streams/paths (plus graceful missing-asset fallback handles/warnings without calling AWT `GraphicsEnvironment`) in `src/hu/openig/host/AssetLocator.java` per `contracts/simulation-host-contract.md`
- [ ] T008 Implement Swing-free `SimulationHost`, `SimulationListener`, and `WorldSnapshot` (owning `World`, `Simulator.compute`, `Radar.compute`, `Allocator.compute`, AI pool, and save/load using headless `AssetLocator` / world XML loading) in `src/hu/openig/host/SimulationHost.java` and `src/hu/openig/host/WorldSnapshot.java`
- [ ] T009 [P] Implement `LabelResolver` with fallback chain (`activeLanguage` to `en` to `[key]`) in `src/hu/openig/modern/i18n/LabelResolver.java` per `contracts/ui-shell-screen-contract.md`
- [ ] T010 [P] Write headless JUnit 5 boundary tests for `SimulationHost` tick/pause/speed parity, `MainThreadDispatcher`, `AssetLocator` missing-asset fallback, and `LabelResolver` fallback in `test/hu/openig/host/SimulationHostTest.java`, `test/hu/openig/host/AssetLocatorTest.java`, and `test/hu/openig/modern/i18n/LabelResolverTest.java`

**Checkpoint**: Headless simulation core and asset/localization boundaries compile and pass JUnit 5 tests without Swing; user story implementation can begin.

---

## Phase 3: User Story 1 - Resolution-Independent Windowing & Persistent HUD (Priority: P1) 🎯 MVP

**Goal**: Deliver the end-to-end vertical slice: minimal session start/load into one live strategic Starmap view framed by a resolution-independent hybrid HUD (edge-anchored status bar, speed/pause controls, screen-switcher menu, and placeholders for unbuilt screens `002`–`010`).

**Independent Test**: Run `./gradlew runModern`, start/load a default session into the live Starmap, resize across `1024x640` to 4K/ultrawide and toggle Windowed/Borderless/Fullscreen, toggle `PAUSE`/`1x`/`2x`/`4x`, and open unbuilt screen placeholders via the navigation menu without losing simulation state.

### Tests for User Story 1

- [ ] T011 [P] [US1] Write JUnit 5 tests validating `ViewportProfile.physicalWidth`, `ViewportProfile.physicalHeight`, `ViewportProfile.dpiScale`, `ViewportProfile.effectiveUiScale`, `ViewportProfile.layoutPolicy`, and `ViewportProfile.hudSafeInsets` (`specs/001-modern-ui-shell/data-model.md`) in `test/hu/openig/modern/ui/ViewportManagerTest.java`
- [ ] T012 [P] [US1] Write JUnit 5 state-transition tests validating `UISessionState.sessionId`, `UISessionState.activePrimaryScreen`, `UISessionState.activeModal`, `UISessionState.simulationStatus`, `UISessionState.simulationSpeed`, and `UISessionState.activeLanguage` (`specs/001-modern-ui-shell/data-model.md`) in `test/hu/openig/modern/state/UISessionStateTest.java`

### Implementation for User Story 1

- [ ] T013 [P] [US1] Implement `UISessionState`, `ModalKind`, and `SimulationStatus` enforcing `UISessionState.sessionId`, `UISessionState.activePrimaryScreen`, `UISessionState.activeModal`, `UISessionState.simulationStatus`, `UISessionState.simulationSpeed`, and `UISessionState.activeLanguage` (`specs/001-modern-ui-shell/data-model.md`) in `src/hu/openig/modern/state/UISessionState.java`
- [ ] T014 [P] [US1] Implement `ViewportProfile`, `LayoutPolicy`, and `ViewportManager` enforcing `ViewportProfile.physicalWidth`, `ViewportProfile.physicalHeight`, `ViewportProfile.dpiScale`, `ViewportProfile.effectiveUiScale`, `ViewportProfile.layoutPolicy`, and `ViewportProfile.hudSafeInsets` (`specs/001-modern-ui-shell/data-model.md`) in `src/hu/openig/modern/ui/ViewportManager.java`
- [ ] T015 [P] [US1] Define `ModernScreen` lifecycle interface (`onEnter`, `onResize`, `onUpdate`, `onExit`) in `src/hu/openig/modern/screen/ModernScreen.java` per `contracts/ui-shell-screen-contract.md`
- [ ] T016 [US1] Implement `ModernStartup` and `ModernGameApp` (LWJGL3 window mode switching, DPI resize propagation, FreeType font scaling, simulation stepping, and `ModernScreen` switching) in `src/hu/openig/modern/ModernStartup.java` and `src/hu/openig/modern/ModernGameApp.java`
- [ ] T017 [US1] Implement minimal vertical-slice session launcher screen (start default campaign/skirmish or load latest save, with `LOADING` and `ERROR` recovery states) in `src/hu/openig/modern/screen/SliceEntryScreen.java`
- [ ] T018 [P] [US1] Implement edge-anchored `PersistentHud` (top bar: credits, game date/time, alert badge, screen menu button; bottom bar: `PAUSE`/`1x`/`2x`/`4x` speed controls, objectives/settings buttons) in `src/hu/openig/modern/hud/PersistentHud.java`
- [ ] T019 [P] [US1] Implement `ScreenMenuOverlay` and `PlaceholderScreen` (localized screen name, planned feature ID `002`–`010`, one-click/`ESC` return) in `src/hu/openig/modern/hud/ScreenMenuOverlay.java` and `src/hu/openig/modern/screen/PlaceholderScreen.java`
- [ ] T020 [US1] Implement live vertical-slice `StarmapSliceScreen` (pan/zoom galactic canvas, star/planet/fleet markers, selection summary panel synchronized with `SimulationHost`) in `src/hu/openig/modern/screen/StarmapSliceScreen.java`

**Checkpoint**: User Story 1 vertical slice runs end-to-end as a standalone MVP (`./gradlew runModern`).

---

## Phase 4: User Story 2 - Notifications, Mission Objectives & Tooltips (Priority: P2)

**Goal**: Surface real-time colorblind-safe event alerts, chronological notification history, active campaign objectives, and viewport-clamped contextual tooltips.

**Independent Test**: Trigger gameplay events during the vertical slice, verify non-blocking alert toasts and chronological history entries with icon+label severity badges, inspect active/completed objectives, and verify hover/focus tooltips stay inside viewport bounds.

### Tests for User Story 2

- [ ] T021 [P] [US2] Write JUnit 5 projection tests validating `NotificationEntry.id`, `NotificationEntry.gametimeText`, `NotificationEntry.severity`, `NotificationEntry.text`, `NotificationEntry.targetScreen`, `NotificationEntry.targetEntityId`, `NotificationEntry.read`, and `MissionObjectiveView.id`, `MissionObjectiveView.title`, `MissionObjectiveView.description`, `MissionObjectiveView.state`, `MissionObjectiveView.isPrimary`, `MissionObjectiveView.subObjectives` (`specs/001-modern-ui-shell/data-model.md`) in `test/hu/openig/host/SimulationProjectorTest.java`

### Implementation for User Story 2

- [ ] T022 [P] [US2] Implement `NotificationEntry` and `MissionObjectiveView` projection mappers from `World` / `Player.messageHistory` enforcing all `NotificationEntry.*` and `MissionObjectiveView.*` fields (`specs/001-modern-ui-shell/data-model.md`) in `src/hu/openig/host/SimulationProjector.java`
- [ ] T023 [P] [US2] Implement non-blocking alert toast strip and `NotificationDrawer` (chronological list, colorblind-safe icon+label severity badges, read state, clear action) in `src/hu/openig/modern/hud/NotificationDrawer.java`
- [ ] T024 [P] [US2] Implement `ObjectivesDrawer` displaying primary/secondary objectives, nested sub-objectives, and icon+text completion states in `src/hu/openig/modern/hud/ObjectivesDrawer.java`
- [ ] T025 [US2] Implement `TooltipManager` (hover/focus delay, `showTooltips` toggle, viewport clamping) in `src/hu/openig/modern/hud/TooltipManager.java` and integrate `NotificationDrawer`, `ObjectivesDrawer`, and tooltips into `src/hu/openig/modern/hud/PersistentHud.java` and `src/hu/openig/modern/ModernGameApp.java`

**Checkpoint**: User Stories 1 and 2 work together cleanly and pass independent verification.

---

## Phase 5: User Story 3 - Input Ergonomics, Audio/Display Settings & Language Switching (Priority: P3)

**Goal**: Provide a persistent Settings dialog, audio volume/mute controls, live language switching, accessibility options (UI/font scale, high-legibility font, subtitles, colorblind-safe indicators), keyboard focus traversal, and remappable shortcuts.

**Independent Test**: Open Settings (`F10`), change UI scale, high-legibility font, subtitles, volumes/mutes, language, and a rebound keybinding; verify immediate runtime effect and persistence across application restarts.

### Tests for User Story 3

- [ ] T026 [P] [US3] Write JUnit 5 tests validating `UserPreferences.displayMode`, `UserPreferences.windowBounds`, `UserPreferences.uiScalePercent`, `UserPreferences.useHighLegibilityFont`, `UserPreferences.colorblindSafeIndicators`, `UserPreferences.subtitlesEnabled`, `UserPreferences.showTooltips`, `UserPreferences.musicVolume`, `UserPreferences.muteMusic`, `UserPreferences.effectVolume`, `UserPreferences.muteEffect`, `UserPreferences.voiceVolume`, `UserPreferences.muteVoice`, `UserPreferences.language`, `UserPreferences.classicControls`, `UserPreferences.swapMouseButtons`, and `UserPreferences.keyBindings` (`specs/001-modern-ui-shell/data-model.md`) clamping, conflict rejection, and persistence in `test/hu/openig/modern/state/UserPreferencesStoreTest.java`

### Implementation for User Story 3

- [ ] T027 [P] [US3] Implement `UserPreferences` model and `Configuration` persistence store (`open-ig-config.xml` + keymap file) enforcing all `UserPreferences.*` bounds and uniqueness rules (`specs/001-modern-ui-shell/data-model.md`) in `src/hu/openig/modern/state/UserPreferencesStore.java`
- [ ] T028 [P] [US3] Implement `InputAction` registry, modal keyboard focus traversal (`Tab`/`Shift+Tab`/arrows/`ESC`), mouse-button behavior (`classicControls`, `swapMouseButtons`), and remappable `InputRouter` in `src/hu/openig/modern/input/InputRouter.java` per `contracts/ui-shell-screen-contract.md`
- [ ] T029 [P] [US3] Implement `AudioController` wrapping Open-IG's `Sounds` and `Music` for live music/effect/voice volume and mute controls in `src/hu/openig/modern/audio/AudioController.java`
- [ ] T030 [US3] Implement `SettingsDialog` (Display mode, UI scale, High-Legibility Font, Colorblind-Safe Indicators, Subtitles, Tooltips, Classic Controls / Swap Mouse Buttons, Audio sliders/mutes, Language selector, Keybinding rebind UI) in `src/hu/openig/modern/hud/SettingsDialog.java` and wire live updates to `ModernGameApp`, `LabelResolver`, `ViewportManager`, `InputRouter`, and `AudioController`

**Checkpoint**: All three user stories (`US1`, `US2`, `US3`) are complete and independently testable.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Verify cross-cutting constitutional compliance, legacy regression safety, and full quickstart validation.

- [ ] T031 [P] Verify legacy Swing application builds and runs cleanly via `./gradlew run` alongside `./gradlew runModern` in `build.gradle`
- [ ] T032 [P] Audit imports and source trees under `src/hu/openig/host/` and `src/hu/openig/modern/` to confirm zero Swing/AWT UI leaks and zero embedded original assets (Constitution Principles III & IV)
- [ ] T033 Run `./gradlew test` and execute all end-to-end scenarios in `specs/001-modern-ui-shell/quickstart.md` (including timing screen-switch latency `< 0.5s` for `SC-002` and verifying 60 FPS frame pacing via a debug frame-time overlay/log)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — starts immediately (`T001` before `T002`/`T003` or parallel directory creation).
- **Foundational (Phase 2)**: Depends on Setup (`T001`) — **BLOCKS** all user stories (`T004`–`T010`).
- **User Story 1 (Phase 3 — P1 MVP)**: Depends on Foundational (`Phase 2`) completion.
- **User Story 2 (Phase 4 — P2)**: Depends on Foundational (`Phase 2`) and integrates into `PersistentHud`/`ModernGameApp` from `US1` (`T025`).
- **User Story 3 (Phase 5 — P3)**: Depends on Foundational (`Phase 2`) and integrates into `ModernGameApp`/`ViewportManager`/`PersistentHud` from `US1` (`T030`).
- **Polish (Phase 6)**: Depends on completion of `US1`–`US3`.

### Within Each User Story

- Tests (`T011`–`T012`, `T021`, `T026`) should be written first and verified failing before implementation.
- State models, viewport math, and interfaces before screens/drawers.
- Standalone drawers/controllers before integration into `PersistentHud` / `ModernGameApp`.

### Parallel Opportunities

- **Setup**: `T002` and `T003` run in parallel after `T001`.
- **Foundational**: `T005` (`World`), `T006` (`Profile`/`Allocator`), `T009` (`LabelResolver`), and `T010` (tests) can run in parallel once `T004` (`MainThreadDispatcher`) is defined.
- **US1**: `T011`, `T012`, `T013`, `T014`, `T015` can run in parallel; after `T016`, `T018` and `T019` can run in parallel alongside `T017`/`T020`.
- **US2**: `T021`, `T022`, `T023`, `T024` can all run in parallel before `T025`.
- **US3**: `T026`, `T027`, `T028`, `T029` can all run in parallel before `T030`.

---

## Parallel Example: User Story 1

```bash
# Run US1 unit tests and core UI/state models in parallel:
Task: "T011 [P] [US1] ViewportManagerTest in test/hu/openig/modern/ui/ViewportManagerTest.java"
Task: "T012 [P] [US1] UISessionStateTest in test/hu/openig/modern/state/UISessionStateTest.java"
Task: "T013 [P] [US1] UISessionState in src/hu/openig/modern/state/UISessionState.java"
Task: "T014 [P] [US1] ViewportManager in src/hu/openig/modern/ui/ViewportManager.java"
Task: "T015 [P] [US1] ModernScreen in src/hu/openig/modern/screen/ModernScreen.java"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete **Phase 1: Setup** (`T001`–`T003`)
2. Complete **Phase 2: Foundational** (`T004`–`T010`) — validates headless core extraction
3. Complete **Phase 3: User Story 1** (`T011`–`T020`)
4. **STOP and VALIDATE**: Run `./gradlew test` and `./gradlew runModern` to prove the live Starmap + HUD + hybrid widescreen vertical slice before expanding scope

### Incremental Delivery

1. Setup + Foundational → Headless core verified by JUnit 5
2. Add **US1** → Live widescreen vertical slice MVP
3. Add **US2** → Notifications, Objectives, and Tooltips
4. Add **US3** → Accessible Settings, Remappable Input, Audio, and Localization Persistence
5. Complete **Phase 6: Polish** → Full `quickstart.md` validation & constitutional audit before planning `002`–`010`
