---
description: "Task list template for knowledge-work execution"
---

# Tasks: [PROJECT NAME]

**Input**: Project artifacts from `/specs/[###-project-name]/`

**Prerequisites**: `spec.md` and `plan.md` (required); `research.md`,
`outline.md`, and `validation-guide.md` when the plan calls for them.

## Format: `[ID] [P?] [WS/Q?] Action with output path`

- **[P]**: Safe to run in parallel because it has no dependency on another
  incomplete task and does not modify the same output.
- **[WS/Q]**: Workstream or brief question supported by the task.

Each task must include these detail lines:

- **Supports**: Objective, question, or success criterion
- **Inputs**: Artifact paths and/or prior task IDs
- **Output**: Exact project-relative output path
- **Quality**: Observable completion standard
- **Depends on**: Earlier task IDs, or `none`
- **Protocol**: Only for persistent-research tasks; the applicable
  `speckit.research.*` contract

<!--
  The tasks below are examples only. The __SPECKIT_COMMAND_TASKS__ command MUST
  replace them with project-specific tasks. Do not retain placeholders or
  sample tasks in generated tasks.md.

  When the plan says new research is required, task generation inserts the
  explicit persistent-research tasks before evidence-dependent analysis and
  drafting. When no new research is required, no research tasks are generated.
-->

## Phase 1: Execution Setup

**Purpose**: Prepare the concrete output files and traceability needed for the
deliverable.

- [ ] T001 Create deliverable files from `outline.md` in `deliverables/`
  - Supports: Deliverable production
  - Inputs: `spec.md`, `plan.md`, `outline.md`
  - Output: `deliverables/[artifact]`
  - Quality: Structure and allocated depth match the approved outline
  - Depends on: none

- [ ] T002 Create a question-to-section evidence map in `drafts/evidence-map.md`
  - Supports: All key questions and citation requirements
  - Inputs: `spec.md`, `research.md`
  - Output: `drafts/evidence-map.md`
  - Quality: Every key question maps to findings/evidence or an explicit gap
  - Depends on: none

**Checkpoint**: Output structure and evidence traceability are ready.

---

## Phase 2: Analysis and Synthesis

**Purpose**: Turn the completed research base into the analyses required by the
brief without overstating the evidence.

- [ ] T003 [Q1] Synthesize the evidence for Question 1 in `drafts/q1.md`
  - Supports: Q1
  - Inputs: `research.md`, `drafts/evidence-map.md`
  - Output: `drafts/q1.md`
  - Quality: Distinguishes verified findings, inference, contradiction, and uncertainty
  - Depends on: T002

- [ ] T004 [P] [Q2] Synthesize the evidence for Question 2 in `drafts/q2.md`
  - Supports: Q2
  - Inputs: `research.md`, `drafts/evidence-map.md`
  - Output: `drafts/q2.md`
  - Quality: All material factual claims trace to evidence identifiers
  - Depends on: T002

**Checkpoint**: Every in-scope question has an evidence-bounded answer or a
clearly stated unresolved gap.

---

## Phase 3: Drafting and Assembly

**Purpose**: Produce the requested artifact for its intended audience and use.

- [ ] T005 Draft the final artifact in `deliverables/[artifact]`
  - Supports: Objective and intended use
  - Inputs: `drafts/q1.md`, `drafts/q2.md`, `outline.md`
  - Output: `deliverables/[artifact]`
  - Quality: Meets the brief's format, depth, audience, tone, and citation rules
  - Depends on: T003, T004

- [ ] T006 Integrate conclusions and recommendations in `deliverables/[artifact]`
  - Supports: Decision/use defined in `spec.md`
  - Inputs: T005 output, `research.md`
  - Output: `deliverables/[artifact]`
  - Quality: Recommendations follow from evidence and disclose material uncertainty
  - Depends on: T005

---

## Phase 4: Validation and Finalization

**Purpose**: Verify the artifact against the brief and quality gates.

- [ ] T007 Validate the artifact and record results in `deliverables/validation.md`
  - Supports: All success criteria
  - Inputs: `deliverables/[artifact]`, `validation-guide.md`, `spec.md`
  - Output: `deliverables/validation.md`
  - Quality: Records pass/fail for every success criterion and required correction
  - Depends on: T006

- [ ] T008 Apply required corrections to `deliverables/[artifact]`
  - Supports: Final deliverable acceptance
  - Inputs: `deliverables/validation.md`, `deliverables/[artifact]`
  - Output: `deliverables/[artifact]`
  - Quality: All blocking validation failures are resolved; residual limits are disclosed
  - Depends on: T007

## Execution Notes

- Respect task dependencies even when multiple questions can be synthesized in
  parallel.
- Preserve conflicting and refuted evidence in the written analysis where it
  materially affects the answer.
- Do not treat remaining research budget as a reason to reopen research after
  the report has established adequate coverage.
