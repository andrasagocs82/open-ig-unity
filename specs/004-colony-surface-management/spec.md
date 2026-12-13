# Feature Specification: Colony Surface & Planetary Management

**Feature Branch**: `004-colony-surface-management`

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "Planetary surface view for colony building construction, upgrades, repair, demolition, road/paving placement, resource and problem monitoring, colonist transfers, colony abandonment, and surface weather visualization."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Inspect Planet Surface & Build/Upgrade Colony Structures (Priority: P1)

A player selects a colony to view its isometric/grid planetary surface, pans and zooms across terrain features, checks housing, energy, food, morale, and workforce metrics, and places new buildings or upgrades, repairs, enables/disables, or demolishes existing structures.

**Why this priority**: Colony development is the economic engine of the game and represents one of the richest, most frequently used screens in Imperium Galactica.

**Independent Test**: Can be fully tested by opening an owned colony, panning/zooming the surface, placing a new building on valid terrain, upgrading and repairing an existing building, toggling building power, demolishing a structure, and observing resource/problem indicators update.

**Acceptance Scenarios**:

1. **Given** a player opens an owned planet, **When** the colony surface renders, **Then** terrain tiles, natural obstacles, roads, existing buildings, construction progress, and active surface weather effects display accurately alongside planetary statistics.
2. **Given** the player selects a building from the unlocked construction catalog, **When** hovering over surface tiles, **Then** valid and invalid placement footprints (including road adjacency or terrain rules) highlight clearly before placement.
3. **Given** an existing building on the colony, **When** the player selects it and triggers Upgrade, Repair, Enable/Disable, or Demolish, **Then** construction/repair status, power consumption, and colony output metrics update according to game rules.

---

### User Story 2 - Roads, Paving, Colony Problems & AI Governor Controls (Priority: P2)

A player maintains colony infrastructure by laying roads or paving over allowable surface features, diagnosing problem indicators (power shortages, food deficits, low morale, unemployment, or missing police/hospital coverage), and optionally toggling AI planetary management rules.

**Why this priority**: Diagnosing colony bottlenecks and using Open-IG's quality-of-life enhancements (paving, problem alerts, auto-build options) keeps large empires manageable.

**Independent Test**: Can be tested on a colony with resource deficits and rough terrain by laying roads/paving, viewing problem tooltips, toggling auto-build/governor mode, and verifying infrastructure rules are respected.

**Acceptance Scenarios**:

1. **Given** a colony has surface tiles eligible for roads or paving, **When** the player uses road or pave tools, **Then** road connections and paved ground render cleanly and update building connectivity.
2. **Given** a colony experiences shortages or morale issues, **When** problem icons appear, **Then** inspecting them reveals exact causes and affected metrics so the player can resolve them.
3. **Given** the player enables or configures colony auto-build/AI management, **When** simulation time advances, **Then** the UI clearly shows automated management status and reflects buildings queued or upgraded by the governor.

---

### User Story 3 - Colonist Transfers & Abandoning Colonies (Priority: P3)

A player transfers colonists between owned planets using transport capability or abandons an unsustainable or unwanted colony through dedicated confirmation flows.

**Why this priority**: Population redistribution and colony abandonment are key strategic actions tied directly to planetary management.

**Independent Test**: Can be tested by initiating a colonist transfer between two owned colonies and initiating (and confirming or canceling) colony abandonment, verifying population and ownership changes match game rules.

**Acceptance Scenarios**:

1. **Given** the player opens the colonist transfer flow for an eligible colony, **When** they choose a destination planet and transfer amount within capacity limits, **Then** source and target population projections update and the transfer order starts.
2. **Given** the player selects Abandon Colony, **When** the confirmation dialog opens, **Then** consequences (loss of buildings, population evacuation/loss rules) are clearly explained and require explicit confirmation before executing.

### Edge Cases

- What happens when the player attempts to build without sufficient credits, energy/worker headroom, or valid terrain? Placement preview clearly shows the blocking reason (cost, terrain, road connection, or building limit) and prevents invalid placement.
- What happens when viewing a foreign or partially scouted planet? Only surface and statistical details permitted by the player's current intelligence level are shown, and construction controls are hidden/disabled.
- What happens when switching rapidly between multiple colonies via next/previous planet controls? Camera position, build-mode cursor state, and resource panels reset cleanly to the newly selected planet without ghost footprints.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST render the planetary surface map (terrain, roads, buildings, animations, damage states, and optional weather effects) with smooth panning and zooming.
- **FR-002**: System MUST display real-time colony statistics including population, housing, energy supply/demand, food, morale, tax/income, radar/shield/orbital defense presence, and problem alerts.
- **FR-003**: System MUST provide building placement previews indicating valid vs. invalid tiles, resource costs, and terrain/road constraints before committing construction.
- **FR-004**: System MUST support building inspection and actions—upgrade, repair, power toggle, demolish, and construction cancellation—matching Open-IG's planetary mechanics.
- **FR-005**: System MUST support road placement, surface paving where allowed by game rules, and planetary auto-build/AI governor controls.
- **FR-006**: System MUST provide dedicated workflows for transferring colonists between colonies and abandoning a colony with explicit confirmation.
- **FR-007**: System MUST allow rapid cycling across owned planets and direct navigation to/from the Galactic Starmap.

### Key Entities

- **Colony Surface Map**: Grid representation of a planet's terrain, obstacles, roads, and placed buildings along with active weather state.
- **Building Instance**: Placed planetary structure with type, level, health/damage, power state, construction progress, and operational efficiency.
- **Colony Summary**: Aggregated metrics for population, morale, housing, energy, food, workers, income, and active problem indicators.
- **Colonist Transfer Order**: Population movement specification linking source colony, destination colony, and headcount.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Players can select a building type, verify tile validity via live footprint preview, and place a building in 2 clicks or fewer once on the planet screen.
- **SC-002**: Every colony resource deficit or morale warning is identifiable with its root cause within 1 hover or click on the colony panel.
- **SC-003**: Switching between any two owned colonies updates all surface tiles and statistics within 0.3 seconds with zero leftover placement previews.
- **SC-004**: 100% of destructive colony actions (demolishing critical structures where prompted, abandoning a colony) require explicit confirmation or clear undo/cancel before execution.

## Assumptions

- Ground combat interactions occurring on a planetary surface are specified separately in `008-ground-combat` to keep colony-building ergonomics and tactical battle controls independently testable, even though both share the planetary surface canvas.
- Terrain tile rules, building footprints, upgrade tiers, and planetary economy formulas remain governed by Open-IG's core mechanics.
