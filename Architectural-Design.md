# Architecture design

## Scope
The system consists of the development of a web platform for the clinical and administrative management of the AN Exóticos veterinary clinic, with the purpose of centralizing information about clients, pets, medical records, medical history logs, and medical exams in a single system.
The solution will allow user authentication and role-based access control, including administrator, veterinarian doctor, and client roles. The administrator will be able to manage users and control system access, the doctor will be able to register and consult medical records, diagnoses, treatments, vaccines, observations, and medical exams, and clients will be able to access a web portal where they can consult information about their pets and receive notifications and reminders.
The system will also allow the management of clients and pets, the upload of files associated with medical exams, and the automation of reminders for appointments, vaccinations, and periodic checkups, improving clinical follow-up and communication with clients.
At this stage, the system will not include billing, payments, or inventory functionalities. The system will be an independent solution that will function as the main clinical and information management tool for the veterinary clinic.

## System Dimensions
The system will be a web application for the clinical management of the AN Exóticos veterinary clinic. It will allow access to three types of users: administrators, veterinarian doctors, and clients, each with specific functionalities according to their role.
The system will allow the management of clients, pets, medical records, diagnoses, treatments, vaccines, medical exams, and automated reminders. It will also include a web portal where clients can consult information about their pets.
The system will be accessible through modern web browsers and can be used on computers, tablets, or mobile devices with an internet connection. Information will be stored in a centralized database.

## Non-Functional Requirements
* Usability: The system must have a clear and intuitive interface, allowing users to perform their tasks easily.
* Security: Access to the system will be protected through user authentication with username and password, and role-based access control.
* Performance: The system must respond quickly to user actions, ensuring smooth operation.
* Availability: The system must be available during the veterinary clinic’s operating hours.
* Data Integrity: The system must ensure the correct and secure storage of information.
* Scalability: The system must allow future expansions, such as billing or inventory modules.
* Compatibility: The system must function correctly on modern web browsers and different devices.

## Domain Modeling
The system domain corresponds to veterinary clinical management, including the administration of users, clients, pets, and medical information. The main entities are the following:
### User
Represents any person who can access the system. It contains information such as identifier, name, email, password, and role. It allows control of system access.
### Administrator
Is a type of user responsible for managing the system. The administrator can create, modify, and manage users, clients, and pets, as well as supervise general system information.
### Doctor
Is a veterinarian user responsible for consulting and registering medical information. The doctor can access medical records and register diagnoses, treatments, vaccines, exams, and observations.
### Client
Represents the owner of one or more pets. It contains personal information such as name, phone number, and email. Clients can consult their pets’ information through the web portal.
### Pet
Represents the animal receiving medical care. It contains information such as name, species, breed, age, and owner. Each pet has an associated medical record.
###  Medical Record
Is the medical history of the pet. It contains diagnoses, treatments, vaccines, observations, and clinical follow-up information.
###  Medical Exam
Represents exams performed on the pet, such as laboratory tests or imaging. It is associated with a medical record.
###  Appointment
Represents a scheduled consultation between the doctor and the pet. It allows the organization of medical care.
###  Treatment
Represents the medications or procedures prescribed by the doctor for the pet.
###  Reminder
Represents an automatic notification sent to the client regarding appointments, vaccinations, or checkups.

<img width="1291" height="1024" alt="DataPet drawio" src="https://github.com/user-attachments/assets/edc9a729-8a8e-48f7-94a7-c2194eeaeb1a" />
