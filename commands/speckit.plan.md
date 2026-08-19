---
description: Execute the knowledge-work planning workflow using the plan template to generate research and structuring artifacts.
handoffs:
  - label: Create Tasks
    agent: speckit.tasks
    prompt: Break the work plan into step-by-step tasks
    send: true
  - label: Create Checklist
    agent: speckit.checklist
    prompt: Create a quality checklist for the following deliverable...
scripts:
  sh: scripts/bash/setup-plan.sh --json
  ps: scripts/powershell/setup-plan.ps1 -Json
  py: scripts/python/setup_plan.py --json
---

## User Input

```text
$ARGUMENTS
```

You MUST consider the user input before proceeding (if not empty).

Pre-Execution Checks

Check for extension hooks (before planning):

  - Check if .specify/extensions.yml exists in the project root.
  - If it exists, read it and look for entries under the hooks.before_plan key
  - If the YAML cannot be parsed or is invalid, skip hook checking silently and
    continue normally
  - Filter out hooks where enabled is explicitly false. Treat hooks without an
    enabled field as enabled by default.
  - For each remaining hook, do not attempt to interpret or evaluate hook
    condition expressions:
      - If the hook has no condition field, or it is null/empty, treat the hook
        as executable
      - If the hook defines a non-empty condition, skip the hook and leave
        condition evaluation to the HookExecutor implementation
  - For each executable hook, output the following based on its optional flag:
      - Optional hook (optional: true):
        ## Extension Hooks

        **Optional Pre-Hook**: {extension}
        Command: `/{command}`
        Description: {description}

        Prompt: {prompt}
        To execute: `/{command}`
      - Mandatory hook (optional: false):
        ## Extension Hooks

        **Automatic Pre-Hook**: {extension}
        Executing: `/{command}`
        EXECUTE_COMMAND: {command}

        Wait for the result of the hook command before proceeding to the Outline.
        After emitting the block above you MUST actually invoke the hook and
        wait for it to finish before continuing. Run it the same way you would
        run the command yourself in this agent/session (the invocation may
        differ from the literal {command} id shown above, e.g. a skills-mode
        agent runs it as /skill:speckit-... or $speckit-...). Emitting the block
        alone does not run the hook.
  - If no hooks are registered or .specify/extensions.yml does not exist, skip
    silently

Outline

1.  Setup: Run {SCRIPT} from repo root and parse JSON for FEATURE_SPEC,
    IMPL_PLAN, SPECS_DIR, BRANCH. For single quotes in args like "I'm Groot",
    use escape syntax: e.g 'I'''m Groot' (or double-quote if possible: "I'm
    Groot").

2.  Load context: Read FEATURE_SPEC (the brief) and /memory/constitution.md.
    Load IMPL_PLAN template (already copied).

3.  Execute plan workflow: Follow the structure in IMPL_PLAN template to:

      - Fill Execution Context (mark unknowns as "NEEDS CLARIFICATION")
      - Fill Constitution Check section from constitution
      - Evaluate gates (ERROR if violations unjustified)
      - Phase 0: Generate the planning section of research.md (resolve all
        NEEDS CLARIFICATION and map questions to methods; do not gather or
        claim evidence)
      - Phase 1: Generate outline.md, drafts/, validation-guide.md
      - Re-evaluate Constitution Check post-synthesis

Mandatory Post-Execution Hooks

You MUST complete this section before reporting completion to the user.

Check if .specify/extensions.yml exists in the project root.

  - If it does not exist, or no hooks are registered under hooks.after_plan,
    skip to the Completion Report.
  - If it exists, read it and look for entries under the hooks.after_plan key.
  - If the YAML cannot be parsed or is invalid, skip hook checking silently and
    continue to the Completion Report.
  - Filter out hooks where enabled is explicitly false. Treat hooks without an
    enabled field as enabled by default.
  - For each remaining hook, do not attempt to interpret or evaluate hook
    condition expressions:
      - If the hook has no condition field, or it is null/empty, treat the hook
        as executable
      - If the hook defines a non-empty condition, skip the hook and leave
        condition evaluation to the HookExecutor implementation
  - For each executable hook, output the following based on its optional flag:
      - Mandatory hook (optional: false) — You MUST emit EXECUTE_COMMAND: for
        each mandatory hook:
        ## Extension Hooks

        **Automatic Hook**: {extension}
        Executing: `/{command}`
        EXECUTE_COMMAND: {command}
        After emitting the block above you MUST actually invoke the hook and
        wait for it to finish before continuing. Run it the same way you would
        run the command yourself in this agent/session (the invocation may
        differ from the literal {command} id shown above, e.g. a skills-mode
        agent runs it as /skill:speckit-... or $speckit-...). Emitting the block
        alone does not run the hook.
      - Optional hook (optional: true):
        ## Extension Hooks

        **Optional Hook**: {extension}
        Command: `/{command}`
        Description: {description}

        Prompt: {prompt}
        To execute: `/{command}`

Completion Report

Command ends after Phase 1 structure design. Report branch, IMPL_PLAN path, and
generated artifacts.

Phases

Phase 0: Strategy & Methodology

1.  Extract unknowns from Execution Context above:

      - For each NEEDS CLARIFICATION → discovery task
      - For each required evidence type → source strategy task
      - For each analytical framework → evaluation criteria task

2.  Generate and dispatch planning agents (if needed):

    For each unknown in Execution Context:
      Task: "Determine approach for {unknown} given {brief context}"
    For each analytical choice:
      Task: "Define evaluation criteria using {framework} in {domain}"

3.  Record the research strategy in `research.md` using format:

      - Core Question: [What we are answering]
      - Method: [How we will answer it - e.g., comparative analysis, literature
        review]
      - Evidence Needed: [Specific data or sources required]
      - Expected Output: [What the synthesized answer looks like]
      - Source Strategy: [Where to look, what to exclude]

Output: `research.md` with all NEEDS CLARIFICATION resolved and questions
clearly mapped. This is a method plan, not research findings. Preserve any
existing `/speckit.research-report` managed block and human-authored content.

Phase 1: Information Architecture & Prep

Prerequisites: research.md complete

1.  Extract themes and structures from the brief → outline.md:

      - Document taxonomy (H1, H2, H3 headers).
      - Core arguments or sections required.
      - Flow of information (how the narrative or data progresses).
      - Word count or sizing allocations per section.

2.  Define deliverable format/templates → /drafts/:

      - Initialize the empty drafting files or document templates required for
        the final output.
      - Examples: drafts/executive-summary.md, drafts/data-tables.csv,
        drafts/appendix.md.
      - Skip if the project is a single, simple document.

3.  Create validation guide → validation-guide.md:

      - Document the Quality Gates and Review criteria that prove the
        deliverable meets the brief.
      - Include specific checks for evidence freshness, tone, style, and
        formatting.
      - Map directly to the Success Criteria defined in the spec.
      - Do not include the actual research or content here; this is purely a
        rubric for evaluating the final product.

Output: outline.md, /drafts/*, validation-guide.md

Key rules

  - HOW, NOT WHAT: The plan must describe HOW the work will answer the questions
    defined in the brief. Do not do the actual research in this command.
  - QUESTION MAPPING: Every major question MUST map to: 1. a method, 2. required
    evidence, and 3. an expected output.
  - RESEARCH: For research-heavy work, use the installed research commands for
    exploratory source gathering, evidence curation, and claim verification.
      - Do not duplicate Research state inside the plan.
      - The plan should describe what must be researched and why; the research
        should track the active evidence-gathering process.
  - Use absolute paths for filesystem operations; use project-relative paths for
    references in documentation.
  - ERROR on gate failures or unresolved clarifications.

Done When

- [ ] Planning workflow executed and structuring artifacts generated
- [ ] Questions mapped to methods, evidence, and outputs
- [ ] Extension hooks dispatched or skipped according to the rules in Mandatory
  Post-Execution Hooks above
- [ ] Completion reported to user with branch, plan path, and generated
  artifacts
