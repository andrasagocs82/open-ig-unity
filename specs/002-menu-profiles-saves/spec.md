# Feature Specification: Main Menu, Player Profiles, Game Setup & Save Management

**Feature Branch**: `002-menu-profiles-saves`

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "Pre-game and session lifecycle screens including main menu, player profiles, campaign and skirmish setup, empire traits and balance customization, load/save management, loading transitions, game over, and credits."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start or Continue a Campaign via Main Menu & Profiles (Priority: P1)

A player opens the game, selects or creates a player profile, and either starts a new story campaign or continues their most recent saved game directly from the main menu.

**Why this priority**: Starting or resuming a game is the primary entry point for every user session; without it, no gameplay can begin.

**Independent Test**: Can be fully tested by launching the application, creating a new profile, starting a new campaign at a chosen difficulty, saving, returning to the main menu, and continuing from that profile.

**Acceptance Scenarios**:

1. **Given** a first-time player launches the game, **When** they create a new player profile, **Then** the profile becomes active and isolates their saves, settings, and unlocked campaign media/achievements from other profiles.
2. **Given** an active profile with an existing campaign save, **When** the player selects Continue from the main menu, **Then** the most recent save loads cleanly and enters active gameplay.
3. **Given** the player selects New Campaign, **When** they choose an available campaign and difficulty level and confirm start, **Then** the game initializes the campaign opening sequence and transitions smoothly through a loading indicator into play.

---

### User Story 2 - Customizable Skirmish, Empire Traits & Balance Setup (Priority: P2)

An experienced player wants a custom sandbox match instead of the scripted campaign. From the setup flow, they configure galaxy parameters, participating factions, empire traits, and custom balance rules before launching a skirmish.

**Why this priority**: Skirmish and custom trait/balance configuration are major replayability pillars already supported by Open-IG's simulation.

**Independent Test**: Can be tested by navigating to Skirmish setup, adjusting galaxy size, faction lineup, empire traits, and custom balance modifiers, starting the match, and verifying the active session reflects those chosen parameters.

**Acceptance Scenarios**:

1. **Given** the player opens Skirmish setup, **When** they select galaxy size, starting resources, victory conditions, and opponent factions, **Then** the preview summary reflects the chosen configuration and prevents invalid/empty faction setups.
2. **Given** the player opens Traits or Custom Balance configuration during setup, **When** they assign positive/negative empire traits or adjust balance modifiers, **Then** point/constraint rules are clearly communicated and applied when the match starts.

---

### User Story 3 - Save, Load, Auto-Save & Session End Flows (Priority: P3)

During or outside active play, a player manages manual save slots, triggers quicksaves, browses autosaves with clear metadata, handles defeat/victory game-over summaries, and views project credits.

**Why this priority**: Reliable save management protects player progress and completes the full session lifecycle from launch through victory or defeat.

**Independent Test**: Can be tested by creating multiple manual saves, triggering an autosave/quicksave, deleting or overwriting an older save with confirmation, loading an earlier slot, and reaching a game-over/credits screen.

**Acceptance Scenarios**:

1. **Given** an active game session, **When** the player opens Save/Load, **Then** existing saves for the active profile display clear metadata (save name, timestamp, game date, campaign/skirmish mode, difficulty) and support saving, overwriting with confirmation, loading, and deleting.
2. **Given** an active game reaches a victory or defeat condition, **When** the session ends, **Then** a clear Game Over summary presents the outcome and allows returning to the main menu or loading a previous save.
3. **Given** the player selects Credits from the main menu, **When** the credits screen opens, **Then** original and modernization contributors and asset acknowledgements are cleanly readable and dismissible.

### Edge Cases

- What happens when a player attempts to load a save created with missing or incompatible campaign definitions? The system warns the player clearly with actionable details rather than crashing or leaving an empty screen.
- What happens when a player attempts to delete a profile or overwrite an existing save slot? The UI requires explicit confirmation before destructive action.
- What happens if no saves exist yet for a newly created profile? The Continue option is clearly disabled or prompts the player to start a new game.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST provide a Main Menu offering Continue, New Campaign, Skirmish, Load Game, Profile selection, Settings, Video/Extras access, Credits, and Exit.
- **FR-002**: System MUST support multiple isolated player profiles, each maintaining its own saves, unlocked media/achievements, and profile-specific state.
- **FR-003**: System MUST provide campaign selection and difficulty configuration for starting scripted campaigns.
- **FR-004**: System MUST provide Skirmish configuration covering galaxy parameters, faction/AI configuration, empire traits selection, and custom balance modifiers consistent with Open-IG's simulation rules.
- **FR-005**: System MUST provide a Save/Load interface supporting manual named saves, quicksaves, and autosaves with searchable/sortable metadata and confirmation prompts before overwriting or deleting.
- **FR-006**: System MUST display responsive loading feedback during world initialization or save restoration.
- **FR-007**: System MUST present clear Game Over (victory/defeat) and Credits screens with smooth return paths to the Main Menu or Save/Load.

### Key Entities

- **Player Profile**: Named user identity owning save files, achievement progress, and unlocked cutscenes.
- **Save Slot**: Persisted snapshot of a campaign or skirmish state including title, save type (manual/quick/auto), timestamp, in-game date, and mode metadata.
- **Match Configuration**: Selected campaign or skirmish settings including difficulty, galaxy layout, participating empires, traits, and balance rules.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A player can launch the game, create a profile, and enter a new campaign or skirmish in under 60 seconds.
- **SC-002**: Players can identify and load a desired save file from a list of 20+ saves within 5 seconds using visible metadata.
- **SC-003**: 100% of destructive actions (deleting a save or profile, overwriting an existing save) require explicit confirmation with zero accidental data loss.
- **SC-004**: Returning from an active session to the Main Menu and loading a different save leaves zero stale state from the prior session.

## Assumptions

- Save file formats remain compatible with Open-IG's authoritative save data model so existing or imported saves remain readable where supported.
- Campaign definitions and skirmish rules come from Open-IG's existing data/campaign modules rather than inventing new game rules.
