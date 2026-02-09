
## 1. Generalidades del Proyecto

### 1.1 Problem Description and Software Solution
The veterinary clinic AN Exóticos currently uses the OKVet system as an ERP to manage various clinical and administrative processes. This system plays a fundamental role in the clinic’s daily operations and serves as the primary source for storing medical and operational information. However, during the context analysis, several functional limitations were identified that prevent the system from fully addressing some of the clinic’s specific needs, particularly those related to customer experience, detailed clinical follow-up, process automation, and flexibility in information management.

Among the main limitations are the lack of role customization, limited automation of reminders and follow-ups, inflexible management of medical exams and controls, and the absence of a customer-oriented portal that allows direct interaction with information related to their pets. Due to these restrictions, clinic staff are forced to complement their processes with manual tasks or external tools, which can lead to operational inefficiencies, duplicated efforts, increased risk of errors, and a higher administrative workload that negatively affects service quality.

As a solution, the development of a complementary web-based system is proposed, designed to function as a functional extension of the OKVet ERP, without replacing it or duplicating its core responsibilities. This new system will act as a layer of interaction and support, focused on customer relationship management (CRM), clinical follow-up, and the visualization of relevant information, while maintaining OKVet as the single and central source of clinical and administrative data.

The proposed system will allow authorized users to consult and update clinical information in a controlled manner, visualize medical records, manage appointments, exams, and follow-ups, and provide clients with a web portal where they can interact with information related to their pets, receive recommendations, and access automated reminders. The integration with OKVet is defined at a conceptual and functional level, ensuring that any modification made through the complementary system follows the validation and storage cycle established by the existing ERP.



---

### 1.2 Project members and Roles

| Name | Email | Photo | Rol |
|------|----------------------|------|-----|
| Mariana Carrasquilla | mcarrasqub@eafit.edu.co | ![](ruta/imagen.png) | Rol en el proyecto |
| David García | dgarciaz1@eafit.edu.co | ![](ruta/imagen.png) | Rol en el proyecto |
| Juan Manuel Gallo | jmgallol@eafit.edu.co | ![](ruta/imagen.png) | Rol en el proyecto |
| Samuel Llano | mcarrasqub@eafit.edu.co | ![](ruta/imagen.png) | Rol en el proyecto |

---

### 1.3 Target Audience and Context

The proposed system is intended for the following types of end users:

* Veterinarians and doctors, who use the system during medical consultations to access and update clinical information, review medical records, exams, treatments, and follow-ups, and support decision-making in patient care.

* Administrative staff, responsible for managing appointments, clients, billing information, and monitoring operational processes through consultation and administrative support features.

* Clients (pet owners), who interact with the system mainly through automated reminders and notifications, receiving information related to appointments, vaccinations, and periodic medical check-ups for their pets.

---
#### Usage Context

The system will be used within the daily operational environment of the AN Exóticos veterinary clinic, both during on-site medical consultations and administrative activities, as well as remotely by staff when reviewing information or managing appointments. Clients will interact with the system primarily outside the clinic through web-based notifications and reminders.

---
#### Interacting Software Systems

The solution will interact with the following software systems:

* OKVet, the veterinary ERP currently used by AN Exóticos, which acts as the primary system for storing and managing clinical and administrative data.

* Web browsers (such as Google Chrome, Mozilla Firefox, or similar), used by clinic staff to access the complementary web system.

* External communication services, such as email servers and WhatsApp messaging services, used to deliver automated reminders and notifications to clients.

---
#### Required Hardware Elements

The system requires the following hardware components for its operation:

* Desktop or laptop computers used by veterinarians and administrative staff within the clinic.

* Mobile devices (smartphones or tablets) used by staff or clients to receive notifications and reminders.

* A server or cloud infrastructure to host the complementary web system and manage integration with OKVet.

Internet connectivity, required for accessing the web system, synchronizing information with OKVet, and sending notifications.
> **Recomendación:** Elaborar un diagrama de contexto para representar gráficamente estas interacciones.

---

### 1.4 Description of the Interaction Process

The complementary web system of AN Exóticos, functionally integrated with the veterinary ERP OKVet, will enable structured and secure interaction based on user roles. This system will act as a support and extension layer, while OKVet remains the primary system for storing and managing clinical and administrative information.

The general interaction flow will be as follows:

#### Login and Access Control

All users must access the system through an authentication process using credentials.
The system will validate the user’s role (administrator, doctor, assistant, or administrative staff) and, based on this role, will enable or restrict specific functionalities of the complementary system, ensuring secure and controlled access to information.

#### Client and Pet Management

If a client is not previously registered in the OKVet ERP, the doctor or authorized staff may register the client’s basic information through the complementary system, which will then be sent to OKVet for storage and validation.
If the client already exists, the system will retrieve the information through the integration module and display it within the portal.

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

Any modifications made by the doctor through the complementary system will be sent to OKVet to follow its standard validation and storage process, avoiding data duplication and ensuring clinical data integrity.

#### Exam Registration and Visualization

Doctors may register and consult medical exams (laboratory tests, imaging, among others) through the complementary system.
The system will allow attaching files or digital results and associating them with the corresponding medical record.
All exam-related information will be stored and managed by OKVet, while the complementary system will facilitate visualization and consultation to support future diagnoses.

#### Appointment Management and Reminder Automation

The system will allow users to create, modify, and cancel medical appointments through the web portal.
These actions will be synchronized with OKVet for official registration.
Additionally, the complementary system will automate the sending of reminders for:

* Medical appointments

* Pending vaccinations

* Periodic check-ups

Reminders may be sent via email or WhatsApp notifications, improving communication with clients and reducing missed appointments.

#### Administrative Processes

Administrative staff will be able to view information related to:

* Billing

* Payments

This information will be retrieved from OKVet, avoiding data duplication and allowing the complementary system to function as a consultation, support, and administrative follow-up tool.

In this way, the system does not replace the existing ERP, but rather extends its capabilities, centralizing interaction with clinical and administrative information without altering the internal structure of OKVet.

---
### 1.5 Glossary of Terms

### ERP (Enterprise Resource Planning):
A software system that integrates and automates the operational, administrative, and clinical processes of an organization within a single platform.

### OKVet:
The veterinary ERP system currently used by AN Exóticos, which serves as the primary system for managing and storing clinical and administrative information.

### Medical Record:
An electronic record that stores, in a structured manner, all medical information related to a pet over time.

### User Roles:
A set of permissions and access levels assigned to different types of users within the system, determining which functionalities and information each user can access based on their responsibilities.

### Automated Reminders:
Scheduled notifications for appointments, vaccinations, and check-ups. These reminders aim to keep clients continuously informed about their pet’s health-related information.

### Complementary System:
A web-based application developed to extend the functionalities of the existing ERP (OKVet). It focuses on user interaction, clinical follow-up, reminder automation, and customer relationship management, without replacing or duplicating the core responsibilities of the ERP.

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
