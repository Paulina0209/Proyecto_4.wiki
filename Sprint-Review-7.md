# Sprint Review 7 - Copiloto Oncologico
##### Natalia Mejía, Paulina Medina, Santiago Toro y Laura Reyes (Grupo 7)

### Problem that the Product Solves
Oncologists make complex, high-stakes decisions with patient information scattered across systems, while spending a large share of their time on administrative work. They also have no easy way to confirm that each recommendation follows the current clinical practice guidelines (such as NCCN or ESMO) and that the data behind it is complete and trustworthy.
### Product Goal
Develop an intelligent clinical copilot for oncology that helps oncologists make faster, safer decisions by centralizing patient information, automating clinical documentation, and offering explainable recommendations backed by clinical guidelines, always leaving the final judgment to the oncologist.
### Sprint Goals
##### Sprint 1 (4/08/2026)
(No hubo porque era la creación del backlog - no se había empezado a desarrollar el proyecto como tal)
##### Sprint 2 (18/08/2026)
Build the first functional version of the AI-assisted clinical documentation workflow, transforming consultation data into structured and traceable clinical note drafts while keeping the physician control. It should generate structured clinical note drafts from consultation data, ensure generated information is traceable to its origin source, and prevent unsupported information and maintain physician oversight.
##### Sprint 3 (01/09/26)
Integrate an AI agent into the clinical copilot so oncologists can interact with the system through natural language, while allowing the agent to use existing classifier as a tool to process clinical requests and support different clinical tasks. As well as continuing with the functionalities, that were the analysis of uncertainty, approval of AI-generated medical records, as well as being able to edit them, request more information if it isn't enough to define a diagnostic and the implementation of feedback when the suggested diagnose matches the one the doctor makes. Moreover, suggest treatments based on the guidelines with it's respective level of evidence and register the patient's information.
##### Sprint 4 (15/09/26)
Deliver a secure, auditable core clinical workflow, from patient registration to a documented, safety-checked treatment decision, establishing that AI recommends but the oncologist decides, with a full traceability trail for every decision made.
##### Sprint 5 (29/09/26)
Enable oncologists to access complete, centralized, and reliable patient information by delivering fast patient search, a unified 360° clinical dashboard, centralized document management (including imaging), and clear visibility into missing data, so clinical decisions are faster, safer, and easier to share across the team.
##### Sprint 6 (13/10/2026)
Integrate external clinical data sources (prior history, labs, imaging, and biomarkers) into a unified record, backed by the access control and data governance that volume of information demands.
##### Sprint 7 (27/10/2026)
Make the clinical copilot easier to follow and ready for real use by showing each patient's chronological timeline, adding notifications and alerts, tracking usage metrics, and guaranteeing performance, availability, accessibility, and scalability.
### User stories addressed in this last sprint
##### NFR-03 — Accessibility WCAG 2.1 AA
As a user with a visual or motor impairment, I want the interface to comply with accessibility standards (WCAG 2.1 AA), so that I can use it without barriers.

* _Epic_: Non-Functional
* _Priority_: High
* _Story Points_: 5
* _Dependencies_: —
##### ADM-02 — Usage metrics Dashboard
As a medical director, I want a system usage metrics dashboard (adoption, time saved, alerts generated), so that I can evaluate the impact of the tool.

* _Epic_: Administration
* _Priority_: Medium
* _Story Points_: 8
* _Dependencies_: AUD-01

**Description**: Administrative dashboard displaying adoption, estimated time saved, alerts generated, and AI recommendation acceptance rate.

**UX Considerations**: The "AI recommendation acceptance rate" should be presented carefully — a low rate is not necessarily negative (it may reflect sound medical judgment when filtering suggestions), and it should not be used as an individual physician performance metric.


##### NFR-01 —Performance and response time
As a system user, I want low response times (queries <2s, note generation <10s), so that the tool does not interrupt my consultation workflow.

* _Epic_: Non-Functional
* _Priority_: Highest
* _Story Points_: 8
* _Dependencies_: —

##### NFR-02 —Availability (SLA)
As an institution, I want high system availability (SLA ≥99.5%), so that it remains accessible during clinical hours.

* _Epic_: Non-Functional
* _Priority_: Highest
* _Story Points_: 8
* _Dependencies_: —
##### HC-06 — Chronological timeline
As an oncologist, I want to view a chronological timeline of the patient's clinical events, so that I can understand the evolution of the case at a glance.

* _Epic_: Clinical History
* _Priority_: Highest
* _Story Points_: 5
* _Dependencies_: HC-01, HC-02, HC-04

**Description**: Timeline view displaying all relevant clinical events (diagnosis, studies, treatments, consultations) in chronological order.

**Acceptance Criteria**:

* Given that the patient has multiple clinical events recorded
When I open the timeline
Then I see them displayed in chronological order with the option to filter by event type

* Given that an event does not have an exact date (only month/year)
When it is displayed on the timeline
Then it is visually indicated that the date is approximate
##### CFG-02 — Notificacions and alerts
As an oncologist, I want to configure notifications and alerts (e.g., critical results, pending studies), so that I do not miss relevant information.

* _Epic_: Configuration
* _Priority_: Medium
* _Story Points_: 3
* _Dependencies_: HC-02, SEC-01

**Description**: Configuration of which events generate notifications (critical result, pending study, detected interaction) and through which channel.

### Arquitecture schema
![Diagrama de Arquitectura](https://eiaedu.sharepoint.com/:i:/r/sites/EngineeringandDataScienceProject2026-2/Documentos%20compartidos/Forms/AllItems.aspx?id=%2Fsites%2FEngineeringandDataScienceProject2026%2D2%2FDocumentos%20compartidos%2FGeneral%2FSprint%20Deliverables%2FSprint%207%2FGrupo%207%20%2D%20Paulina%20Medina%2C%20Natalia%20Mejia%2C%20Santiago%20Toro%2C%20Laura%20Reyes%2FDiagramaArqui%2Epng&parent=%2Fsites%2FEngineeringandDataScienceProject2026%2D2%2FDocumentos%20compartidos%2FGeneral%2FSprint%20Deliverables%2FSprint%207%2FGrupo%207%20%2D%20Paulina%20Medina%2C%20Natalia%20Mejia%2C%20Santiago%20Toro%2C%20Laura%20Reyes&p=true&share=cQqR4%5FQ0m149QoOGH%2DG%5F3afxEgUB80Bms5KPEBPvBizveZ5zQQ)
### Diagram Explaining the Agent
![Agente 1 - Asistente](https://eiaedu.sharepoint.com/:i:/r/sites/EngineeringandDataScienceProject2026-2/Documentos%20compartidos/Forms/AllItems.aspx?id=%2Fsites%2FEngineeringandDataScienceProject2026%2D2%2FDocumentos%20compartidos%2FGeneral%2FSprint%20Deliverables%2FSprint%207%2FGrupo%207%20%2D%20Paulina%20Medina%2C%20Natalia%20Mejia%2C%20Santiago%20Toro%2C%20Laura%20Reyes%2Fagente%5F1%5Fasistente%2Epng&parent=%2Fsites%2FEngineeringandDataScienceProject2026%2D2%2FDocumentos%20compartidos%2FGeneral%2FSprint%20Deliverables%2FSprint%207%2FGrupo%207%20%2D%20Paulina%20Medina%2C%20Natalia%20Mejia%2C%20Santiago%20Toro%2C%20Laura%20Reyes&p=true&share=cQqPrQ1oUKCXS4HIwN134RFcEgUBg2KD4Xqh9uJ1uAbRN%5FBTCg)

![Agente 2 - Tratamiento](https://eiaedu.sharepoint.com/:i:/r/sites/EngineeringandDataScienceProject2026-2/Documentos%20compartidos/Forms/AllItems.aspx?id=%2Fsites%2FEngineeringandDataScienceProject2026%2D2%2FDocumentos%20compartidos%2FGeneral%2FSprint%20Deliverables%2FSprint%207%2FGrupo%207%20%2D%20Paulina%20Medina%2C%20Natalia%20Mejia%2C%20Santiago%20Toro%2C%20Laura%20Reyes%2Fagente%5F2%5Ftratamiento%2Epng&parent=%2Fsites%2FEngineeringandDataScienceProject2026%2D2%2FDocumentos%20compartidos%2FGeneral%2FSprint%20Deliverables%2FSprint%207%2FGrupo%207%20%2D%20Paulina%20Medina%2C%20Natalia%20Mejia%2C%20Santiago%20Toro%2C%20Laura%20Reyes&p=true&share=cQpqv3cgWRinQ5Z6ap83BUwwEgUBWWAzaduFlgkq2QvnBBwbSA)

![Agente 3 - Guias](https://eiaedu.sharepoint.com/:i:/r/sites/EngineeringandDataScienceProject2026-2/Documentos%20compartidos/Forms/AllItems.aspx?id=%2Fsites%2FEngineeringandDataScienceProject2026%2D2%2FDocumentos%20compartidos%2FGeneral%2FSprint%20Deliverables%2FSprint%207%2FGrupo%207%20%2D%20Paulina%20Medina%2C%20Natalia%20Mejia%2C%20Santiago%20Toro%2C%20Laura%20Reyes%2Fagente%5F3%5Fguias%2Epng&parent=%2Fsites%2FEngineeringandDataScienceProject2026%2D2%2FDocumentos%20compartidos%2FGeneral%2FSprint%20Deliverables%2FSprint%207%2FGrupo%207%20%2D%20Paulina%20Medina%2C%20Natalia%20Mejia%2C%20Santiago%20Toro%2C%20Laura%20Reyes&p=true&share=cQqSDNlHE8ACQbvE0Qi4BC%5FKEgUBgocBd%5FlZjz0B1UGTPxjoCw)
### Future Work
Because we already finished the entire scope of the project, we now can continue to move towards the direction of production by:

1) **User testing**: We would test the interface with about five real people, ideally including two or three from medicine or nursing. Each would complete a few concrete tasks, such as finding a patient’s critical alert and marking it as reviewed, while thinking aloud. We would record task completion, time, and points of confusion, and finish each session with the System Usability Scale (SUS), a standard usability questionnaire. Only synthetic data would be used.

2) **Cloud deployment**: We would deploy the system in the cloud in a container, served over HTTPS, with the encryption key stored as a managed secret. Before that, we would strengthen the login with two-factor authentication, since exposing the system to the internet makes a weak login a real risk. The deployment would hold only synthetic data, because real patient data brings legal obligations beyond a college project.
### Link to the Documentation (GITHUB WIKI)
https://github.com/Paulina0209/Proyecto_4/wiki

### Link to the Backlog
https://github.com/users/Paulina0209/projects/1

### Link to the Repo
https://github.com/Paulina0209/Proyecto_4
