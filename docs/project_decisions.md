# Project Decisions

This is the authoritative record of technical choices. Distinguish **selected**, **provisional**, **planned**, and **TBD** items. A planned controller or component is not a completed implementation or a purchased part.

## 1. Project definition and constraints

| Item | Current direction | Status / notes |
|---|---|---|
| Project title | Design and Control of a Wheeled Mobile Robot | Working project title |
| Platform | Wheeled-biped with two driven wheels and two articulated legs | Working configuration |
| Degrees of freedom | 6 total: 2 wheels, 2 hips, 2 knees | Current configuration |
| Main objective | Design, model, build, and control a compact wheeled-biped robot | Current scope |
| Target overall height | Below 0.50 m | Design constraint |
| Budget | Below ₹10,000 | Project constraint |
| Team | Four members | Confirmed |
| Primary operating/test scope | Planar-surface balance and wheeled locomotion; controlled height changes as a later stage | Core validation direction |
| Final demonstration | Working prototype and experimentally supported control results | Target |

## 2. Mechanical and actuation decisions

| Item | Current direction | Status / notes |
|---|---|---|
| Wheel arrangement | Differential drive | Selected |
| Wheel motors | 12 V geared DC motors with encoders | Motor model and gear ratio TBD |
| Leg actuators | Hip and knee actuators selected after torque/speed calculations | TBD; do not purchase before sizing |
| Leg mechanism | Final linkage and joint arrangement | Under design |
| Mechanical dimensions | Verify against current CAD | Not frozen |
| Mass properties | Extract from CAD and validate | Pending |
| Fabrication | Use available 3D printing, CNC, lathe/milling, welding and sheet-metal facilities as appropriate | Available facilities |

## 3. Electronics and sensing

| Item | Current direction | Status / notes |
|---|---|---|
| Real-time controller | Teensy primary; STM32 secondary alternative | Direction selected; exact board TBD |
| IMU | MPU6050 | Selected for initial prototype |
| Wheel feedback | Motor encoders | Required; exact resolution TBD |
| Motor drivers | Select from motor rated/peak current requirements | TBD |
| Battery and power rails | Size after actuator and current budget | TBD |
| Emergency stop | Independent hardware E-stop / power interruption | Required design item |
| Balance-loop execution | Run on microcontroller at a fixed real-time rate | Design direction |
| ROS 2 | Optional for high-level integration, visualisation or logging | Not a dependency for the real-time balance loop |

## 4. Modelling, simulation, and control

| Item | Current direction | Status / notes |
|---|---|---|
| Simulation environment | MuJoCo | Selected |
| Analytical tools | MATLAB for kinematics, dynamics, linearisation and LQR analysis | Planned workflow |
| Coordinate conventions | Chassis reference; hip angle q1 measured from world horizontal; q2 relative to q1 | Existing modelling convention; verify against final CAD |
| First dynamics model | Reduced fixed-leg wheeled-inverted-pendulum (WIP) model | First modelling priority |
| State estimation | IMU and wheel encoder feedback | Planned |
| Initial balance controller | Fixed-configuration LQR | First controller target |
| Wheel locomotion | Velocity control and differential yaw control | Planned after balance baseline |
| Leg control | Joint-space PD / controlled height regulation | Planned after balance baseline |
| Advanced balance | Height-dependent or gain-scheduled LQR | Later development target |
| Reinforcement learning | Retain as a future research extension for possible terrain-informed supervisory control | Excluded from core scope; revisit only if time and mentor approval permit |

## 5. Review and schedule constraints

| Milestone | Date / target |
|---|---|
| Review 1 and mentor feedback | 24 December 2026 |
| Review 2 | 12 February 2027 |
| Final review / demonstration | Mid-March 2027 |

## 6. Decision log

| Date | Decision / update | Status | Rationale / evidence |
|---|---|---|---|
| 24 Dec 2026 | Defer RL from immediate implementation; prioritise CAD, prototype and feasible control | Accepted project direction | Mentor feedback after Review 1 |
| 28 Dec 2026 | Use a fixed-leg WIP + LQR baseline before integrating leg adaptation | Development sequence | Reduces modelling and control integration risk |
| 28 Dec 2026 | Use MuJoCo as the simulation environment | Selected | Current project simulation choice |
| 28 Dec 2026 | Teensy primary, STM32 secondary; MPU6050 for initial IMU | Current hardware direction | Exact board and wiring still require confirmation |

## 7. Open decisions and freeze checklist

- [ ] Freeze detailed mechanical layout and CAD dimensions.
- [ ] Verify coordinate frames and sign conventions against CAD.
- [ ] Complete mass budget, centre of mass, and link/chassis inertias.
- [ ] Calculate wheel motor torque, speed, power, and encoder requirements.
- [ ] Calculate hip/knee torque and speed envelopes.
- [ ] Select leg actuators based on calculations and availability.
- [ ] Select motor drivers, battery, regulators, and wiring.
- [ ] Finalise the emergency-stop and safe-test arrangement.
- [ ] Validate the reduced WIP model and linearisation.
- [ ] Validate fixed-gain LQR in simulation before hardware testing.

Do not mark an item complete until the choice is documented and supported by the relevant calculation, drawing, datasheet, simulation, or test evidence.
