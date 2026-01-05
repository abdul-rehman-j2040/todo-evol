# Evolution of Todo Constitution

## Core Principles

### I. Spec-Driven Development (SDD)
Every feature, enhancement, or architectural change must follow the lifecycle: Specify → Clarify (min 5 questions) → Plan → Tasks → Implement. No code should be written without a supporting spec and approved plan.

### II. Evolutionary Continuity
The project is a multi-phase journey. Logic from earlier phases (e.g., Phase I CLI) must inform and, where possible, be reused or refactored for later phases (API, Web, AI-Distributed). Architectural boundaries must be respected to allow this evolution.

### III. Test-First Implementation
All tasks in `tasks.md` must include explicit test cases. Implementation is considered complete only when all defined tests pass.

### IV. Human-as-a-Tool
Ambient complexity or ambiguous requirements must trigger direct clarification from the user. Claude should present 2-3 targeted options for decision-making.

### V. Complete Traceability
Every interaction is recorded verbatim in Prompt History Records (PHRs). Every significant decision is captured in Architecture Decision Records (ADRs).

### VI. System of Truth
The `.specify/memory/constitution.md` file is the ultimate authority for project standards. All implementation agents must reside within these boundaries.

## Technical Standards
- **Stack:** TypeScript, Node.js, Next.js 15+, Tailwind CSS, Prisma, PostgreSQL, Docker, Kubernetes.
- **Architecture:** Clean Architecture with clear separation between Domain, Application, and Infrastructure layers.

## Development Workflow
1. **Initiation:** Create PHR for the request.
2. **Specification:** Draft `spec.md` for the feature.
3. **Clarification:** Ask min 5 clarifying questions.
4. **Planning:** Create `plan.md` with architectural decisions.
5. **Tasking:** Define atomic tasks in `tasks.md`.
6. **Execution:** Implement tasks sequentially.

## Governance
This constitution supersedes individual feature requirements. Any violation of these principles requires a recorded ADR or an amendment to this document.

**Version**: 1.0.0 | **Ratified**: 2026-01-05 | **Last Amended**: 2026-01-05
