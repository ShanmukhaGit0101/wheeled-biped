# Meeting Minutes

Use this file to preserve meeting outcomes. Record decisions in `docs/project_decisions.md` as well; this file captures the discussion and action items.

## Meeting — 27 November 2026

**Purpose:** Project planning, team discussion and literature survey allocation  
**Attendees:** Shanmukha, Rakesh, Surya, Umaa

### Agenda
1. Discuss the project objectives and expected outcome.
2. Review project constraints, including budget, team size and project timeline.
3. Discuss possible wheeled-biped robot configurations.
4. Identify the major technical areas requiring research.
5. Allocate literature survey topics among team members.
6. Discuss individual skills and responsibilities.
7. Establish immediate tasks and deadlines.

### Discussion notes
- Discussed the concept of a height-adaptive wheeled-biped robot combining wheeled mobility with articulated legs.
- Identified mechanical design, drivetrain, dynamics, balance control and terrain adaptation as the major research areas.
- Discussed the importance of selecting a feasible mechanical architecture within the available budget of ₹10,000.
- Reviewed the team's individual technical strengths and interests.
- Divided the literature survey into four research areas:
  - Bin 1: Robot Morphology and Mechanical Design — Rakesh.
  - Bin 2: Actuation, Drivetrain and Transmission — Surya.
  - Bin 3: Dynamics, Balance and Control — Shanmukha.
  - Bin 4: Locomotion, Terrain Adaptation and Intelligent Control — Umaa.
- Agreed to study existing research papers before finalizing the robot's architecture and control approach.

### Decisions made
- Literature survey work would be distributed among all four team members.
- Each member would identify and study relevant research papers from their assigned area.
- A common literature survey matrix would be maintained to compare research papers.
- Final mechanical and control architecture decisions would be made after reviewing the research findings.

### Open questions
- What mechanical configuration is most suitable for the proposed robot?
- What leg mechanism and drivetrain should be considered?
- Which actuators and sensors would be suitable within the budget?
- What control approach would provide stable and adaptive locomotion?

### Action items
| Action | Owner | Due date | Status |
|---|---|---|---|
| Complete individual skill matrix | All members | 27 Nov 2026 | Done |
| Confirm literature work packages | Team | 27 Nov 2026 | Done |
| Identify and collect two relevant research papers | All members | 4 Dec 2026 | In progress |
| Study assigned research papers | All members | 4 Dec 2026 | In progress |
| Update literature survey matrix | All members | 4 Dec 2026 | Pending |

---

## Meeting — 4 December 2026

**Purpose:** Literature review progress, research paper analysis and identification of suitable technical approaches  
**Attendees:** Shanmukha, Rakesh, Umaa

### Agenda
1. Review the progress of individual literature surveys.
2. Discuss the selected research papers and their relevance to the project.
3. Understand existing approaches for wheeled-biped locomotion.
4. Explore reinforcement learning and terrain adaptation techniques.
5. Identify possible components and technical requirements.
6. Plan the next stage of research and development.

### Discussion notes
- Reviewed the progress of research paper collection and screening based on the assigned research areas.
- Discussed the importance of understanding the methodology, robot configuration, control techniques, experimental results and limitations of each research paper.
- Explored reinforcement-learning-based terrain adaptation for bipedal wheeled robots, particularly its application in handling different terrain conditions.
- Did the basic simulation in MujoCo
- Identified the need to understand the mechanical and electrical requirements before selecting components.
- Discussed how findings from existing research can help establish a suitable control and mechanical architecture for the proposed robot.

### Decisions made
- Continue literature analysis before freezing the robot architecture.
- Compare existing control approaches based on stability, complexity and suitability for the proposed robot.
- Use research findings to identify suitable sensors, actuators and other hardware components.
- Maintain the literature survey matrix with technical details and limitations of the selected papers.
- Prioritize understanding and establishing a feasible baseline control approach before considering advanced reinforcement learning implementation.

### Open questions
- How can reinforcement learning be integrated with conventional control methods?
- What sensors are required for state estimation and terrain adaptation?
- Which actuators and mechanical components meet the project's requirements and budget?
- How can the proposed robot be modelled and validated through simulation?
- What should be the optimal robot height, and what torque requirements need to be considered?

### Action items
| Action | Owner | Due date | Status |
|---|---|---|---|
| Complete assigned research paper analysis | All members | Next meeting | In progress |
| Update the literature survey comparison matrix | All members | Next meeting | In progress |
| Identify relevant control techniques and their limitations | Shanmukha / Umaa | Next meeting | In progress |
| Research suitable mechanical components and actuators | Rakesh / Surya | Next meeting | Pending |
| Identify suitable sensors and their specifications | Team | Next meeting | Pending |
| Prepare preliminary BOM | Team | Next meeting | Pending |
| Discuss potential robot architecture based on research findings | Team | Next meeting | Pending |

---

## Meeting — 11 December 2026

**Purpose:** Review project progress and plan tasks for the first review.  
**Attendees:** Shanmukha, Rakesh, Surya, Umaa

### Agenda
1. Review research papers on reinforcement learning and terrain adaptation.
2. Discuss robot dimensions, kinematics, dynamics and motor selection.
3. Review basic mechanical design and simulation plans.
4. Finalize literature survey and select six papers for the first review.
5. Plan preparation of the first-review PPT.

### Discussion notes
- Presented research papers and project progress to the mentor.
- Discussed reinforcement learning for terrain adaptation.
- Finalized preliminary robot height as 50 cm.
- Completed initial kinematic equations.
- Dynamics analysis to be carried out in MATLAB.
- Discussed motor selection and terrain evaluation.
- Basic robot design targeted for completion by next week.
- Shortlist six research papers and classify the literature survey.
- Prepare PPT for the first project review..

### Decisions made
- Proceed with MATLAB-based dynamics analysis.
- Conduct an in-depth study of RL approaches.
- Complete preliminary design and motor selection.
- Develop the robot model after completing calculations.
- Finalize six papers and prepare the literature survey and review PPT.
### Open questions
- Which RL algorithm is suitable?
- What motor torque and specifications are required?
- Which terrains should be considered for testing?
- How will the model be validated?eed to be considered?
- What is the research novelty of our project, and how can we differentiate it from existing work?

### Action items
| Action | Owner | Due date | Status |
|---|---|---|---|
|Complete dynamics analysis in MATLAB |	Shanmukha / Team |	Next meeting |	Pending
|Study RL approaches | Shanmukha / Umaa |	Next meeting |	In progress
|Research motor selection and torque |	Rakesh / Surya |	Next meeting |	Pending
|Complete basic robot design | Team | Next meeting |	In progress
|Shortlist six papers and classify literature |	All members |	First review |	Pending
|Prepare first-review PPT	 | All members |	First review |	Pending

---

## Meeting — 18 December 2026

**Purpose:** Prepare for the first project review and consolidate the presentation.  
**Attendees:** Shanmukha, Rakesh, Surya, Umaa

### Agenda
1. Review the progress of the first-review presentation.
2. Consolidate the literature survey and research findings.
3. Organize the technical content for the review.
4. Plan the remaining preparation before the review.

### Discussion notes
- Worked on preparing the presentation for the first project review.
- Consolidated the selected research papers and their key findings.
- Prepared the comparative summary and identified research gaps from the reviewed papers.
- Organized the project progress and technical content for presentation.
- The first project review was postponed to the following week.

### Decisions made
- Continue preparing and refining the review presentation.
- Use the additional time to verify the research content and improve presentation readiness.
- Attend the first project review the following week.

### Open questions
- Are there any changes required in the presentation based on the final review preparation?
- What feedback and directions will be provided by the review panel?

### Action items
| Action | Owner | Due date | Status |
|---|---|---|---|
| Refine and finalize the first-review PPT | All members | Next week | In progress |
| Verify the literature survey and comparative summary | All members | Next week | In progress |
| Prepare for questions from the review panel | All members | Next week | Pending |
| Present project progress during the review | All members | Next week | Pending |

---

