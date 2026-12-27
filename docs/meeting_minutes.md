# Meeting Minutes

A concise record of each project discussion. Technical decisions are maintained separately in [project_decisions.md](project_decisions.md), while current status and review actions are tracked in [progress.md](progress.md).

## 27 November 2026 — Project planning

**Attendees:** Shanmukha, Rakesh, Surya, Uma

**Summary**
- Discussed the wheeled-biped concept, project constraints, expected outcome, and possible architecture.
- Identified mechanical design, drivetrain, dynamics, balance control, and terrain adaptation as the main study areas.
- Divided the literature survey across morphology, actuation, dynamics/control, and locomotion/terrain adaptation.

**Agreements**
- Maintain a shared literature comparison matrix.
- Use literature findings to guide architecture and component selection.

**Actions**

| Action | Owner | Status |
|---|---|---|
| Complete skill matrix | All | Done |
| Collect and review assigned papers | All | Done |
| Update common literature matrix | All | Done |

---

## 4 December 2026 — Literature and technical direction

**Attendees:** Shanmukha, Rakesh, Uma

**Summary**
- Reviewed paper collection and comparison criteria.
- Explored RL-based terrain adaptation as a possible future direction.
- Ran an initial MuJoCo simulation exploration.
- Identified the need for component sizing before finalising hardware.

**Agreements**
- Compare candidate approaches by stability, complexity, and feasibility.
- Establish a feasible baseline controller before advanced RL work.

**Actions**

| Action | Owner | Status |
|---|---|---|
| Complete paper analysis | All | Done |
| Research motors, actuators, and sensors | Rakesh / Surya / Team | Pending |
| Prepare preliminary BOM | Team | Pending |
| Consolidate architecture options | Team | In progress |

---

## 11 December 2026 — Technical progress and Review 1 preparation

**Attendees:** Shanmukha, Rakesh, Surya, Uma

**Summary**
- Drafted initial kinematic equations and planned MATLAB dynamics analysis.
- Discussed the preliminary robot design, motor selection, and terrain scope.
- Considered RL-based terrain adaptation as a candidate research direction.
- Organised the selected papers and presentation content.

**Agreements**
- Continue modelling and mechanical design work.
- Complete the Review 1 presentation and literature comparison.

**Actions**

| Action | Owner | Status |
|---|---|---|
| Continue kinematics/dynamics analysis | Shanmukha / Team | In progress |
| Research motor torque and selection | Rakesh / Surya | Pending |
| Consolidate Review 1 material | All | Done |

---

## 18 December 2026 — Review 1 preparation

**Attendees:** Shanmukha, Rakesh, Surya, Uma

**Summary**
- Consolidated the literature comparison, research gap, and proposed methodology.
- Refined the presentation; the review was rescheduled to 24 December.

**Actions**

| Action | Owner | Status |
|---|---|---|
| Finalise presentation and verify references | All | Done |
| Prepare for review questions | All | Done |

---

## 24 December 2026 — Review 1 and mentor feedback

**Attendees:** Shanmukha, Rakesh, Surya, Uma

**Mentor feedback**
- Remove RL from the immediate implementation scope due to the remaining timeline and project complexity.
- Prioritise detailed CAD design and a physical prototype.
- Narrow the implementation plan to a feasible control and validation path.

**Team direction after the review**
- Prioritise mechanical design, component sizing, fabrication, and prototype development.
- Begin with fixed-leg balancing using a reduced wheeled-inverted-pendulum model and LQR.
- Add wheel locomotion and leg posture control after the balance baseline is established.
- Evaluate height adaptation and gain-scheduled LQR if the prototype and schedule permit.
- Retain RL-based terrain-informed supervisory control as future research; it is deferred, not permanently abandoned.

**Actions**

| Action | Owner | Target |
|---|---|---|
| Revise project plan and technical scope | Team | Immediate |
| Complete CAD and manufacturing design | Team | Before fabrication |
| Calculate actuator requirements and finalise BOM | Team | Before procurement |
| Build and integrate physical prototype | Team | Review 2 |
| Develop reduced WIP model and fixed-LQR baseline | Modelling/control | Review 2 |
| Prepare safe subsystem and balance tests | Team | Before hardware balancing |
