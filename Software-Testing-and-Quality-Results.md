## 1. Introduction

During Sprint 3 of the DataPet project, several validation activities were carried out to verify the quality, functionality, and usability of the system. These activities included usability testing with representative users, automated software testing, and code quality analysis using SonarQube.

The main objective of these tests was to confirm that the MVP meets the needs of the system’s main users: **Administrator**, **Doctor**, and **Client**. The tests also helped identify possible improvements in the interface, system behavior, and overall user experience.

This section presents the testing process, evaluated tasks, results obtained, findings, improvements applied, pending improvements, and final conclusions.

---

## 2. Usability Testing

The usability tests were designed to evaluate whether end users could interact with DataPet in a clear, efficient, and understandable way. These tests were based on the usability testing protocol defined in the previous sprint and executed during Sprint 3.

The tests focused on the main flows of the system according to the three user roles:

- Administrator
- Doctor
- Client

The purpose was to determine whether users could complete their tasks without major difficulties and whether the system interface was understandable for each role.

---

## 3. Participants

The tests were performed with representative users of the main roles of the system.

| Participant | Evaluated Role | Description |
| :--- | :--- | :--- |
| Ana María| Administrator | User responsible for administrative management and system supervision. |
| Gabriela | Doctor | User responsible for clinical and medical processes. |
| Alejo | Client | Pet owner who consults information about their pet. |

---

## 4. Evaluated Tasks

The evaluated tasks were selected according to the main functionalities of the DataPet MVP.

| Role | Evaluated Task |
| :--- | :--- |
| Administrator | Log in and manage system users. |
| Administrator | Consult registered clients or pets. |
| Doctor | Search for a registered pet and review its medical history. |
| Doctor | Register or update a medical consultation. |
| Client | Log in and consult their pet’s information. |
| Client | Review the information available in their profile. |

---

## 5. Evaluation Criteria

The following criteria were used to evaluate the interaction between users and the system:

| Criterion | Description |
| :--- | :--- |
| Execution Time | Time taken by the user to complete each task. |
| Success Rate | Indicates whether the user completed the task correctly. |
| Error Rate | Number of errors or difficulties encountered during the task. |
| Need for Assistance | Number of times the user required support. |
| Satisfaction | User perception after completing the test. |

---

## 6. Usability Testing Results

| Task | Result | Observations |
| :--- | :--- | :--- |
| Login | Successful | Users were able to access the system according to their assigned role. |
| User management | Successful | The Administrator understood the flow for creating and consulting users. |
| Pet consultation | Successful | Users were able to find pet information without major difficulties. |
| Medical history review | Successful | The Doctor correctly identified the patient’s clinical information. |
| Medical consultation registration | Partially successful | Some fields required clearer labels or additional instructions. |
| Client pet information review | Successful | The Client understood the information displayed on the screen. |

---

## 7. Main Usability Findings

Based on the usability tests, the following findings were identified:

- The general navigation of the system was understandable for users.
- Role-based access helped users identify the options available to them.
- Users were able to complete most of the main tasks successfully.
- Some medical forms required clearer field names.
- Some validation messages could be more descriptive.
- The Client view could include additional explanatory text to improve understanding.
- The medical consultation flow could be improved visually in future iterations.

---

## 8. Improvements Applied

Based on the results obtained from the usability tests, minor improvements were applied before the final delivery:

- Button texts were reviewed to improve clarity.
- Form labels were adjusted to make them easier to understand.
- Validation messages were reviewed.
- Some interface elements were reorganized to improve navigation.
- Minor visual adjustments were made in specific screens.

---

## 9. Pending Improvements

Some improvements were identified as possible future work for a hypothetical Sprint 4, since they require more analysis or development time.

| Pending Improvement | Description |
| :--- | :--- |
| Contextual help in forms | Add small instructions or tooltips inside clinical forms. |
| Improved medical history interface | Make the medical history module more visual and easier to navigate. |
| Advanced patient search | Include filters to search patients by name, species, owner, or medical status. |
| Improved client notifications | Add more detailed reminders or notifications for pet owners. |
| Enhanced appointment experience | Improve the appointment and reminder flow. |
| Administrative dashboard | Add more complete metrics and visual indicators for administrators. |

---

## 10. Automated Software Testing

In addition to usability testing, automated software tests were implemented to validate the main functionalities of the system.

These tests focused on critical flows such as authentication, role-based access control, appointment management, clinical records, medical observations, medical exam uploads, and doctor agenda privacy.

| Functionality | Test Type | Justification |
| :--- | :--- | :--- |
| Authentication | Functional Test | Validates secure access through user credentials. |
| Role-Based Access Control | Security / Integration Test | Ensures that each user can only access the modules allowed by their role. |
| Appointment Management | Integration Test | Validates the creation, modification, and cancellation of appointments. |
| Clinical Records | Functional Test | Verifies that diagnoses and treatments are correctly stored. |
| Clinical Observations | Integration Test | Validates the registration of patient progress and medical notes. |
| Medical Exam Uploads | Integration Test | Ensures correct handling of uploaded medical files. |
| Doctor Agenda | Functional Test | Verifies that each doctor can only view their assigned appointments. |

---

## 11. SonarQube Results

To complement the validation process, SonarQube was used as a code quality analysis tool. SonarQube was connected directly to the project repository and allowed the team to analyze aspects such as reliability, security, maintainability, and test coverage.

The analysis showed the following general results:

- Test coverage: **65%**
- Security performance: **Positive**
- Reliability performance: **Positive**
- Bugs detected: **0**
- Opportunities for improvement: increase test coverage in future versions

These results show that the project has a positive technical quality base. However, it is recommended to continue increasing automated test coverage in future iterations.

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/26e7ba92-fb6d-47c6-acf1-e027d99aa5ac" />

---

## 12. Evidence

The following evidence should be attached to support the testing process:

- Screenshots of usability testing sessions.
- Observation forms or notes taken during the tests.
- Screenshots of automated test execution.
- SonarQube report screenshot.
- Repository evidence showing the implemented tests.


<img width="500" height="450" alt="WhatsApp Image 2026-05-18 at 8 16 07 PM" src="https://github.com/user-attachments/assets/8ff9190a-b029-42f2-84a2-c61b9f9c2ea4" />

<img width="500" height="450" alt="Mari" src="https://github.com/user-attachments/assets/6aac4f0d-1813-4640-9041-cc1690c3b04a" />

<img width="500" height="450" alt="WhatsApp Image 2026-05-18 at 21 23 32" src="https://github.com/user-attachments/assets/a9e31bbd-280d-4baf-85da-657b3f1cb1fb" />

<img width="500" height="450" alt="Llano1" src="https://github.com/user-attachments/assets/02759b3a-5342-45e0-a2cd-2ebee809b0fd" />

<img width="500" height="450" alt="Llano2" src="https://github.com/user-attachments/assets/f722fc84-0dfd-466d-8ba6-65e2f990daa8" />

<img width="500" height="450" alt="Llano3" src="https://github.com/user-attachments/assets/dda04ee0-b4da-4021-ba76-755fdfd006a1" />

<img width="500" height="450" alt="Llano4" src="https://github.com/user-attachments/assets/41001729-483e-4021-9813-f6fd1ead4c5b" />

---

## 13. General Conclusion

The testing activities carried out during Sprint 3 allowed the team to validate that DataPet meets the main functionalities defined for the MVP. Users were able to complete most of the essential tasks successfully, and the system proved to be understandable for the Administrator, Doctor, and Client roles.

Usability testing helped identify interface improvements and areas where forms and messages could be clearer. Automated testing and SonarQube analysis provided technical evidence regarding the quality, reliability, and security of the system.

In conclusion, DataPet presents an adequate functional state for the final Sprint 3 delivery. The system meets the core needs of the project and provides a solid foundation for future improvements.