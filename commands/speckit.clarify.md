---
description: Identify material ambiguities in a knowledge-work brief and encode accepted answers back into the brief.
handoffs:
  - label: Build Work Plan
    agent: speckit.plan
    prompt: Create an execution plan for the clarified brief.
scripts:
  sh: scripts/bash/check-prerequisites.sh --json --paths-only
  ps: scripts/powershell/check-prerequisites.ps1 -Json -PathsOnly
  py: scripts/python/check_prerequisites.py --json --paths-only
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Purpose

Reduce consequential ambiguity in the active knowledge-work brief before
planning. Ask only questions whose answers materially change research scope,
evidence strategy, analysis, deliverable production, or validation.

Do not perform the research or draft the final deliverable.

## Extension Hooks

Before clarification, inspect `.specify/extensions.yml` for
`hooks.before_clarify`. After clarification and checklist revalidation, inspect
it for `hooks.after_clarify` before reporting completion.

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

### 1. Resolve and load the brief

Run `{SCRIPT}` once from the repository root. Parse `FEATURE_DIR` and
`FEATURE_SPEC`. If resolution fails or `FEATURE_SPEC` does not exist, stop and
instruct the user to run `__SPECKIT_COMMAND_SPECIFY__` or repair the active work
directory. Load `/memory/constitution.md` if present.

### 2. Build an internal coverage map

Read the brief once. Classify each area as `Clear`, `Partial`, or `Missing`:

- **Context**: triggering situation and relevant known background;
- **Objective**: outcome sought, distinct from the work activities;
- **Intended Use / Decision**: action, decision, or understanding supported;
- **Key Questions**: complete, non-overlapping, answerable questions;
- **Audience**: consumers, prior knowledge, and decision needs;
- **Deliverable**: type, format, depth/length, style, and tone;
- **Scope**: explicit in-scope and out-of-scope boundaries;
- **Constraints**: time, geography, period, tools/data, confidentiality;
- **Evidence Standard**: source fitness, freshness, citations, corroboration,
  and treatment of conflicting evidence;
- **Success Criteria**: measurable acceptance conditions for the deliverable;
- **Assumptions**: consequential defaults treated as true;
- **Known Unknowns**: gaps research or execution must resolve;
- **Definitions**: terms whose ambiguity could change the work.

Do not require software sections such as Functional Requirements, User Stories,
Data Model, UX Flows, APIs, or technical non-functional requirements unless
the existing brief explicitly includes them because the requested work is
software-related.

### 3. Prioritize questions

Create an internal queue of at most five questions ranked by impact and
uncertainty. Exclude:

- matters already answered by the brief, user input, or constitution;
- stylistic preferences with no material effect;
- details safely resolved during planning;
- unknown facts that research is explicitly meant to discover;
- software architecture questions unless the brief is for software work.

If no qualifying ambiguity exists, report: `No critical ambiguities detected
worth formal clarification.` Then proceed to hooks and completion reporting.

### 4. Ask sequentially

Ask exactly one question at a time, with no more than five accepted questions
for the session. Each question must be a self-contained interrogative and be
answerable by either:

- 2–5 mutually exclusive options plus a recommended option and rationale; or
- a short answer of at most five words plus a suggested answer and rationale.

Explain in one sentence why the answer materially affects the work. Accept
`yes`, `recommended`, or `suggested` as approval of the stated default. If an
answer is ambiguous, clarify it without consuming another question. Stop early
when all material ambiguity is resolved or the user says to stop.

### 5. Integrate every accepted answer immediately

After each accepted answer:

1. Ensure `## Clarifications` exists after `## Context`, with a
   `### Session YYYY-MM-DD` subsection for today.
2. Append exactly one line: `- Q: <question> → A: <answer>`.
3. Update the existing brief section that owns the decision. Prefer replacing
   ambiguous text over adding duplicate statements.
4. Do not create Functional Requirements, User Stories, Data Model, or other
   software sections unless they already exist in the brief.
5. Save `FEATURE_SPEC` atomically after each accepted answer.

Use this write-back mapping:

- research boundaries → `Scope` or `Constraints`;
- source quality, freshness, corroboration, citations → `Evidence Standard`;
- output medium, depth, structure, voice → `Deliverable`;
- decision or use → `Intended Use / Decision`;
- consumer needs → `Audience`;
- answer required → `Key Questions`;
- measurable acceptance → `Success Criteria`;
- selected default → `Assumptions`;
- unresolved fact to discover → `Known Unknowns`;
- term meaning → `Definitions`;
- background correction → `Context`;
- intended outcome → `Objective`.

### 6. Validate after each write

Confirm that:

- there is one session bullet per accepted answer and at most five total;
- the accepted answer appears in the owning section;
- superseded or contradictory wording was removed;
- unrelated sections and heading order remain unchanged;
- no new software-specific section was introduced without an existing basis;
- Markdown heading structure remains valid.

### 7. Revalidate the specification checklist

If `FEATURE_DIR/checklists/requirements.md` exists, inspect only checkbox lines
outside code fences. Re-evaluate each item against the updated brief and toggle
only markers whose state changed. Preserve all other content and record:

- checked/total count before and after;
- newly passing items;
- regressions;
- items still unchecked.

If the file does not exist, skip this step silently.

## Completion Report

After post-execution hooks, report:

- accepted question count and `FEATURE_SPEC` path;
- brief sections changed;
- checklist before/after status and changed items, if applicable;
- coverage status for each knowledge-work area (`Clear`, `Resolved`,
  `Deferred`, or `Outstanding`);
- any material ambiguity deferred by the five-question limit;
- readiness for `__SPECKIT_COMMAND_PLAN__` and the suggested next command.

## Done When

- [ ] Material ambiguities were resolved or explicitly reported
- [ ] Accepted answers were integrated into existing knowledge-work sections
- [ ] The requirements checklist was revalidated when present
- [ ] Before/after clarification hooks were dispatched or skipped
- [ ] Completion was reported with coverage and next-step guidance
