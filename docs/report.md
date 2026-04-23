# Hospital Management System - Technical Report

## 1. System Description
The Hospital Management System (HMS) is a centralized information system designed to integrate multiple healthcare departments into a unified digital ecosystem. It manages the lifecycle of a patient visit—from initial registration and appointment booking to diagnostic testing, prescription fulfillment, and final billing. 

The system prioritizes data integrity and accessibility, ensuring that Doctors have real-time access to Medical Records while administrative staff can monitor equipment and billing status without manual intervention.

---

## 2. Part I: Context (C4 Model)

### C4 Level 1: Context Diagram
This diagram shows the HMS as a "black box" and its interactions with Patients, Doctors, and external services like the Payment Gateway.

![C4 Context](../uml/c4_context.png)

### C4 Level 2: Container Diagram
The technical architecture consists of a React Web App, a Laravel API for business logic, and a PostgreSQL database for persistent storage.

![C4 Container](../uml/c4_container.png)

---

## 3. Part II: Interactions

### Use Case Diagram
The following diagram outlines the core functionalities available to the three primary actors: Patient, Doctor, and Admin.

![Use Case](../uml/use_case.png)

### Use Case Descriptions
| Use Case ID | Name | Actor | Description |
| :--- | :--- | :--- | :--- |
| UC-01 | Book Appointment | Patient | Patient selects a doctor and available time slot. |
| UC-02 | Write Prescription | Doctor | Doctor logs medication details into the EHR. |

### Sequence Diagram (Detailed)
This diagram represents the developer-level interaction between the Frontend, the API, and the Database during a data request.

![Sequence Detailed](../uml/sequence_detailed.png)

---

## 4. Part III: Structure

### Class Diagram
The structure is built around the relationship between Patients, Doctors, and Appointments, with strong composition between Patients and their Medical Records.

![Class Diagram](../uml/class_diagram.png)

---

## 5. Part IV: Behavior

### Activity Diagram
We have modeled the **Patient Registration** workflow with swimlanes to show the logic flow between the user's input and the system's validation steps.

![Activity Diagram](../uml/activity_diagram.png)

---

## 6. Diagram Explanations
* **C4 Models:** Ensure the boundary between internal hospital networks and external insurance APIs is clear.
* **Sequence Diagrams:** Focus on the "Happy Path" of the API returning a 201 Created status.
* **Activity Diagram:** Shows error-handling logic if registration data is invalid.