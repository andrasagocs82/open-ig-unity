# Feature Specification: Real-Time Space Combat UI

**Feature Branch**: `007-space-combat`

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "Real-time tactical space battle interface including fleet/unit selection, unit grouping, movement and targeting orders, planetary orbital defenses, battle speed/pause controls, retreat, and space battle summary."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Command Ships & Squadrons in Real-Time Space Combat (Priority: P1)

When an orbital or deep-space engagement begins, a player views the tactical space battlefield, selects individual capital ships, fighter squadrons, or orbital defense structures via click or box-selection, assigns tactical control groups, and issues movement, attack, or hold orders while projectiles, shields, and damage feedback play out in real time.

**Why this priority**: Real-time space combat is one of the defining gameplay pillars of Imperium Galactica and requires responsive selection and targeting ergonomics.

**Independent Test**: Can be fully tested by initiating a space battle against an enemy fleet or defended planet, selecting/grouping ships, issuing move and target orders, observing weapon fire and hull/shield updates, and resolving the battle.

**Acceptance Scenarios**:

1. **Given** a space battle engagement begins, **When** the tactical screen loads, **Then** friendly and enemy ships, fighter squadrons, planetary orbital defenses (if present), health/shield bars, and battlefield bounds render clearly.
2. **Given** friendly units are on the battlefield, **When** the player clicks a unit, drags a selection box, or activates a unit group hotkey, **Then** the selected units highlight with clear status details in the selection panel.
3. **Given** one or more friendly units are selected, **When** the player issues move, attack-target, or kamikaze/special orders where supported, **Then** visual order feedback confirms the command and ships maneuver and fire according to Open-IG combat rules.

---

### User Story 2 - Tactical Controls, Battle Speed & Retreat (Priority: P2)

During combat, a player adjusts battle simulation speed or pauses to issue complex orders, toggles tactical overlays (health bars, range/grid indicators), switches between direct ship control and AI/auto-battle assistance if desired, or orders an orderly retreat.

**Why this priority**: Pause-and-command and speed controls make large multi-ship battles approachable and faithful to Open-IG's tactical play.

**Independent Test**: Can be tested mid-battle by pausing, queuing movement and target commands across multiple unit groups, resuming at varying battle speeds, and triggering a fleet retreat.

**Acceptance Scenarios**:

1. **Given** an active space battle, **When** the player pauses or changes battle speed, **Then** ship movement and projectiles pause or scale speed while selection and order-issuing remain responsive.
2. **Given** an unfavorable engagement where retreat is permitted, **When** the player activates Retreat, **Then** friendly ships execute the retreat sequence and exit cleanly to battle resolution without losing state integrity.

---

### User Story 3 - Space Battle Resolution Summary (Priority: P3)

Once all enemy forces are defeated, retreat, or combat ends, the player reviews a clear battle summary detailing surviving forces, losses on each side, and experience/captured outcomes before returning to the strategic map or proceeding to planetary invasion.

**Why this priority**: Players need clear closure and casualty accounting after every engagement to inform their next strategic decision.

**Independent Test**: Can be tested by completing a space battle (victory, defeat, or retreat) and verifying the battle summary displays accurate unit losses and transitions cleanly back to the Starmap or Planet invasion flow.

**Acceptance Scenarios**:

1. **Given** a space battle concludes, **When** the battle finish summary displays, **Then** surviving units, destroyed ships/fighters, and victory/defeat/retreat status accurately reflect the simulation outcome.
2. **Given** the player dismisses the battle summary after clearing orbital defenses, **When** ground invasion is available or returning to Starmap, **Then** the game transitions seamlessly to the next appropriate state.

### Edge Cases

- What happens when dozens of fighter squadrons and projectiles are active simultaneously? Selection controls, selection panel cells, and health indicators remain readable without tanking input responsiveness.
- What happens when a player targets a unit that gets destroyed mid-flight or retreats? Selection and target indicators clear gracefully without orphaned markers or errors.
- What happens when the player loses all controllable units while orbital defenses or retreating ships remain? Controls reflect remaining valid actions until the simulation signals battle completion.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST render the real-time space tactical arena showing friendly/enemy ships, fighter squadrons, orbital stations/guns, projectiles, shield/hull states, and explosion/hit feedback.
- **FR-002**: System MUST support single-unit clicking, drag-box selection, selection panel picking, and numbered unit grouping for friendly combat units.
- **FR-003**: System MUST support issuing movement, attack-target, stop, stance/formation, and retreat commands with clear visual order indicators.
- **FR-004**: System MUST provide battle pause and speed controls that allow issuing commands while paused.
- **FR-005**: System MUST support tactical overlays (such as unit health/shield bars, minimap/overview, and selection stats) and camera panning/zooming across the arena.
- **FR-006**: System MUST present a post-battle summary screen reporting outcome, losses, and next-step transition while preserving Open-IG's exact battle simulation outcomes.

### Key Entities

- **Space Combat Unit**: Active vessel, fighter group, or orbital defense structure with position, orientation, hull/shield integrity, weapons, and current tactical order.
- **Tactical Control Group**: Player-assigned numbered subset of friendly combat units for rapid re-selection.
- **Battle Outcome Summary**: Post-engagement record of victor, participant losses, and strategic follow-up state.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Players can select a group of ships, assign a control group, and issue a focus-fire or maneuver command within 3 seconds even during active combat.
- **SC-002**: Box selection and unit picking register accurately on moving units across all supported display scales with zero missed clicks due to DPI scaling offsets.
- **SC-003**: 100% of unit losses and surviving fleet inventories reported in the battle summary match the fleet state upon returning to the Starmap.

## Assumptions

- Combat physics, weapon ranges, hit probabilities, AI fleet tactics, and orbital defense rules remain governed by Open-IG's battle simulator.
- Automated battle resolution / auto-resolve options, if enabled by Open-IG, continue to defer to Open-IG's simulation logic.
