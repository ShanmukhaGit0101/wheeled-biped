# Design and Control of a Wheeled Mobile Robot
## Mini Project – First Review | Team Slide Content Guide

**Date:** 18 December 2026  
**Department:** Mechanical Engineering – Automation and Robotics  
**Institution:** Amrita Vishwa Vidyapeetham, Coimbatore

---

## Team Division Overview

| Member | Assigned Slides / Sections |
| :--- | :--- |
| **Shanmukha Vinayak M** | Objectives (Slide 6), Novelty of the Work (Slide 7), Research Gap (Slide 15) |
| **Rakesh** | Introduction (Slide 3), Problem Formulation (Slide 4), Motivation (Slide 5) |
| **Surya** | Literature Review – Overview (Slide 8), Future Work (Slide 18), Gantt Chart (Slide 19), References (Slide 20) |
| **Uma** | Comparative Summary (Slide 14), Proposed Work (Slide 16), Summary (Slide 17) |

*(Note: Coordinate together on Slide 1 – Title & Team Details, Slide 2 – Agenda, and Slides 9–13 – Individual Literature Review Papers.)*

---

## 1. Shanmukha Vinayak M
**Assigned:** Objectives, Novelty, Research Gap

### Slide 6 — Objectives
* **Primary Objective:**
  To design, model, and develop a wheeled-biped mobile robot with adaptive leg configurations and an RL-based supervisory control framework.
* **Secondary Objectives:**
  1. Develop a 6-DOF wheeled-biped mechanical configuration (2 wheels, 2 hips, 2 knees).
  2. Establish the kinematic and dynamic models of the robot.
  3. Implement terrain perception to identify relevant ground variations.
  4. Develop an RL-based supervisory controller for Cruise and Adapt mode selection.
  5. Implement low-level control for wheel motion, leg posture, and chassis stability.
  6. Validate the robot through simulation and physical prototype testing.

### Slide 7 — Novelty of the Work
* **Proposed Contribution:** *RL-Based Cruise Adaptive Supervisory Control for a Wheeled Biped*
* **Core Pipeline (Show as a block diagram):**
  1. **Terrain Perception:** Extract terrain height variations and geometric features.
  2. **RL Supervisory Controller:** Selects the appropriate operating mode.
  3. **Mode Execution:**
     * **CRUISE MODE:** Normal wheeled locomotion with nominal leg posture.
     * **ADAPT MODE:** Leg-posture and chassis-configuration adjustment.
  4. **Low-Level Control:** Wheel and joint control with stability regulation.
* **Difference from Existing Approaches:**
  * Moves beyond fixed locomotion modes.
  * Uses perception information for RL-based supervisory decisions.
  * Separates high-level mode selection from low-level motor control.
  * Combines wheeled mobility with adjustable leg behaviour.
* **Expected Improvement:** Improved terrain adaptability while maintaining stable wheeled locomotion and continuous wheel contact.

### Slide 15 — Research Gap
* **Limitations in Existing Work:**
  * Existing wheeled-biped studies focus heavily on mechanical design, dynamic modelling, and whole-body stability.
  * Terrain-adaptive controllers demonstrate posture and height adjustment, but autonomous selection of locomotion behaviour remains a key control challenge.
  * RL-based locomotion studies explore learned terrain responses, but their supervisory decision-making strategies need further investigation.
  * Perception and low-level locomotion control are often treated as separate subsystems.
* **Identified Research Gap:**
  Developing an integrated supervisory framework that uses terrain perception and reinforcement learning to select between **Cruise** and **Adapt** modes, while coordinating wheeled locomotion and articulated leg control.
* **Comparison Visual:**
  * *Existing:* Fixed or predefined locomotion behaviour.
  * *Proposed:* Perception-informed RL supervisory mode selection with coordinated low-level control.

---

## 2. Rakesh
**Assigned:** Introduction, Problem Formulation, Motivation

### Slide 3 — Introduction
* **Background:**
  * Wheeled-legged robots combine the mobility of wheeled platforms with the adaptability of articulated legs.
  * Wheels provide efficient locomotion on relatively smooth surfaces.
  * Articulated legs enable changes in chassis height and posture to accommodate terrain variations.
  * Coordinated wheel and leg control is essential for maintaining stability and mobility.
* **Importance:**
  * Improves mobility across varying ground conditions.
  * Provides adjustable chassis height and posture.
  * Offers a practical compromise between conventional wheeled and legged locomotion.
* **Applications (Include 3 icons/images):**
  1. Industrial automation
  2. Rough-terrain mobility
  3. Search and rescue
* **Closing Line:** *The project focuses on developing a compact wheeled-biped platform with adjustable leg configurations and intelligent supervisory control.*

### Slide 4 — Problem Formulation
* **Problem Definition:**
  Conventional wheeled mobile robots are efficient on smooth surfaces but have limited ability to accommodate variations in terrain elevation. Wheeled-biped configurations provide additional adaptability through articulated legs, but require coordinated control of wheel motion, leg posture, and chassis stability.
* **Existing Challenges:**
  1. Maintaining chassis stability during terrain variations.
  2. Coordinating wheel locomotion with articulated leg movements.
  3. Determining when leg adaptation is necessary.
  4. Implementing effective control within limited actuator and computational resources.
* **Scope and Constraints (Use a table):**
  * **Robot configuration:** Two wheels + two articulated legs (6 DOF: 2 wheels, 2 hips, 2 knees)
  * **Target height:** Approximately 800 mm
  * **Locomotion:** Differential wheeled drive
  * **Control approach:** RL-based Cruise–Adapt supervisory control
  * **Simulation:** ROS 2 Humble, Gazebo
  * **Budget:** Below ₹10,000
  * **Initial terrain scope:** Controlled terrain-height variations with continuous wheel contact

### Slide 5 — Motivation
* **Why This Problem Is Chosen:**
  * Conventional wheeled robots have limited adaptability to changes in ground elevation.
  * Wheeled-biped configurations offer an additional degree of terrain adaptability through articulated legs.
  * Fixed control strategies may not be suitable for all terrain conditions.
  * An intelligent supervisory controller can select suitable locomotion behaviour based on environmental perception.
* **Practical & Industrial Relevance:**
  * Autonomous material transportation
  * Mobile robotic inspection
  * Navigation across uneven industrial floors
  * Adaptive robotic mobility in semi-structured environments
* **Key Motivation Statement:** *To develop a wheeled mobile platform that combines efficient wheeled locomotion with intelligent leg adaptation for improved mobility across varying terrain conditions.*

---

## 3. Uma
**Assigned:** Comparative Summary, Proposed Work, Summary

### Slide 14 — Comparative Summary
Build a compact comparison table covering the 5 core papers reviewed in Slides 9–13:

| Paper (Author, Year) | Modeling / Platform | Control Scheme | Key Result | Main Limitation |
| :--- | :--- | :--- | :--- | :--- |
| Qian et al., 2026 | Bipedal wheeled-legged, variable height | RL-enabled terrain adaptation | Adaptive posture on uneven terrain | Needs clearer high-level supervisory mode logic |
| Zhao et al., 2025 | Bio-inspired wheeled-biped | Variable-height balance & motion control | Stable height modulation | Limited perception-driven switching |
| He et al., 2025 | Wheel-legged platform | Residual Policy Optimization (TRPO) | Stable & agile locomotion | High-level Cruise/Adapt supervision not isolated |
| Klemm et al., 2020 (*Ascento*) | Kinematic loops + contact constraint | 400 Hz Hierarchical QP-WBC + LQR | Recovers from 2 kg impact; 0.20 m step | Assumes flat normals & left-wheel contact |
| Zhang et al., 2022 (*SR600-II*) | Height-varying WIP | IK height + 200 Hz parameter-varying LQR | Survives 132 N impact; WtF transition | Symmetric sagittal motion; no perception trigger |

*(Note: Swap any row if your team decides to feature a different paper from Slides 9–13.)*

### Slide 16 — Proposed Work
* **Proposed Methodology (6 Steps):**
  1. **Mechanical Design:** 6-DOF wheeled-biped structure and actuator integration.
  2. **Kinematic and Dynamic Modelling:** Derive robot models and validate motion in MATLAB.
  3. **Terrain Perception:** Extract terrain height and geometric features using a depth sensor.
  4. **RL Supervisory Controller:** Use perceived terrain information to select Cruise or Adapt mode.
  5. **Low-Level Control:** Execute wheel motion, leg posture, and chassis stability control.
  6. **Simulation and Validation:** Evaluate performance in Gazebo and on the physical prototype.
* **Tools and Technologies (Use a table):**
  * **CAD & Mechanical Design:** SolidWorks
  * **Kinematics & Dynamics:** MATLAB
  * **Robot Simulation:** ROS 2 Humble, Gazebo
  * **Reinforcement Learning:** Python, PyTorch
  * **Robot Control:** ROS 2, `ros2_control`
  * **Perception:** Depth camera, point-cloud processing
  * **Prototyping:** 3D printing, machining, and fabrication

### Slide 17 — Summary
* **Problem:** Conventional wheeled robots have limited adaptability to terrain variations, while wheeled-bipeds require coordinated wheel-leg control to maintain stability.
* **Proposed Work:** Design and develop a 6-DOF wheeled-biped mobile robot with adjustable leg configurations.
* **Proposed Novelty:** RL-Based Cruise Adaptive Supervisory Control for a Wheeled Biped.
* **Research Gap:** Investigating the integration of terrain perception and RL-based mode selection with coordinated wheel-leg control.
* **Expected Outcome:** A functional wheeled-biped prototype capable of selecting suitable locomotion behaviour and adapting its leg configuration to terrain variations.

---

## 4. Surya
**Assigned:** Literature Review Overview, Future Work, Gantt Chart, References

### Slide 8 — Literature Review: Overview
Include a compact table with the 5 key papers (title, year, relevance):

| No. | Paper | Year | Relevance |
| :---: | :--- | :---: | :--- |
| 1 | Reinforcement Learning-Enabled Terrain Adaptation for Bipedal Wheeled-Legged Robots with Height Adjustment Capability | 2026 | RL-based terrain adaptation |
| 2 | Design and Control of a Bio-Inspired Wheeled Bipedal Robot | 2025 | Variable-height wheeled-biped control |
| 3 | Residual Policy Optimization With Trust Region Constraints: A Learning Framework for Stable and Agile Wheel-Legged Locomotion | 2025 | Learning-based locomotion stability |
| 4 | LQR-Assisted Whole-Body Control of a Wheeled Bipedal Robot With Kinematic Loops | 2020 | Conventional balance and whole-body control |
| 5 | Autonomous Navigation of Underactuated Bipedal Robots in Height-Constrained Environments | 2023 | Perception-based planning & variable-height control |

* **Literature Review Focus:** Mechanical design & modelling, terrain adaptation, RL for locomotion, perception-driven supervisory control, and coordinated wheel-leg stability.

### Slide 18 — Future Work
* **Plan for the Next Review:**
  1. Complete literature review and finalize comparison with closest competing methods.
  2. Finalize mechanical configuration and component selection.
  3. Complete actuator sizing and Bill of Materials (BOM).
  4. Develop CAD assembly and validate mechanical feasibility.
  5. Complete kinematic and dynamic modelling.
  6. Establish baseline Cruise and Adapt controllers.
  7. Develop terrain perception and RL supervisory architecture.
  8. Begin simulation and prototype integration.
* **Expected Deliverables:** Finalized mechanical design & BOM, validated mathematical model, working baseline controllers, initial perception & RL integration in simulation.

### Slide 19 — Gantt Chart (Dec 2026 – Mar 2027)

| Milestone | Dec '26 | Jan '27 | Feb '27 | Mar '27 |
| :--- | :---: | :---: | :---: | :---: |
| Literature review | ● | | | |
| Mechanical design and BOM | ● | ● | | |
| CAD and fabrication | | ● | ● | |
| Kinematic / dynamic modelling | ● | ● | | |
| Baseline control development | | ● | ● | |
| Terrain perception | | ● | ● | |
| RL supervisory controller | | | ● | ● |
| Simulation and integration | | | ● | ● |
| Physical testing and validation | | | | ● |
| Final documentation | | | | ● |

### Slide 20 — References
1. T. Qian, S. Zhou, H. Huang, C. Ye, H. Jing, and S. Liu, "Reinforcement Learning-Enabled Terrain Adaptation for Bipedal Wheeled-Legged Robots with Height Adjustment Capability," *2026 IEEE 19th International Conference on Advanced Motion Control (AMC)*, 2026, doi: 10.1109/AMC67705.2026.11435832.
2. H. Zhao, L. Yu, S. Qin, G. Jin, and Y. Chen, "Design and Control of a Bio-Inspired Wheeled Bipedal Robot," *IEEE/ASME Transactions on Mechatronics*, vol. 30, no. 4, pp. 2461–2472, 2025.
3. N. He, Z. Yang, X. Fan, W. Que, S. Liu, H. Xu, C. Bu, and B. Zhang, "Residual Policy Optimization With Trust Region Constraints: A Learning Framework for Stable and Agile Wheel-Legged Locomotion," *IEEE Transactions on Automation Science and Engineering*, vol. 22, pp. 23352–23365, 2025, doi: 10.1109/TASE.2025.3620908.
4. V. Klemm, A. Morra, L. Gulich, D. Mannhart, et al., "LQR-Assisted Whole-Body Control of a Wheeled Bipedal Robot With Kinematic Loops," *IEEE Robotics and Automation Letters*, vol. 5, no. 2, Apr. 2020.
5. C. Zhang, T. Liu, S. Song, J. Wang, and M. Q.-H. Meng, "Dynamic wheeled motion control of wheel-biped transformable robots," *Biomimetic Intelligence and Robotics*, vol. 2, no. 2, 100027, 2022, doi: 10.1016/j.birob.2021.100027.
6. Z. Cui, Y. Xin, S. Liu, X. Rong, and Y. Li, "Modeling and Control of a Wheeled Biped Robot," *Micromachines*, vol. 13, no. 5, 747, 2022, doi: 10.3390/mi13050747.

*(Add the 2023 height-constrained autonomous navigation citation here if it is included in Slide 8.)*

---

## Consistency Check for the Whole Team
Before exporting the final deck, make sure every slide uses the same wording:
* **Project Title:** Design and Control of a Wheeled Mobile Robot
* **Research Novelty:** RL-Based Cruise Adaptive Supervisory Control for a Wheeled Biped
* **Architecture Flow:** Perception (terrain info) $\rightarrow$ RL Supervisor (Cruise / Adapt mode) $\rightarrow$ Low-level controllers (execute mode)
* **Operating Constraint:** Continuous wheel contact is the initial operating scope
* **Sequence:** RL training comes *after* baseline Cruise and Adapt controllers are established
