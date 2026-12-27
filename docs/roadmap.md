# Project Roadmap

**Review 2:** 12 February 2027  
**Final review / demonstration target:** Mid-March 2027

The immediate priority is a working physical prototype and a validated classical balance-control baseline. Mechanical/hardware work and analytical/simulation work should proceed in parallel and converge during integration.

## 1. Milestones

| Period | Phase | Main activities | Exit evidence |
|---|---|---|---|
| Late December 2026 | Scope and design consolidation | Apply Review 1 feedback; verify configuration, coordinate conventions, CAD dimensions, and requirements | Updated decisions, CAD plan, work breakdown |
| Late Dec–early Jan | Mechanical design and engineering analysis | Complete CAD; estimate mass/COM/inertia; derive kinematics and reduced WIP dynamics; calculate wheel and joint requirements | CAD assembly, derivations, preliminary sizing and BOM |
| January 2027 | Fabrication and parallel development | Manufacture chassis/links; procure components; build staged MuJoCo model; develop MATLAB analysis and fixed LQR; prepare Teensy firmware and sensor interfaces | Fabricated subsystems, simulation baseline, controller and firmware tests |
| 1–11 February | Assembly and commissioning | Assemble robot, integrate power and sensors, validate motor/encoder directions, IMU, E-stop and wiring | Safe integrated prototype with documented subsystem checks |
| 12 February | Review 2 | Present mechanical progress, prototype, modelling and initial balancing/control results | Review 2 demonstration, results and action list |
| 13 February–mid-March | Control integration and validation | Integrate wheel velocity/yaw and leg posture control; evaluate height changes and gain-scheduled LQR; run repeatable planar tests | Integrated controller, test dataset, comparison plots and final demonstration |
| Mid-March | Final review | Present design, modelling, implementation, experiments, limitations and future work | Final report, presentation and working demonstration |

Dates are planning targets, not claims that work is complete. Update the roadmap when procurement, fabrication, or review feedback changes the schedule.

## 2. Parallel workstreams

### Mechanical and hardware
- Finalise CAD, dimensions, joint layout, and manufacturing drawings.
- Extract mass properties and verify clearances and mechanical limits.
- Calculate wheel-drive and leg-actuator requirements before purchasing actuators.
- Prepare the BOM, source components, fabricate, assemble, and wire the robot.
- Validate each hardware subsystem before closed-loop balancing.

### Modelling and simulation
- Freeze coordinate frames, generalized coordinates, and sign conventions.
- Complete forward/inverse kinematics and Jacobian validation.
- Derive a reduced fixed-leg wheeled-inverted-pendulum model first.
- Linearise around the upright equilibrium and verify controllability.
- Build MuJoCo progressively: balancing model, articulated leg model, then integrated robot.
- Compare analytical predictions with simulation and, later, hardware observations.

### Control and embedded implementation
- Establish IMU/encoder state estimation.
- Implement fixed-configuration LQR as the first balance controller.
- Add wheel velocity and differential-yaw loops.
- Add joint PD and controlled height regulation after baseline balance.
- Evaluate gain scheduling across selected leg-height configurations.
- Run the real-time balance loop on the microcontroller; use ROS 2/host tools only where useful for higher-level integration, visualisation, or logging.

### Research and documentation
- Maintain the literature survey and design rationale.
- Record mentor feedback and resulting scope changes in progress.md.
- Record accepted technical choices in project_decisions.md.
- Maintain calculations, test procedures, evidence, plots, and review material.

## 3. Control-development sequence

1. **Baseline:** fixed leg posture, state estimation, reduced WIP model, and LQR.
2. **Locomotion:** wheel velocity tracking and differential steering.
3. **Leg coordination:** joint-space PD and controlled body-height changes.
4. **Adaptation:** compare fixed-gain and height-dependent/gain-scheduled LQR.
5. **Optional research extension:** revisit RL-based terrain/supervisory control only after the core robot works, with sufficient time and mentor approval.

The project does not depend on RL, stair climbing, or a terrain-perception subsystem for completion.

## 4. Review deliverables

### Review 2 — 12 February 2027
- Mechanical CAD and fabrication/assembly status.
- Updated BOM and actuator-sizing rationale.
- Kinematic and reduced dynamic model.
- MuJoCo balancing simulation.
- Fixed-configuration LQR design and simulation.
- Hardware subsystem validation and initial balancing evidence, if safe and ready.

### Final review — mid-March 2027
- Integrated wheeled-biped prototype.
- Balance and planar locomotion demonstration.
- Wheel and leg control integration.
- Height adaptation and gain-scheduled LQR evaluation, subject to hardware readiness.
- Quantitative experimental results and limitations.
- Future work, including possible RL-based supervisory control.

## 5. Risks and mitigation

- **Actuator selection before calculations:** do not purchase leg actuators until torque and speed requirements are estimated.
- **Full model complexity:** validate the reduced WIP model before building the full six-DOF simulation.
- **Control integration too early:** validate IMU, encoders, motor directions, and safety independently before balancing.
- **Fabrication delays:** freeze critical geometry and check component lead times early.
- **Over-scoping:** protect the fixed-LQR and working-prototype baseline; advanced adaptation and RL remain secondary.
- **Unsafe testing:** use a restraint/stand for initial balancing, conservative tilt and current limits, and an independent emergency stop.

## 6. Progress tracking

- Actual completed work and review actions: progress.md.
- Accepted technical choices and unresolved decisions: project_decisions.md.
- Consolidated work packages: work_breakdown.md.
- Meeting discussion records: meeting_minutes.md.
