# Meeting Minutes

Use this file to preserve meeting discussions and action items. Record accepted technical choices in docs/project_decisions.md and resulting progress/actions in docs/progress.md.

## Meeting — 27 November 2026

**Purpose:** Project planning, team discussion and literature survey allocation  
**Attendees:** Shanmukha, Rakesh, Surya, Uma

### Agenda
1. Discuss project objectives and expected outcome.
2. Review constraints, including budget, team size and timeline.
3. Discuss possible wheeled-biped configurations.
4. Identify major technical research areas.
5. Allocate literature-survey topics.
6. Discuss individual skills and responsibilities.
7. Establish immediate tasks and deadlines.

### Discussion notes
- Discussed a height-adaptive wheeled-biped concept combining wheeled mobility with articulated legs.
- Identified mechanical design, drivetrain, dynamics, balance control and terrain adaptation as major research areas.
- Discussed selecting a feasible architecture within the ₹10,000 budget.
- Reviewed team strengths and interests.
- Divided the literature survey into four areas: morphology/mechanical design (Rakesh), actuation/drivetrain (Surya), dynamics/balance/control (Shanmukha), and locomotion/terrain adaptation/intelligent control (Uma).
- Agreed to study prior work before finalising the architecture and control approach.

### Decisions
- Distribute literature-survey work across the team.
- Maintain a common literature comparison matrix.
- Finalise mechanical and control architecture after reviewing research findings.

### Action items

| Action | Owner | Due date | Status |
|---|---|---|---|
| Complete individual skill matrix | All members | 27 Nov 2026 | Done |
| Confirm literature work packages | Team | 27 Nov 2026 | Done |
| Identify and collect relevant papers | All members | 4 Dec 2026 | Done |
| Study assigned papers and update matrix | All members | 4 Dec 2026 | Done |

---

## Meeting — 4 December 2026

**Purpose:** Literature review progress and identification of technical approaches  
**Attendees:** Shanmukha, Rakesh, Uma

### Discussion notes
- Reviewed paper collection and screening across the assigned research areas.
- Discussed comparing robot configuration, modelling, control, experimental results and limitations.
- Explored reinforcement-learning-based terrain adaptation as a possible research direction.
- Ran an initial/basic MuJoCo simulation exploration.
- Identified the need to understand mechanical and electrical requirements before selecting components.
- Discussed using literature findings to guide a feasible architecture.

### Decisions
- Continue literature analysis before freezing the architecture.
- Compare control approaches by stability, complexity and suitability.
- Use research findings to guide sensor, actuator and hardware selection.
- Establish a feasible baseline control approach before considering advanced RL implementation.

### Action items

| Action | Owner | Due date | Status |
|---|---|---|---|
| Complete assigned paper analysis and comparison matrix | All members | Next meeting | Done |
| Identify control techniques and limitations | Shanmukha / Uma | Next meeting | Done |
| Research mechanical components and actuators | Rakesh / Surya | Next meeting | Pending |
| Identify sensors and specifications | Team | Next meeting | Pending |
| Prepare preliminary BOM | Team | Next meeting | Pending |
| Discuss architecture using research findings | Team | Next meeting | In progress |

---

## Meeting — 11 December 2026

**Purpose:** Review project progress and plan for Review 1  
**Attendees:** Shanmukha, Rakesh, Surya, Uma

### Discussion notes
- Presented research papers and project progress.
- Discussed reinforcement learning for terrain adaptation.
- Set the preliminary robot height target at approximately 0.50 m; the current design constraint is below 0.50 m.
- Drafted initial kinematic equations.
- Planned dynamics analysis in MATLAB.
- Discussed motor selection, terrain evaluation, and the basic robot design.
- Shortlisted papers and organised the literature review for the first review presentation.

### Decisions and action items
- Continue MATLAB-based dynamics analysis.
- Study RL approaches as a possible research direction, subject to feasibility.
- Complete preliminary design and motor-sizing work.
- Finalise the selected review papers and presentation.

| Action | Owner | Due date | Status |
|---|---|---|---|
| Continue dynamics analysis in MATLAB | Shanmukha / Team | Next meeting | In progress |
| Study RL approaches | Shanmukha / Uma | Next meeting | Done |
| Research motor selection and torque | Rakesh / Surya | Next meeting | Pending |
| Complete basic robot design | Team | Next meeting | In progress |
| Finalise literature review and presentation | All members | Review 1 | Done |

---

## Meeting — 18 December 2026

**Purpose:** Prepare and consolidate the first-review presentation  
**Attendees:** Shanmukha, Rakesh, Surya, Uma

### Discussion notes
- Consolidated selected research papers and key findings.
- Prepared the comparative summary and identified candidate research gaps.
- Organised project progress and technical content for presentation.
- The first project review was postponed to the following week.

### Decisions and action items
- Refine the presentation and verify the literature comparison.
- Prepare for questions from the review panel.
- Present at the rescheduled review.

| Action | Owner | Due date | Status |
|---|---|---|---|
| Refine and finalise Review 1 presentation | All members | Following week | Done |
| Verify literature survey and comparative summary | All members | Following week | Done |
| Prepare for review questions | All members | Following week | Done |

---

## Meeting — 24 December 2026

**Purpose:** Present project progress and receive mentor feedback  
**Attendees:** Shanmukha, Rakesh, Surya, Uma

### Discussion notes
- Presented project progress and the literature review to the mentor.
- The mentor advised removing reinforcement learning from the immediate project implementation scope.
- The immediate priority is to complete the robot's CAD design and develop a physical prototype.
- The project plan needs to be narrowed to a feasible control and implementation path within the remaining semester timeline.

### Decisions / direction after feedback
- Prioritise detailed mechanical CAD, component sizing, fabrication, and prototype development.
- Establish a classical balance-control baseline before attempting advanced control.
- Begin with fixed-leg-configuration balancing and a reduced wheeled-inverted-pendulum model.
- Focus core experimental validation on planar-surface balancing and wheeled locomotion.
- Progress towards coordinated wheel and leg control, controlled height adaptation, and gain-scheduled LQR if the baseline system and schedule permit.
- **RL is deferred, not permanently abandoned.** Retain RL-based terrain-informed supervisory control as future research. Reconsider it only after the core prototype and control framework are functioning, if time remains and the mentor approves.

### Open questions
- Which final leg mechanism and actuator arrangement best fit the CAD, torque requirements, and budget?
- What motor, driver, and battery specifications are required?
- What is the simplest safe route to a repeatable hardware balance demonstration?
- Which height configurations and planar experiments can be validated within the semester?

### Action items

| Action | Owner | Due date | Status |
|---|---|---|---|
| Revise project scope and development plan | Team | Next meeting | In progress |
| Complete and verify robot CAD design | Team | Before fabrication | Pending |
| Calculate actuator requirements and finalise BOM | Team | Before procurement | Pending |
| Develop the physical prototype | Team | Review 2 | Pending |
| Develop reduced WIP model and fixed-LQR baseline | Control/modelling team | Review 2 | Pending |
| Prepare safe subsystem and balancing tests | Team | Before hardware balancing | Pending |

---
