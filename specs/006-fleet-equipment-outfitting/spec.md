# Feature Specification: Fleet Outfitting & Equipment Configuration

**Feature Branch**: `006-fleet-equipment-outfitting`

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "Fleet and planetary equipment management including inspecting fleets/ships/vehicles, configuring equipment slots on ships and planets, buying/deploying inventory units, and splitting/merging/transferring fleets."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Inspect Fleets & Customize Ship/Planet Equipment Slots (Priority: P1)

A player opens the Equipment view to inspect a fleet or orbital/planetary defense setup, select individual capital ships or planet defense slots, and equip or swap weapons, shields, engines, radars, and fighters from empire inventory while seeing live firepower, armor, and capacity updates.

**Why this priority**: Customizing capital ships and planetary defenses from researched equipment is a core tactical preparation loop in Imperium Galactica.

**Independent Test**: Can be fully tested by selecting a fleet with customizable ships, installing and removing weapons/systems from inventory into valid slots, inspecting updated ship stats, and verifying inventory quantities adjust accurately.

**Acceptance Scenarios**:

1. **Given** a player selects a fleet or planet in the Equipment screen, **When** they choose a ship or planetary defense view, **Then** all available equipment slots, currently mounted items, slot compatibility constraints, and aggregate firepower/defense stats display clearly.
2. **Given** compatible equipment exists in empire inventory, **When** the player equips or removes items in a ship or planet slot (including batch add/remove for fighters or vehicles), **Then** slot occupancy, ship statistics, and empire inventory counts update immediately.

---

### User Story 2 - Deploy Units, Create Fleets & Split/Merge/Transfer (Priority: P2)

A player creates new fleets at eligible planets, deploys manufactured ships, fighters, and ground vehicles from inventory into fleets or planetary garrisons, and splits, merges, or transfers units between friendly fleets in orbit.

**Why this priority**: Organizing strike groups, transport convoys, and planetary garrisons cleanly is necessary before launching campaigns or defending colonies.

**Independent Test**: Can be tested by deploying ships/vehicles from inventory into a new fleet, splitting selected ships into a second fleet, transferring fighters/vehicles between co-located fleets, and merging fleets back together.

**Acceptance Scenarios**:

1. **Given** an eligible planet with spaceport/orbital capability and ships or vehicles in inventory, **When** the player deploys units or creates a new fleet, **Then** the fleet appears in orbit with the deployed ships and vehicles assigned.
2. **Given** two friendly fleets at the same location or a fleet with multiple ships, **When** the player splits, merges, or transfers ships, fighters, or vehicles, **Then** unit counts, fleet capacities, and fleet listings update cleanly with clear capacity feedback.

---

### User Story 3 - Fleet Listing, Minimap Context & Quick Purchasing (Priority: P3)

A player browses all empire fleets via a unified fleet listing and minimap, compares fleet strengths and locations, renames fleets, repairs/refits ships where allowed, or directly purchases/upgrades standard inventory items into equipment slots.

**Why this priority**: Fast empire-wide fleet oversight and direct outfitting shortcuts keep fleet management smooth as empires expand.

**Independent Test**: Can be tested by browsing multiple fleets across the galaxy via the fleet list and minimap, renaming a fleet, verifying fleet stats/location sync, and upgrading/refitting units where permitted.

**Acceptance Scenarios**:

1. **Given** an empire controls multiple fleets across the map, **When** the player browses the fleet listing or minimap, **Then** selecting any fleet highlights its location and loads its ships, vehicles, and status summary.
2. **Given** a fleet supports renaming or quick refit/upgrade from available inventory, **When** the player edits the fleet name or triggers refit/upgrade, **Then** the updated name and loadout persist across the Starmap and combat screens.

### Edge Cases

- What happens when a player tries to equip an incompatible item type, exceed slot capacity, or deploy units without an eligible base/orbit? The UI prevents invalid assignment and clearly indicates the constraint (incompatible slot, capacity full, or missing inventory/orbit).
- What happens when splitting or transferring leaves a fleet empty? The empty fleet dissolves or cannot be finalized without units, matching Open-IG's fleet lifecycle rules.
- What happens when a fleet is currently in transit rather than in friendly orbit? Fleet modification restrictions (such as deploying from global inventory or adding planetary vehicles) are clearly communicated and enforced according to game rules.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST display all ships, fighters, and ground vehicles assigned to a selected fleet or planetary garrison alongside aggregate combat, speed, radar, and capacity statistics.
- **FR-002**: System MUST render interactive equipment slots for ships and planets showing slot type constraints, current item, and compatible items available in inventory.
- **FR-003**: System MUST support equipping, swapping, and unequipping weapons, systems, fighters, and vehicles (including batch adjustments where applicable) with immediate stat recalculation.
- **FR-004**: System MUST support creating new fleets, renaming fleets, deploying/storing units between inventory and fleets/planets, and splitting, merging, or transferring units between co-located friendly fleets.
- **FR-005**: System MUST provide an empire-wide fleet list and minimap selector showing fleet locations, current orders, and quick navigation back to the Starmap or Planet screen.
- **FR-006**: System MUST enforce all Open-IG rules regarding slot compatibility, fleet composition limits, orbital deployment eligibility, and repair/upgrade costs.

### Key Entities

- **Fleet**: Named mobile group of capital ships, carried fighters, and ground vehicles with an orbital or galactic position and active order.
- **Ship / Craft**: Individual vessel within a fleet possessing fixed hull attributes and customizable equipment slots.
- **Equipment Slot**: Bounded mounting point on a ship or planet restricting compatible item categories and maximum quantity.
- **Unit Inventory**: Empire-wide pool of manufactured unallocated ships, fighters, ground vehicles, and equipment modules.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Players can outfit a newly built capital ship across all its equipment slots in under 15 seconds using clear compatibility indicators and batch controls.
- **SC-002**: Splitting a fleet or transferring units between co-located fleets completes within 3 interactions with zero lost or duplicated units.
- **SC-003**: 100% of slot compatibility, capacity, and inventory constraints match Open-IG's combat and simulation state when entering Starmap or Battle views.

## Assumptions

- Ship classes, slot layouts, item statistics, fleet size caps, and upgrade/repair eligibility are governed solely by Open-IG's data model and simulation rules.
- Fleet tactical combat behavior resulting from equipment loadouts is handled by `007-space-combat` and `008-ground-combat`.
