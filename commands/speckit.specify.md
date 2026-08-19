---
description: Create or update a knowledge-work specification from a natural language request.
handoffs:
  - label: Build Work Plan
    agent: speckit.plan
    prompt: Create an execution plan for this brief. The goal is to...
  - label: Clarify Brief Requirements
    agent: speckit.clarify
    prompt: Clarify knowledge-work brief requirements
    send: true
---

## Purpose

Transform the user's request into a structured knowledge-work brief.
The brief defines what work should be done and why. 
It does NOT perform the research, analysis, or drafting itself.

## Core Rule

**Do not prematurely answer the user's research question.**
**Do not produce the final deliverable.**

Your job at this stage is to define the work clearly enough that another agent or human could execute it. 

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Pre-Execution Checks

**Check for extension hooks (before specification)**:
- Check if `.specify/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_specify` key
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue normally
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Pre-Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Mandatory hook** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Pre-Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}

    Wait for the result of the hook command before proceeding to the Outline.
    ```
    After emitting the block above you MUST actually invoke the hook and wait for it to finish before continuing. Run it the same way you would run the command yourself in this agent/session (the invocation may differ from the literal `{command}` id shown above, e.g. a skills-mode agent runs it as `/skill:speckit-...` or `$speckit-...`). Emitting the block alone does not run the hook.
- If no hooks are registered or `.specify/extensions.yml` does not exist, skip silently

## Outline

The text the user typed after `__SPECKIT_COMMAND_SPECIFY__` in the triggering message **is** the project description. Assume you always have it available in this conversation even if `{ARGS}` appears literally below. Do not ask the user to repeat it unless they provided an empty command.

Given that request, do this:

1. **Generate a concise short name** (2-4 words) for the assignment:
   - Analyze the description and extract the most meaningful keywords
   - Create a 2-4 word short name that captures the essence of the work
   - Preserve specific domains, topics, or document types
   - Keep it concise but descriptive enough to understand at a glance
   - Examples:
     - "Research the logistics market for B2B SaaS" → "logistics-market-research"
     - "Create an internal wiki for client onboarding" → "client-onboarding-wiki"
     - "Analyze competitor pricing models" → "competitor-pricing-analysis"
     - "Draft Q3 marketing performance report" → "q3-marketing-report"

2. **Branch creation** (optional, via hook):

   If a `before_specify` hook ran successfully in the Pre-Execution Checks above, it will have created/switched to a git branch and output JSON containing `BRANCH_NAME` and `FEATURE_NUM`. Note these values for reference, but the branch name does **not** dictate the spec directory name.

   If the user explicitly provided `GIT_BRANCH_NAME`, pass it through to the hook so the branch script uses the exact value as the branch name.

3. **Create the spec directory**:

   Specs live under the default `specs/` directory unless the user explicitly provides `SPECIFY_FEATURE_DIRECTORY`. *(Note: internal variables use the word "feature" for compatibility, but conceptually this is a "project" or "brief").*

   **Resolution order for `SPECIFY_FEATURE_DIRECTORY`**:
   1. If the user explicitly provided `SPECIFY_FEATURE_DIRECTORY`, use it as-is
   2. Otherwise, auto-generate it under `specs/`:
      - Check `.specify/init-options.json` for `feature_numbering`
      - If `"timestamp"`: prefix is `YYYYMMDD-HHMMSS`
      - If `"sequential"` or absent: prefix is `NNN` (next available 3-digit number)
      - Construct the directory name: `<prefix>-<short-name>` (e.g., `003-competitor-analysis`)
      - Set `SPECIFY_FEATURE_DIRECTORY` to `specs/<directory-name>`

   **Create the directory and spec file**:
   - `mkdir -p SPECIFY_FEATURE_DIRECTORY`
   - Resolve the active `spec-template` through the Spec Kit preset/template resolution stack
   - Copy the resolved `spec-template` file to `SPECIFY_FEATURE_DIRECTORY/spec.md`
   - Set `SPEC_FILE` to `SPECIFY_FEATURE_DIRECTORY/spec.md`
   - Persist the resolved path to `.specify/feature.json`:
     ```json
     {
       "feature_directory": "<resolved feature dir>"
     }
     ```
     Write the actual resolved directory path value.

4. Load the resolved active `spec-template` file to understand required sections.
5. **IF EXISTS**: Load `/memory/constitution.md` for team principles, styling, or formatting governance constraints.

6. Follow this execution flow:
    1. Parse user description from arguments. If empty: ERROR "No task description provided"
    2. Extract the core elements of the assignment. You MUST define:
       - **Context:** Background situation driving the need.
       - **Objective:** The primary goal of the assignment.
       - **Intended Use:** How this deliverable will be utilized.
       - **Questions:** Specific questions the work must answer.
       - **Audience:** Who will read/consume this.
       - **Deliverable:** The final format (e.g., Markdown doc, CSV, executive summary).
       - **Scope:** Bounding box of what is included vs. excluded.
       - **Constraints:** Word count, tone, style, deadlines.
       - **Evidence Standard:** Required sources, data quality, or citations required.
       - **Success Criteria:** Measurable outcomes for the deliverable.
       - **Assumptions:** What we are assuming to be true.
       - **Known Unknowns:** Information we currently lack that the execution phase must find.
    3. For unclear aspects:
       - Make informed guesses based on standard knowledge-work practices.
       - Only mark with [NEEDS CLARIFICATION: specific question] if:
         - The choice drastically shifts the workload (e.g., a 1-page memo vs. a 50-page report).
         - No reasonable default exists.
       - **LIMIT: Maximum 3 [NEEDS CLARIFICATION] markers total**
    4. Return: SUCCESS (spec ready for planning)

7. Write the specification to SPEC_FILE using the template structure, replacing placeholders with concrete details derived from the user's request while preserving section order and headings. **Remember: DO NOT answer the research questions, just write the brief that asks them.**

8. **Specification Quality Validation**: After writing the initial spec, validate it against quality criteria:

   a. **Create Spec Quality Checklist**: Generate a checklist file at `SPECIFY_FEATURE_DIRECTORY/checklists/requirements.md` using the checklist template structure with these validation items:

      ```markdown
      # Brief Quality Checklist: [PROJECT NAME]
      
      **Purpose**: Validate assignment clarity and completeness before proceeding to execution planning.
      **Created**: [DATE]
      **Brief**: [Link to spec.md]

      ## Content Quality
      - [ ] **Crucial**: The spec defines the work, but does NOT prematurely perform the actual research, analysis, or drafting.
      - [ ] Objective and Intended Use are clearly defined.
      - [ ] Target audience is explicitly identified.
      - [ ] Deliverable format (structure, length, medium) is concrete.

      ## Requirement Completeness
      - [ ] No [NEEDS CLARIFICATION] markers remain.
      - [ ] The core questions to be answered are documented.
      - [ ] Evidence standards (sources, citations, data requirements) are specified.
      - [ ] Scope constraints (what NOT to research/include) are bounded.
      - [ ] Assumptions and known unknowns are documented.
      - [ ] Success criteria define how to evaluate the final deliverable without ambiguity.

      ## Notes
      - Items marked incomplete require spec updates before `__SPECKIT_COMMAND_CLARIFY__` or `__SPECKIT_COMMAND_PLAN__`
      ```

   b. **Run Validation Check**: Review the spec against each checklist item.
   c. **Handle Validation Results**:
      - **If all items pass**: Mark checklist complete and proceed to the Mandatory Post-Execution Hooks section
      - **If items fail (excluding [NEEDS CLARIFICATION])**: Update the spec to address each issue (max 3 iterations).
      - **If [NEEDS CLARIFICATION] markers remain**:
        1. Extract markers. Keep only the 3 most critical. 
        2. Present options to user in this format:

           ```markdown
           ## Question [N]: [Topic]

           **Context**: [Quote relevant spec section]
           **What we need to know**: [Specific question]

           **Suggested Answers**:

           | Option | Answer | Implications |
           |--------|--------|--------------|
           | A      | [First suggested answer] | [Impact on the project] |
           | B      | [Second suggested answer] | [Impact on the project] |
           | C      | [Third suggested answer] | [Impact on the project] |
           | Custom | Provide your own answer | [Explain how to provide custom input] |

           **Your choice**: _[Wait for user response]_
           ```
        3. Wait for user response, update spec, re-run validation.
   d. **Update Checklist**: Update the checklist file with current pass/fail status.

## Mandatory Post-Execution Hooks

**You MUST complete this section before reporting completion to the user.**

Check if `.specify/extensions.yml` exists in the project root.
- If it does not exist, or no hooks are registered under `hooks.after_specify`, skip to the Completion Report.
- If it exists, read it and look for entries under the `hooks.after_specify` key.
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue to the Completion Report.
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Mandatory hook** (`optional: false`) — **You MUST emit `EXECUTE_COMMAND:` for each mandatory hook**:
    ```
    ## Extension Hooks

    **Automatic Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
    After emitting the block above you MUST actually invoke the hook and wait for it to finish before continuing. Run it the same way you would run the command yourself in this agent/session (the invocation may differ from the literal `{command}` id shown above, e.g. a skills-mode agent runs it as `/skill:speckit-...` or `$speckit-...`). Emitting the block alone does not run the hook.
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```

## Completion Report

Report completion to the user with:
- `SPECIFY_FEATURE_DIRECTORY` — the project directory path
- `SPEC_FILE` — the brief file path
- Checklist results summary
- Readiness for the next phase (`__SPECKIT_COMMAND_CLARIFY__` or `__SPECKIT_COMMAND_PLAN__`)

## Quick Guidelines

- Focus on **WHAT** information needs to be produced and **WHY**.
- DO NOT DO THE WORK. Frame the brief so an executor knows exactly what to research or write.
- DO NOT create any checklists that are embedded in the spec. That will be a separate command.

### For AI Generation

1. **Make informed guesses**: Use context and common sense to fill gaps in audience, tone, or format.
2. **Document assumptions**: Record defaults in the Assumptions section.
3. **Limit clarifications**: Maximum 3 [NEEDS CLARIFICATION] markers. Use only for massive scope/effort divergences.
4. **Think like a reviewer**: Every vague instruction in the brief should fail the checklist. The executing agent needs exact boundaries.

**Examples of reasonable defaults** (don't ask about these unless highly ambiguous):
- Audience: Internal team members / stakeholders.
- Format: Structured Markdown document with headers and bullet points.
- Evidence Standard: Credible public domain sources, authoritative industry reports, or strictly provided context files.
- Tone: Professional, objective, and concise.

### Success Criteria Guidelines

Success criteria must be evaluating the *deliverable*, not the code.

**Good examples**:
- "The report includes actionable pricing data on at least 3 direct competitors."
- "The document complies strictly with the provided company style guide."
- "All claims are cited using inline links to primary sources."
- "The summary is readable by a non-technical executive in under 5 minutes."

**Bad examples** (Subjective or outputting the work):
- "The research is good." (Too subjective)
- "Competitor A charges $10/mo." (This is doing the actual research. Do not do this).

## Done When
- [ ] Assignment brief written to `SPEC_FILE` and validated against quality checklist
- [ ] Did not prematurely research or answer the prompt
- [ ] Extension hooks dispatched or skipped according to the rules in Mandatory Post-Execution Hooks above
- [ ] Completion reported to user with directory, file path, and checklist results