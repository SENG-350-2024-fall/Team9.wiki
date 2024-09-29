# 1. System Description<br>
The Mr. ED's system will serve patients who require medical attention. The system will ask them to register their ailment and provide personal information. Based on registration data, the Mr. ED's system will guide the patient through a "virtual triage" which will sort the patient’s health issue based on the current queue of patients in the area as well as the severity of the health issue for common symptoms. The system will then decide whether the patient needs emergency care, general practitioner care, over-the-counter medication or a nurse hotline call. If the patient needs to visit an emergency department, they will wait at home for their appointment according to the current wait time from the Mr. ED's system. If the patient is not present for their given appointment time, the Emergency Department Manager, who is responsible for maintaining patient flow in the emergency department, may bump any absent patients off. Notifications will inform patients when they can visit the emergency department, update them on the progress of their condition's assessment, and provide guidance on any actions they should take. Since the needs of hospital departments fluctuate, accurately fulfilling the equipment, staffing and space requirements of the various medical units can be a complex task. Thus the Mr. ED's system also has functionality that allows the Emergency Department Manager to view and track statistics of their emergency department. Then, in an autonomous feature, the Emergency Department Manager can have these statistics used to dynamically schedule staff and order hospital products based on demand. There will also be an option that allows for manual staff scheduling and product ordering per the preference of the Emergecny Department Manager who can also review their department statistics through the Mr. ED's system to guide their decisions.<br>

# 2. Use Case Views<br>
# Hotline Nurse Actor
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/Nurse_Hotline_UseCaseDiagram.drawio.png)

| **Field**                                   | **Description**                                                                                                                  |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 1. View_Respond_Patient_Call<br>                                                                                                 |
| **Modification History**                    | **history** created 9/19/24 Amir Abdullahi.                                                                                      |
| **Description**                             | Nurses can use Mr. ED to view and respond to patients awaiting a call.                                                           |
| **Actors**                                  | - Nurse (Primary)<br> - System (Mister Ed)<br> - Patient                                                                         |
| **Assumptions**                             | The patient remains on the hotline until the Nurse responds to them.                                                             |
| **Steps**                                   | 1. Nurse selects "Hotline Waitlist" in Mr. ED app.<br> 2. Nurse selects a patient.<br> 3. Nurse responds to the patient.         |
| **Variations (Optional)**                   | NA.                                                                                                                              |
| **Non-Functional (Optional)**               | Nurses must be able to view patients waiting in a UI that is easily navigable and has a simple to read layout.                   |
| **Issues**                                  | How will Mr. ED regulate the length of calls to ensure that all the patients are servered effectively?                           | 

| **Field**                                   | **Description**                                                                                                                  |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 2. View_Summary_Patient_Call<br>                                                                                                 |
| **Modification History**                    | **history** created 9/19/24 Amir Abdullahi.                                                                                      |
| **Description**                             | Nurses can use Mr. ED to view summary of patient condition awaiting call.                                                        |
| **Actors**                                  | - Nurse (Primary)<br> - System (Mister Ed)<br> - Patient                                                                         |
| **Assumptions**                             | The patient provided a description of their condition to Mr. ED prior to getting on the hotline.                                 |
| **Steps**                                   | 1. Nurse selects "Hotline Waitlist" in Mr. ED app.<br> 2. Nurse selects a patient.<br> 3. Nurse selects the patient's sumamry.   |
| **Variations (Optional)**                   | NA.                                                                                                                              |
| **Non-Functional (Optional)**               | Summary must be provided to nurse in a concise format that allows the nurse to quickly understand the patient's condition.       |
| **Issues**                                  | Will the summary of the patient's condition provide enough information for the nurse responding to the call?                     | 


| **Field**                                   | **Description**                                                                                                                  |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 3. Auto_Log_Patient_Call<br>                                                                                                     |
| **Modification History**                    | **history** created 9/19/24 Amir Abdullahi.                                                                                      |
| **Description**                             | Nurses can use Mr. ED’s auto-log feature to generate a summary transcript of the patients call.                                  |
| **Actors**                                  | - Nurse (Primary)<br> - System (Mister Ed)<br> - Patient                                                                         |
| **Assumptions**                             | The auto-log feature can accurately transcribe most patient voices accross varying clarities, speeds and accents of voices.      |
| **Steps**                                   | 1. Nurse responds to the patient.<br> 2. Nurse toggles "Auto-Log" to "On".<br> 3. Nurse continues the call with the patient.     |
| **Variations (Optional)**                   | #2. Nurse may toggle "Auto-Log" to "Off" if the patient does not want thier call transcribed.                                    |
| **Non-Functional (Optional)**               | The transcriber's speech to text latency must be minimal and in the worst case the latency must be no more than 5 seconds.       |
| **Issues**                                  | What will happen in cases where the auto-log feature can not effectively transcribe the conversation?                            | 

| **Field**                                   | **Description**                                                                                                                  |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 4. Send_Patient's_Call_Transcript<br>                                                                                            |
| **Modification History**                    | **history** created 9/19/24 Amir Abdullahi.                                                                                      |
| **Description**                             | Nurses can ask Mr. ED to send transcript of the patient’s call to the desired hospital and department.                           |
| **Actors**                                  | - Nurse (Primary)<br> - System (Mister Ed)<br> - Patient<br> - Hospital                                                          |
| **Assumptions**                             | A transcript of the patient's call actually exists and sending the transcript does not violate the patient's privacy.            |
| **Steps**                                   | 1. Call ends.<br> 2. Nurse selects "Send Transcript to Hospital" and sends the transcript to the desired hospital and department.|
| **Variations (Optional)**                   | #2. Nurse will not select "Send Transcript to Hospital" if there is no transcript or if the patient does not consent.            |
| **Non-Functional (Optional)**               | Sending the transcript of the patient's call must be secure.                                                                     |
| **Issues**                                  | Will the nurse have to further revise the transcript if it has too much irrelevant info before sending it to the hospital?       |

| **Field**                                   | **Description**                                                                                                                  |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 5. Direct_Patient_After_Call<br>                                                                                                 |
| **Modification History**                    | **history** created 9/19/24 Amir Abdullahi.                                                                                      |
| **Description**                             | Nurses can ask Mr. ED to direct patient to a General Practitioner(GP) or ED if the call did not resolve the patient's condition. |
| **Actors**                                  | - Nurse (Primary)<br> - System (Mister Ed)<br> - Patient                                                          |
| **Assumptions**                             | The patient will follow the directions of the nurse to go to either a GP or ED after the call.                                   |
| **Steps**                                   | 1. Call ends.<br> 2. Nurse selects "Direct Patient"<br> 3. Nurse selects GP or ED based on the patient's need.                   |
| **Variations (Optional)**                   | NA.                                                                                                                              |
| **Non-Functional (Optional)**               | NA.                                                                                                                              |
| **Issues**                                  | Could the patient have avoided being directed to a GP or ED if they had been better paired with a different nurse on the hotline?| 

# General Practitioner Actor

![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/JustinWork/General_Practitioner_UseCaseDiagram.png)

| **Field**                                   | **Description**                                                                                                                 |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 6. Patient_Approval_Practitioner <br>            
| **Modification History**                    | **history** created 9/19/24 Justin Paetkau.                                                                                     |
| **Description**                             | The general practitioner has to approve all appointments set up by Mister Ed. This is helpful to ensure the general practitioner has time in his schedule for all his appointments and nothing was mistakenly scheduled at a bad time as well. Additionally, it gives the general practitioner a chance to review the reason for the appointment to ensure it is valid and a mistake was not made by the Mister Ed System.                                                                                                                                |
| **Actors**                                  | - General Practitioner (Primary)<br>- System (Mister Ed)<br>- Patient  |
| **Assumptions**                             | - General practitioner has enough time to review appointments.<br>- Their is enough data attached to each appointment for an effective analysis, for approval.                                                                                                                              |
| **Steps**                                   | 1. General practitioner reviews appointments set up by Mister Ed System.<br>2. General practitioner approves apointments.                                                                                                                               |
| **Variations (Optional)**                   | #2. Don't require approvals, and instead assume if nothing is done it is approved.                                                                                                                             |
| **Non-Functional (Optional)**               | NA.                                                                                                                                |
| **Issues**                                  | Could the Mister Ed system bog down general practitioners with extra work related to rescheduling and reviewing appointments if it is unreliable?                                                                                                                                | 

| **Field**                                   | **Description**                                                                                                                 |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 7. Patient_Appointment <br>                                                |
| **Modification History**                    | **history** created 9/19/24 Justin Paetkau.                                                                                     |
| **Description**                             | The general practitioner conducts an appointment with the patient regarding their health issues reported through the Mister Ed System.                                                                                                                                |
| **Actors**                                  | - General Practitioner (Primary)<br>- System (Mister Ed)<br>- Patient                                                                                                                              |
| **Assumptions**                             | - Patients arrive on time for their appointments.<br>- The general practitioner has access to the patient's medical history and relevant information during the consultation.                                                                                                                             |
| **Steps**                                   | 1. Patient arrives for appointment.<br>2. General practitioner conducts appointment.                                                                                                                                |
| **Variations (Optional)**                   | NA.                                                                                                                             |
| **Non-Functional (Optional)**               | NA.                                                                                                                                |
| **Issues**                                  | Could their be challanges with communication for the patient to arrive on time based on communication through the Mister Ed System?                                                                                                                                | 


| **Field**                                   | **Description**                                                                                                                 |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 8. Patient_Diagnosis <br>                                  |
| **Modification History**                    | **history** created 9/19/24 Justin Paetkau.                                                                                     |
| **Description**                             | The general practitioner assesses the patient’s symptoms, performs necessary examinations, and makes a diagnosis based on the information gathered during the appointment and relevant medical history from the Mister Ed System.                                                                                                                                |
| **Actors**                                  | - General Practitioner (Primary)<br>- System (Mister Ed)<br>- Patient                                                                                                                               |
| **Assumptions**                             | - The general practitioner has access to diagnostic tools and tests if needed.                                                                                                                               |
| **Steps**                                   | 1. The general practitioner performs neccasary tests to diagnose patient.<br>2. The general practitioner makes a diagnosis.<br>3. The general practitioner records the diagnosis in the Mister Ed System.|
| **Variations (Optional)**                   | NA.                                                                                                                             |
| **Non-Functional (Optional)**               | NA.                                                                                                                                |
| **Issues**                                  | 1. Could their be misscommunication about symptoms due to Mister Ed medium largely transmitting through text?                                                                                                                                | 


| **Field**                                   | **Description**                                                                                                                 |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 9. Practitioner_Override_ER <br>                                   |
| **Modification History**                    | **history** created 9/19/24 Justin Paetkau.                                                                                     |
| **Description**                             | The general practitioner has the authority to override scheduled appointments and direct patients to the emergency room (ER) when their condition is deemed urgent or critical. This is in place to prevent a misientified emergency that the Mister Ed System may have missed.                                                                                                                               |
| **Actors**                                  | - General Practitioner (Primary)<br>- System (Mister Ed)<br>- Patient                                                                                                                               |
| **Assumptions**                             | - Their is enough information within the Mister Ed System to effectively make these decisions.<br>2. Their is an effective direct method of communication with the patient.                                                                                                                               |
| **Steps**                                   | 1. General practitioner reviews appointments set up by Mister Ed System.<br>2. During the evaluation the general practitioner realizes that the symptoms point towards a potentially urgent health issue.<br>3. General practitioner sends the patient straight to the ER through the Mister Ed System.                                                                                                                               |
| **Variations (Optional)**                   | NA.                                                                                                                             |
| **Non-Functional (Optional)**               | - Communication after overriding to the ER should be fast and contacting the patient should be persistent.<br>- Override requests should be logged for review to identify errors the Mister Ed System made.|
| **Issues**                                  | Could this system overun the ER with false alarms based on insufficient data being communicated via the Mister Ed System?                                                                                                                                | 

| **Field**                                   | **Description**                                                                                                                 |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 10. Practitioner_Prescription<br>                                   |
| **Modification History**                    | **history** created 9/19/24 Justin Paetkau.                                                                                     |
| **Description**                             | The general practitioner can write prescriptions directly within the Mister Ed System, which then relays the information to the designated pharmacy as well as the patient with all the necessary data.                                                                                                       |
| **Actors**                                  | - General Practitioner (Primary)<br>- System (Mister Ed)<br>- Patient<br>- Pharmacy                                                                                                                              |
| **Assumptions**                             | - Information is able to accurately be communicated to both the pharmacy and patient in a secure manner.                                                                                                                             |
| **Steps**                                   | 1. General practitioner enters prescription details into the Mister Ed System.<br>2. The Mister Ed System processes the entry, for any potential conflicts or errors.<br>3. The Mister Ed System emails the prescription information to both the pharmacy and patient.                                                                                                                             |
| **Variations (Optional)**                   | NA.                                                                                                                             |
| **Non-Functional (Optional)**               | - The prescription data must be securely transmitted to maintain patient confidentiality.                                                                                                                                |
| **Issues**                                  | Could their be potential privacy concerns with transmitting the prescription information?                                                                                                                                | 

| **Field**                                   | **Description**                                                                                                                 |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 11. Ed_Setup_Appointments_Practitioner <br>                                   |
| **Modification History**                    | **history** created 9/19/24 Justin Paetkau.                                                                                     |
| **Description**                             | The Mister Ed System has a semi-automated process for creating appointments for patients that need a general practioner within their area. The system must notify the general practitioner of the appointments set up within their schedule for thier final approval.                                                                                                                                |
| **Actors**                                  | - General Practitioner (Primary)<br>- System (Mister Ed)<br>- Patient<br>- Pharmacy                                                                                                                              |
| **Assumptions**                             | - Mister Ed System is relatively reliable in its assesment of a general practitioner being needed.<br>- Schedule of general practitioner is known or input somewhere.                                                                                                                               |
| **Steps**                                   | 1. Mister Ed System asseses that the symptoms of the patient require a general practitioner<br>2. Mister Ed System sets an appointment time with a general practitioner                                                                                                                                |
| **Variations (Optional)**                   | NA.                                                                                                                             |
| **Non-Functional (Optional)**               | - Data security must be managed with the transmistion to the general practitioner.                                                                                                                                |
| **Issues**                                  | How will the general practitioner's office manage appointments being set through the office directly and the Mister Ed system simultaneously?                                                                                                                                | 



# Emergency Department Manager Actor<br>
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/ED_Manager_UseCaseDiagram.drawio.png)
---
| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 12. Manage_Waitlist                                                           |
| **Modification History**                    |  created 09/26/2024 - by Elior Desage        |
| **Description**                             | Emergency Department Manager can manage the waitlist in the Mister Ed's system, adjusting patient priorities based on critical needs or schedule.                  |
| **Actors**                                  | - **Emergency Department Manager(Primary)**: Medical Information System facilitating registration and queue management.<br>  - **Patients**: People seeking medical attention on the waitlist.                                                                |
| **Assumptions**                             | - Emergency Department Manager has access to the waitlist and the authority to adjust it.<br> - Emergency Department has up-to-date information on capacity and wait times.                                  |
| **Steps**                                   | 1. Emergency Department Manager selects "Manage Waitlist" in the system.<br> 2. Emergency Department Manager adjusts patient priorities or removes patients.                                  |
| **Variations (Optional)**                  | NA.                                                               |
| **Non-Functional (Optional)**              | Changes should be reflected in real-time and notify staff of updates to patient orders.                                          |
| **Issues**                                 | - Handling last-minute changes in Emergency Department capacity (e.g., sudden influx of emergency cases).<br> - Ensuring accurate and timely updates for Emergency Department wait times and treatment time.     |

---

| **Field**                                   | **Description**                                                                                                                    |
|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 13. Track_ED_Statistics                                                                                                             |
| **Modification History**                    | created 09/26/2024 - by Elior Desage .                                                                                        |
| **Description**                             | Emergency Department Manager can use the system to track statistics such as average wait time, patient inflow/outflow, and staff workload.           |
| **Actors**                                  | - Emergency Department Manager (Primary)<br> - System (Mister Ed's)<br> - Patient                                                                                    |
| **Assumptions**                             | Emergency Department Manager requires up-to-date statistics to improve emergency department performance.                                                              |
| **Steps**                                   | 1. Emergency Department Manager selects "Emergency Department Statistics" from the menu.<br> 2. The system displays various statistics related to Emergency Department operations.<br>    |
| **Variations (Optional)**                   | Emergency Department Manager can filter statistics by time period or patient type.                                                                   |
| **Non-Functional (Optional)**               | The data should be presented in easy-to-read charts and tables for quick decision-making.                                           |
| **Issues**                                  | How often should data be updated, and what sources are used to gather this data?            |

---


| **Field**                                   | **Description**                                                                                                                    |
|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 14. Auto_Schedule_Staff_Shifts                                                                                                      |
| **Modification History**                    | created 09/26/2024 - by Elior Desage .                                                                                        |
| **Description**                             | Emergency Department Manager uses an automated system feature to schedule staff shifts based on patient load and staff availability.                  |
| **Actors**                                  | - Emergency Department Manager (Primary)<br> - System (Mister Ed's)<br> - On-call staff                                                                                  |
| **Assumptions**                             | The system has access to staff schedules and patient load projections.                                                             |
| **Steps**                                   | 1. Emergency Department Manager selects "Auto-Schedule Shifts" in the system.<br> 2. The system generates shift schedules based on criteria.<br>      |
| **Variations (Optional)**                   | Manager can manually adjust shift suggestions provided by the system.                                                              |
| **Non-Functional (Optional)**               | The scheduling algorithm must consider staff preferences and regulations for shift lengths.                                         |
| **Issues**                                  | How will the system handle conflicts between patient needs and staff availability?                                                 |

---

| **Field**                                   | **Description**                                                                                                                    |
|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 15. Reorganize_Patient_Appointments                                                                                                 |
| **Modification History**                    | created 09/26/2024 - by Elior Desage .                                                                                        |
| **Description**                             | Emergency Department Manager can reorganize the waitlist when a patient is late to an appointment to ensure smooth flow of patients in the emergency department.        |
| **Actors**                                  | - Emergency Department Manager (Primary)<br> - System (Mister Ed)<br> - Patient                                                                      |
| **Assumptions**                             | Patients might be late for their scheduled appointments, and the manager has the authority to adjust the schedule.                 |
| **Steps**                                   | 1. Emergency Department Manager is alerted of a late patient.<br> 2. Emergency Department  Manager selects "Reorganize Appointments".<br> 3. System adjusts waitlist.<br>|
| **Variations (Optional)**                   | The system could provide suggestions on patient flow adjustments.                                                                  |
| **Non-Functional (Optional)**               | Updates must occur quickly to avoid patient backlog in the emergency department.                                                                     |
| **Issues**                                  | How will the system prioritize reorganization when multiple patients are late?                                                     |
---

| **Field**                                   | **Description**                                                                                                                    |
|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 16. Toggle_Wait_Room_Capacity                                                                                                       |
| **Modification History**                    | created 09/26/2024 - by Elior Desage .                                                                                        |
| **Description**                             | Emergency Department Manager can adjust the capacity of the emergency department waiting room based on the average length of patient appointments.                     |
| **Actors**                                  | - Emergency Department Manager (Primary)<br> - System (Mister Ed)<br> -Patient                                                                                    |
| **Assumptions**                             | Emergency Department Manager needs flexibility in adjusting room capacity to manage patient flow effectively.                                        |
| **Steps**                                   | 1. Emergency Department Manager selects "Toggle Wait Room Capacity".<br> 2. The system adjusts capacity based on manager input.<br>                   |
| **Variations (Optional)**                   | NA.                                                                                                                                |
| **Non-Functional (Optional)**               | Adjustments should take into account current and projected patient inflow.                                                          |
| **Issues**                                  | What factors should the system consider when adjusting the wait room capacity (e.g., emergency cases)?                             |

# Patient Actor
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/PatientUseCaseDiagram.drawio.png)

| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 17. Log In                                                          |
| **Modification History**                    |  created 2024/09/26 by Oliver Goodrum          |
| **Description**                             | This use case allows the user to log in to their account where all of their medical information and medical history is stored.|
| **Actors**                                  | - **Patient**: Person seeking medical attention. |
| **Assumptions**                             | - The patient has access to a mobile device or computer with Mister ED and a wifi connection.<br> - The patient already has a Mister ED account.|
| **Steps**                                   | 1. The user clicks on the log in button on the Mister ED System.<br> 2. The user is presented with two text boxes and two buttons. One text box says username and the other says password, and one button says log in and the other says create an account.<br> 3. The user enters their username into the username text box and their password into the password text box.<br> 4. The user presses the log in button and is taken to the homepage. |
| **Variations (Optional)**                  | - If the user enters an invalid password or username into the text boxes when they press on the login button, then text will show up on screen saying "Invalid username and/or password". Additionally the text boxes will be cleared and the user will be able to re-enter their username and password as normal. |
| **Non-Functional (Optional)**              | - The system must be secure and not allow someone to access other peoples accounts.<br> - The system should be availible to users who have entered the right username and password.<br> - The system should be user friendly with a nice appearance and colours.|
| **Issues**                                 | - Storing the usernames and passwords on a secure database.

| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 18. Log Out                                                          |
| **Modification History**                    |  created 2024/09/26 by Oliver Goodrum          |
| **Description**                             | This use case allows the user to log out of their account where all of their medical information and medical history is stored.|
| **Actors**                                  | - **Patient**: Person seeking medical attention. |
| **Assumptions**                             | - The patient is currently logged in to the Mister ED system.|
| **Steps**                                   | 1. The user clicks on their account profile in the top right of the screen.<br> 2. They are presented with the log out button.<br> 3. They click on the log out button and they are now logged out of their account. |
| **Variations (Optional)**                  | NA |
| **Non-Functional (Optional)**              | - This should be intuitive for the user to ensure that the user does not log out accidently |
| **Issues**                                 | How will the system be different when the user is logged in compared to when they are not?

| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 19. Call Nurse Hotline                                                          |
| **Modification History**                    |  created 2024/09/26 by Oliver Goodrum          |
| **Description**                             | This use case allows the patient to call the nurse hotline to get medical advice from a rgistered nurse.|
| **Actors**                                  | - **Patient**: Person seeking medical attention.<br> - **Nurse**: A registered nurse employed to answer the nurse hotline|
| **Assumptions**                             | - The patient has access to a mobile device or computer with Mister ED.<br> - The patient starts on the Mister ED homepage. |
| **Steps**                                   | 1. The patient clicks on the nurse hotline tab from the homepage.<br> 2. On the nurse hotline tab there is a button that says "Call Nurse Hotline" that the patient will click on.<br> 3. The patient is put into the nurse hotline waitlist and waits until a nurse is availible.<br> 4. Now that a nurse is availible the patients call is answered.<br> 5. The patient talks with the nurse about his symptoms and the nurse helps them with what they should do next.<br> 6. Once the patient and nurse are done talking then either the patient or nurse can end the call.|
| **Variations (Optional)**                  | - If the patient does not want to use a wifi connection to call the nurse hotline then they can call using their cell service.|
| **Non-Functional (Optional)**              | - The call must be secure not allowing anyone other than the nurse and patient to hear the call.|
| **Issues**                                 | - The patient could try to make the call to the nurse hotline with a poor wifi or cell connection.

| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 20. Create New Account                                                          |
| **Modification History**                    | created 2024/09/26 by Oliver Goodrum          |
| **Description**                             | This use case allows the patient to create their account where all of their medical information and medical history is stored.|
| **Actors**                                  | - **Patient**: Person seeking medical attention. |
| **Assumptions**                             | - The patient has access to a mobile device or computer with Mister ED and a wifi connection.<br>|
| **Steps**                                   | 1. The patient is on the Mister Ed homescreen and clicks on create new account.<br> 2. The patient enters the username and password that they would like for their account.<br> 3. The patient enters all of their medical information and medical history to add to their account.<br> 4. Now that all of the patients information is entered they can click on the button that says "Create Account" and their account will be created, they will logged in, and they will be on the hompage.|
| **Variations (Optional)**                  | - If the username that the patient enters is already taken then the Mister Ed system will prompt them to change their username.|
| **Non-Functional (Optional)**              | - The system must be secure and force users to make good passwords.
| **Issues**                                 | - Storing the usernames and passwords on a secure database.

| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 21. View Nearby Hospital                                                          |
| **Modification History**                    | created 2024/09/28 by Oliver Goodrum          |
| **Description**                             | This use case allows the patient to view all the hospitals nearest to their location.|
| **Actors**                                  | - **Patient**: Person seeking medical attention. |
| **Assumptions**                             | - The patient has access to a mobile device or computer with Mister ED and a wifi connection.<br> - The patient has their GPS location turned on.|
| **Steps**                                   | 1. The patient is on the Mister Ed homescreen and clicks on view nearby hospitals.<br> 2. They are taken to a map showing their location as well as all of the hospitals near their location.<br> 3. The user can then click on one of the hospitals to view the waitime as well as an estimation of how long it will take the patient to get to the hospital.|
| **Variations (Optional)**                  |NA |
| **Non-Functional (Optional)**              | - The system should be accurate showing the correct travel times.
| **Issues**                                 | - Choosing a map to use for our system

| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 22. Register for Virtual Triage                                                          |
| **Modification History**                    | created 2024/09/28 by Oliver Goodrum          |
| **Description**                             | This use case allows the patient to register for the virtual triage.|
| **Actors**                                  | - **Patient**: Person seeking medical attention. |
| **Assumptions**                             | - The patient has access to a mobile device or computer with Mister ED and a wifi connection.<br>|
| **Steps**                                   | 1. The patient is on the Mister Ed homescreen and clicks on virtual triage.<br> 2. The patient is prompted to enter their symptoms.<br> 3. Once the patient has entered their symptoms they then wait for the system to respond with what they should do next.
| **Variations (Optional)**                  | NA |
| **Non-Functional (Optional)**              | - The system should be quick as patients may need urgent attention.
| **Issues**                                 | - Getting correct information about a patient symptoms.

| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 23. View Virtual Triage Response                                                          |
| **Modification History**                    | created 2024/09/28 by Oliver Goodrum          |
| **Description**                             | This use case allows the patient to view the response from the system once they have registered for the virtual triage.|
| **Actors**                                  | - **Patient**: Person seeking medical attention. |
| **Assumptions**                             | - The patient has access to a mobile device or computer with Mister ED and a wifi connection.<br> - The patient has already entered their symptoms and completed the virtual traige registration.|
| **Steps**                                   | 1. The patient is in the Mister Ed system and receives a noitification at the top of their screen that they can click on.<br> 2. The patient clicks on the notification.<br> 3. The patient is then taken to a page with options for what they should do next. Each option lists positives and negatives. Additionally, the options are ranked by what the system thinks is best based on the pateints symptoms and medical history.
| **Variations (Optional)**                  | - If the system reccomends that the patient should go to the hospital then they are able to register for the hospital waitlist. |
| **Non-Functional (Optional)**              | - The system should be quick as patients may need urgent attention.
| **Issues**                                 | - How to rank all the options given to the patient.

| **Field**                                   | **Description**                                                                                          |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 24. View Waitlist                                                      |
| **Modification History**                    | created 2024/09/28 by Oliver Goodrum          |
| **Description**                             | This use case allows the patient to view the hospital that they are in.|
| **Actors**                                  | - **Patient**: Person seeking medical attention. |
| **Assumptions**                             | - The patient has access to a mobile device or computer with Mister ED and a wifi connection.<br> - The patient is on an ER waitlist for a hospital.|
| **Steps**                                   | 1. The patient is on the Mister Ed homescreen and clicks on waitlist.<br> 2. The patient can see where they are in the waitlist, such as how many people are ahead of them and the estimated time that it will take until they are helped.
| **Variations (Optional)**                  | - When the patient has clicked on the waitlist they can then choose to leave the waitlist if they decide they do not want to be seen by the doctor anymore. |
| **Non-Functional (Optional)**              | - The system should have accurate wait times so that the patients are satisfied and not waiting longer than they expected to wait.
| **Issues**                                 | - Getting correct wait times can be tricky as we do not know the length of time that it will take to treat each patient.

# 3. Contributions<br>
Amir Abdullahi:<br>
Developed use cases including diagram and textual description for Hotline Nurse primary actor.<br> 
Wrote system description for Emergency Department Manager.<br> Revised overall system description paragraph.<br> 
Elior Desage:<br> 
Developed use cases including diagram and textual description for Emergency Department Manager primary actor.<br>
Wrote system description including emergency department, patient, hotline nurse and general practioner.<br>
Justin Paetkau:<br> 
Developed use cases including diagram and textual description for General Practitioner primary actor.<br>
Contributed to the system description paragraph, writing the section on triage.<br>
Oliver Goodrum:<br> 
Developed use cases including diagram and textual description for Patient primary actor.<br>