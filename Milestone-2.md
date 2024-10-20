# 1. Incremental Construction
## Milestone 2 
In this milestone we will implement code representing the structure of all the primary actor classes in our class model. We will code these implementations in Java. 
## Milestone 3
In this milestone, we will link together the existing primary actor classes and introduce code so these classes exhibit some basic functionality by producing meaningful command line output. We will also begin implementing the Mr. ED System class. The team will also discuss the feasibility of implementing 100% of the features and determine which functionality we may omit from the final system due to the impracticality of coding these items.
## Milestone 4
By this milestone we target to have refined and implemented the full feasible functionality of the Mr. ED System. 
## Pre Milestone 2 Report
In Milestone 2, we completed ...

# 2. Class Model<br>
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M2/Mister_ED_ClassDiagram.drawio.png)<br>
In the Class Diagram for the Mr. ED system, the Hotline Nurses interact with the system through receiving calls placed by patients. The Mr. ED system categorizes Hotline Nurses as hospital employees. When a patient makes a call, the system pairs the patient with one of the Hotline Nurses in the hospital employees group, then the patient and hotline nurse can conduct their call. Because the Hotline Nurse only directly interacts with the system, the diagram only has the "interacts with" arrow to the System class outgoing from the Hotline Nurse class. By the ED Manager class methods, the ED Manager primarily and extensively engages with the Mr. ED system which the diagram shows with the "interacts with" arrow to the system class. All the supported methods for the ED Manager class only require the ED Manager to access the relevant sub-system within the application with no need for the ED Manager to retrieve additional information in the real world. These methods include manageEDWaitlist(), reorganizeAppointments() and toggleWaitRoomCapacity() which involve viewing and changing the wait time if the ED Manager desires a change in the wait time, per the ED Manager use cases. Importantly, affected persons will have access to updated information from any changes the ED manager makes in the system. autoScheduleStaffShifts() also relies on system-specific interaction, with the software recognizing the dynamic staffing needs of the ED and eventually contacting staff if needed as shown in the ED Manager use case diagram. Overall, the process of the ED manager performing these operations does indirectly regulate the behavior of the patients. Therefore, the Patient and ED manager classes share a “manages” relationship in the diagram going from the ED Manager class to the Patient class. Moving on to the General Practitioner(GP) class, the GP class's methods mostly involve system-only interactions as shown by the "interacts with" arrow from the GP class to the System class. Apart from system usage, Patient to GP meetings make up the GP's activities outside of the Mr. ED system. While such activities outside of the Mr. ED application exceed the system scope, these in person relations necessitate the need for an "attends to" pointer from the GP class to the Patient class. Like the GP, the patient class also has it's primary interaction with the Mr. ED application represented by the "interacts with" link from the Patient class to the System class. These interactions include the patient listing their symptoms in registerForVirtualTriage() and filling in their medical details in createAccount(). As the patient is the central concern of Mr. ED's existence, the Patient Class also shares relationships with every other class as shown in the above diagram. Lastly, given that the Mr. ED application provides the medium for any interaction to occur, the System class includes all the fields and methods necessary to facilitate the relationships between the other classes and itself.<br>  

# 3. Collaboration Model
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/JustinWork/collaboration2.png)<br>
The Collaboration Diagram covers the general flow of signing up, entering health data and receiving an appointment. There are two potential errors including invalid sign up info or triage request. Otherwise, the system moves smoothly through the actors. The Mister Ed system triages and then sends emails to both the patient and relevant healthcare professionals.

# 4. Sequence Models
## 4.1 Hotline Nurse(HN) Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M2/Nurse_Hotline_SequenceDiagram.drawio.png)<br>
The diagram for the HN outlines the main sequence for the HN of responding to a patient call, logging the patient call if the patient desires then directing the patient after the call and sending the log transcript to the relevant hospital representative. Additionally, the HN can follow a subsequence in this diagram where the HN can view a summary of what a patient in the waitlist wishes to call about. Having the ability to view call summaries provides benefits such as letting each HN decide if they want to respond to a call or leave that call for a more appropriately qualified HN.   
## 4.2 Emergency Department Manager(EDM) Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M2/ED_Manager_SequenceDiagram.drawio.png)<br>
The EDM's behavior consists mainly of one step activities where they either toggle a toggle-switch or adjust a slider and resume their previous activity. This is shown in the diagram above where the EDM starts in the StatisticsGUI and uses the current and past statistics to determine how they 
adjust wait room capacity, reprioritize the waitlist or schedule staff. After the EDM makes each change, the EDM returns to the StatisticsGUI allowing the EDM to view the immediate effects on their emergency department. 
## 4.3 General Practitioner(GP) Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M2/GP_SequenceDiagram.drawio.png)<br>
This diagram concentrates on the main behavior of the GP. In our system, this behavior consists of accepting appointments from Mr. ED, seeing the patient to address their condition and administering a prescription if the patient requires. The diagram also shows the odd case where the GP must override an appointment from Mr. ED and instruct Mr. ED that the patient should receive more immediate attention in an ER. 
## 4.4 Patient Basic Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M2/P1_SequenceDiagram.drawio.png)<br>
The first patient sequence diagram, outlines the most basic patient process. The patient creates an account if they does not already have an account, they login and then they view ED wait times in the Mr. ED HospitalWaitTimesGUI. Viewing the wait times here in the GUI means the patient can avoid a trip to the hospital and a long wait in the ER when not necessary.<br>   
## 4.5 Patient Complex Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M2/P2_SequenceDiagram.drawio.png)<br>
The second patient sequence diagram outlines the more complex procedures in the Mr. ED system, thus focusing on the virtual triaging functions.<br>

# 5. Activity Model
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/JustinWork/swimlane2.png)<br>
The Swimlane Diagram shows how the client, Mister Ed and the hospital interact throughout the process of a triage request. The system adds the patient to the waitlist or sends them directly to the ER depending on Mister Ed’s analysis.

# 6. State Models <br>

## 6.1 Hotline Nurse State Machine Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/HotlineNurseStateDiagram.drawio.png)<br>
This state machine demonstrates the basic steps of the nurse hotline. We first start with the systme idle until the nurse logs in. They are then in the viewing wailist state and they can view the call summary before joining the call. When the nurse accepts the call they are then on the call with the patient, however they are not transcribing. If they would like to have a transcription of the call then they have to turn on auto log. Once the call ends, then the patient is directed to what they should do next and if the transcption is logged then it is stored in the database and we return to the viewing wailist state. Finally, when the nurse is done taking calls then they can log out and the system is idle again.

## 6.2 Emergency Department Manager Statemachine Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/drawio_pngs/ED_Manager_SMD.drawio.png)<br>
The EDM's behavior consists mainly of one step activities where they either toggle a toggle-switch or adjust a slider and resume their previous activity. This is shown in the diagram above where the EDM starts in the StatisticsGUI and uses the current and past statistics to determine how they adjust wait room capacity, reprioritize the waitlist or schedule staff. After the EDM makes each change, the EDM returns to the StatisticsGUI allowing the EDM to view the immediate effects on their emergency department.<br>

## 6.3 General Practioner State Machine Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/GeneralPractitionerStateDiagram.drawio.png)<br>
The genral practitioner statmachine has five states. The initial state is the general practiotioner viewing their appointment that they have. If the GP decides that the symptoms of the patient are very severe then they can send the patient to the ER without having an appointment taking us to the sending patient to ER state. Once the patient is sent to the ER then the GP goes back to viewing their next appointment. Contrarly, if the GP aproves the appointment then we move to the In appointment state where the GP has to diagnose the patient to move to the prescribing state. Once in the prescribing state the GP has to make a decision about whether or not the patient needs a prescription. If the patient does need a prescription then we go to the receiving medication and once the patient has their medication then we go back to viewing appointments. If the patient does not need medication then we just go straight from prescribing back to viewing appointment.

## 6.4 Patient Basic State Machine Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/drawio_pngs/PatienLogin_SMD.drawio.png)<br>
The first patient sequence diagram, outlines the most basic patient process. The patient creates an account if they does not already have an account, they login and then they view ED wait times in the Mr. ED HospitalWaitTimesGUI. Viewing the wait times here in the GUI means the patient can avoid a trip to the hospital and a long wait in the ER when not necessary.<br>

## 6.5 Patient Complex State Machine Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/PatientStateDiagram.drawio.png)<br>
The initial state of the patient complex state machine diagram is the login screen. At the login screen we only have one transition out and that is pateint logs in which goes to the home screen state. At the home screen we can either go back to the login screen with the pateint logs out transition, or we can go to the On call with nurse state, viewing waitlist state, or triage state. To get to the on call with nurse state we take the patient call nurse transition. To get to the viewing waitlist state the patient must select the waitlist, and finally to get to the triage pending state the patient must register for the virtual triage. Once on the call with the nurse we can easily get back to the home screen once the call ends, where as when viewing the wailist we can get back to the home screen when the patient exits. In the triage pending state there  is no way to get back to the home screen, the patient must enter their symptoms and then they can go to registered for triage. Once at registered for triage the patient can go back and forth between viewing triage response and registered for triage by selecting triage response and exiting triage response. Lastly, if the patient is in registered for triage then they may log out putting them in the logged out state.

# 7. Data Flow Models
## 7.1 Context Level Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/DFDContextLevel.drawio.png)<br>
The context level data flow diagram shows the highest level of how data moves from the system to the different actors. The patient has the most data flows with two data flows going into the system and four data flows coming out of the system. This shows how important the patient is for the system. The emergency department manager has data flows related to the ER. They receive ER statistics and then input ER waitlist edits. The nurse has data flows for the nurse hotline. This includes accepting patient calls, giving patients advice, and receiving patient calls. The general practitioner has data flows that are all about creating appointments with the patient. They receive patient appointments and then approve those appointments and give diagnoses back.

## 7.2 Level 0 Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/DFDLevel0.drawio.png)<br>
The level 0 data flow diagram is one level deeper than the context level diagram. We are now showing the many parts of the system and how data flows not only from the actors to the system, but also how data flows between different parts of the system. The system is split up into five parts. The first part being the nurse hotline where lots of data flows from and to the nurse as they will be the ones manning the nurse hotline. Additionally, stuff like the patient information and symptoms will flow into the nurse hotline as it will help the nurses asses the patients. The second part of the system is the virtual triage. Here the patient will send the data about their symptoms and an assessment will be made about where the patient should go next and the patients information will be sent accordingly. The emergency rooms are managed by the ER managers and are intended to give care to the patients, this is why we have lots of data flowing to the patient as well as flows with the ER manager. The patient accounts will take in the patients medical history and store it, as well as give the patient information to certain places when it is requested. Lastly, the GP appointments has many data flows between with the GP as they will be ones taking care of appointments but it also has data flows giving it patient information and symptoms so that the GP can better assess the patient.

## 7.3 Level 1 Nurse Hotline Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/Level1DFDNurseHotline.drawio.png)<br>
The level 1 nurse hotline data flow diagram has three processes. The first one being the assign patient to nurse which will pair one patient and one nurse together. Once this happens the process will give the patient and nurse informationn to the create call process where the nurse and the patient will be added to a call. Additionally, the patient symptoms will be sent to the nurse through the receive symptoms process so that the nurse can make assesments based on the patients symptoms.

## 7.4 Level 1 Virtual Triage Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/Level1DFDVirtualTriage.drawio.png)<br>
Initially in the virtual triage data flow diagram the patient sends their symptoms to the receive patient symptoms process. From that process the patient symptoms are sent to both the process patent symptoms and store patient symptoms process. In process patient symptoms an assessment is made about the patient symptoms and what the patient should do next and is this is sent to the patient. The store patient symptoms process simply sends the pateints symptoms to the symptoms database.

## 7.5 Level 1 Emergency Rooms Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/Level1DFDEmergencyRooms.drawio.png)<br>
The emergency rooms level 1 data flow diagram has 5 processes, the first being add patient to waitlist which simply takes in a patient and their symptoms and then adds them to the waitlist. Change waitlist will take in the waitlist edits from the emergency room manager and adds them to the waitlist. Calculate ER statistics will take in the waitlist and its history to make some calculations about the wailist and the relevant statistics will be sent to the ER manager and the waitimes will be sent to the patient if requested. Give medical attention simply removes the first person in line from the waitlist and then gives them medical attention. Give hospital locations takes the in the hospital information and gives the hospital locations to the patient upon request.

## 7.6 Level 1 Patient Accounts Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/Level1DFDPatientAccounts.drawio.png)<br>
For the level 1 patients accounts data flow diagram recieve patient information takes in the medical history of the patient then sends it to add to patient database to send to the database. Access patient database gets patient information from the patient database and then sends it to the correct place whether that be the virtual triage, nurse hotline, or GP appointment.

## 7.7 Level 1 GP Appointments Data Flow Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone2/Level1DFDGPAppointments.drawio.png)<br>
The level 1 GP apointments data flow diagram has the first process assign patient to GP which will pair one patient with a GP and once the accepts the GP and patient information will be sent to create appointment. In create appointment both the GP and the patient are added to the appointment. Once the appointment is completed then the diagnose patient process takes the diagnosis from the GP and then gives it to the patient.

# 8. Entity Relationship Model

![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/drawio_pngs/ERD.drawio%20v2.png)

The diagram illustrates the flow of patient information and decision-making in the Mr. ED system, which directs patients to the appropriate healthcare services based on their condition. Patients provide personal details such as name, injury, contact info, and appointment time, which the system processes. The attributes that represent primary keys are highlighted in blue: the contact info and appointment time for the Patient entity, and the prescription for medication provided by the General Practitioner.

Based on the system's evaluation of the patient's condition, it either sends the patient to a General Practitioner for non-emergency care or places them in Emergency Department (ED) triage, managed by the Emergency Department Manager. The ED Manager tracks Emergency Department Availability and ensures patients are appropriately triaged based on resource availability and condition severity. For unusual cases, the system connects the patient to a hotline nurse for further evaluation. For non-emergency cases, the general practitioner provides a prescription for medication (a primary key) and updates the system with patient information. This diagram shows how the Mr. ED system integrates patient care, using available resources and triaging based on need.

# 9. Component Model
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/JustinWork/component2.png)<br>
The Component Diagram covers the connections between components of the system, including the databases and key functions. Notably the triage queue has a lot of connections as it needs to pull from the clients request, the patient database and the health professionals database. This portion performs the triage and is the core of the system. All the surrounding components support the triage by providing data, including the patients info and the health professionals schedule.

# 10. Deployment Model
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/JustinWork/deployment2.png)<br>
The Deployment Diagram covers the three machines interacting with each other throughout the triage process. The client's machine, the Mister Ed server and the health professionals machine. The client machine connects with the Mister Ed server via JDBC to send updates to the client database or the triage queue. The Mister Ed server is then able to process any requests internally using the health professionals schedule to set up an appointment to email to both the client and hospital.

# 11. Contributions
## Amir Abdullahi
Created class diagram for the entire Mr. ED system with textual description. Created sequence diagrams for all the primary actors with textual description. Drafted incremental implementation plan for coding and construction of the software. Also coded the Hotline Nurse class. <br>    
## Elior Desage
Created the state machine diagrams on the emergency department manager and the basic patient diagram. I also created the entity relationship diagram to represent the overall workings of the system.
## Justin Paetkau:<br> 
Created diagrams and descriptions for Collaboration, Activity, Component and Deployment diagrams. Additionally created patient and general practitioner Java classes.
## Oliver Goodrum:<br> 
Created all of the data flow diagrams. Additionally, created the state machine diagram for the hotline nurse, General Practitioner, and the complex patient. 