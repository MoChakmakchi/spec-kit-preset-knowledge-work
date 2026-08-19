---
description: Generate an actionable, dependency-ordered tasks.md for a knowledge-work project.
scripts:
  sh: scripts/bash/setup-tasks.sh --json
  ps: scripts/powershell/setup-tasks.ps1 -Json
  py: scripts/python/setup_tasks.py --json
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Extension Hooks

Before task generation, inspect `.specify/extensions.yml` as core Spec Kit
does for `hooks.before_tasks`. After task generation and validation, do the
same for `hooks.after_tasks` before reporting completion.

For each hook set: skip silently if the file/key is absent or invalid; ignore
entries with `enabled: false`; treat a missing `enabled` as enabled; execute
only hooks whose `condition` is absent or empty, leaving non-empty conditions
to `HookExecutor`. For an executable optional hook, report its command,
description, prompt, and how to invoke it. For an executable mandatory hook,
emit `EXECUTE_COMMAND: {command}`, actually invoke it in the current agent
environment, and wait for completion. Merely printing the directive does not
execute the hook.

## Outline

1. Run `{SCRIPT}` from the repository root and parse `FEATURE_DIR`,
   `TASKS_TEMPLATE_CONTENT`, `TASKS_TEMPLATE`, and `AVAILABLE_DOCS`.
2. Read `spec.md` and `plan.md` from `FEATURE_DIR`. Read `research.md`,
   `outline.md`, `validation-guide.md`, and files under `drafts/` when present.
   If `/memory/constitution.md` exists, read it for governance constraints.
3. Load `TASKS_TEMPLATE_CONTENT`; if an older setup script omits it, read
   `TASKS_TEMPLATE` instead.
4. Generate `FEATURE_DIR/tasks.md` by replacing the template's sample tasks
   with concrete execution tasks derived from the active artifacts.

## Task Generation Rules

- Organize tasks by dependency-ordered execution phase, then by the brief's
  key question (`Q1`, `Q2`, ...) or the plan's workstream (`WS1`, `WS2`, ...).
- Map every key question and every success criterion to at least one task or
  explicitly state why it needs no execution task.
- Use research-state outputs as inputs. Do not create tasks that repeat
  completed exploration or verification unless `research.md` identifies a
  material evidence gap.
- Separate evidence collection, analysis, drafting, assembly, and validation
  when they have different dependencies or outputs.
- Mark a task `[P]` only when it can run concurrently without relying on
  another incomplete task or modifying the same output.
- Give every task a concrete output path and a verifiable quality condition.
- Do not invent software-development phases, source-code paths, tests, data
  models, or API contracts unless the brief actually calls for software work.
- Do not retain any sample task or placeholder from the template.

Every task heading line must use this format:

```text
- [ ] T001 [P?] [Q/WS?] Action with concrete output path
```

IDs are sequential in execution order. `[P]` and `[Q/WS]` are included only
when applicable. Detail lines immediately below a task must specify:

- `Supports`: question, objective, or success criterion;
- `Inputs`: source artifacts or prior task IDs;
- `Output`: exact project-relative path;
- `Quality`: observable completion standard;
- `Depends on`: task IDs, or `none`.

## Validation

Before writing the completion report, confirm that:

- every task has a checkbox and unique sequential ID;
- every task has an exact output path and completion standard;
- dependencies refer to existing earlier tasks and contain no cycles;
- all questions and success criteria are covered;
- parallel markers are safe;
- no placeholders or sample tasks remain.

## Completion Report

Report the generated `tasks.md` path, total task count, phase/question coverage,
parallel opportunities, and any explicitly deferred scope.

## Done When

- [ ] `tasks.md` contains concrete, dependency-ordered knowledge-work tasks
- [ ] Questions and success criteria are covered
- [ ] Task format and dependency validation pass
- [ ] Before/after task hooks were dispatched or skipped according to the rules
- [ ] Completion is reported with path and task summary
