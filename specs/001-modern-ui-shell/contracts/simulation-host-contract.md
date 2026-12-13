# Contract: Headless Simulation Host & Environment Boundary

**Feature**: `001-modern-ui-shell` | **Package Target**: `hu.openig.core` / `hu.openig.model` / `hu.openig.host`

## Purpose

Defines the Swing-free boundary separating Open-IG's authoritative simulation (`World`, `Simulator`, `Radar`, `Allocator`, `Profile`, `Configuration`, `Labels`) from the presentation shell, enforcing Constitution Principle III (Strict Separation of UI and Game Core).

## 1. `MainThreadDispatcher` (Replaces Direct `SwingUtilities.invokeLater` Calls)

- **Location**: `hu.openig.core` (zero Swing/AWT dependencies).
- **Contract**:
  - `void dispatch(Runnable task)` — Schedules a UI-thread callback cleanly on whichever presentation loop is active (libGDX `Gdx.app.postRunnable`, Swing `SwingUtilities.invokeLater`, or synchronous executor in headless unit tests).
- **Required Core Cleanups**:
  - `hu.openig.mechanics.Allocator` accepts a `MainThreadDispatcher` (defaulting to synchronous/injected) instead of calling `javax.swing.SwingUtilities.invokeLater`.
  - `hu.openig.model.Profile` accepts a `MainThreadDispatcher` instead of hard-coding `SwingUtilities`.
  - `hu.openig.model.World` uses core color constants (`hu.openig.core.GameColors` or `TextColors`) instead of importing `hu.openig.render.TextRenderer`.

## 2. `SimulationHost` Interface (Replaces `CommonResources` Simulation Ownership)

### Lifecycle & World Access
- `void startNewSession(String campaignOrSkirmishId, Difficulty difficulty)` — Initializes a fresh `World` via Open-IG's world loader and AI factory without touching UI widgets.
- `void loadSession(String saveNameOrNull)` — Loads the named save (or latest save for the active profile) and fires `SessionStateChanged`.
- `void saveSession(String name, SaveMode mode)` — Persists `World` asynchronously/safely matching Open-IG save formats.
- `void shutdown()` — Cleanly stops simulation ticks and AI thread pools.
- `WorldSnapshot currentWorld()` — Exposes read-only empire/status projections (credits, date/time, speed, active planet/fleet summary, notifications, objectives) and controlled `World` reference for vertical-slice rendering.

### Time & Simulation Control
- `void setPaused(boolean paused)`
- `void setSpeed(SimulationSpeed speed)` (`NORMAL`, `FAST`, `ULTRA_FAST`)
- `void stepIfDue(double deltaSeconds)` — Advances `Simulator.compute(world)`, `Radar.compute(world)`, and `Allocator.compute(world, pool)` deterministically when elapsed time meets current speed delay, decoupled from Swing `Timer`.

### Event Stream (`SimulationListener`)
- `onStatusChanged(SimulationStatus status)`
- `onNotificationRaised(NotificationEntry entry)`
- `onObjectivesUpdated(List<MissionObjectiveView> objectives)`
- `onScreenTransitionRequested(Screens targetScreen)` (e.g., battle trigger or bridge forced message)
- `onLanguageChanged(String languageCode, Labels newLabels)`

## 3. `AssetLocator` Boundary (Principle IV Isolation)

- New UI shell packages (`hu.openig.modern.*`) resolve game artwork, fonts, and audio exclusively through `AssetLocator` using raw stream/path lookup against Open-IG's isolated `data/`, `images/`, `audio/`, and `dlc/` directories (bypassing `ResourceLocator`'s `BufferedImage`/`GraphicsEnvironment` AWT path so `hu.openig.host` and `hu.openig.modern` remain Swing/AWT-free and headless-testable).
- Missing asset lookups MUST NOT crash or return unguarded `null`s: `AssetLocator` logs a warning and returns an explicit missing-asset placeholder handle or empty/no-op stream.
- No original Digital Reality assets are copied, embedded, or re-packaged into new UI source trees.
