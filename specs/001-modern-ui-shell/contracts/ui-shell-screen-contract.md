# Contract: UI Shell, Viewport, Navigation & Preferences

**Feature**: `001-modern-ui-shell` | **Package Target**: `hu.openig.modern.*`

## 1. `ModernScreen` Lifecycle Contract

Every screen hosted by the modernized shell implements a framework-clean screen contract:

- `Screens screenId()` — Corresponding `hu.openig.model.Screens` identifier.
- `LayoutPolicy layoutPolicy()` — Returns `HYBRID_WIDESCREEN` (maps, menus, HUD) or `ASPECT_LOCKED_4_3` (fixed FMV/walkable scenes).
- `void onEnter(SimulationHost host, ScreenContext context)` — Binds to current simulation readouts without mutating simulation rules.
- `void onResize(ViewportProfile viewport)` — Recomputes edge-anchored bounds and minimum-viewport clamping (`>= 1024x640` logical bounds).
- `void onUpdate(double deltaSeconds)` — Polls/updates view projections smoothly at frame rate.
- `void onExit()` — Detaches listeners cleanly; zero stale state left on screen switch.

### Placeholder Screen Contract (`002`–`010` Pending Migration)
- Unimplemented `Screens` values selected from the `ScreenMenu` open a standardized `PlaceholderScreen` displaying:
  - Screen title (localized via `Labels` with fallback),
  - Feature reference (e.g., `"Planned in 004-colony-surface-management"`),
  - Immediate one-click / `ESC` return to the live vertical-slice screen (`STARMAP`), keeping the persistent HUD live.

## 2. Persistent HUD & Overlay Contract

- **Top Status Bar**: Displays treasury credits, current game date/time, unread notification badge, and quick-menu trigger; anchored to top edge across all strategic screens.
- **Bottom Control Bar**: Displays simulation speed selector (`PAUSE`, `1x`, `2x`, `4x`), active alerts strip, quick objectives toggle, and settings trigger; anchored to bottom edge.
- **Overlay Stack Rules**:
  - `ScreenMenu`, `NotificationHistoryDrawer`, `ObjectivesDrawer`, and `SettingsDialog` render above the active screen inside `hudSafeInsets`.
  - Opening any modal/drawer keeps keyboard focus trapped within the active modal (`Tab` / `Shift+Tab` / arrow keys) and closes on `ESC`.
  - Notification & objective items render both an icon/badge and text label when `colorblindSafeIndicators` is enabled.

## 3. Remappable Input Actions (`InputAction`)

| Action ID | Default Key | Scope | Description |
|---|---|---|---|
| `PAUSE_TOGGLE` | `Space` / `P` | Strategic | Pause or resume simulation |
| `SPEED_1` / `SPEED_2` / `SPEED_3` | `1` / `2` / `3` | Strategic | Set simulation speed |
| `TOGGLE_SCREEN_MENU` | `M` | Global | Open/close screen navigation menu |
| `TOGGLE_OBJECTIVES` | `O` | Strategic | Open/close mission objectives drawer |
| `TOGGLE_NOTIFICATIONS` | `N` | Strategic | Open/close notification history drawer |
| `OPEN_SETTINGS` | `F10` | Global | Open/close settings dialog |
| `MUTE_AUDIO` | `Ctrl+M` | Global | Toggle master audio mute |
| `DISMISS_MODAL` | `Escape` | Modal | Close topmost modal/overlay |

## 4. Tooltip & Localization Fallback Contract

- Tooltips appear after hover or keyboard focus delay when `UserPreferences.showTooltips` is `true`, clamping strictly inside viewport bounds so adjacent HUD elements are never obscured.
- `LabelResolver.get(key)`:
  1. Look up `key` in active `UserPreferences.language`.
  2. If missing, fall back to English (`en`).
  3. If still missing, return `[key]` safely without throwing or breaking layout.
