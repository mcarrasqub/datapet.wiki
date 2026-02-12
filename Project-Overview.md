
## 1. Generalidades del Proyecto

### 1.1 Problem Description and Software Solution

A.N Hospital Veterinario currently uses the ERP system OKVet to manage its clinical and administrative processes. However, this system does not fully adapt to the operational reality of the clinic.

OKVet is mainly designed for conventional veterinary practices that focus on common pets such as dogs and cats. In contrast, A.N Hospital Veterinario specializes in non-conventional and exotic animals, which require different medical tracking structures, flexible clinical records, and customized follow-up processes.

Additionally, the clinic does not use many of OKVet’s built-in functionalities because they are not aligned with its workflow. This results in:

* Underutilization of the ERP.

* Manual processes outside the system.

* Limited flexibility in clinical records.

* Lack of structured follow-up adapted to exotic species.

* No client portal for real-time monitoring of their pets.

* Limited personalization of roles and internal processes.

Because of this mismatch, the clinic needs a system specifically designed around its real operational model.

The proposed solution is the development of a custom web-based system that combines ERP and CRM functionalities, specifically designed for A.N Hospital Veterinario.

This system will:

* Replace OKVet as the main management platform.

* Centralize clinical, administrative, and customer relationship processes.

* Provide flexible medical records adaptable to exotic species.

* Include internal management tools (ERP features).

* Include customer interaction and follow-up tools (CRM features).

---

### 1.2 Project members and Roles

| Name | Email | Photo | Rol |
|------|----------------------|------|-----|
| Mariana Carrasquilla | mcarrasqub@eafit.edu.co | ![](ruta/imagen.png) | Scrum Master and developer |
| David García | dgarciaz1@eafit.edu.co | ![](ruta/imagen.png) | Developer |
| Juan Manuel Gallo | jmgallol@eafit.edu.co | ![](ruta/imagen.png) | Developer |
| Samuel Llano | sllanom@eafit.edu.co | ![](ruta/imagen.png) | Developer |

---

### 1.3 Target Audience and Context

The proposed system is intended for the following types of end users:

* Veterinarians and doctors, who use the system during medical consultations to access and update clinical information, review medical records, exams, treatments, and follow-ups, and support decision-making in patient care.

* Administrative staff, responsible for managing clients, organizing and monitoring doctors’ pending tasks, and monitoring operational processes through consultation and administrative support features.

* Clients (pet owners), who interact with the system mainly through automated reminders and notifications, receiving information related to appointments, vaccinations, and periodic medical check-ups for their pets.

---
#### Usage Context

The system will be used on-site during medical consultations, in administrative offices for operational management, remotely by clients through a secure web portal, possibly on mobile devices for notifications and quick access.
---
#### Interacting Software Systems

Since the new system replaces OKVet, it will no longer depend on it.

* It will interact with:

* Web browsers (Chrome, Firefox, Edge).

* Email servers.

* WhatsApp messaging services (for reminders).

* Cloud hosting infrastructure.

---
#### Required Hardware Elements

The system requires the following hardware components for its operation:

* Desktop or laptop computers used by veterinarians and administrative staff within the clinic.

* Mobile devices (smartphones or tablets) used by staff or clients to receive notifications and reminders.

* A server or cloud infrastructure.

Internet connectivity, required for accessing the web system, synchronizing information with OKVet, and sending notifications.
> **Recomendación:** Elaborar un diagrama de contexto para representar gráficamente estas interacciones.

---

### 1.4 Description of the Interaction Process

The general interaction flow will be as follows:

#### Login and Access Control

All users must access the system through an authentication process using credentials.
The system will validate the user’s role (administrator, doctor, assistant, or administrative staff) and, based on this role, will enable or restrict specific functionalities of the complementary system, ensuring secure and controlled access to information.

#### Client and Pet Management

The system will allow authorized users to register and manage client and patient information directly within the platform.

If a new client arrives at the clinic, administrative staff or authorized medical personnel will:

* Register the owner’s personal and contact information.

* Create a patient profile for each pet.

* Define species, age, weight, and relevant biological characteristics.

* Add species-specific medical parameters (especially important for exotic animals).

If the client already exists, the system will retrieve their information from the internal database and display their associated pets and medical history.

All information will be stored and managed directly within the new system’s database, ensuring centralized and structured data management.

#### Medical Record Consultation and Management

Doctors will be able to access the pet’s digital medical record stored in OKVet through the complementary system, in order to support the medical care process.
The medical record includes, among other elements:

* Pet identification data

* Owner (client) information

* Medical history

* Reason for consultation

* Clinical examination

* Diagnosis

* Medical exams

* Treatment

* Vaccinations

* Surgeries and procedures

* Progress and follow-up

* Additional observations

The system will allow flexible configuration of medical records to adapt to different species, especially exotic and non-conventional animals.

Any modification made by the doctor will be stored immediately in the system’s database, maintaining data integrity, traceability, and version control without relying on external systems.

#### Exam Registration and Visualization

Doctors will be able to:

* Register laboratory tests and diagnostic imaging.

* Upload digital files such as PDFs, images, or reports.

* Associate exam results with the corresponding medical record.

* Track exam history over time.

All exam-related information will be stored directly in the system and organized chronologically to support future diagnoses and clinical decision-making.

This ensures centralized and accessible medical documentation.

#### Appointment Management and Reminder Automation

The system will allow users to create, modify, and cancel medical appointments through the web portal. Additionally, the system will automate the sending of reminders for:

* Medical appointments

* Pending vaccinations

* Periodic check-ups

Reminders may be sent via email or WhatsApp notifications, improving communication with clients and reducing missed appointments.

---
### 1.5 Glossary of Terms

### ERP (Enterprise Resource Planning)

A system that manages operational and administrative processes such as billing, inventory, appointments, and internal workflows.

### CRM (Customer Relationship Management)

A system that manages client interaction, communication, follow-up, and service personalization.

### Hybrid ERP-CRM System

A platform that integrates operational management and customer relationship functionalities into a single unified system.

### Medical Record

A structured digital document that stores all medical information related to a patient over time.

### Exotic Species

Non-conventional animals that require specialized medical treatment and flexible clinical tracking structures.

### User Roles

Defined access levels that determine what each type of user can see or modify in the system.

### Client Portal

A secure web interface where pet owners can monitor their pet’s medical progress and receive notifications.

### Automated Reminders:
Scheduled notifications for appointments, vaccinations, and check-ups. These reminders aim to keep clients continuously informed about their pet’s health-related information.

### End User:
Any person who directly interacts with the system to perform tasks or access information. In this project, end users include veterinarians, administrative staff, and clients (pet owners), each with different permissions and usage objectives.

### Administrator:
A user with elevated permissions responsible for managing system configurations, user roles, access control, and monitoring the correct operation of the complementary system. The administrator does not replace clinical or administrative roles but ensures system availability and security.

### Veterinarian / Doctor:
A professional user responsible for providing medical care to pets. This user accesses medical records, reviews exams, updates clinical information, and performs follow-up activities through the complementary system, while all data is stored and validated by OKVet.

### Client (Pet Owner):
The owner or caretaker of a pet receiving veterinary services. Clients interact indirectly with the system through notifications, reminders, and informational content related to their pets, such as appointments, vaccinations, and medical check-ups.

---
## 2. Needs Determination

### 2.1 Functional Requirements

Techniques for Requirements Elicitation must be used in order to identify the main functional requirements of the project.

The entire process must be documented, including:
- Techniques used  
- Participants involved  
- Date when the activities were carried out  

Additionally, supporting evidence of the process must be attached.

### 2.2 Competitor Analysis

At least three applications with functionalities similar to those planned for implementation in the project must be identified.

For each identified application, the following information must be provided:
- The company that offers the application  
- Its cost  
- A brief description of the factor that differentiates the proposed solution from the existing one
