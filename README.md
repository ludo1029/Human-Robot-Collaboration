# 🤖 SO-101 Modular Bimanual Test Bench & Sim-to-Real Hardware Setup

> **Context:** Semester Project at **Reutlingen University** (*Hochschule Reutlingen*, Sept. 2026 – Feb. 2027)  
> **Hardware Base:** Dual **SO-101** Open-Source Robotic Arms (6-DOF per arm, actuated by **Feetech STS3215** serial bus servos)  
> **Goal:** Design, source, and manufacture a modular, transportable, table-independent robotics test bench to streamline **Leader/Follower teleoperation** and **Sim-to-Real** deployment (**NVIDIA Isaac / LeRobot**).

---

## 📋 Project Overview & System Architecture

<p align="center">
  <img src="tout.jpg" alt="Full Modular Test Bench CAD Assembly" width="75%" />
</p>

Deploying bimanual manipulation policies from simulation (NVIDIA Isaac) to physical hardware requires strict geometric repeatability without permanently bolting equipment to a single lab bench. This setup solves portability and spatial calibration through a self-contained aluminum-extrusion frame:

- **Table-Independent Modular Frame:** Built using **item** T-slot aluminum profiles, guide rollers, and complete Bill of Materials (BOM) sourcing. The sliding rail mechanism allows precise adjustment of the center-to-center distance between both SO-101 arms while keeping them rigidly co-planar.
- **Non-Invasive Bench Mounting:** Combines vacuum pump suction cups (for rigid clamping on smooth lab benches) and polyurethane Nano-Grip gel pads (for vibration damping and friction on textured surfaces) — independent of table thickness and requiring zero drilling.
- **Joint vs. Spatial Calibration:** While servo joint calibration remains valid anywhere during Leader/Follower teleoperation, locking the arms and cameras onto a single rigid frame preserves spatial coordinate frames across room moves, eliminating repetitive hand-eye recalibration for autonomous Sim-to-Real tasks.

---

## 🛠️ Mechanical Subsystems & Engineering Highlights

### 1. Topology-Optimized Sliding Carriage (`Chariot`)
To minimize moving mass while maintaining torsional stiffness on the aluminum rail, the base carriage plate underwent **Topology Optimization** in Fusion 360 before final CAD redesign and multi-material 3D printing (with brass heat-set threaded inserts):

<p align="center">
  <img src="opti%20topo%20simu.jpg" alt="Topology Optimization Load Path Simulation" width="48%" />
  <img src="opti%20topo%20piece%20finale.png" alt="Redesigned Carriage Plate CAD" width="48%" />
</p>

<p align="center">
  <img src="Chariot.png" alt="Carriage Assembly with V-Groove Rollers and Quick-Release Clamps" width="48%" />
  <img src="IMG_0884.jpg" alt="3D-Printed Carriage Plate with Heat-Set Inserts" width="48%" />
</p>

- **Weight Reduction:** ~50% mass reduction compared to a solid plate while preserving direct load paths between the SO-101 base mounting bosses and the four rail roller bearings.
- **Quick-Lock Indexing:** Equipped with V-groove guide wheels and indexed clamping levers for rapid repositioning and rigid locking along the **item** rail.

---

### 2. Bimanual Arms (Leader & Follower) & Compliant TPU Gripper
The test bench integrates both the **Leader** arm (for human teleoperation demonstrations) and the **Follower** arm (for autonomous policy execution), upgraded with a custom compliant end-effector:

<p align="center">
  <img src="Bras%20Leader.png" alt="SO-101 Leader Arm CAD" width="48%" />
  <img src="bras%20follower%20+%20Chariot.png" alt="SO-101 Follower Arm Mounted on Sliding Carriage" width="48%" />
</p>

<p align="center">
  <img src="gripperTPU.png" alt="Compliant TPU Gripper CAD" width="45%" />
  <img src="bras%20follower.png" alt="Follower Arm with TPU Gripper" width="48%" />
</p>

- **Compliant TPU Gripper (`gripperTPU.png`):** Redesigned and 3D-printed in flexible **TPU** featuring ribbed flexure cutouts and high-friction serrated jaws. This adds passive mechanical compliance and grip surface conformity when grasping delicate or irregular objects in real-world trials.

---

### 3. Dual Vision Integration (Fixed Workspace & Eye-in-Hand)
To support both global scene perception and close-range manipulation, two custom camera mounts were engineered for **Intel RealSense** depth cameras:

#### A. Indexed Enclosure Wall Mount (Fixed Overhead/Angled View)
<p align="center">
  <img src="camera%20wall%20mount.png" alt="RealSense Wall Mount CAD Assembly" width="48%" />
  <img src="mecanisme.png" alt="Spring-Loaded Ratchet Indexing Mechanism" width="48%" />
</p>

<p align="center">
  <img src="vue%20de%20coupe%2022,5%20degre.png" alt="Cross-Section at 22.5 Degrees" width="48%" />
  <img src="vue%20de%20coupe%2045%20degre.png" alt="Cross-Section at 45 Degrees" width="48%" />
</p>

<p align="center">
  <img src="IMG_0845.jpg" alt="3D-Printed Indexed Wall Mount Prototype" width="45%" />
  <img src="IMG_0886.jpg" alt="Bearing and Spring Detent Mechanism Close-Up" width="45%" />
</p>

- **Discrete Angular Indexing (`22.5°` & `45°`):** Incorporates an **SKF 608 ball bearing** pivot paired with a spring-loaded locking pawl and notched detent teeth, allowing tool-free, repeatable camera tilt adjustments inside the enclosure without losing angular calibration.

#### B. Eye-in-Hand Wrist Mount & Full Physical Prototype
<p align="center">
  <img src="EB1A17B6-561F-45EF-8449-71ABDECD8487.jpg" alt="Eye-in-Hand RealSense Wrist Mount on SO-101" width="48%" />
  <img src="07CE6F7C-D6E7-4968-83DD-864F21316A5B.jpg" alt="Assembled Physical SO-101 Arm on Optimized Carriage" width="48%" />
</p>

- **Eye-in-Hand Mount (`EB1A17B6-561F-45EF-8449-71ABDECD8487.jpg`):** Lightweight ventilated shroud mounted directly onto the wrist link of the SO-101 Follower arm, maintaining a constant rigid transform between the optical sensor and the TPU gripper regardless of bench placement.

---

## 📂 Repository Contents

- `README.md` — Project overview, mechanical design documentation, and hardware build showcase.
- `/CAD/` — SolidWorks / Fusion 360 assemblies and parts (carriage, indexed camera mount, Eye-in-Hand bracket, TPU gripper, enclosure frame).
- `/STL/` — Ready-to-print STL files (PLA/PETG structural parts & TPU flexible gripper).
- `/BOM/` — Complete Bill of Materials with **item** aluminum profiles, fasteners, bearings, rollers, and pricing.
- `/images/` — CAD renders, FEA/topology optimization plots, and physical build photos.

---

## 🎓 Context & Skills Mobilized

- **Institution:** Reutlingen University (*Hochschule Reutlingen*) — Semester Project (2026–2027)
- **Key Competencies:** Robotics Hardware Integration, Topology Optimization & Generative Design, Multi-Material Additive Manufacturing (PLA/PETG/TPU), Mechanical Indexing Mechanisms, Eye-in-Hand / Fixed Vision Calibration, and Sim-to-Real Workflows (**NVIDIA Isaac / LeRobot**).
