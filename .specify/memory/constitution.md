<!--
Sync Impact Report
- Version change: 1.0.0 -> 1.1.0
- Modified principles:
  - None (Core Principles I-V unchanged)
- Modified sections:
  - Technical and Architectural Constraints (updated Presentation Paradigm to in-process Java 2D UI replacement; removed Unity preference and resolved host-language boundary decision)
- Added sections:
  - None
- Removed sections:
  - None
- Follow-up TODOs:
  - None (specific Java 2D framework choice, upstream collaboration, and new UI-code licensing remain deferred to planning and ADRs)
-->
# Open-IG Modernisation Constitution

## Core Principles

### I. Build on Open-IG, Never From Scratch

The project MUST build upon Open-IG's existing game logic, simulation, and data model rather
than rewriting Imperium Galactica from scratch. New development MUST leverage Open-IG as the
authoritative gameplay foundation and focus effort on modernizing the user interface and
presentation layer.

*Rationale*: Reusing Open-IG avoids an unsustainable multi-year rewrite for a solo hobby
project and preserves years of reverse-engineered mechanics and stability.

### II. Gameplay and Aesthetic Fidelity

The modernized interface MUST preserve the core gameplay rules, pacing, and visual and audio
atmosphere of Imperium Galactica as carried forward by Open-IG. Presentation improvements MUST
enhance ergonomics, clarity, and modern display support without silently altering game balance
or simulation behavior.

*Rationale*: The goal is a faithful modernization of a classic real-time 4X strategy experience,
not a reimagined game.

### III. Strict Separation of UI and Game Core

User interface, rendering, and input handling MUST be cleanly decoupled from simulation state,
game rules, and data loading through explicit, well-defined boundaries. Any chosen integration
architecture—whether bridging across processes/languages, porting isolated layers, or replacing
the UI within the existing runtime—MUST enforce this boundary so neither presentation details
nor core logic leak across layers.

*Rationale*: Strict decoupling prevents framework lock-in, contains complexity across language
or process boundaries, and enables incremental replacement without destabilizing game logic.

### IV. Licensing and Asset Isolation (NON-NEGOTIABLE)

Original game assets (including graphics, audio, and full-motion video) MUST remain strictly
separated from newly authored UI source code until redistribution permissions and intellectual
property ownership are explicitly verified. Newly created code MUST honor Open-IG's
open-source license obligations and MUST NOT bundle or relicense third-party assets under
unverified terms.

*Rationale*: Documented asset permissions apply specifically to Open-IG; isolating assets from
new UI code prevents legal ambiguity and keeps the codebase safe for open-source distribution.

### V. Solo-Hobby Simplicity and Incremental Validation

Every architectural, tooling, and workflow decision MUST prioritize low operational overhead,
clarity, and maintainability by a single contributor working with AI assistance. Major technical
commitments—including UI frameworks, cross-language bridges, or fork-versus-upstream
strategies—MUST be proven through a small end-to-end vertical slice before broad rollout.

*Rationale*: A solo hobby project succeeds by constraining complexity, avoiding speculative
abstractions, and validating feasibility empirically before scaling implementation.

## Technical and Architectural Constraints

- **Presentation Paradigm**: The project stays on Open-IG's native runtime and replaces the legacy desktop UI with a modern in-process 2D presentation layer, avoiding cross-language bridges or full simulation rewrites.
- **Version Independence**: This constitution MUST NOT hard-code specific runtime, engine, framework, or package versions; concrete dependency versions belong in build and project manifests rather than governance rules.
- **Cross-Cutting UI Standards**: Modern display scaling, resolution independence, window management, input ergonomics, and accessibility MUST be addressed as shared architectural concerns rather than ad-hoc per-screen workarounds.
- **Deferred Architectural Decisions**: Remaining open questions—including the specific 2D UI framework selection, upstream contribution versus maintaining a standalone fork, and the exact license for newly authored UI code within Open-IG's open-source obligations—MUST be resolved in explicit specification or architecture decision records prior to broad rollout.

## Development Workflow and Quality Gates

- **Codebase Discovery Before Commitment**: Maintainers MUST inspect Open-IG's module
  structure, UI-to-logic coupling, and existing test coverage before committing to an
  integration architecture or effort estimate.
- **Vertical Slice Gate**: Before full-scale UI replacement begins, one representative
  end-to-end vertical slice MUST validate the chosen rendering/input stack, core integration
  mechanism, and asset-loading boundary.
- **Parity and Boundary Verification**: Changes affecting Open-IG interfaces, state exchange, or
  core simulation behavior MUST include automated boundary or regression verification to confirm
  gameplay parity is preserved.
- **AI-Assisted Engineering Discipline**: All AI-generated or AI-assisted changes MUST remain
  modular, readable, and explicitly reviewed by the maintainer against these principles before
  acceptance.

## Governance

- **Supremacy**: This constitution supersedes ad-hoc implementation choices, convenience
  shortcuts, and unverified assumptions across all specifications, plans, and tasks.
- **Amendments**: Amendments MUST document the motivation, affected downstream artifacts, and a
  semantic version bump:
  - `MAJOR`: Backward-incompatible removal or redefinition of core principles or licensing and
    scope boundaries.
  - `MINOR`: Addition of a new principle or section, or material expansion of existing
    governance rules.
  - `PATCH`: Clarifications, wording refinements, or non-semantic edits.
- **Compliance Review**: Every specification, architectural plan, and milestone review MUST
  verify compliance with these principles—specifically UI/core separation, asset and licensing
  isolation, avoidance of from-scratch rewrites, and absence of hard-coded versions or feature
  specifications in governance documents.

**Version**: 1.1.0 | **Ratified**: 2026-12-13 | **Last Amended**: 2026-12-13
