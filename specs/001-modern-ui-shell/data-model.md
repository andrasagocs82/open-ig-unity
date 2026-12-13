# Data Model: Modern UI Shell, HUD & Core Boundary (`001-modern-ui-shell`)

**Date**: 2026-12-13 | **Spec**: [spec.md](file:///home/andrasagocs/Projects/open-ig/specs/001-modern-ui-shell/spec.md)

## 1. Entities & Relationships

```text
UISessionState 1 ──── 1 SimulationHost (wraps World, Simulator, Profile)
      │
      ├── 1 UserPreferences (backed by Configuration + keymap)
      ├── 1 ViewportProfile (derived from window/display + UserPreferences)
      ├── * NotificationEntry (projected from Player.messageHistory & live events)
      └── * MissionObjectiveView (projected from World/Campaign objectives)
```

---

### 1.1 `UISessionState`
Represents the active presentation session bound to a single headless `SimulationHost` instance.

| Field | Type | Validation / Rules |
|---|---|---|
| `sessionId` | String | Non-empty identifier for active session lifecycle |
| `activePrimaryScreen` | `Screens` | Must be a valid `hu.openig.model.Screens` enum entry (live slice or placeholder) |
| `activeModal` | `ModalKind` (`NONE`, `SETTINGS`, `NOTIFICATIONS`, `OBJECTIVES`, `SCREEN_MENU`, `EXIT_CONFIRM`) | At most one modal/drawer active at a time (`ESC` dismisses top modal) |
| `simulationStatus` | `SimulationStatus` (`UNLOADED`, `LOADING`, `RUNNING`, `PAUSED`, `ERROR`) | Driven by `SimulationHost`; UI must reflect `PAUSED` or `LOADING` without freezing input |
| `simulationSpeed` | `SimulationSpeed` (`NORMAL`, `FAST`, `ULTRA_FAST`) | Synchronized bidirectionally with `World.params().speed()` |
| `activeLanguage` | String | Language code (e.g., `en`, `hu`, `de`, `fr`, `ru`, `es`); falls back to `en` on missing keys |

**State Transitions**:
- `UNLOADED` → `LOADING` (minimal start/load invoked) → `RUNNING` or `PAUSED`.
- `RUNNING` ↔ `PAUSED` (HUD pause toggle, space/hotkey, or modal pause).
- Any error during load/tick transitions to `ERROR` with user-visible recovery notice (retry or return to minimal launcher).

---

### 1.2 `UserPreferences`
Persistent player configuration mapped onto Open-IG's `Configuration` (`open-ig-config.xml`) plus new accessibility and keybinding fields.

| Field | Domain / Range | Default | Mapping / Notes |
|---|---|---|---|
| `displayMode` | `WINDOWED`, `BORDERLESS`, `FULLSCREEN` | `WINDOWED` | Extends `Configuration.fullScreen` / `maximized` |
| `windowBounds` | `(left, top, width, height)` | OS centered, `>= 1024x640` | Clamped to minimum usable viewport (`FR-001` / Edge Case) |
| `uiScalePercent` | `75`..`200` (step `5` or `10`) | `100` | Maps to `Configuration.uiScale` |
| `useHighLegibilityFont` | Boolean | `false` | Maps to `Configuration.useStandardFonts` (scalable FreeType UI font) |
| `colorblindSafeIndicators` | Boolean | `true` | Ensures alerts/status icons pair shape/text labels with color (`FR-007`) |
| `subtitlesEnabled` | Boolean | `true` | Maps to `Configuration.subtitles` |
| `showTooltips` | Boolean | `true` | Maps to `Configuration.showTooltips` |
| `musicVolume` / `muteMusic` | `0..100` / Boolean | `100` / `false` | Maps to `Configuration.musicVolume` / `muteMusic` |
| `effectVolume` / `muteEffect` | `0..100` / Boolean | `100` / `false` | Maps to `Configuration.effectVolume` / `muteEffect` |
| `voiceVolume` / `muteVoice` | `0..100` / Boolean | `100` / `false` | Maps to `Configuration.videoVolume` / `muteVideo` |
| `language` | Supported Open-IG code | `en` (or existing config) | Maps to `Configuration.language` |
| `classicControls` / `swapMouseButtons` | Boolean / Boolean | `false` / `false` | Maps directly to `Configuration` |
| `keyBindings` | Map<`InputAction`, `KeyStroke`> | Standard defaults | Stored without conflicting duplicate bindings per context |

**Validation Rules**:
- Volume values clamp to `[0, 100]`.
- `uiScalePercent` clamps to `[75, 200]`.
- Duplicate `KeyStroke` bindings within the same input context (`GLOBAL` or `SCREEN`) are rejected with a clear rebind prompt or explicit swap confirmation.

---

### 1.3 `ViewportProfile`
Computed layout geometry derived from window pixel dimensions, monitor DPI scale, `UserPreferences.uiScalePercent`, and active screen's `LayoutPolicy`.

| Field | Type | Validation / Rules |
|---|---|---|
| `physicalWidth` / `physicalHeight` | Integer (px) | Must be `>= 1` (minimum logical window `1024x640`) |
| `dpiScale` | Float (`>= 1.0`) | Read from OS/window backend on creation and monitor move |
| `effectiveUiScale` | Float | `dpiScale * (uiScalePercent / 100.0)` |
| `layoutPolicy` | `HYBRID_WIDESCREEN` or `ASPECT_LOCKED_4_3` | `HYBRID_WIDESCREEN` for HUD/maps/menus; `ASPECT_LOCKED_4_3` for fixed FMV/walkable rooms |
| `hudSafeInsets` | `(top, bottom, left, right)` | Reserved heights/widths for edge-anchored top/bottom HUD bars |

---

### 1.4 `NotificationEntry`
Immutable UI view projection of an Open-IG gameplay event or `hu.openig.model.Message`.

| Field | Type | Notes |
|---|---|---|
| `id` | String | Unique entry key |
| `gametimeText` | String | Formatted simulation timestamp (`yyyy-MM-dd HH:mm` GMT matching `NotificationHistory`) |
| `severity` | `INFO`, `WARNING`, `ALERT`, `CRITICAL` | Paired with distinct icon + label for colorblind safety (`FR-007`) |
| `text` | String | Localized notification summary |
| `targetScreen` | Optional `Screens` | Target view (e.g., `COLONY`, `RESEARCH`, `STARMAP`) |
| `targetEntityId` | Optional String | Target planet/fleet ID when applicable |
| `read` | Boolean | Tracks unread badge count in status bar |

---

### 1.5 `MissionObjectiveView`
Read-only projection of Open-IG's active campaign objectives (`World` / scripting state) for the Objectives drawer.

| Field | Type | Notes |
|---|---|---|
| `id` | String | Objective identifier |
| `title` | String | Localized objective title |
| `description` | String | Optional detail text |
| `state` | `ACTIVE`, `COMPLETED`, `FAILED` | Paired with icon + status text (not color alone) |
| `isPrimary` | Boolean | Distinguishes primary vs. secondary goals |
| `subObjectives` | List<`MissionObjectiveView`> | Nested progress steps |
