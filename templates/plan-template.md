# Execution Plan: [PROJECT/BRIEF NAME]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Knowledge-work brief from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `__SPECKIT_COMMAND_PLAN__` command; its definition describes the execution workflow.

## Summary

[Extract from work brief: Primary objective + analytical approach from initial evaluation]

## Execution Context

<!--
  ACTION REQUIRED: Replace the content in this section with the concrete parameters 
  for the knowledge work. The structure here is presented in an advisory capacity to guide 
  the AI or human executor.
-->

**Primary Output Format**: [e.g., Markdown document, CSV, Executive Summary, Presentation Deck or NEEDS CLARIFICATION]

**Tools / Platforms**: [e.g., Web Search, Notion, Excel, Specific Internal Databases or N/A]

**Audience Level**: [e.g., C-Suite, General Public, Internal Technical Team or NEEDS CLARIFICATION]

**Scale/Scope**: [e.g., Top 5 competitors, 3-page memo, 10-year historical data or NEEDS CLARIFICATION]

**Evidence Freshness**: [e.g., Data from the last 6 months, all-time historical, current fiscal year or NEEDS CLARIFICATION]

**Tone/Style**: [e.g., Objective, Persuasive, Academic, Executive or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 synthesis.*

[Gates determined based on constitution file - e.g., "Must adhere to company style guide", "Must cite all primary sources"]

## Artifact Structure

<!--
  ACTION REQUIRED: This section maps the files that will be created during this project.
  The `specs/` directory holds the planning and management files. 
  The `deliverables/` (or equivalent) directory holds the actual output.
-->

### Planning & Management (this project)

```text
specs/[###-feature]/
├── plan.md              # This file (__SPECKIT_COMMAND_PLAN__ command output)
├── research.md          # Research strategy plus managed evidence synthesis
├── research/            # Persistent candidates, evidence, budgets, and verification
├── outline.md           # Phase 1 output (Information architecture/taxonomy)
├── drafts/              # Phase 1 output (Initial writing/synthesis)
├── validation-guide.md  # Deliverable quality gates
└── tasks.md             # Phase 2 output (__SPECKIT_COMMAND_TASKS__ command)
```

### Final Deliverables

```text
deliverables/
└── [final artifact(s) defined by the brief]
```
