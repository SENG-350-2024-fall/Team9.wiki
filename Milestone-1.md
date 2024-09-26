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
| **Use Case Identifier and Reference Number**| 1. Approves patient appointments being set up from Mister Ed <br>            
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
| **Use Case Identifier and Reference Number**| 2. Sees patients <br>                                                |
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
| **Use Case Identifier and Reference Number**| 3. Diagnose patients <br>                                  |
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
| **Use Case Identifier and Reference Number**| 4. Can override the appointments and send the patient directly to ER <br>                                   |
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
| **Use Case Identifier and Reference Number**| 5. Can write out prescription and Mister Ed relays information to both pharmacy and patient<br>                                   |
| **Modification History**                    | **history** created 9/19/24 Justin Paetkau.                                                                                     |
| **Description**                             | The general practitioner can write prescriptions directly within the Mister Ed System, which then relays the information to the designated pharmacy as well as the patient with all the neccesary data.                                                                                                       |
| **Actors**                                  | - General Practitioner (Primary)<br>- System (Mister Ed)<br>- Patient<br>- Pharmacy                                                                                                                              |
| **Assumptions**                             | - Information is able to accurately be communicated to both the pharmacy and patient in a secure manner.                                                                                                                             |
| **Steps**                                   | 1. General practitioner enters prescription details into the Mister Ed System.<br>2. The Mister Ed System processes the entry, for any potential conflicts or errors.<br>3. The Mister Ed System emails the prescription information to both the pharmacy and patient.                                                                                                                             |
| **Variations (Optional)**                   | NA.                                                                                                                             |
| **Non-Functional (Optional)**               | - The prescription data must be securely transmitted to maintain patient confidentiality.                                                                                                                                |
| **Issues**                                  | Could their be potential privacy concerns with transmitting the prescription information?                                                                                                                                | 

| **Field**                                   | **Description**                                                                                                                 |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Use Case Identifier and Reference Number**| 6. Sets up patient appointments for General Practitioner <br>                                   |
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
| **Use Case Identifier and Reference Number**| 1. Manage waitlist                                                           |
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
| **Use Case Identifier and Reference Number**| 2. Track_ED_Statistics                                                                                                             |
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
| **Use Case Identifier and Reference Number**| 3. Auto_Schedule_Staff_Shifts                                                                                                      |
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
| **Use Case Identifier and Reference Number**| 4. Reorganize_Patient_Appointments                                                                                                 |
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
| **Use Case Identifier and Reference Number**| 5. Toggle_Wait_Room_Capacity                                                                                                       |
| **Modification History**                    | created 09/26/2024 - by Elior Desage .                                                                                        |
| **Description**                             | Emergency Department Manager can adjust the capacity of the emergency department waiting room based on the average length of patient appointments.                     |
| **Actors**                                  | - Emergency Department Manager (Primary)<br> - System (Mister Ed)<br> -Patient                                                                                    |
| **Assumptions**                             | Emergency Department Manager needs flexibility in adjusting room capacity to manage patient flow effectively.                                        |
| **Steps**                                   | 1. Emergency Department Manager selects "Toggle Wait Room Capacity".<br> 2. The system adjusts capacity based on manager input.<br>                   |
| **Variations (Optional)**                   | NA.                                                                                                                                |
| **Non-Functional (Optional)**               | Adjustments should take into account current and projected patient inflow.                                                          |
| **Issues**                                  | What factors should the system consider when adjusting the wait room capacity (e.g., emergency cases)?                             |


Document use cases textually with [this guideline and template](https://www.bredemeyer.com/pdf_files/use_case.pdf).<br> 
We recommend using [PlantUML with GitHub Integration](https://github.com/jgraph/drawio-github).<br>
[Assignment Info](https://bright.uvic.ca/d2l/lms/dropbox/user/folder_submit_files.d2l?db=171492&grpid=385768&isprv=0&bp=0&ou=360476).<br>

# 3. Contributions<br>
Amir:<br>
Developed use cases including diagram and textual description for Hotline Nurse primary actor.<br> 
Wrote system description for Emergency Department Manager.<br> 
Elior:<br> 
Developed use cases including diagram and textual description for Emergency Department Manager primary actor.<br>
PWrote system description including emergency department, patient, hotline nurse and general practionner.<br>
Justin:<br> 
Developed use cases including diagram and textual description for General Practitioner primary actor.<br>
Contributed to the system description paragraph, writing the section on triage.<br>
Oliver:<br> 
Developed use cases including diagram and textual description for Patient primary actor.<br>
Point out/summarize the other sections/parts that you were "most responsible" for.<br>
Group:<br> 
Revised overall system description paragraph.<br> 

Submission:<br> Submit your milestone on GitHub.<br>Important: also remember to submit your teamwork peer assessment form.<br>