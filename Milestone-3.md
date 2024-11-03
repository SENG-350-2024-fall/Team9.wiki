# 1. Incremental Construction 
## Milestone 3
- Create and complete our main code files and files for each system actor 
- Represent system functionality using command line interface 
- Apply availability tactics to the implemented code 
- Apply design patterns to the implemented code
- Use text files, lists and/or other objects to represent databases as needed

## Milestone 4
- More specific notifications for communicating info to patients 
- GUI for system
- Replacing some ED manager print statements with more concrete functionality
- Improving code quality 
- Code for hotline nurse autoLogPatientCall() and directPatientAfterCall()
- Code for general practitioner overriding appointments and sending a patient straight to the ER
- Anything we may have missed looking over in the previous milestones 

## Pre Milestone 3 Report 
- Completed code for all actors in the system with command line output 
- Completed integration of availability tactics and design patterns
- Used text files and java list objects to mock databases as needed
- ED manager code is mostly stubs but we will replace the stubs with functional code where feasible
- Hotline nurse still needs code for autoLogPatientCall() and directPatientAfterCall()
- General practitioner still needs code for overriding appointments and sending a patient straight to the ER

# 2. Architectural Tactic for Availability
## 2.1 Checklist/Questions for Availability Monitoring
- What monitoring tools or services are in place to observe system health?
- How does the monitoring system handle alerting in case of an anomaly?
- Is data replication used to enhance availability?
- How frequently is data synchronized between replicas, and what is the impact on system performance?
- Are there mechanisms to ensure data reliability?

## 2.2 Tactics, Manifestations and Tactic Test Summaries        
| Tactic       | Manifestation                         | Tactic Test Summary                                                                           |
|--------------|---------------------------------------|-----------------------------------------------------------------------------------------------|
| Redundancy   | Store backup data of call summaries   | Test the system overnight, check in the morning if the system stored backup data              |
| Exceptions   | Exception detection                   | Delete call_summaries.txt, for example, to test if the system handles situation logically     |
| Timestamp    | Timestamp heartbeat outputs           | Check timestamps to test that events happen in the correct sequence                           |
| Heartbeat    | Print heartbeat message periodically  | Test the system overnight, check later if the heartbeat messages printed as expected          |
| Sanity Check | Check that ipinfo.io/json is ok       | Test that the sanity check detects when there is a connection issue with ipinfo.io/json       |

# 3. Design Patterns
For your project, identify and plan at least five design patterns in your design and system. It should be a pattern that you implement. On your Wiki, create a section, "Design Patterns," where you describe each design pattern in general and how they manifest in your design and system. Implement the code for these five design patterns in your project.
## 3.1 Chain of Responsibility 
We implemented the chain of responsibility design pattern in the triage process of our Mr. ED system (see the file ResponsibilityChain.java). We want patients to be handling by a hotline nurse (HN), general practitioner (GP) or an emergency department (ED) ordered by severity. The big picture of this handling chain is as follows: 
- The patient is first handled by an HN if possible.
- If the HN cannot handle the patient due to the patient's case severity, the HN will pass the patient on to the GP. 
- Finally, the GP will pass the patient on to the ED if the patient's case is still to severe for the GP to handle.
## 3.2 Observer
We used the observer pattern because we realized it is helpful that Mr. ED can notify all patients in the system at once (see ObserverComponents.java). With the observer pattern in our design, all patients get the message "Mr. ED notifying all patients." by default. But, we can change the string that the message contains to provide more useful information as needed.
## 3.3 Decorator
Nurse can have various combinations of specializations. Therefore, we realized we should be able to decorate our hotline nurses to help our patients identify and connect to the hotline nurse best suited to address that patient's issue (see DecoratorComponents.java). Using decorators, when a patient connects to a hotline nurse, the system inform the patient of the nurses basic capabilities by default. Subsequently, depending on the patient's info the system may inform the patient that their nurse specializes in geriatric, pediatric and/or respiratory care. 
## 3.4 Singleton
We use singleton to ensure that we only have one instance of our Heartbeat, SanityCheck and Backup threads given that we only need one of each object to coordinate actions across the system. This use of singleton can be seen in Heartbeat.java, Backup.java and SanityCheck.java.
## 3.5 Prototype 
Because members of the same family may share the same info such as phone number and email, we implemented the prototype pattern. With the prototype pattern the system can clone the family members and then only change the attributes of each family member that differ from the prototype. Using this pattern thus facilitates the system adding multiple patients who share some attributes (see Patient.java and Main.java).

# 4. Updated Design Diagrams and System Description
## 4.1 Updated Class Diagram 
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/Mister_ED_ClassDiagram.drawio.png)<br>
### 4.1.1 Mr. ED Main Class Changes/Notes
The system does not need know the capacity of hospital wait rooms. It will just hold the percentage capacity that the ED manager sets. Thus we removed "WaitRoomCapacities: Array" from the Mr. ED Main Class attributes. GPs can send prescription by email, Mr. ED does not need to handle that data. Thus, we removed methods for emailing prescriptions from this class. GPs execute appointment override so we can assume the system will always accept these overrides. Thus, Mr. ED Main Class does not need acceptPractitionerOverride().
### 4.1.2 Patient Class Changes/Notes
The system will not support accounts to limit the risk to user data. Thus, we removed account creation and log in/out methods. Additionally, we removed joinCall() and joinHotlineQueue() and incorporated these methods into callNurseHotline(). We also removed configureCallSettings() as this is an ability we want to restrict to the Hotline Nurse, for security reasons, through autoLogPatientCall(). We removed viewVirtualTriageResponse as this involves analyzing a patients medical history since, for security and simplicity, the system will only have access to current patient symptoms and not medical history. We renamed viewWaitlist() into join&ViewWaitlist() to better reflect what occurs.
### 4.1.3 ED Manager Class Changes/Notes 
We deemed implementing autoScheduleStaffShifts() unfeasible so we removed this method. Initially, the intention was to perform autoScheduleStaffShifts() using analytical AI that could learn from past ED staff schedules. However, we realized that is not realistic given the learning outcomes for this course and the project timelines. 
### 4.1.4 General Practitioner (GP) Class Changes/Notes
Seeing and diagnosing patients is an in person activity. So we removed these methods from this class. Furthermore, GPs can send prescription by email, Mr. ED does not need to handle that data. Thus, we removed log prescription method from this class. 

## 4.2 Updated Use Case Diagrams
### 4.2.1 Patient Actor Use Case Diagram (PUCD)
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/PatientUseCaseDiagramV2.drawio.png)<br>
We updated the Patient use case diagram as we will not store data, so patients will not have accounts. Since patient will not have accounts, we removed the create account use case from the original PUCD. Given that patients will not have accounts, they also can not log in or out of any account so we removed those use cases too. We removed view virtual triage response use case as this involves analyzing a patients medical history and since, for security, the system will only have access to current patient symptoms and not medical history. We renamed view waitlist into join and view waitlist to better reflect what occurs in the use case. We then combined get waitlist into this new join & view waitlist use case to reduce redundancy.
### 4.2.2 General Practitioner Use Case Diagram 
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/General_Practitioner_UseCaseDiagram.drawio.png)<br>
Accepting patients should include seeing and diagnosing patients, so we added the required includes arrows. GPs can send prescription by email, so Mr. ED does not need to handle that data. Thus, we removed visuals relating to prescription handling from this class. The system should set up appointments without input from the GP. The GP's only input on the appointment setup should be overriding the appointments after the setup. This input is shown by the includes arrow from override to setup use cases.  
### 4.2.3 Emergency Department Manager (EDM) Use Case Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/ED_Manager_UseCaseDiagram.drawio.png)<br>
We deemed implementing autoScheduleStaffShifts() unfeasible so we removed that use case. Additionally, due to some misunderstanding the Milestone 1 EDM use case diagram did not communicate some the use cases effectively. Therefore we made changes to remedy this situation in Milestone 3 as shown above.

## 4.3 Updated Sequence Diagrams
### 4.3.1 Hotline Nurse (HN) Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/Nurse_Hotline_SequenceDiagram.drawio.png)
The current design of our Mr. ED system now has the waitlist and call summary in the same view. Therefore, the HN diagram should not have a separate sequence segment for the call summary views. So, we combined the waitlist and call summary into one sequence segment to align with the our system's implementation. 
### 4.3.2 Emergency Department Manager (EDM) Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/M3/Updated_EDM_SequenceDiagram.png)<br>
We deemed implementing autoScheduleStaffShifts() unfeasible. Thus, the sequence diagram for the EDM no longer includes sequence segments for auto scheduling shifts for the hospital staff in the emergency department of the EDM.
### 4.3.3 General Practitioner (GP) Sequence Diagram 
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/GP_SequenceDiagram.drawio.png)<br>
We modified the GP sequence diagram by removing sequences segments handling prescriptions to align with the changes made to the GP's use cases as described in Section 4.2.2 above. Note that the new message "appointment complete" assumes there's cases where the appointment was maybe a consultation and the patient does not necessarily require a diagnoses. 
### 4.3.4 Patient Basic Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/M3/Updated_Patient_Basic_SequenceDiagram.png)<br>
As explained in Section 4.1.2, our Mr. ED system will not support accounts. Thus, we removed account creation and log in/out sequence segments from the Patient Basic State Machine Diagram and modified the diagram to only describe viewing nearby hospitals and their wait times.
### 4.3.5 Patient Complex Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/M3/Updated%20P2_SequenceDiagram.drawio.png)<br>
As explained in Section 4.1.2, patients will not have a view virtual triage response option due to security regarding patients medical history data and the complexity of functionally analyzing that data. Therefore we removed sequence segments relating to viewing virtual triage response from the above diagram. Additionally, we renamed LoginGUI to HomePageGUi and HomePageGUi to MrEDSystemGUI to better reflect the patient position in the sequence. Lastly, we shifted the WaitListGUI sequence segment from the middle to the end of the sequence. Having WaitListGUI at the end of the sequence more accurately communicates when the patient enters that sequence segement. 

## 4.4 Updated Activity Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/M3/Updated%20Activity%20Model.png)<br>
As explained in Section 4.1.2, our Mr. ED system will not support accounts. Therefore, we replaced the Log In activity with the Enter Severity 1-10 activity so that the above activity diagram better represents the function of our system.

## 4.5 Updated State Machine Diagrams
### 4.5.1 Hotline Nurse (HN) State Machine Diagram 
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/HotlineNurseStateDiagram.drawio.png)<br>
The current design of our Mr. ED system now has the waitlist and call summary in the same view. Therefore, the HN diagram should not have a separate state for the call summary views. So, we combined the waitlist and call summary into one state to align with the our system's 
implementation. Additionally, as explained in Section 4.1.2, our Mr. ED system will not support accounts. Therefore, we removed state transitions for logging in/out.
### 4.5.2 Emergency Department Manager State Machine Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/M3/Updated%20ED_Manager_SMD.png)<br>
As explained in Section 4.1.3, we deemed implementing autoScheduleStaffShifts() unfeasible. Thus, the state diagram for the EDM no longer includes states for auto scheduling shifts for the hospital staff in the emergency department of the EDM. We also added a state for rescheduling due to patients running late for their appointments to delineate this rescheduling function outside of the more general processes in the Using WaitRoomManagerGUI state. 
### 4.5.3 General Practitioner (GP) State Machine Diagram 
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/GeneralPractitionerStateDiagram.drawio.png)<br>
We modified the GP state machine diagram by removing the states handling prescriptions to align with the changes made to the GP's use cases as described in Section 4.2.2 above. Furthermore, we renamed the GP Diagnoses Patient transition to Appointment Complete. This renamed transition now accounts for cases where the appointment was maybe a consultation and the patient does not actually require a diagnoses. Lastly, we renamed the Viewing Appointment state to Viewing Appointments to better cohere with what we want implemented in our system. 
### 4.5.4 Patient Basic State Machine Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/M3/Updated%20Patient%20Basic%20SMD.png)<br>
As explained in Section 4.1.2, our Mr. ED system will not support accounts. Thus, we removed account creation and log in/out states from the Patient Basic State Machine Diagram and modified the diagram to only describe viewing nearby hospitals and their wait times.
### 4.5.5 Patient Complex State Machine Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/M3/Updated%20PatientComplexSMD.drawio.png)<br>
As explained in Section 4.1.2, patients will not have a view virtual triage response option due to security regarding patients medical history data and the complexity of functionally analyzing that data. Therefore we removed states relating to viewing virtual triage response from the above diagram. Additionally, we shifted the Registered for Triage state to serve more as the focal point of the system. We focalized the Registered for Triage state as it is from this state where each patient will split off to seeing the general practitioner, going to the emergency department, calling the hotline nurse or viewing waitlist and thus completing their task. We also modified the necessary transitions to support focalizing the Registered for Triage state as shown above. Also as explained in Section 4.1.2, our Mr. ED system will not support accounts. Thus, we removed account creation and log in/out states from the Patient Complex State Machine Diagram. 

## 4.6 Updated Data Flow Diagrams 
### 4.6.1 Context Level Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/DFDContextLevel.drawio.png)<br>
We made the following changes to the Context Level Data Flow Diagram:
- Changed Medical History and Information data flow to Patient Info as the system will not use medical history data as explained in Section 4.1.2
- Removed Diagnoses data flow as there's cases where the appointment is a consultation and the patient does not necessarily require a diagnoses
- Renamed Approve Appointments data flow to Approve/Override Appointments to account for cases when the general practitioner (GP) overrides appointments
### 4.6.2 Level 0 Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/DFDLevel0.drawio.png)<br>
We made the following changes to the Level 0 Data Flow Diagram: 
- Removed Patient Accounts process since our Mr. ED system will not support accounts as explained in Section 4.1.2 
- Removed data flows relating to the Patient Accounts process since we removed the Patient Accounts process
- Patient now sends the Patient Info flow to the Virtual Triage process as the system won't store this info in accounts as explained in Section 4.1.2 
- Renamed the Approve Appointments flow to Approve/Override Appointments to account for cases when the general practitioner overrides appointments
- Patient now sends the Severity data flow to Virtual Triage since severity is the key measure our system now uses to assess patients
- Instead of Patient Symptoms, the Virtual Triage process now sends the Call Summary flow to the Nurse Hotline process as the summary is how the nurses delegate patients
- Instead of Patient Symptoms, the Virtual Triage process now sends Patient Appointment to the GP Appointments Process since the triage actually sets up the appointments for the GP 
- Instead of Patient Symptoms, the Virtual Triage process now sends Patient Severity to the Emergency Department Process since the Emergency Department further sort the patients based on the severity of each patient
### 4.6.3 Level 1 Nurse Hotline Diagram 
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/Level1DFDNurseHotline.drawio.png)<br>
We made the following changes to the Level 1 Nurse Hotline Diagram: 
- Replaced Patient Accounts data store with Virtual Triage data store since our Mr. ED system will not support accounts as explained in Section 4.1.2 
- The Virtual Triage data store now sends the Call Summary flow to the Assign Patient to Nurse process as the summary is how the nurses delegate patients
### 4.6.4 Level 1 Virtual Triage Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/Level1DFDVirtualTriage.drawio.png)<br>
We made the following changes to the Level 1 Virtual Triage Data Flow Diagram:
- As patients will not have accounts, as explained in Section 4.1.2, there is no purpose of storing symptoms so we removed the data flows, data stores and process related to storing patient symptoms
- Since the system analyzes patients based on their severity, the Patient data store now sends the Severity data flow
- Since the Patient data store now sends the Severity data flow, the Receive Patient Symptoms process now goes by Receive Patient Severity  
- Since the Receive Patient Symptoms process now goes by Receive Patient Severity it now sends the Patient Severity data flow
- Since Receive Patient Severity sends the Patient Severity data flow, the Process Patient Symptoms process now goes by Process Patient Severity  
### 4.6.5 Level 1 Emergency Rooms Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/Level1EmergencyRoomsDFD.drawio.png)<br>
We made the following change to the Level 1 Emergency Rooms Data Flow Diagram:
- Since the system analyzes patients based on their severity, the Virtual Triage data store now sends the Patient Severity data flow
### 4.6.6 Level 1 Patient Accounts Data Flow Diagram
Because our Mr. ED system will not support accounts as explained in Section 4.1.2, there is no longer a data flow diagram for patient accounts. 
### 4.6.7 Level 1 General Practitioner (GP) Appointments Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/Level1DFDGPAppointments.drawio.png)<br>
We made the following changes to the Level 1 GP Appointments Data Flow Diagram:
- Replaced Patient Accounts data store with Virtual Triage data store since our Mr. ED system will not support accounts as explained in Section 4.1.2 
- The Virtual Triage data store sends Patient Appointment flow to the GP Appointments Process since the triage actually sets up the GP's appointments 
- Instead of diagnoses, the GP data store now sends Approvals/Overrides flows for appointments where the patient does not necessarily require a diagnoses or for cases where the GP must override the scheduled appointment and send the patient to emergency 
- The Diagnose Patient process now goes by Approve/Override Appointment corresponding to the Approvals/Overrides flows now sent by the GP (the GP will still diagnose patients here in appointments if appropriate)
- The Approve/Override Appointment process sends Appointment Completion data to the Patient data store which represents info that the GP conducted the appointment and diagnosed the patient as required or overrode the appointment and sent the patient to emergency.

## 4.7 Updated Entity Relationship Diagram 
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M3/ERD.drawio.png)
We made one minor change, renaming the patient's injury attribute with severity since severity is the key measure our system now uses to assess patients.

## 4.8 Updated Component Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/M3/Updated%20ComponentDiagram.drawio.png)<br>
The only change we made is replacing the Sign Up component with the Enters Info component. This change makes the above diagram consistent with our Mr. ED system not supporting accounts as explained in Section 4.1.2. 

## 4.9 Updated System Description 
The Mr. ED's system will serve patients who require medical attention. The system will ask them to provide the severity of their ailment and provide personal information. Based on registration data, the Mr. ED system will guide the patient through a "virtual triage" which will queue the patient’s based on the current queue of patients and the severity of the health issue. The system will then decide whether the patient needs emergency care, general practitioner care or a nurse hotline call. If the patient needs to visit an emergency department, they will wait at home for their appointment according to the current wait time from the Mr. ED's system. If the patient is not present for their given appointment time, the Emergency Department Manager, who is responsible for maintaining patient flow in the emergency department, may bump any absent patients off. Notifications will inform patients when they can visit the emergency department, update them on the progress of their condition's assessment, and provide guidance on any actions they should take. The Mr. ED's system also has functionality that allows the Emergency Department Manager to view and track statistics of their emergency department.<br>

# 5. Contributions
## Amir Abdullahi
He contributed stuff, he did a fantastic job!   
## Elior Desage
Updated the diagrams and descriptions from previous milestones that were not relevant anymore. 
## Justin Paetkau
He contributed stuff, he did a spectacular job! 
## Oliver Goodrum:<br> 
He contributed stuff, he did a terrific job!