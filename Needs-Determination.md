### 2.1 Functional Requirements

***

#### Techniques Used for Defining Functional Requirements

To define the functional requirements of the complementary system, several techniques were applied, including document review, process analysis, role identification, and direct stakeholder validation.

The document review allowed us to understand the operation of the existing ERP system and identify its limitations. Process analysis facilitated the identification of clinical and administrative workflows within the veterinary practice. Role identification helped define specific functionalities according to each type of user within the system.

Additionally, we conducted an on-site visit to the veterinary clinic, where we met in person with the Product Owner. During this session, we presented our mockup to gather feedback and suggestions for improvement. This visit also enabled us to directly observe the clinic’s daily workflow, identify operational gaps, and detect areas for optimization.

Finally, functional decomposition was applied to structure the requirements in a clear, verifiable manner aligned with the real needs and operational context of the veterinary practice.

***

#### FR-001 – User Authentication

Description:
The system shall allow users to authenticate using secure credentials (username and password).

#### FR-002 – Role-Based Access Control

Description:
The system shall validate the user role upon login and enable functionalities according to assigned permissions.

#### FR-003 – Client Registration

Description:
The system shall allow authorized staff to register new clients (pet owners).

#### FR-004 – Patient (Pet) Registration

Description:
The system shall allow registration of new patients associated with a client.

#### FR-005 – Medical Record Management

Description:
The system shall allow doctors to create and manage complete digital medical records.

#### FR-006 – Clinical Observations Registration

Description:
The system shall allow doctors to register clinical observations during consultations.

#### FR-007 – Diagnosis and Treatment Management

Description:
The system shall allow doctors to register diagnoses and associated treatment plans.

#### FR-008 – Vaccination Management

Description:
The system shall allow registration and tracking of vaccinations.

#### FR-009 – Exam Registration and File Upload

Description:
The system shall allow doctors to register medical exams and upload related files.

#### FR-010 – Appointment Management

Description:
The system shall allow administrative staff to create, modify, and cancel medical appointments.

#### FR-011 – Automated Appointment Reminders

Description:
The system shall automatically send reminders for upcoming appointments.

#### FR-012 – Vaccination and Follow-Up Reminders

Description:
The system shall generate automated reminders for pending vaccinations and periodic check-ups.

#### FR-013 – Client Portal Access

Description:
The system shall provide clients with secure access to their pets’ information.

#### FR-014 – Doctors’ Pending Tasks Management

Description:
The system shall allow administrative staff to manage and monitor doctors’ pending tasks and follow-ups.

#### FR-015 – Business Statistics Dashboard

Description:
The system shall provide a dashboard with business performance indicators.

#### FR-016 – Adoption Section

Description:
The system shall include an adoption module where available animals for adoption can be published and viewed by users.

#### FR-017 – Secure Logout

Description:
The system shall allow users to securely log out.

#### FR-018 – Appointment Scheduling Redirect to WhatsApp

Description:
The system shall provide a “Schedule Appointment” option that redirects users to a predefined WhatsApp chat with the clinic.

#### FR-019 – Real-Time Photo Capture Capability

Description:
The system shall allow users to capture photos in real time using the device camera when a photo is required (e.g., pet profile, clinical record, exam documentation).

#### FR-020 – Doctor Appointment and Schedule View

Description:
The system shall allow doctors to view their assigned appointments and daily schedule.


***

### 2.2 Competitor Analysis


***

#### PetsApp

* Company: PetsApp (software specialized in veterinary communication and management)

* Cost:
Pricing depends on the size of the clinic and is provided upon contacting the vendor.
They offer personalized plans and a product demonstration; a free trial or demo version may be available.

* Description:
PetsApp is a platform focused on online appointment management, client communication via chat/SMS/WhatsApp, automated reminders, and digital payments. It also integrates features such as video calls, CRM tools, and wellness plans.

* Differentiating Factor:
While PetsApp prioritizes communication and client engagement (chat, video, payments), our solution focuses on comprehensive clinical and administrative management within a single integrated system. Instead of emphasizing communication add-ons, our platform centralizes medical records, operational workflows, and business analytics to provide deeper control over clinical and administrative processes.

***

#### Clinicanes

* Company: Clinicanes (platform focused on small and medium-sized clinics)

* Cost:
Clinicanes does not publish pricing directly on its website. Typically, these systems offer monthly subscription plans based on the number of users and selected modules. (Variable cost; direct contact with the provider is required for a quote.)

* Description:
Clinicanes offers medical record management, appointment scheduling, reminders via email and WhatsApp, consultation tracking, and the ability to upload multimedia documents to patient files.

* Differentiating Factor:
Although Clinicanes covers standard features such as appointments and reminders, our system is designed to provide a more comprehensive management environment. Beyond basic scheduling and record-keeping, it includes advanced administrative controls, performance tracking, and consolidated business statistics, offering a broader strategic perspective for clinic management rather than functioning solely as a standalone operational tool.


***

#### iVeter

* Company: iVeter (veterinary software solution with multiple modules)

* Cost:
Pricing details are generally provided upon contacting the vendor. Plans are typically tailored to clinic size and the number of selected modules. (Variable cost depending on modules.)

* Description:
Software designed for managing medical records, online appointment scheduling, inventory management, sales and billing, as well as providing statistics and reports for clinic administration.

* Differentiating Factor:
iVeter offers a general clinic management solution with multiple operational modules. Our system differentiates itself by emphasizing a streamlined, fully centralized platform that integrates clinical, administrative, and analytical functions into a cohesive workflow. This approach reduces fragmentation between modules and enhances decision-making through unified data visibility and performance insights tailored to the clinic’s operational needs.
