# Experiment 1: Analysis and Identification of Suitable Process Models

## 1. Project Title, Team Members and Roles

* **Project Title:** Library Seat and Book Reservation System (Project #2)
* **Course:** BCSE301P Software Engineering Lab (SCOPE, VIT Vellore)
* **Date:** December 10, 2026
* **Team Members & Initial Roles (Experiments 1–3):**
  * **Rohit Pal** — Scrum Master & Repository Owner (manages the Git repository, branch/PR workflow, GitHub Projects board, and `exp1-final` tag submission)
  * **Team Member 2** — Product Owner (maintains scope consistency, user stories, and acceptance criteria across experiments)
  * **Team Member 3** — Architect (leads system design and UML/ERD/DFD modelling in Modelio and draw.io)
  * **Team Member 4** — Quality Lead (reviews cross-experiment diagram consistency and leads testing in Experiment 9)

### Project Actors and Responsibilities

| Actor | Role / Type | What They Do in the Project |
| :--- | :--- | :--- |
| **Student** | Primary User | Searches the book catalog, reserves available books, views real-time floor maps, books a study seat, checks in via QR code within 15 minutes, and renews or cancels bookings |
| **Faculty / Research Scholar** | Primary User | Searches and reserves specialized reference books, books quiet-zone carrels or research rooms for extended slots, and requests priority holds |
| **Librarian** | Operational Staff | Manages book inventory (issue, return, hold queue, overdue fines), verifies physical seat occupancy, and overrides or releases disputed seat holds |
| **Administrator** | System Admin | Configures library floors, seating zones, capacity limits, operating hours, hold-timeout durations (15-minute rule), and user role permissions |
| **Notification Service** | External System | Sends automated email/SMS/push alerts for expiring 15-minute seat holds, auto-cancellations, book pickup readiness, and overdue reminders |
| **University SSO / Auth Service** | External System | Authenticates students, faculty, and staff credentials against institutional campus directory records |

---

## 2. Project Description

The **Library Seat and Book Reservation System** is a web and mobile-responsive platform built for campus students, faculty, and library staff to eliminate seat hogging and streamline book borrowing during peak academic hours. Users can browse live floor-wise seat availability, reserve a specific study seat, and search or place holds on physical library books in real time. To prevent unattended reservations from blocking scarce seating during exam periods, the system enforces an automated **15-minute check-in timer**: if a student fails to scan the desk QR code within 15 minutes of their reserved slot starting, the hold automatically expires and releases the seat back into the public pool while notifying waitlisted users.

---

## 3. Project Characteristics

Each characteristic is rated from **1 (Low)** to **5 (High)** based on the operational realities of a campus library system:

* **Requirement clarity — 4 / 5:** Core workflows such as book catalog search, seat booking, and librarian check-in/return are well understood by students and library staff.
* **Expected requirement change — 4 / 5:** Policies around grace periods, peak-exam booking quotas, penalty rules for repeated no-shows, and UI floor-map layouts are likely to evolve after user testing.
* **Technical risk — 3 / 5:** Handling concurrent seat reservations without double-booking and running reliable background timers for 15-minute auto-expiry introduces moderate concurrency and state-management risk.
* **Need for early delivery — 4 / 5:** Delivering a working seat-reservation module early allows campus users to pilot seat check-ins before exam weeks while book-reservation features are added incrementally.
* **Availability of users for feedback — 5 / 5:** Students, research scholars, and librarians are directly accessible on campus every day for rapid usability feedback.
* **Need for formal documentation or compliance — 2 / 5:** Aside from standard institutional login authentication, the platform has low regulatory or safety-critical compliance overhead.

---

## 4. Models Considered

Five candidate process models were shortlisted from the lab manual for evaluation:

* **Waterfall:** A linear sequential model where requirements, design, implementation, testing, and deployment happen once in strict order without revisiting earlier phases.
* **V-Model:** An extension of Waterfall that pairs every development stage with a corresponding verification and validation test phase, emphasizing strict traceability.
* **Incremental Model:** Divides the system into planned functional builds (such as Seat Reservation first, followed by Book Reservation and Analytics), delivering usable subsets early.
* **Prototyping Model:** Focuses on building a rapid interactive UI mockup to clarify seat-map selection and check-in workflows with users before finalizing full system engineering.
* **Scrum (Agile):** An iterative and incremental framework organized into fixed-length sprints backed by a prioritized product backlog, daily stand-ups, sprint reviews, and retrospectives.

---

## 5. Weighted Decision Matrix with Calculation

Weights were assigned across six selection criteria totaling **100**, and each shortlisted model was scored from **1 (poor fit)** to **5 (excellent fit)** specifically for the Library Seat and Book Reservation project:

| Selection Criterion | Weight | Waterfall | V-Model | Incremental | Prototyping | Scrum (Agile) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Handles changing requirements** | 25 | 1 | 1 | 3 | 4 | 5 |
| **Early working release** | 20 | 1 | 1 | 4 | 3 | 5 |
| **Frequent user feedback** | 20 | 1 | 1 | 3 | 5 | 5 |
| **Risk & concurrency control** | 15 | 2 | 3 | 3 | 2 | 4 |
| **Fits a 4-person student team** | 10 | 4 | 3 | 4 | 3 | 4 |
| **Documentation and traceability** | 10 | 5 | 5 | 3 | 2 | 2 |
| **Total Weight / Weighted Score (out of 5)** | **100** | **1.85** | **1.90** | **3.30** | **3.40** | **4.45** |

### Step-by-Step Calculation

Formula:
$$\text{Weighted Score} = \frac{\sum (\text{Weight} \times \text{Score})}{100}$$

* **Waterfall:**
  $$\frac{(25 \times 1) + (20 \times 1) + (20 \times 1) + (15 \times 2) + (10 \times 4) + (10 \times 5)}{100} = \frac{25 + 20 + 20 + 30 + 40 + 50}{100} = \frac{185}{100} = \mathbf{1.85}$$

* **V-Model:**
  $$\frac{(25 \times 1) + (20 \times 1) + (20 \times 1) + (15 \times 3) + (10 \times 3) + (10 \times 5)}{100} = \frac{25 + 20 + 20 + 45 + 30 + 50}{100} = \frac{190}{100} = \mathbf{1.90}$$

* **Incremental:**
  $$\frac{(25 \times 3) + (20 \times 4) + (20 \times 3) + (15 \times 3) + (10 \times 4) + (10 \times 3)}{100} = \frac{75 + 80 + 60 + 45 + 40 + 30}{100} = \frac{330}{100} = \mathbf{3.30}$$

* **Prototyping:**
  $$\frac{(25 \times 4) + (20 \times 3) + (20 \times 5) + (15 \times 2) + (10 \times 3) + (10 \times 2)}{100} = \frac{100 + 60 + 100 + 30 + 30 + 20}{100} = \frac{340}{100} = \mathbf{3.40}$$

* **Scrum (Agile):**
  $$\frac{(25 \times 5) + (20 \times 5) + (20 \times 5) + (15 \times 4) + (10 \times 4) + (10 \times 2)}{100} = \frac{125 + 100 + 100 + 60 + 40 + 20}{100} = \frac{445}{100} = \mathbf{4.45}$$

---

## 6. Selected Model and Justification

**Selected Model:** **Scrum (Agile)** combined with a **1-week Prototyping Sprint (Sprint 0)** (Scrum scored highest at **4.45 / 5.00**, followed by Prototyping at **3.40 / 5.00**).

### Justification

1. **Iterative tuning of seat-hold and penalty rules:** Campus seat-reservation rules—such as adjusting the 15-minute grace window, daily booking caps, or repeat no-show cooldowns—require rapid feedback from students and librarians after real trials, which Scrum accommodates directly through sprint reviews and backlog reprioritization.
2. **Early validation of floor-map and QR UX via Sprint 0 Prototyping:** Visualizing multi-floor library seating layouts and scanning desk QR codes on mobile screens can easily fail if cluttered; starting with a 1-week prototyping sprint lets the team test interactive floor-plan wireframes with classmates before writing production code.
3. **Incremental isolation of high-risk concurrency features:** Scrum allows the team to deliver the core seat-reservation and 15-minute auto-expiry scheduler in an early sprint, thoroughly test race conditions when multiple students click the same seat, and then layer on book catalog holds and fine notifications in subsequent sprints.
4. **High stakeholder proximity on campus:** Because both end users (VIT students/faculty) and domain operators (librarians) are physically on campus, short feedback loops at the end of every sprint are practical without scheduling delays.

---

## 7. Tailoring

* **Iteration Length:**
  * **Sprint 0 (1 week):** UI/UX wireframing and clickable prototype of the interactive floor-map seat picker and QR check-in flow.
  * **Sprints 1–4 (2 weeks each):** Iterative engineering and software modelling sprints aligned with lab milestones across Experiments 2–10.
* **Ceremonies:**
  * **Sprint Planning (30 mins):** Select user stories from the backlog and assign sub-tasks on the Kanban/Scrum board at the start of each lab cycle.
  * **Asynchronous Daily Stand-ups (10 mins via team chat):** Share progress, blockers, and pending pull requests three times a week.
  * **Sprint Review & Demo (20 mins):** Demonstrate working diagrams, schemas, or prototypes to teammates and peer reviewers.
  * **Sprint Retrospective (15 mins):** Identify modelling inconsistencies or Git workflow bottlenecks before rotating roles every three experiments.
* **Artefacts (Experiments 2–10):**
  * **Exp 2:** Work Breakdown Structure (WBS) and Gantt schedule (`docs/exp2-wbs/`).
  * **Exp 3:** Entity-Relationship Diagram (ERD) and relational SQL schema for seats, holds, books, and loans (`docs/exp3-erd/`).
  * **Exp 4:** Level-0/1/2 Data Flow Diagrams and Data Dictionary covering the 15-minute expiry timer (`docs/exp4-dfd/`).
  * **Exp 5:** State Machine Diagram (seat states: *Available → Held → Checked-In / Expired*) and Activity Diagrams (`docs/exp5-behaviour/`).
  * **Exp 6–8:** Use Case, Class, Sequence, Interaction, and System Architecture diagrams (`docs/exp6-usecase-class/`, `docs/exp7-interaction/`, `docs/exp8-architecture/`).
  * **Exp 9–10:** Automated unit/concurrency test suites (JUnit/Selenium/JMeter) and final UI implementation (`docs/exp9-testing/`, `docs/exp10-ui/`, `src/`, `tests/`).
* **Tools:**
  * **Project & Version Control:** GitHub (protected `main` branch, feature branches, PR reviews, release tags) and GitHub Projects (`Backlog`, `Sprint`, `In progress`, `Review`, `Done` columns).
  * **Modelling & Planning:** ProjectLibre (WBS/Gantt), MySQL Workbench (ERD/SQL), draw.io and Modelio (UML/DFD diagrams).
  * **Documentation & Matrix:** Markdown (`docs/`), LibreOffice Calc / Excel.

---

## 8. Risks of the Chosen Model and Mitigation Strategies

* **Risk 1 — Weak Architectural Documentation (Scrum's primary weakness):** Rapid iteration can cause UML diagrams, database schemas, and actual requirements to drift out of sync across experiments.
  * *Mitigation:* Enforce a strict **Definition of Done (DoD)** requiring the Quality Lead to verify and update all affected ERD, DFD, and UML diagrams before merging any pull request.
* **Risk 2 — Scope Creep During User Feedback:** Students and librarians may request extra features (such as room-temperature sensors, fine payment gateways, or inter-library loans) mid-semester.
  * *Mitigation:* The Product Owner logs all new ideas into the Product Backlog and freezes the active Sprint Backlog once a sprint begins, deferring lower-priority enhancements until core seat-hold and book-reservation stories are complete.
* **Risk 3 — Concurrency Bugs in the 15-Minute Seat Hold Mechanism:** Two students reserving the same seat simultaneously or race conditions between a late QR scan and the expiry cron job can corrupt seat states.
  * *Mitigation:* Dedicate an early technical spike in Sprint 1 to design explicit state transitions (Exp 5) and database-level row locking, backed by automated concurrency/load tests in Experiment 9.
* **Risk 4 — Uneven Workload Across Rotating Roles:** Rotating roles every three experiments can stall momentum if handoffs are unclear.
  * *Mitigation:* Maintain living documentation in `README.md` and `docs/` and conduct a structured 15-minute role-handoff checklist during Sprint Retrospectives every third experiment.