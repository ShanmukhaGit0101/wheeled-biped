# Design and Control of a Wheeled Mobile Robot

A semester mini-project to design, model, build, and control a compact wheeled-biped robot. The platform combines differential wheeled locomotion with articulated legs. The immediate engineering focus is a reliable prototype and stable planar-surface operation.

## Project overview

Conventional wheeled robots are efficient on smooth surfaces but have limited ability to accommodate changes in ground elevation. A wheeled-biped configuration adds articulated legs that can change robot posture and body height. Making this useful requires coordinated wheel motion, leg positioning, and chassis balance.

The project is being developed under practical constraints: target robot height below 0.50 m, budget below ₹10,000, a four-member team, and available campus fabrication facilities.

## Current system direction

| Item | Current direction | Status |
|---|---|---|
| Configuration | 6 DOF: two driven wheels, two hip joints, two knee joints | Working configuration |
| Locomotion | Differential drive | Selected |
| Wheel motors | 12 V geared DC motors with encoders | Motor model/ratio pending |
| Leg actuators | Select after torque and speed calculations | Pending |
| Main controller | Teensy primary; STM32 alternative | Direction selected; exact board TBD |
| IMU | MPU6050 | Selected for initial prototype |
| Initial balance | Fixed leg posture | Initial development scope |
| Baseline balance control | LQR | Development target |
| Leg posture control | Joint PD / height control | Development target |
| Simulation | MuJoCo | Selected |
| ROS 2 | Optional high-level integration/visualisation | Not required in real-time balance loop |

Detailed mechanical arrangement, dimensions, mass properties, actuator models, and electrical ratings must be verified against CAD and calculations. Preliminary modelling values are not frozen hardware specifications.

## Objectives

1. Finalise a manufacturable six-DOF wheeled-biped mechanical design.
2. Develop and validate kinematic and dynamic models.
3. Size and select wheel motors, leg actuators, power electronics, and sensors.
4. Build a MuJoCo model and validate the reduced wheeled-inverted-pendulum balance model.
5. Implement fixed-configuration LQR, then integrate wheel and leg control.
6. Fabricate, assemble, and experimentally evaluate the prototype.
7. Investigate height-dependent or gain-scheduled LQR after the baseline controller is stable.

## Control development strategy

1. Estimate pitch and wheel motion using the IMU and wheel encoders.
2. Balance at a fixed leg configuration using a reduced WIP model and LQR.
3. Add wheel velocity and differential-yaw control.
4. Add leg joint control and controlled body-height changes.
5. Evaluate height-dependent or gain-scheduled LQR against fixed-gain LQR.

**Future research — reinforcement learning:** RL-based terrain interpretation or supervisory mode selection remains an interesting future extension. It is not part of the committed prototype or core deliverables. Revisit it only after the mechanical platform and classical control baseline work reliably, and if time and mentor approval permit.

## Project milestones

| Milestone | Target |
|---|---|
| Review 1 | Completed; mentor feedback received in December 2026 |
| Review 2 | 12 February 2027 |
| Final review / demonstration | Mid-March 2027 |

See the [roadmap](docs/roadmap.md) for development phases and [progress tracker](docs/progress.md) for actual status.

## Repository guide

- [Project decisions](docs/project_decisions.md) — confirmed, provisional, and pending technical choices.
- [Progress tracker](docs/progress.md) — completed work, review feedback, blockers, and next actions.
- [Roadmap](docs/roadmap.md) — target milestones.
- [Meeting minutes](docs/meeting_minutes.md) — discussion records and mentor feedback.
- [Work breakdown](docs/work_breakdown.md) — eight consolidated work bins.
- [Team strengths](docs/team_strengths.md) — team skill matrix.
- [Literature survey](research/literature_survey.md) — paper assignments and comparison matrix.
- [Project rules](project_rules.md) — collaboration conventions.

## Engineering workspace

Create technical folders only when the corresponding work produces real files. Intended grouping:

\`\`\`text
engineering/
├── mechanical/       # CAD, drawings, fabrication files
├── modelling/        # Kinematics, dynamics, MATLAB and calculations
├── simulation/       # MuJoCo models and simulation results
├── control/          # Controller design, implementation and tuning
├── electronics/      # Schematics, firmware and wiring
└── experiments/      # Test procedures, logs, datasets and plots
\`\`\`

Do not add empty folders or duplicate planning documents. Keep the project record concise and link technical evidence where it is produced.

## Constraints and working principles

- Budget target: below ₹10,000.
- Target overall robot height: below 0.50 m.
- Fabrication access: 3D printing, CNC, lathe, milling, welding, and sheet-metal work.
- Keep the real-time balance loop on the microcontroller.
- Distinguish selected items from provisional assumptions and pending selections.
- Support engineering claims with calculations, CAD, simulation, or experimental evidence.
- Prioritise safe, incremental testing and preserve a working baseline before adding advanced features.

## Team

Shanmukha, Rakesh, Surya, and Uma.

This README describes the current project direction. Update it when an important scope or architecture decision is formally accepted.
