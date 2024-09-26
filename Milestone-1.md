# 1. System Description<br>
The Mr. ED system will serve patients who require medical attention. The system will ask them to register their ailment and provide personal information. Based on registration data, the Mr. ED system will guide the patient through a "virtual triage" which will sort the patient’s health issue based on the current queue of patients in the area as well as the severity of the health issue for common symptoms. The system will then decide whether the patient needs emergency care, general practitioner care, over-the-counter medication or a nurse hotline call. If the patient needs to visit an ED, they will wait at home for their appointment according to the current wait time from the Mr. ED system. If the patient is not present for their given appointment time, the ED Manager, who is responsible for maintaining patient flow in the ED, may bump any absent patients off. Notifications will inform patients when they can visit the ED, update them on the progress of their condition's assessment, and provide guidance on any actions they should take. Since the needs of hospital departments fluctuate, accurately fulfilling the equipment, staffing and space requirements of the various medical units can be a complex task. Thus the Mr. ED system also has functionality that allows the ED Manager to view and track statistics of their ED. Then, in an autonomous feature, the ED Manager can have these statistics used to dynamically schedule staff and order hospital products based on demand. There will also be an option that allows for manual staff scheduling and product ordering per the preference of the ED Manager who can also review their department statistics through the Mr. ED system to guide their decisions.<br>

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


Elior: Identify and model the use cases in a use case diagram.<br>
Justin: Identify and model the use cases in a use case diagram.<br>
Oliver: Identify and model the use cases in a use case diagram.<br>

Document use cases textually with [this guideline and template](https://www.bredemeyer.com/pdf_files/use_case.pdf).<br> 
We recommend using [PlantUML with GitHub Integration](https://github.com/jgraph/drawio-github).<br>
[Assignment Info](https://bright.uvic.ca/d2l/lms/dropbox/user/folder_submit_files.d2l?db=171492&grpid=385768&isprv=0&bp=0&ou=360476).<br>

# 3. Contributions<br>
Amir:<br>
Developed use cases including diagram and textual description for Hotline Nurse primary actor.<br> 
Wrote system description for ED Manager.<br> 
Elior:<br> 
Developed use cases including diagram and textual description for ______ primary actor.<br>
Point out/summarize the other sections/parts that you were "most responsible" for.<br>
Justin:<br> 
Developed use cases including diagram and textual description for ______ primary actor.<br>
Point out/summarize the other sections/parts that you were "most responsible" for.<br>
Oliver:<br> 
Developed use cases including diagram and textual description for ______ primary actor.<br>
Point out/summarize the other sections/parts that you were "most responsible" for.<br>
Group:<br> 
Revised overall system description paragraph.<br> 

Submission:<br> Submit your milestone on GitHub.<br>Important: also remember to submit your teamwork peer assessment form.<br>