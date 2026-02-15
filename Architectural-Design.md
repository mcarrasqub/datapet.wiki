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


# Component Description

## System Components

### Frontend
**Description:** User interface that enables interaction between users (administrators, doctors, and clients) and the system. Provides the necessary views and forms to manage users, pets, medical appointments, clinical records, and other functionalities of the veterinary system.

**Responsibilities:**
- Render user interfaces
- Validate client-side input data
- Communicate with the Backend API through HTTP requests
- Manage application state in the browser
- Provide an intuitive and responsive user experience

**Proposed Technologies:**
- **React.js** or **Vue.js**: JavaScript framework for building dynamic user interfaces
- **HTML5/CSS3**: Page structure and styles
- **Tailwind CSS** or **Bootstrap**: CSS framework for responsive design
- **Axios**: HTTP client for backend communication
- **React Router** or **Vue Router**: Route management in the application

---

### Backend API
**Description:** Central system component that contains business logic and coordinates communication between different services. Acts as an intermediary between the frontend and specialized services (Auth Service, Appointment Service, User Management, Clinical Records Service, File Storage Service, Reminder Service).

**Responsibilities:**
- Expose RESTful endpoints for CRUD operations
- Validate and process frontend requests
- Coordinate calls to specialized services
- Apply business rules
- Manage transactions and data consistency
- Handle errors and exceptions

**Proposed Technologies:**
- **Node.js** with **Express.js**: Runtime environment and web framework
- **Python** with **FastAPI** or **Django REST Framework**: Alternative for robust APIs
- **Java** with **Spring Boot**: For enterprise architectures
- **JWT (JSON Web Tokens)**: For session management and authentication
- **Swagger/OpenAPI**: API documentation

---

### Auth Service
**Description:** Service specialized in user authentication and authorization. Manages login, registration, access tokens, and role-based permissions (Administrator, Doctor, Client).

**Responsibilities:**
- Authenticate user credentials
- Generate and validate access tokens (JWT)
- Manage roles and permissions
- Implement Role-Based Access Control (RBAC)
- Handle password recovery
- Log access attempts

**Proposed Technologies:**
- **JWT (JSON Web Tokens)**: Authentication tokens
- **bcrypt** or **Argon2**: Secure password hashing
- **OAuth 2.0**: Authorization protocol
- **Passport.js** (Node.js) or **Spring Security** (Java): Authentication middleware

---

### Appointment Service
**Description:** Service dedicated to managing medical appointments through WhatsApp integration. Allows creating, modifying, canceling, and querying appointments between doctors and pets via WhatsApp messaging.

**Responsibilities:**
- Process appointment requests received via WhatsApp
- Validate schedule availability
- Manage doctor calendars
- Update appointment status (pending, confirmed, completed, canceled)
- Send appointment confirmations through WhatsApp
- Query appointment history
- Parse and interpret WhatsApp messages for appointment creation

**Proposed Technologies:**
- **Node.js/Python/Java**: Microservice language
- **PostgreSQL** or **MySQL**: Relational database for storage
- **Redis**: Cache for schedule availability
- **WhatsApp Business API**: Integration for receiving and processing messages
- **NLP Library** (Dialogflow, Wit.ai, or Rasa): Natural language processing for message interpretation

---

### User Management
**Description:** Service responsible for managing user and client information and profiles. Handles CRUD operations on system users.

**Responsibilities:**
- Create, read, update, and delete users
- Manage administrator, doctor, and client profiles
- Maintain personal and contact information
- Validate user data
- Manage relationships between clients and pets

**Proposed Technologies:**
- **Node.js/Python/Java**: Microservice language
- **PostgreSQL** or **MongoDB**: Database for user information
- **Express Validator** or **Joi**: Data validation

---

### Clinical Records Service
**Description:** Service specialized in managing pet medical records. Handles diagnoses, treatments, vaccines, medical exams, and clinical observations.

**Responsibilities:**
- Create and update medical histories
- Register diagnoses and treatments
- Manage vaccine information
- Store medical exam results
- Maintain observations and clinical follow-ups
- Generate medical reports
- Control access to sensitive information

**Proposed Technologies:**
- **Node.js/Python/Java**: Microservice language
- **PostgreSQL**: Relational database for structured records
- **Elasticsearch**: Advanced search for medical records (optional)

---

### File Storage Service
**Description:** Service dedicated to storing and managing files related to the system, such as pet images, exam results, medical documents, and other attachments.

**Responsibilities:**
- Store files in the cloud
- Generate file access URLs
- Manage file access permissions
- Validate file type and size
- Optimize images
- Delete obsolete files

**Proposed Technologies:**
- **AWS S3** or **Google Cloud Storage**: Cloud storage
- **Azure Blob Storage**: Microsoft alternative
- **MinIO**: Open-source S3-compatible solution
- **Multer** (Node.js): Middleware for file uploads
- **Sharp** or **Pillow**: Image processing

---

### Reminder Service
**Description:** Service responsible for sending automatic reminders to clients about scheduled appointments, pending vaccines, medical checkups, and other important events related to their pets.

**Responsibilities:**
- Schedule automatic reminders
- Generate event-based notifications
- Send messages through WhatsApp and Email
- Manage message templates
- Log sent notifications
- Handle retries in case of failure

**Proposed Technologies:**
- **Node.js/Python**: Microservice language
- **Cron Jobs** or **Bull Queue**: Task scheduling
- **Node-cron** or **Celery**: Scheduled task management
- **Redis**: Message queue and cache

---

### Database
**Description:** Persistent storage component that contains all structured system information, including users, clients, pets, appointments, medical records, and configurations.

**Responsibilities:**
- Store data persistently
- Guarantee referential integrity
- Optimize queries through indexes
- Perform periodic backups
- Manage ACID transactions
- Scale according to demand

**Proposed Technologies:**
- **PostgreSQL**: Robust open-source relational database
- **MySQL**: Popular and widely supported alternative
- **MongoDB**: NoSQL database for unstructured data (optional)
- **Redis**: In-memory database for caching

---

### Cloud Storage
**Description:** Cloud storage service that hosts multimedia files and documents generated by the File Storage Service.

**Responsibilities:**
- Provide scalable storage
- Guarantee file availability and durability
- Manage data redundancy
- Provide secure access through signed URLs
- Optimize storage costs

**Proposed Technologies:**
- **AWS S3**: Amazon storage service
- **Google Cloud Storage**: Google Cloud Platform service
- **Azure Blob Storage**: Microsoft Azure service
- **Cloudinary**: Platform specialized in image and video management

---

## External Services

### WhatsApp API
**Description:** External API used by the Reminder Service and Appointment Service to send notifications, reminders, and process appointment requests from clients through WhatsApp.

**Responsibilities:**
- Send text messages through WhatsApp
- Receive and process incoming messages
- Manage delivery confirmation
- Handle approved message templates
- Process appointment booking requests
- Send appointment confirmations and updates

**Proposed Technologies:**
- **Twilio API for WhatsApp**: Robust commercial service
- **WhatsApp Business API**: Official Meta API
- **Baileys**: Open-source library for WhatsApp Web
- **Webhooks**: For receiving incoming messages

---

### Email Server
**Description:** Email server used by the Reminder Service to send notifications, confirmations, and reminders to clients via email.

**Responsibilities:**
- Send transactional emails
- Manage email templates
- Track email delivery
- Handle bounces and errors

**Proposed Technologies:**
- **SendGrid**: Transactional email service
- **Amazon SES**: AWS Simple Email Service
- **Mailgun**: Email platform for developers
- **Nodemailer** (Node.js): Library for sending emails
- **SMTP**: Standard email sending protocol

---

## General Architecture

The system follows a **microservices architecture** where each component has well-defined responsibilities and communicates through REST APIs. This architecture provides:

- **Scalability**: Each service can scale independently
- **Maintainability**: Changes in one service do not affect others
- **Resilience**: Failure in one service does not compromise the entire system
- **Technological flexibility**: Each service can use the most appropriate technology
- **Ease of deployment**: Independent deployments per service

<img width="944" height="665" alt="image" src="https://github.com/user-attachments/assets/e0c3ec24-fa1f-4f53-b992-2ebabe14710d" />


