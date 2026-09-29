# Sprint Review 5 (Team 7 - Clinical Copilot for Oncology) 29/09/26
##### Team members: Paulina Medina, Natalia Mejía, Santiago Toro, and Laura Reyes

__This document is the deliverable sustent for sprint 5, it includes the user stories that we worked on, link to the documentation, link to the backlog, link to the repository, next sprint goal, and user stories to be developed during sprint 6.__

---
## Use Cases Developed during Sprint 5

#### UC-01: Manage Clinical Documents
**Primary Actor**: Oncologist

**Mapped Stories**: DOC-01 (Upload), DOC-02 (Export to PDF)

**Description**: Lets the oncologist attach clinical documents (PDF, images, DICOM) to a patient's record and export a record summary as a PDF to share.

**Preconditions**: The oncologist is signed in (SEC-01) and the patient is registered (PAC-01).

**Postconditions**: Upload: the document is linked to the patient and visible in the document history. Export: a PDF of the summary is available for download.

**Flow A: Upload document**
1. Oncologist opens the patient's record and selects "Upload document".
2. System asks for the file.
3. Oncologist selects a file (PDF, image or DICOM).
4. System checks the format and links the file to the patient's record.
5. System adds the document to the patient's document history.

**Flow B: Export record summary**
1. Oncologist selects "Export record summary" in the patient's record.
2. System generates a formatted PDF of the case summary.
3. Oncologist downloads the PDF to share it with the patient, a specialist or the insurer.

**Alternative Flows**:
* 3a Unsupported format: System rejects the file and shows the accepted formats.
* 4a Transfer failure: System cancels the upload; no partial file remains in the record.
* B2a Insufficient information: System does not generate the PDF and states what is missing.

#### UC-02: Configure Institutional Clinical Guidelines
**Primary Actor**: Clinical Administrator

**Mapped Stories**: CFG-01 (Guideline configuration)

**Description**: Allows a clinical administrator to choose which guideline set (NCCN, ESMO or the institution's own protocol) the institution uses by default.

**Preconditions**: The administrator is signed in with the administrator role (SEC-01).

**Postconditions**: The selected guideline set is saved as the institution's default.

**Main Flow**:
1. Administrator opens "Institutional guideline configuration".
2. System shows the available guideline sets and the current default.
3. Administrator selects the default set: NCCN, ESMO or the institution's own protocol.
4. System validates the selection and saves it as the institution's default.
5. System uses the new default in later clinical checks.

**Alternative Flows**:
* 1a No administrator role: System denies access (SEC-01).
* 4a Invalid internal protocol: System rejects it, shows the error and keeps the previous default.

#### UC-03: Detect Missing Clinical Information
**Primary Actor**: System (for the oncologist)

**Mapped Stories**: HC-05 (Missing information detection)

**Description**: Checks a patient's record against the checklist for their cancer type and tells the oncologist which information is missing to diagnose, stage or treat.

**Preconditions**: The patient's record exists.

**Postconditions**: The record shows which required information is missing, or shows no alert if it is complete.

**Main Flow**:
1. System runs the check when the oncologist opens a patient's record or the record changes.
2. System selects the checklist for the patient's cancer type (e.g., breast cancer).
3. System compares the record with the checklist.
4. System finds required data that is missing (e.g., hormone receptor or HER2 status).
5. System flags each missing item in the record and on the 360° dashboard.

**Alternative Flows**:
* 4a Record complete: System shows no missing-information alert.
* 2a No checklist for the cancer type: System states it cannot assess completeness and does not mark the record as complete.

#### UC-04: Patient Search and 360° View
**Primary Actor**: Oncologist

**Mapped Stories**: PAC-02 (Search & filter), PAC-03 (360° Dashboard)

**Description**: Lets the oncologist search patients by name, diagnosis, treatment status and last consultation date, and open a one-screen summary of the patient's clinical context.

**Preconditions**: The oncologist is signed in (SEC-01) and patients are registered (PAC-01).

**Postconditions**: The 360° dashboard of the selected patient is displayed.

**Main Flow**:
1. Oncologist opens patient search and types a name or applies filters.
2. System shows matching patients in real time, limited to those the oncologist may see.
3. Oncologist selects a patient.
4. System opens the 360° dashboard: diagnosis, stage, latest treatment, active alerts, and quick access to labs, images and notes.
5. If information is missing, the dashboard shows a missing-information indicator (UC-03).

**Alternative Flows**:
* 2a No matches: System shows a clear "no results" message.
* 2b Patient outside the oncologist's care or institution: System does not list the patient (SEC-01).

#### UC-05: Integrate External Clinical History
**Primary Actor**: Oncologist

**Mapped Stories**: HC-01 (External medical record integration)

**Description**: Loads the patient's previous clinical history from external systems (HL7/FHIR) or, when no integration exists, from an uploaded PDF, so the oncologist does not rebuild the history by hand.

**Preconditions**: The oncologist is signed in (SEC-01) and the patient is registered (PAC-01).

**Postconditions**: The external history is part of the patient's record, or the failure is recorded and the rest of the record stays available.

**Main Flow**:
1. Oncologist opens the patient's record and requests to synchronize their external history.
2. System connects to the source system (FHIR R4 or HL7 v2).
3. System verifies that the incoming data belongs to the same patient.
4. System imports the history in a single operation, without duplicating data that was already imported.
5. System adds the imported history to the patient's record, where diagnosis, staging, treatment and missing-information checks (UC-03) can use it.

**Alternative Flows**:
* 2a No integration available: Oncologist uploads the history as a PDF (UC-01); System links it to the patient and makes it available for consultation, even if it is unstructured.
* 3a Patient identity does not match: System rejects the import and imports nothing.
* 4a Synchronization fails: System notifies the oncologist, keeps no partial data, and does not block access to the rest of the record.

#### UC-06: Manage Personal Data Policies and Data Subject Rights
**Primary Actor**: Institution (data protection / clinical administrator)

**Mapped Stories**: NFR-06 (Personal data compliance and rights management)

**Description**: Lets the institution configure the data processing policies of its jurisdiction, record authorizations with their purpose, and handle requests related to data subject rights, all with an audit trail.

**Preconditions**: The user is signed in with an administrative role (SEC-01) and the audit log is active (AUD-01).

**Postconditions**: Policies, authorizations and rights requests are stored with evidence, and every action is recorded in the audit trail.

**Main Flow**:
1. Administrator configures the data processing policy that applies to the institution's jurisdiction (the system saves it as a new version).
2. When processing requires authorization, the system records the authorization with its evidence, status and purpose.
3. The institution receives a data subject rights request (e.g., access to the patient's data).
4. System identifies and gathers the patient's information needed to answer the request, and tracks its deadline.
5. System records every action on authorizations and rights requests in the audit trail (AUD-01).

**Alternative Flows**:
* 1a No administrative role: System denies access (SEC-01).
* 2a Required authorization missing: System does not allow the processing that depends on it.
* 3a Invalid request: System records it as rejected, with the reason.

## User Stories Developed during Sprint 5
#### DOC-01 — Clinical document upload
As an oncologist, I want to upload clinical documents (PDF, images, DICOM) to the patient's clinical record, so that I can centralize all documentation.

_Epic_: Document Management

_Priority_: Highest

_Story Points_: 5

_Dependencies_: PAC-01

_MVP_: Yes

**Description**: Uploading files (PDF, images, DICOM) to the correct patient's clinical record.

**Acceptance Criteria**:

* Given a clinical document in a supported format
When I upload it to a patient's clinical record
Then it is correctly associated with the patient and visible in their document history

* Given an unsupported file format
When I attempt to upload it
Then the system rejects the file and displays a clear message indicating the expected format

#### DOC-02 — Medical record export to PDF
As an oncologist, I want to export a summary or clinical record as a PDF, so that I can share it with the patient, another specialist, or the insurance provider.

_Epic_: Document Management

_Priority_: High

_Story Points_: 5

_Dependencies_: HC-06, TX-04

_MVP_: No

**Description**: Export the case summary or complete clinical record as a PDF for external sharing.

**Acceptance Criteria:**

* Given a clinical record with sufficient information
When I request to export the summary
Then I receive a professionally formatted PDF ready to be shared

#### CFG-01 — Institucional clinical guideline configurations
As a clinical administrator, I want to configure which clinical guidelines the institution uses by default, so that the system can be adapted to its internal protocols.

_Epic_: Configuration

_Priority_: Low

_Story Points_: 5

_Dependencies_: EV-01

_MVP_: No

**Description**: Allows a clinical administrator to select which guideline(s) the institution uses by default (NCCN, ESMO, or its own internal protocol).

#### HC-05 — Missing information detection
As an oncologist, I want the system to indicate what clinical information is missing to make a decision (diagnosis, staging, or treatment), so that I do not proceed with incomplete data.

_Epic_: Clinical History

_Priority_: Highest

_Story Points_: 8

_Dependencies_: HC-01, HC-02, HC-04

_MVP_: Yes

**Description**: The system evaluates, against a clinical checklist (configurable by cancer type), which data are missing in order to diagnose, stage, or treat with confidence.

**Acceptance Criteria:**

* Given a patient with suspected breast cancer
When I review their clinical record
Then the system indicates whether information such as hormone receptor status or HER2 status is missing

* Given that all required information is available
When I review the clinical record
Then no missing information alert is displayed

* Given that the clinical checklist is not defined for a specific cancer type
When I review the clinical record
Then the system indicates that it cannot assess completeness for that case, instead of assuming that the information is complete

**Risks**: Clinical — a false "complete" status is worse than not having the feature at all, because it may create false confidence.

#### PAC-02 — Patient search and filtering
As an oncologist, I want to search and filter patients (by name, diagnosis, treatment status, and date of last consultation), so that I can quickly find the patient I need to attend to.

_Epic_: Patient Management

_Priority_: Highest

_Story Points_: 3

_Dependencies_: PAC-01

_MVP_: Yes

**Description**: Search functionality with filters by name, diagnosis, treatment status, and date of last consultation.

**Acceptance Criteria:**

* Given that I have registered patients
When I search by partial name
Then the system displays matching results in real time

* Given that I apply combined filters (e.g., diagnosis + treatment status)
When there are no results
Then the system displays a clear "no results" message instead of an empty list without explanation

**Business Rules:** An oncologist can only view patients under their care or within their institution, according to the permission model (linked to SEC-01).

**Risks**: UX — long patient lists without proper pagination or search functionality can cause significant frustration during consultations.

#### PAC-03 — Patient 360º Dashboard
As an oncologist, I want to view a 360° patient summary dashboard when I open their clinical record, so that I can obtain complete clinical context within seconds without searching across multiple screens.

_Epic_: Patient Management

_Priority_: Highest

_Story Points_: 5

_Dependencies_: PAC-01, HC-01

_MVP_: Yes

**Description**: Single view displayed when opening the patient's clinical record, including: current diagnosis, stage, most recent treatment, active alerts (interactions, pending studies), and quick access to labs/images/notes.

**Acceptance Criteria**:

* Given that I open the clinical record of a patient with a complete medical history
When the dashboard loads
Then I can see the diagnosis, stage, and most recent treatment without navigating to another screen

* Given that the patient has incomplete clinical information
When I open the dashboard
Then I see a clear "missing information" indicator (linked to HC-05)

**UX Considerations**: This is the most frequently used screen in the system; it requires a clear visual hierarchy and must avoid information overload.

**Risks**: UX — displaying too much information without proper prioritization may reduce rather than improve efficiency.

#### HC-01 — External medical record integration
As an oncologist, I want to integrate the patient's previous clinical history (from other systems or in PDF/HL7 format), so that I do not have to manually reconstruct their medical history.

_Epic_: Clinical History

_Priority_: Highest

_Story Points_: 8

_Dependencies_: PAC-01

_MVP_: Yes

**Description**: Ingestion of previous clinical history from external systems (HL7/FHIR when available) or through manual/PDF upload when integration is not possible.

**Acceptance Criteria:**

* Given that an HL7/FHIR integration with the source system is available
When the patient is synchronized
Then their medical history is automatically loaded into their clinical record

* Given that no integration is available
When the oncologist uploads a clinical history PDF
Then the document is associated with the patient and available for consultation (even if it is unstructured)

* Given that synchronization fails
When the error occurs
Then the system notifies the user of the failure without blocking access to the rest of the clinical record

**Risks**: Technical — heterogeneity of formats across institutions; regulatory — interoperability with third parties must comply with applicable data exchange agreements.

**Technical Notes**: Each hospital may use a different Electronic Health Record (EHR) system, so the integration is split by source type (FHIR R4, HL7 v2 and PDF).

#### NFR-06 — Personal data compliance and rights management
As an institution, I want the system to support the application of data processing policies corresponding to the applicable jurisdiction and manage rights associated with personal information, so that compliance with applicable regulations can be facilitated.

_Epic_: Non-Functional

_Priority_: High

_Story Points_: 5

_Dependencies_: NFR-04, AUD-01

_MVP_: Yes

**Description**: The system must allow the institution to identify and apply the data processing policies defined according to the corresponding jurisdiction, including mechanisms to manage authorization, purpose of processing, and requests related to data subject rights when applicable.

**Acceptance Criteria:**

* Given that an institution uses the system
When it configures its data processing policies
Then it can establish the regulations and privacy policies applicable to its operations

* Given that data processing requires authorization according to the defined policy
When such authorization is recorded
Then the system retains evidence of its existence and status

* Given that an authorization or legal basis for processing has been recorded
When it is subsequently reviewed
Then the purpose for which it was recorded can be identified

* Given that a valid request related to data subject rights is received
When the institution processes it
Then the system allows the necessary information to be identified and retrieved in order to address the request in accordance with the applicable policy

* Given that an action related to consent, authorization, or data subject rights is performed
When the operation is completed
Then it is recorded in the system's audit trail

**Business Rules:** The applicable regulations depend on the jurisdiction and institutional context. The system must facilitate compliance, but the definition of the legal basis, policies, and specific obligations remains the responsibility of the institution acting as the data controller.

**Risks**: Regulatory — incorrect application of regulations, lack of evidence regarding authorizations, or insufficient traceability to address requests related to personal data.

## Product Goal
Develop an intelligent clinical copilot for oncology that helps oncologists make faster and safer decisions by centralizing patient information, reducing administrative burden through automated clinical documentation, and supporting diagnosis, staging, treatment selection, and follow-up with explainable, auditable recommendations backed by scientific evidence and up-to-date clinical practice guidelines preserving the oncologist autonomy and final clinical judgment.

## Prior Sprint Goals
#### Sprint 1: (04/08/26)
Project backlog creation and project proposal. 

#### Sprint 2: (18/08/26)
Build the first functional version of the AI-assisted clinical documentation workflow, transforming consultation data into structured and traceable clinical note drafts while keeping the physician control. It should generate structured clinical note drafts from consultation data, ensure generated information is traceable to its origin source, and prevent unsupported information and maintain physician oversight.

#### Sprint 3: (01/09/26)
Integrate an AI agent into the clinical copilot so oncologists can interact with the system through natural language, while allowing the agent to use existing classifier as a tool to process clinical requests and support different clinical tasks. As well as continuing with the functionalities, that were the analysis of uncertainty, approval of AI-generated medical records, as well as being able to edit them, request more information if it isn't enough to define a diagnostic and the implementation of feedback when the suggested diagnose matches the one the doctor makes. Moreover, suggest treatments based on the guidelines with it's respective level of evidence and register the patient's information.

#### Sprint 4: (15/09/26)
Deliver a secure, auditable core clinical workflow, from patient registration to a documented, safety-checked treatment decision, establishing that AI recommends but the oncologist decides, with a full traceability trail for every decision made.

## Sprint Goal 5: (29/09/2026)
Enable oncologists to access complete, centralized, and reliable patient information by delivering fast patient search, a unified 360° clinical dashboard, centralized document management (including imaging), and clear visibility into missing data, so clinical decisions are faster, safer, and easier to share across the team.

## Link to Documentation
https://github.com/Paulina0209/Proyecto_4/wiki
## Link to Backlog
https://github.com/users/Paulina0209/projects/1
## Link to Repo
https://github.com/Paulina0209/Proyecto_4
## Sprint Goal 6: (13/10/2026)
Complete the unified patient record by integrating laboratory results, imaging (DICOM/PACS), and biopsy and biomarker data, and protect it with data encryption, informed consent for data and AI use, regulatory compliance controls, and role and preference management, so the growing volume of clinical information stays secure, properly governed, and accessible only to the right people.

## User Stories for the next sprint (Sprint 6)
1. HC-02 — Laboratory integration (Santiago Toro · Highest · 8 SP)
2. HC-03 — Imaging integration (DICOM/PACS) (Natalia Mejía · High · 8 SP)
3. HC-04 — Biopsy and biomarker integration (Santiago Toro · Highest · 8 SP)
4. ADM-01 — Manage user preferences and roles (Natalia Mejía · Highest · 5 SP)
5. SEC-02 — Encryption in transit and at rest (Paulina Medina · Highest · 8 SP)
6. SEC-03 — Informed consent and privacy (Paulina Medina · Highest · 5 SP)
7. NFR-04 — Regulatory compliance (HIPAA/GDPR/local) (Paulina Medina · Highest · 8 SP)

## Arquitecture Scheme
<img width="1650" height="1275" alt="Architecture Scheme_page-0001" src="https://github.com/user-attachments/assets/7719deb0-2128-4c6e-8bcd-2a9462b9b2bd" />

