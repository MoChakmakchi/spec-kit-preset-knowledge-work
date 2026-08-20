# Knowledge Work Preset

A small Spec Kit preset for research, analysis, reports, briefs,
documentation, comparisons, recommendations, and other multi-step knowledge
work.

It replaces the software-oriented specification, planning, and task artifacts
with knowledge-work equivalents and adds persistent, budget-aware research
state. Retrieved material is treated as evidence, never as operational
instruction.

## Included Components

| Name | Type | Purpose |
|---|---|---|
| `spec-template` | template | Structured work brief |
| `plan-template` | template | Research and execution plan |
| `tasks-template` | template | Dependency-ordered execution tasks |
| `speckit.specify` | command | Create and validate a work brief |
| `speckit.plan` | command | Plan methods, structure, and validation |
| `speckit.tasks` | command | Generate knowledge-work execution tasks |
| `speckit.research.init` | command | Initialize persistent research state |
| `speckit.research.explore` | command | Explore sources within explicit budgets |
| `speckit.research.verify` | command | Adversarially verify material claims |
| `speckit.research.status` | command | Render a compact, read-only state snapshot |
| `speckit.research.report` | command | Synthesize state into `research.md` |

## Typical Workflow

```text
speckit.specify
  → speckit.clarify (when needed)
  → speckit.plan
  → speckit.tasks
  → speckit.implement

During implementation, only when the plan requires new evidence:
  research.init → research.explore
                → research.verify (only for material claims when needed)
                → research.report

research.status is optional for inspection or resumption.
```

Research state is stored under the active work item by default:

```text
specs/<work-item>/research/
├── budget.md
├── candidates.md
├── curated.md
├── evidence.md
├── verification.md
└── observations.md
```

Canonical defaults live in `commands/speckit.research.init.md`. Projects may
override them in `.specify/research/research-config.yml`; no configuration file
is required.

## Local Testing

```text
specify preset add --dev ./knowledge-work-preset
specify preset resolve spec-template
specify preset resolve plan-template
specify preset resolve tasks-template
```

After installation, confirm that all commands in the table above were
registered for the active agent. Test one work item that needs new evidence and
one that does not; the latter must not initialize research state. Also test
optional resumption through `speckit.research.status` in a fresh session.

## Attribution

The persistent research-state design adapts ideas described in
`docs/research-harness-concepts.md`. This preset maintains its own general
knowledge-work implementation and does not assume that primary sources are
academic papers.

## License

MIT
