# Feature Specification: Real-Time Ground Combat UI

**Feature Branch**: `008-ground-combat`

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "Real-time planetary ground battle interface on the colony surface including tank/vehicle selection and grouping, movement and target orders, turret/shield/projector status, battle speed controls, and ground battle summary."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Command Ground Forces on the Planetary Surface (Priority: P1)

During a planetary invasion or defense, a player commands tanks, rocket vehicles, and mobile units directly across the colony's surface terrain, selecting individual units or drag-selecting squads, assigning control groups, and issuing movement or attack orders against enemy vehicles and planetary defense structures.

**Why this priority**: Planetary ground invasions are a core differentiator of Imperium Galactica's 4X gameplay and directly determine colony capture or defense.

**Independent Test**: Can be fully tested by initiating a ground assault or defense on a colonized planet, selecting ground vehicles, assigning groups, ordering attacks on enemy units and buildings, and verifying combat plays out to victory or defeat.

**Acceptance Scenarios**:

1. **Given** a ground battle starts on a planet, **When** the tactical surface view activates, **Then** friendly and enemy vehicles, surface buildings, defensive turrets, planetary shields/projectors, and unit health bars render clearly over the colony terrain.
2. **Given** friendly ground units are deployed, **When** the player clicks, box-selects, or uses unit-group shortcuts or the vehicle list panel, **Then** the chosen units highlight with live health and order status.
3. **Given** friendly ground units are selected, **When** the player orders movement across passable terrain or attacks enemy units/turrets/buildings, **Then** pathfinding indicators and combat fire confirm the orders accurately.

---

### User Story 2 - Battle Speed Controls, Defense Awareness & Deployment State (Priority: P2)

A player pauses or adjusts ground battle speed to coordinate maneuvers around impassable terrain and defensive structures, monitors planetary shield and turret status, and issues focus-fire orders against high-priority defenders or invaders.

**Why this priority**: Real-time ground battles involve navigating roads, obstacles, and overlapping turret fire; responsive speed and tactical awareness controls keep combat fair and readable.

**Independent Test**: Can be tested by pausing a ground battle, inspecting turret/building damage and passable paths, issuing coordinated attack orders to multiple squads, and adjusting simulation speed.

**Acceptance Scenarios**:

1. **Given** an active ground battle, **When** the player pauses or alters ground battle speed, **Then** unit movement and firing pause or scale cleanly while unit selection and order assignment remain active.
2. **Given** a defender has active planetary shields, meson/ion projectors, or defensive turrets, **When** the player inspects or targets them, **Then** their operational state and damage progress are clearly visible.

---

### User Story 3 - Ground Battle Resolution & Colony Transition (Priority: P3)

When the invasion succeeds, is repelled, or ends via retreat/destruction, a battle summary reports surviving forces, destroyed vehicles and structures, and colony ownership outcome before returning cleanly to colony management or the starmap.

**Why this priority**: Clear outcome reporting and clean transition back to strategic play complete the invasion loop without losing track of captured or defended planets.

**Independent Test**: Can be tested by concluding a ground battle (attacker victory capturing the colony or defender victory repelling the assault) and verifying summary losses and post-battle colony ownership state.

**Acceptance Scenarios**:

1. **Given** a ground battle ends, **When** the battle summary opens, **Then** surviving units, vehicle/building losses, and conquest/defense outcome match the simulation result.
2. **Given** the player confirms the ground battle summary, **When** returning to strategic play, **Then** colony ownership, surviving planetary garrison, and damaged structures reflect the battle outcome.

### Edge Cases

- What happens when a player orders ground units toward impassable terrain or blocked roads? Units navigate around obstacles per simulation pathfinding or indicate unreachable targets cleanly without getting stuck in invalid UI states.
- What happens when ground combat occurs on a planet the player is actively managing? Construction/economy controls cleanly transition into tactical ground-combat controls and restore afterward (if retained/retaken).
- What happens when units overlap near narrow choke points or buildings? Unit selection panels and health indicators allow picking specific units cleanly without mis-clicking underlying buildings.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST display the planetary ground battle over the colony terrain showing terrain obstacles, roads, buildings, defensive turrets, shields/projectors, projectiles, and friendly/enemy ground vehicles.
- **FR-002**: System MUST support clicking, drag-box selection, vehicle-panel selection, and numbered unit grouping for friendly ground units.
- **FR-003**: System MUST support issuing movement, attack-unit, attack-building/turret, stop, and retreat (where permitted) orders with clear visual feedback.
- **FR-004**: System MUST provide ground battle pause and speed controls allowing command queuing while paused.
- **FR-005**: System MUST clearly display unit health, building/turret integrity, and planetary defense states during combat.
- **FR-006**: System MUST present an accurate post-battle summary and transition seamlessly back to colony or starmap management while preserving Open-IG's ground combat mechanics.

### Key Entities

- **Ground Combat Unit**: Deployed tank or tactical vehicle with surface coordinates, health, weapon range, and active movement/attack order.
- **Planetary Defense Structure**: Defensive turret, shield generator, or projector participating in surface defense with health and operational state.
- **Ground Battle Summary**: Outcome record capturing surviving vehicles, damaged/destroyed buildings, and resulting planet ownership.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Players can select vehicles, assign a tactical group, and direct fire onto a priority turret or enemy squad within 3 interactions.
- **SC-002**: Camera panning/zooming and unit selection across the colony terrain remain responsive with zero coordinate mismatch across all supported UI scales.
- **SC-003**: 100% of surviving vehicles, destroyed buildings, and ownership transitions match Open-IG's planetary state after the battle summary closes.

## Assumptions

- Ground unit pathfinding, weapon line-of-sight/range, turret targeting, and colony capture conditions are executed exclusively by Open-IG's simulation engine.
- Non-combat colony construction and civilian management are specified separately in `004-colony-surface-management`.
