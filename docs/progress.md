# Project Progress Tracker

Use this file as the concise, chronological record of project progress. Separate completed work from plans. Link commits, CAD revisions, calculations, simulation runs, photographs, and test reports when available.

## Current status — 28 December 2026

| Area | Current status |
|---|---|
| Project stage | Post-Review 1; detailed design, modelling, and prototype preparation |
| Robot configuration | Working six-DOF configuration: two wheels, two hips, two knees |
| Mechanical design | Detailed CAD and mechanism finalisation remain priorities |
| Kinematics | Initial equations drafted; verification and complete analysis pending |
| Dynamics | MATLAB modelling planned; reduced WIP model is the first priority |
| Component sizing / BOM | Wheel-motor direction identified; leg actuator selection awaits torque calculations |
| Simulation | MuJoCo selected; robot model and controller validation remain to be developed |
| Control | Fixed-leg balancing with LQR is the first control target |
| Electronics | Teensy primary, STM32 alternative; MPU6050 selected for initial sensing |
| Hardware | Prototype fabrication and integration remain ahead |
| RL | Retained as a possible future extension; excluded from core deliverables for now |

## Review 1 — 24 December 2026: feedback and scope update

### Mentor feedback
- Remove reinforcement learning from the immediate implementation scope because it is too ambitious for the current project schedule and prototype priorities.
- Prioritise completing the mechanical CAD design and developing a physical prototype.
- Focus the next development phase on a feasible control implementation and experimental validation.

### Resulting project direction
- The core project remains the design, modelling, and control of a wheeled-biped robot.
- Establish a stable baseline balance controller at a fixed leg configuration before adding leg-posture adaptation.
- Use a reduced wheeled-inverted-pendulum model for the first LQR development and validation.
- Progress towards coordinated wheel and leg control, then evaluate controlled height changes and height-dependent/gain-scheduled LQR.
- Prioritise planar-surface experiments for core validation.
- Keep reinforcement learning as a future research extension, not a deleted topic and not a dependency for the final prototype. Reconsider it only if the baseline system is working, time remains, and the mentor agrees.

### Actions arising from the review
- [ ] Complete and verify the mechanical CAD assembly.
- [ ] Extract realistic masses, centres of mass, and inertias from CAD.
- [ ] Complete wheel-drive and leg-actuator sizing calculations.
- [ ] Prepare a costed BOM and check component availability.
- [ ] Derive and validate the reduced WIP model.
- [ ] Set up the MuJoCo model in stages, starting with the balancing model.
- [ ] Design and validate the fixed-configuration LQR controller.
- [ ] Prepare the prototype for safe assembly and subsystem testing.

## Current technical selections and pending items

**Selected direction**
- Differential-drive wheeled platform with two articulated legs.
- 12 V geared DC wheel motors with encoders.
- MPU6050 IMU for initial state estimation.
- MuJoCo for physics simulation.
- Teensy as the primary real-time controller direction; STM32 remains an alternative.
- Fixed-leg configuration for initial balance testing.

**Not yet finalised**
- Exact Teensy board and motor-driver model.
- Wheel motor model, gear ratio, continuous torque, rated current, and encoder resolution.
- Hip and knee actuator type/model; selection must follow torque and speed calculations.
- Battery capacity, regulator ratings, wiring, and final power architecture.
- Final CAD dimensions, mass properties, and detailed mechanical joint arrangement.

## Next milestone — Review 2, 12 February 2027

**Target evidence**
- Completed mechanical design and a substantially assembled prototype.
- Verified kinematic model and initial dynamics/WIP model.
- MuJoCo balancing simulation.
- Fixed-configuration LQR design and simulation results.
- Hardware sensor, encoder, motor, and safety checks; initial restrained balancing if the prototype is ready.

## Final review — target mid-March 2027

**Target evidence**
- Integrated six-DOF robot.
- Stable planar-surface balancing and wheeled locomotion.
- Wheel velocity and yaw control.
- Leg posture/height control.
- Evaluation of fixed-gain versus height-dependent/gain-scheduled LQR, if hardware readiness permits.
- Experimental metrics, plots, limitations, and simulation-to-hardware comparison.

RL-based supervisory control and stair/step traversal are optional future extensions, not required milestones.

## Weekly update template

Copy this section for each new update.

### Week of [date]
**Overall status:** On track / At risk / Delayed

**Completed**
- 

**In progress**
- 

**Not started / delayed**
- 

**Evidence**
- Links to commits, CAD, calculations, simulation, photos, or test reports.

**Blockers / risks**
- 

**Decisions required**
- 

**Plan for next week**
- 

**Owner(s):**
