# Repository Structure

Keep the repository small and organised around durable project records and actual engineering deliverables. Do not create folders or documents merely to represent every task.

## Current and intended structure

\`\`\`text
wheeled-biped/
├── README.md
├── LICENSE
├── .gitignore
├── project_rules.md
│
├── docs/
│   ├── progress.md
│   ├── roadmap.md
│   ├── project_decisions.md
│   ├── meeting_minutes.md
│   ├── team_strengths.md
│   ├── work_breakdown.md
│   ├── repo_tree.md
│   └── misc/
│       └── R1_slides.md
│
├── research/
│   └── literature_survey.md
│
└── engineering/              # Add subfolders when real work is ready
    ├── mechanical/
    ├── modelling/
    ├── simulation/
    ├── control/
    ├── electronics/
    └── experiments/
\`\`\`

The engineering subfolders above are the intended grouping. Create them only when adding the first relevant files; avoid empty placeholder folders.

## Directory responsibilities

| Path | Purpose |
|---|---|
| Root files | Project introduction, license, ignore rules, and collaboration conventions |
| docs/ | Progress, roadmap, accepted decisions, meeting records, team skills, work breakdown, and repository guide |
| docs/misc/ | Historical or supporting review material that should be retained but is not part of the active project specification |
| research/ | Literature survey, paper notes, and research references |
| engineering/mechanical/ | CAD assemblies, part drawings, manufacturing files, and mechanical validation |
| engineering/modelling/ | Kinematics, dynamics, MATLAB scripts, derivations, and engineering calculations |
| engineering/simulation/ | MuJoCo models, simulation configuration, scenarios, and results |
| engineering/control/ | LQR, PD, gain scheduling, controller implementation notes, and tuning |
| engineering/electronics/ | Electrical schematics, wiring, firmware, and embedded implementation |
| engineering/experiments/ | Test procedures, raw/processed logs, plots, and validation reports |

## Documentation ownership

- README.md: concise project description and navigation.
- docs/progress.md: actual progress, review feedback, blockers, and next actions.
- docs/roadmap.md: target milestones and development sequence.
- docs/project_decisions.md: authoritative technical decisions and open choices.
- docs/meeting_minutes.md: meeting discussion and action records.
- docs/team_strengths.md: team skill matrix and work preferences.
- docs/work_breakdown.md: consolidated work bins and task-level scope.
- research/literature_survey.md: literature collection and comparison.

Avoid duplicating the same information across files. Record mentor comments in meeting minutes, summarise their impact in progress, and put only accepted technical changes in project decisions.
