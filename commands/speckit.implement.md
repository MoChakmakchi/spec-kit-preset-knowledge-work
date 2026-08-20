---
description: Execute dependency-ordered knowledge-work tasks and produce the requested deliverable.
scripts:
  sh: scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks
  ps: scripts/powershell/check-prerequisites.ps1 -Json -RequireTasks -IncludeTasks
  py: scripts/python/check_prerequisites.py --json --require-tasks --include-tasks
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Purpose

Execute the active `tasks.md` as written and produce the knowledge-work
deliverable. The task list, not a presumed software lifecycle, defines the
work.

Do not create code, tests, APIs, models, services, dependencies, or ignore files
unless an explicit task requires them.

This command is an executor, not a planner. Do not reinterpret, expand, split,
redesign, or add tasks. If execution would require a material decision about
scope, evidence, methodology, or deliverable requirements, stop and surface
the ambiguity with the affected task left unchecked.

## Extension Hooks

Before execution, inspect `.specify/extensions.yml` for
`hooks.before_implement`. After execution and final validation, inspect it for
`hooks.after_implement` before reporting completion.

For each hook set:

- skip silently if the file/key is absent or invalid;
- ignore entries with `enabled: false`; missing `enabled` means enabled;
- execute only hooks whose `condition` is absent or empty; leave non-empty
  conditions to `HookExecutor`;
- for an optional hook, report its command, description, prompt, and invocation;
- for a mandatory hook, emit `EXECUTE_COMMAND: {command}`, actually invoke it
  in the current agent environment, and wait for completion.

Printing a directive does not execute a hook.

## Execution

### 1. Resolve prerequisites

Run `{SCRIPT}` once from the repository root and parse `FEATURE_DIR` and
`AVAILABLE_DOCS`. The shared script must confirm that `plan.md` and `tasks.md`
exist. If either is missing, stop and recommend the corresponding Spec Kit
command.

### 2. Apply the checklist gate

If `FEATURE_DIR/checklists/` exists, scan checkbox lines outside code fences in
every checklist and display total, checked, and unchecked counts per file.
Checklist state is read-only in this command.

- If every checklist has zero unchecked items, continue.
- If any item is unchecked, stop and ask whether to proceed.
- Continue only after explicit user approval; otherwise end without executing
  tasks.

`requirements.md` is maintained by specify/clarify. Other checklist markers
represent reviewer approval of requirements quality, not completed execution.

### 3. Load the execution context

Read:

- required: `FEATURE_DIR/tasks.md`, `FEATURE_DIR/plan.md`;
- if present: `FEATURE_DIR/spec.md`, `FEATURE_DIR/research.md`,
  `FEATURE_DIR/outline.md`, `FEATURE_DIR/validation-guide.md`, files under
  `FEATURE_DIR/drafts/`, and `/memory/constitution.md`;
- any additional input path explicitly named by a task.

Treat `research.md` as the evidence-bounded synthesis. Follow evidence IDs and
source pointers when a task requires traceability; do not reopen exploration
merely because research budget remains.

Do not perform substantial ad-hoc research inside an ordinary analysis,
drafting, or validation task. If that task needs new evidence not already
available and no explicit research task authorizes it, stop and surface the
missing task or planning ambiguity rather than bypassing persistent state.

### 4. Parse and validate the task graph

Extract task IDs, phases, `[P]` markers, question/workstream labels, detail
fields, dependencies, input paths, output paths, and quality conditions.

Before execution, stop and report the defect if:

- task IDs are duplicated;
- a dependency refers to a missing task or creates a cycle;
- a task lacks enough information to identify its action or output;
- a task requires a material scope, evidence, methodology, or deliverable
  decision that is not already resolved by the brief, plan, research, or task;
- a task requires gathering or validating new evidence but lacks an explicit
  persistent-research `Protocol`;
- required input is missing and no earlier task produces it;
- two purportedly parallel tasks modify the same output.

### 5. Route persistent-research tasks

Recognize a research task only by its explicit `Protocol` field. For these
tasks, use the corresponding command file in this preset as the execution
contract. The paths below are relative to
`.specify/presets/knowledge-work/` in the project root:

- `speckit.research.init` → `commands/speckit.research.init.md`;
- `speckit.research.explore` → `commands/speckit.research.explore.md`;
- `speckit.research.verify` → `commands/speckit.research.verify.md`;
- `speckit.research.report` → `commands/speckit.research.report.md`.

Read and follow the documented procedure directly in the current execution
session. Spec Kit 0.16.5 command prompts do not provide a general mechanism for
one slash command to programmatically dispatch and await another, so do not
attempt slash-command invocation.

Treat any user-facing “next command” recommendation in a research command as
advisory. During implementation, the task graph controls what runs next.

Research routing rules:

- initialization is idempotent and occurs only for an explicit init task;
- exploration writes every action and finding to persistent research state;
- verification runs only for claims meeting the task's material triggers; if
  none qualify, spend no verification budget and complete the task only when
  its quality condition permits that outcome;
- reporting runs once after sufficient exploration and selective verification,
  and writes the evidence base consumed by dependent analysis/drafting tasks;
- `speckit.research.status` is never a mandatory protocol task; use its
  read-only behavior only when inspecting or resuming interrupted state;
- if research remains insufficient for the report task's quality condition,
  leave that task and its dependents unchecked and report the evidence gap.

### 6. Execute tasks

Process phases and dependencies in order:

- execute a task only after all dependencies are complete;
- tasks marked `[P]` may run concurrently only when their inputs and outputs do
  not conflict;
- perform the task literally, regardless of whether it creates prose, tables,
  spreadsheets, presentations, documentation, analysis, or software artifacts;
- resolve only mechanical execution details that do not change the task's
  intended scope, evidence standard, method, output, or acceptance condition;
- obey the brief, plan, constitution, research caveats, and task-specific
  quality condition;
- preserve established findings, inference, contradictions, and uncertainty;
- do not invent evidence or present an inference as a sourced fact;
- obtain required authorization before authenticated, external, destructive,
  or otherwise consequential actions.

After a task succeeds and its quality condition passes, change only its
checkbox from `[ ]` to `[X]` in `tasks.md`. Report progress after each completed
task.

### 7. Handle failures

- On failure of a non-parallel task, stop dependent work, leave its checkbox
  unchecked, and report the failure with the evidence needed to resume.
- On material ambiguity, stop before acting, identify the exact unresolved
  decision and affected task, and leave that task and its dependents unchecked.
- Within a parallel group, allow independent tasks to finish, mark only
  successful tasks complete, and report failed tasks before continuing.
- Do not mark partial work complete.
- Do not silently weaken a task's quality condition to make it pass.

### 8. Validate completion

When all executable tasks finish:

- confirm every required task is `[X]`;
- validate each output against its task-level `Quality` condition;
- validate the final deliverable against `spec.md` success criteria and
  `validation-guide.md` when present;
- confirm required citations and evidence traceability;
- confirm material contradictions, limitations, and unresolved uncertainty are
  disclosed;
- report any intentionally deferred task or acceptance criterion as incomplete.

Software-specific checks such as tests or coverage apply only when the brief,
plan, or tasks explicitly require them.

## Completion Report

After post-execution hooks, report:

- completed, failed, and deferred task IDs;
- deliverable/output paths;
- success-criteria and validation-guide results;
- material limitations or unresolved uncertainty;
- whether all required tasks are complete.

## Done When

- [ ] Tasks were executed in dependency order with safe parallelism
- [ ] Successful tasks were marked `[X]`; incomplete tasks remain unchecked
- [ ] Outputs passed task-level quality conditions
- [ ] The final deliverable was validated against the brief and validation guide
- [ ] Before/after implementation hooks were dispatched or skipped
- [ ] Completion was reported with outputs, validation, and remaining limits
