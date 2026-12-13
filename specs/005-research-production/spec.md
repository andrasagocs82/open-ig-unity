# Feature Specification: Research & Production Management

**Feature Branch**: `005-research-production`

**Created**: 2026-12-13

**Status**: Draft

**Input**: User description: "Technology research and manufacturing management including research tree browsing, lab/funding allocation, production queues, batch +/-10/100 adjustments, and quick research/production overlay panels."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Manage Research Projects & Resource Allocation (Priority: P1)

A player opens the Research view to browse available technologies across categories, inspect prerequisites, lab requirements, costs, and animated item previews, start or switch the active research project, and adjust funding or lab allocation to control completion speed.

**Why this priority**: Unlocking ships, weapons, buildings, and defenses drives long-term strategic progression in Imperium Galactica.

**Independent Test**: Can be fully tested by opening Research, selecting an eligible technology, verifying prerequisite/lab status, adjusting funding, advancing simulation time until completion, and confirming the technology unlocks.

**Acceptance Scenarios**:

1. **Given** an active game with research labs, **When** the player opens Research & Production, **Then** technologies display clear states (unlocked, active, available, prerequisite-locked, or missing labs) grouped by category.
2. **Given** an available technology meets prerequisites, **When** the player starts research and adjusts funding allocation, **Then** estimated completion time and credit drain update immediately and progress advances over simulation time.
3. **Given** a technology is locked by missing prerequisites or insufficient lab types, **When** the player selects it, **Then** the UI clearly shows which prerequisites or lab counts are missing.

---

### User Story 2 - Manage Production Queues & Batch Quantities (Priority: P2)

A player switches to Production to queue ships, fighters, vehicles, orbital structures, or equipment into manufacturing lines, adjust quantities in single or batch increments (+1/-1, +10/-10, +100/-100), prioritize or cancel lines, and monitor inventory counts.

**Why this priority**: Efficiently queuing and adjusting military/infrastructure manufacturing without repetitive clicking is essential in mid-to-late-game campaigns.

**Independent Test**: Can be tested by queuing multiple unlocked items in Production, modifying counts with batch controls, inspecting factory capacity usage and completion times, and letting simulation time build items into inventory.

**Acceptance Scenarios**:

1. **Given** unlocked producible items and available factory capacity, **When** the player adds items to production queues using +1, +10, or +100 controls, **Then** queued counts, material/credit costs, and estimated completion durations update accurately.
2. **Given** active production lines, **When** the player pauses, adjusts priority, or cancels queued items, **Then** factory capacity reallocates immediately and remaining inventory/refunds reflect game rules.

---

### User Story 3 - Quick Research & Quick Production Panels (Priority: P3)

While managing the Starmap or Planets, a player opens compact Quick Research or Quick Production overlays to check progress, start a next research item, or queue urgent units without leaving their current strategic context.

**Why this priority**: Quick panels are a signature Open-IG usability enhancement that dramatically reduce screen-switching overhead during fast-paced play.

**Independent Test**: Can be tested from the Starmap by opening Quick Research and Quick Production overlays, starting or changing a project/queue item, closing the overlays, and verifying the main Research & Production screen reflects the exact same state.

**Acceptance Scenarios**:

1. **Given** the player is on the Starmap or Planet view, **When** they toggle the Quick Research or Quick Production panel, **Then** current progress and actionable controls appear in an unobtrusive overlay.
2. **Given** the player changes an active research project or increments a production queue from a quick panel, **When** they open the full Research & Production screen, **Then** both views remain 100% synchronized.

### Edge Cases

- What happens when the player reduces factory or lab capacity on a planet while research or production is running? Progress speed and insufficiency warnings update gracefully without negative numbers or division-by-zero display glitches.
- What happens when treasury credits run low while research or production is active? The UI reflects paused/slowed progress or budget deficit alerts clearly rather than silently failing.
- What happens when a player attempts to decrement a production count below zero or cancel partially completed items? Counts clamp cleanly at zero and partial-refund/cancellation rules match Open-IG's mechanics.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST present all technology categories and items with clear visual states (completed, active, available, locked) and detailed specifications, costs, prerequisites, and lab requirements.
- **FR-002**: System MUST allow starting, pausing, prioritizing, and adjusting funding for research projects while displaying real-time progress and estimated completion time.
- **FR-003**: System MUST present producible equipment across categories alongside current empire inventory, active queue counts, factory utilization, and estimated build times.
- **FR-004**: System MUST support single and batch quantity adjustments (+1/-1, +10/-10, +100/-100) and queue prioritization/cancellation in production lines.
- **FR-005**: System MUST provide compact Quick Research and Quick Production overlay panels accessible from strategic screens and synchronized in real time with the full screen.
- **FR-006**: System MUST preserve Open-IG's technology tree rules, lab types, factory capacities, and cost/progress calculations without modification.

### Key Entities

- **Technology Item**: Researchable or producible entry with category, prerequisites, required lab/factory types, cost, progress, and unlocked capabilities.
- **Research Project**: Active or paused research state holding completion progress, funding percentage, and active lab supply.
- **Production Line**: Queued manufacturing entry tracking target quantity, remaining units, completion progress, and allocated factory share.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Players can locate any technology, identify missing prerequisites or labs, and start research or production within 3 interactions.
- **SC-002**: Queuing large unit batches (such as 100 fighters or vehicles) takes no more than 2 clicks via batch controls.
- **SC-003**: Quick panel changes synchronize with the full Research & Production screen instantaneously with 0% state discrepancy.

## Assumptions

- Research prerequisites, lab classifications, production cost curves, and unlock rewards are driven entirely by Open-IG's existing simulation and technology definitions.
- Technology preview visuals/animations reuse Open-IG's isolated asset set where available.
