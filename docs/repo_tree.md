# Repository Structure

Keep the repository organised around project records and actual engineering deliverables. Avoid empty folders and duplicate planning documents.

## Current repository

```text
wheeled-biped/
├── README.md
├── LICENSE
├── project_rules.md
│
├── docs/
│   ├── progress.md
│   ├── roadmap.md
│   ├── project_decisions.md
│   ├── meeting_minutes.md
│   ├── team_strengths.md
│   ├── task_bins.md
│   ├── repo_tree.md
│   └── misc/
│       └── R1_slides.md
│
└── research/
    └── literature_survey.md
```

## File responsibilities

| Path | Purpose |
|---|---|
| README.md | Project overview and navigation |
| project_rules.md | Collaboration and repository conventions |
| docs/progress.md | Actual progress, mentor feedback, blockers, and next actions |
| docs/roadmap.md | Milestones, parallel workstreams, and review deliverables |
| docs/project_decisions.md | Accepted technical choices and unresolved decisions |
| docs/meeting_minutes.md | Concise meeting summaries, feedback, and action records |
| docs/team_strengths.md | Team skill matrix and skill-based inference |
| docs/task_bins.md | Eight consolidated work bins and their task breakdown |
| docs/repo_tree.md | Repository organisation guide |
| docs/misc/R1_slides.md | Historical first-review slide content; retained as an archive |
| research/literature_survey.md | Assigned research areas and completed paper comparison matrix |

## Engineering files

Create engineering directories only when the first real deliverables are ready. Use these groupings as needed:

- `engineering/mechanical/` — CAD, drawings, and fabrication files.
- `engineering/modelling/` — kinematics, dynamics, MATLAB, and calculations.
- `engineering/simulation/` — MuJoCo models and simulation results.
- `engineering/control/` — controller design, implementation, and tuning.
- `engineering/electronics/` — schematics, wiring, and firmware.
- `engineering/experiments/` — test procedures, logs, datasets, and plots.

Do not create placeholder directories just to match this list. Add a folder when its first useful file is ready.
