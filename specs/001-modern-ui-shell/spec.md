# Feature Specification: Modern UI Shell, HUD & Core Boundary

**Feature Branch**: `001-modern-ui-shell`

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "Modernized display shell, resolution-independent HUD, input ergonomics, localization/settings controls, and vertical-slice integration with the Open-IG simulation lifecycle."

## Clarifications

### Session 2026-12-13

- Q: Which target platforms must the modernized UI shell support for the initial release? → A: Linux and Windows desktops (macOS best-effort).
- Q: How should the modernized UI adapt original 4:3 game layouts to modern 16:9 and ultrawide displays? → A: Hybrid layout: widescreen edge-anchored HUD for maps and menus, with aspect-locked framing for fixed-ratio FMV and painted rooms.
- Q: Which input methods must the modernized UI shell support in v1? → A: Mouse and keyboard hotkeys primary, plus keyboard focus navigation in menus and dialogs.
- Q: Which accessibility capabilities must be included in v1 of the modernized UI shell? → A: UI/font scaling, high-legibility font option, subtitles, colorblind-safe status indicators (icons/labels alongside color), and remappable keyboard shortcuts.
- Q: What minimal end-to-end flow defines completion for this `001-modern-ui-shell` vertical slice? → A: Minimal start/load entry into one live simulation screen with persistent HUD, speed/pause, alerts, settings, and switcher links.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Resolution-Independent Windowing & Persistent HUD (Priority: P1)

A player launches the modernized game on a modern widescreen or high-DPI desktop display and immediately interacts with a crisp, properly scaled interface without distortion, clipped controls, or unreadable tiny text. During active gameplay, a persistent status bar and screen-switcher menu keep empire resources, simulation speed controls, date/time, and navigation across game screens visible and responsive.

**Why this priority**: Every playable screen depends on scalable display presentation, persistent status visibility, and screen navigation; this forms the mandatory end-to-end vertical slice validating the modernized UI against the underlying simulation.

**Independent Test**: Can be fully tested via a minimal start/load entry into a single live strategic screen (such as the Starmap), resizing the game window across multiple aspect ratios and DPI scales, toggling fullscreen/windowed modes, exercising the screen navigation menu (including clear placeholder states for unbuilt screens), and verifying simulation speed controls, alerts, settings, and resource readouts update smoothly.

**Acceptance Scenarios**:

1. **Given** a player opens the game on a high-resolution or widescreen monitor, **When** the window renders or is resized across supported window/fullscreen modes, **Then** strategic maps and menus adapt cleanly with edge-anchored HUD panels while fixed-ratio FMV and painted scenes preserve aspect ratio without stretching, overlapping, or clipping.
2. **Given** an active game session entered via minimal start/load flow, **When** the player opens the screen navigation menu or uses screen shortcuts, **Then** the player can switch cleanly between the live vertical-slice view, settings/overlays, and clear placeholder indicators for downstream unbuilt screens while the persistent status bar continues reflecting current credits, time, and empire status.
3. **Given** an active game session, **When** the player pauses or changes simulation speed from the HUD, **Then** the underlying game clock pauses or advances at the selected rate while UI responsiveness remains uninterrupted.

---

### User Story 2 - Notifications, Mission Objectives & Tooltips (Priority: P2)

While managing their empire, a player receives timely alerts about colony problems, completed research, diplomatic messages, and combat events without losing track of earlier notifications. The player can inspect active mission objectives, review notification history, and hover or focus on unfamiliar controls to see clear contextual tooltips.

**Why this priority**: Real-time 4X gameplay generates concurrent events; players need clear situational awareness and discoverable controls to play comfortably without consulting external manuals.

**Independent Test**: Can be tested by triggering game events (such as a building completion, colony problem, or mission update), viewing the notification toast and history log, opening the objectives panel, and hovering over HUD buttons to confirm accurate tooltips appear.

**Acceptance Scenarios**:

1. **Given** one or more simulation events occur during play, **When** alerts are raised, **Then** non-blocking notifications appear with clear status indicators and remain accessible in a chronological notification history panel.
2. **Given** an active campaign with mission goals, **When** the player opens the objectives view, **Then** current primary and secondary objectives and their completion states are displayed accurately.
3. **Given** the player hovers over or focuses on a HUD control or status icon, **When** the tooltip delay elapses, **Then** a concise contextual tooltip explains the control or problem indicator without obstructing adjacent critical readouts.

---

### User Story 3 - Input Ergonomics, Audio/Display Settings & Language Switching (Priority: P3)

A player customizes mouse behavior, keyboard shortcuts, audio volume/mute settings, visual readability options, and interface language from an accessible settings menu so the game fits their hardware and accessibility preferences.

**Why this priority**: Modern UI standards require configurable controls, audio balance, and localization support so diverse players and desktop setups can play comfortably.

**Independent Test**: Can be tested by opening the settings dialog, adjusting audio volume, toggling tooltips/subtitles, rebinding or inspecting key controls, switching interface language, and confirming preferences persist across restarts.

**Acceptance Scenarios**:

1. **Given** the player opens the settings menu, **When** they adjust music/effect/speech volumes or mute controls, **Then** audio output updates immediately and persists across sessions.
2. **Given** a supported language pack is available, **When** the player selects a different interface language, **Then** HUD labels, tooltips, and system text update to the selected language.
3. **Given** a player relies on keyboard shortcuts, focus navigation in menus/dialogs, or pointer scroll/drag interactions, **When** they use standard navigation keys, tab/arrow focus, or mouse actions, **Then** shortcuts, focus highlights, and pointer gestures respond consistently across screens.

### Edge Cases

- What happens when the user drags the window across monitors with different DPI scaling factors or shrinks the window below a comfortable minimum size? The UI enforces a minimum usable viewport size or gracefully switches to compact layout rules so controls remain clickable.
- How does the system behave if the underlying game simulation stalls, pauses, or restarts during a screen transition? The UI shell surfaces a clear busy/paused state without freezing input or corrupting active screen state.
- What happens if an asset or localized text entry is missing in the selected language? The shell falls back to the default language string and preserves layout integrity without crashing.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST render the user interface with resolution-independent scaling across windowed, borderless, and fullscreen display modes on Linux and Windows desktops (with macOS best-effort), using a hybrid layout: widescreen edge-anchored HUD for maps and menus, and aspect-locked framing for fixed-ratio FMV and painted room scenes.
- **FR-002**: System MUST provide a persistent status bar displaying essential empire state (treasury, game date/time, simulation speed controls, and active alerts) across strategic gameplay screens.
- **FR-003**: System MUST provide a unified screen navigation menu and keyboard shortcuts to move between unlocked gameplay views without losing simulation state, with mouse-and-keyboard hotkeys primary plus keyboard focus navigation across menus and dialogs. For the `001-modern-ui-shell` vertical slice, the shell MUST support minimal start/load entry into one live simulation view alongside clear placeholder destinations for screens owned by subsequent features.
- **FR-004**: System MUST maintain a strict boundary between presentation state and core game simulation state so UI layout changes never alter underlying game rules or progression.
- **FR-005**: System MUST surface real-time event notifications, a reviewable notification history, and an active mission objectives display synchronized with simulation events.
- **FR-006**: System MUST provide contextual tooltips for HUD controls, resource readouts, and planet/empire problem icons, with a setting to enable or disable them.
- **FR-007**: System MUST allow players to configure display, mouse, accessibility (UI/font scaling, high-legibility font option, subtitles, colorblind-safe status indicators pairing icons or labels with color, and remappable keyboard shortcuts), audio (music, effects, voice volume and mute), and language preferences, persisting settings between sessions.
- **FR-008**: System MUST ensure original game assets referenced by the shell remain logically separated from newly authored UI definitions in accordance with project licensing isolation rules.

### Key Entities

- **UI Session**: Represents the active presentation state, current screen selection, viewport dimensions, and active modal/overlay stack bound to a single simulation instance.
- **User Preferences**: Persistent player configuration covering display mode, UI scale, audio levels, subtitle visibility, input options, and selected language.
- **Notification Entry**: Timestamped gameplay alert containing severity/category, summary text, and optional navigation target (e.g., affected planet or screen).
- **Mission Objective**: Active or completed campaign goal with status, title, and progress/sub-objectives.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Players can resize the game window across common desktop resolutions (from compact laptop screens to 4K widescreen displays) with 100% of HUD buttons remaining legible and clickable without overlap.
- **SC-002**: Switching between primary gameplay screens completes in under 0.5 seconds with zero dropped simulation ticks or visual flicker.
- **SC-003**: Players can pause, resume, adjust game speed, mute audio, and inspect active objectives within 2 interactions from any strategic screen.
- **SC-004**: 100% of user preference changes (display mode, volume, language, tooltips) persist accurately after restarting the application.

## Assumptions

- Linux and Windows desktop operating systems with mouse and keyboard are the primary supported targets for v1, with macOS supported on a best-effort basis; touch, mobile, and console platforms are out of scope unless added in a later feature.
- The modernized shell connects to Open-IG's authoritative simulation state and preserves Open-IG's supported languages and original gameplay mechanics.
- Original audio, visual, and video assets from Open-IG are loaded from an isolated asset location rather than bundled into newly licensed UI code.
- For the `001-modern-ui-shell` vertical slice, full pre-game menu flows (`002-menu-profiles-saves`) and full domain screens (`003`–`010`) remain out of scope beyond minimal session entry and one live simulation screen to prove the core boundary.
