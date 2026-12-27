# Work Breakdown Structure

Eight consolidated work bins define the project's technical responsibilities. Keep individual equations, scripts, drawings, and tests as subtasks within these work packages rather than creating a separate top-level task for each one.

**Tracking rule:** A task is complete only when its deliverable is available and checked. Use GitHub issues only for substantial tasks that need discussion or tracking.

## B01 — System and Mechanical Design

**Objective:** Freeze a compact, manufacturable six-DOF robot configuration.

| Task | Scope | Main deliverable |
|---|---|---|
| SD-01 Requirements and configuration | Operating scope, DOF, target height, budget, safety and interfaces | Requirements sheet |
| SD-02 Mechanical CAD | Chassis, wheels, leg links, joints, actuator packaging and assembly | CAD assembly |
| SD-03 Geometry and mass validation | Dimensions, clearances, joint limits, mass, COM and inertias | Verified parameter sheet |
| SD-04 Manufacturing preparation | Materials, drawings, tolerances and assembly sequence | Fabrication package |

## B02 — Kinematics and Dynamics

**Objective:** Develop the mathematical description needed for design and control.

| Task | Scope | Main deliverable |
|---|---|---|
| MD-01 Kinematic model | Coordinate frames, FK, IK, Jacobian and workspace | Kinematic derivation and tests |
| MD-02 Robot mass and dynamics | Link masses/inertias, COM, energy formulation and equations of motion | Dynamics derivation |
| MD-03 Reduced WIP model | Fixed-leg wheeled-inverted-pendulum equations | Reduced model |
| MD-04 Linearisation and validation | Upright equilibrium, state-space matrices, controllability and consistency checks | Validated linear model |

Preserve the current convention during modelling: chassis reference frame; hip angle q1 measured from world horizontal; knee angle q2 relative to q1. Recheck the convention against final CAD before freezing it.

## B03 — Engineering Calculations and BOM

**Objective:** Convert the design and dynamic model into component requirements.

| Task | Scope | Main deliverable |
|---|---|---|
| ENG-01 Wheel-drive sizing | Required speed, acceleration force, wheel torque, power, gear ratio and encoder needs | Wheel-motor sizing sheet |
| ENG-02 Leg-actuator sizing | Hip/knee static and dynamic torque, speed and duty requirements | Joint-actuator sizing sheet |
| ENG-03 Mechanical sizing | Link loads, shafts, bearings, fasteners and transmission checks | Mechanical calculation sheet |
| ENG-04 Electrical and power sizing | Current budget, drivers, battery, regulators, wiring and runtime | Power budget |
| ENG-05 Component selection and BOM | Compare datasheets, availability, cost and interfaces | Costed BOM |

Do not select or purchase the leg actuators until the torque and speed envelope has been calculated.

## B04 — MATLAB and Analytical Validation

**Objective:** Implement reusable scripts for mathematical analysis and design checks.

| Task | Scope | Main deliverable |
|---|---|---|
| MAT-01 Kinematics scripts | Parameters, FK, IK, Jacobian and workspace | Tested kinematics scripts |
| MAT-02 Dynamics scripts | Mass properties, leg dynamics and reduced WIP equations | Dynamics scripts |
| MAT-03 Control analysis | Linearisation, controllability, LQR design and response | Control-analysis scripts |
| MAT-04 Engineering analysis | Wheel/actuator sizing and parameter sensitivity | Sizing scripts |
| MAT-05 Validation and plots | Numerical test cases, comparisons and reusable plotting | Validation figures and notes |

Keep MATLAB scripts together in the modelling workspace; do not create a separate folder for every script.

## B05 — MuJoCo Simulation

**Objective:** Validate robot physics and control in a staged simulation.

| Task | Scope | Main deliverable |
|---|---|---|
| SIM-01 Environment and model foundation | MuJoCo setup, model parameters and MJCF structure | Reproducible simulation setup |
| SIM-02 Reduced balancing model | Wheel/chassis dynamics and passive behaviour | WIP simulation |
| SIM-03 Articulated robot model | Hip/knee joints, actuators, contacts and sensors | Six-DOF simulation model |
| SIM-04 Controller integration | Fixed LQR, joint PD and later gain scheduling | Integrated controllers |
| SIM-05 Simulation experiments | Balance, disturbances, velocity tracking and height changes | Simulation results and plots |

Build progressively: reduced WIP model first, articulated leg model second, integrated robot last.

## B06 — Control System Design

**Objective:** Develop the control hierarchy from a stable baseline to coordinated wheel-leg behaviour.

| Task | Scope | Main deliverable |
|---|---|---|
| CTRL-01 State estimation | IMU calibration/filtering and encoder-based wheel state | State-estimation design |
| CTRL-02 Baseline balance | Fixed-leg WIP model, LQR weights, stability and saturation | Validated fixed LQR |
| CTRL-03 Wheel locomotion | Velocity tracking and differential yaw control | Wheel controller |
| CTRL-04 Leg posture control | Joint PD and controlled body-height commands | Leg controller |
| CTRL-05 Height-dependent balance | Gain scheduling and comparison with fixed-gain LQR | Adaptive balance evaluation |
| CTRL-06 Supervisory safety | Operating limits, mode transitions, watchdog and fault response | Safety/control supervisor |

Do not begin advanced scheduling until the baseline balance controller is validated.

## B07 — Electronics and Embedded Systems

**Objective:** Implement the real-time controller and reliable electrical interfaces.

| Task | Scope | Main deliverable |
|---|---|---|
| EMB-01 Controller and power architecture | Teensy selection, pin/peripheral plan, drivers, battery and regulators | Electrical architecture |
| EMB-02 Sensor interfaces | MPU6050, encoders, calibration and signal validation | Sensor firmware |
| EMB-03 Motor/actuator interfaces | PWM, direction, current limits and leg actuator communication | Actuator drivers |
| EMB-04 Real-time control firmware | Fixed-rate loop, state estimation, LQR and saturation | Embedded balance firmware |
| EMB-05 Safety and telemetry | E-stop, watchdog, fault handling and data logging | Safety and telemetry functions |

Keep the balance loop on the microcontroller. Do not power motors or servos from the controller board's logic regulator.

## B08 — Fabrication, Integration and Testing

**Objective:** Build the prototype, commission it safely and collect repeatable evidence.

| Task | Scope | Main deliverable |
|---|---|---|
| INT-01 Mechanical fabrication | Chassis, links, wheel mounts, joints and assembly | Mechanical prototype |
| INT-02 Electrical integration | Controller, drivers, battery, IMU, encoders and wiring | Integrated electrical system |
| INT-03 Subsystem checks | Motor direction, encoder counts, IMU, actuator motion and E-stop | Commissioning checklist |
| INT-04 Initial hardware balance | Restrained fixed-leg LQR testing and conservative tuning | Balance test record |
| INT-05 Full integration | Wheel locomotion and leg posture control | Integrated robot |
| INT-06 Experimental validation | Planar balance, velocity tracking, disturbances and height configurations | Test data, metrics and plots |

Initial balancing must use a suitable restraint/stand, conservative tilt and current limits, and an independent emergency stop. Do not conduct first balance tests near stairs or unprotected edges.

## Dependencies and execution order

1. **Design foundation:** B01 establishes geometry and conventions.
2. **Model and size:** B02 and B03 progress together; leg-actuator purchasing waits for B03 sizing.
3. **Analytical baseline:** B04 supports B06; validate the reduced WIP model before full-robot control.
4. **Parallel implementation:** B05 develops simulation while B07 prepares electronics and firmware.
5. **Prototype and validation:** B08 integrates mechanical, electrical, simulation and control outputs.

## Ownership

Assign a primary owner and a reviewer to each task during sprint planning. Use the existing team skill matrix to distribute work; do not treat skill ratings or relative strength weights as workload percentages. Review ownership as project dependencies and availability change.
