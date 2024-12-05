# 0. How to Run Our Mister ED
1. Make sure your device is connected to the internet so that the system can connect to ipinfo.io/json.
2. From our Team9 repository, change directory into the MisterED_System folder. 
3. In your terminal enter the command "javac Main.java" followed by "java Main". 
4. Follow the prompts in the command line interface to interact with the system. 

# 1.  Build architecture documentation package
Build the documentation package components below using the GitHub Wiki, [using this Template](https://wiki.sei.cmu.edu/confluence/display/SAD/Software+Architecture+Documentation+Template) and [this template](https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=146280255).<br>
## Mr. ED's Software Architecture Documentation<br> SENG-350-2024-fall<br> Software Architecture Document (SAD)<br> Content Owner: Team 9

## 1.0 Table of Contents 
***

- [Documentation Roadmap & Overview](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#11-documentation-roadmap-and-overview)
- [Architecture Background](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#12-architecture-background)
- [Views](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#13-views)
- [Mapping Between Views](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#14-mapping-between-views)
- [Referenced Materials](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#15-referenced-materials)
- [Glossary & Acronyms](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#16-glossary--acronyms)

## 1.1 Documentation Roadmap & Overview
Sub-parts of this section provide information that will help readers or users of this Software Architecture Document (SAD) quickly find information that will enable them to do their jobs. This SAD follows the principle that documenting a software architecture is a matter of documenting the relevant views and then documenting information that applies to more than one view. Readers of this SAD seeking an overview should begin here, as should readers interested in finding particular information to answer a specific question.<br>
- How this SAD is organized explains the information that is found in each section of this SAD.
- How a view is documented explains how architectural views are documented in this SAD.
### 1.1.1 Purpose and Scope of this SAD
This SAD specifies the software architecture for the Mr. ED Medical Information System To Enhance Resources for Emergency Departments. The Mr. ED system is a Java application that contains 12 Java source files. All information regarding the software architecture may be found in this document, although much information is incorporated by reference to other documents. Information is organized following a [template](https://wiki.sei.cmu.edu/confluence/display/SAD/Software+Architecture+Documentation+Template) developed at the [Carnegie Mellon University Software Engineering Institute](http://www.sei.cmu.edu/). The architecture described in this SAD was constructed from the implementation artifacts of the Mr. ED system, as well as documents that describe the design.<br><br>
The software architecture for a system is the structure or structures of that system, which comprise software elements, the externally-visible properties of those elements, and the relationships among them [Bass 2012]. "Externally visible" properties refers to those assumptions other elements can make of an element, such as its provided services, performance characteristics, fault handling, shared resource usage, and so on. This definition sets the standard for what information is included in this SAD, and what information is relegated to downstream documentation.<br><br>
Although software architecture tends to focus on structural information, behavior of each element is part of the software architecture to the extent that the behavior can be observed or discerned from the point of view of another element. This behavior is what allows elements to interact with each other, which is clearly part of the software architecture and will be documented in this SAD as such. Behavior is documented in the element catalog of each view.
### 1.1.2 How this SAD Is Organized
This SAD is organized into the following six sections:
- The [Documentation Roadmap & Overview](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#11-documentation-roadmap-and-overview) provides information about this document and its intended audience. It provides the roadmap and document overview.
- The [Architecture Background](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#12-architecture-background) provides information about the software architecture. It describes the background and rationale for the software architecture. It explains the constraints and influences that led to the current architecture, and it describes the major architectural approaches that have been utilized in the architecture.
- The [Views](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#13-views) provides the most critical info in this SAD, with each view specifying a different system structure.
- The [Mapping Between Views](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#14-mapping-between-views) specifies how elements in one view maps to elements in another view.
- The [Referenced Materials](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#15-referenced-materials) provides look-up information for documents that are cited elsewhere in this SAD.
- The [Glossary & Acronyms](https://github.com/SENG-350-2024-fall/Team9/wiki/Milestone-4#16-glossary--acronyms) defines technical terms used in this SAD that some readers may find unfamiliar. 
### How a View Is Documented
1. Primary Graphical Presentation
   - Provides the information we want to convey about the view first
   - Includes a key that explains the notation
   - Shows elements and relations among them
   - Identifies elements that are external to the scope of the view
2. Element Catalog
   - Explains elements depicted in primary presentation and their properties using a table with element name and textual description
   - Contains interface documentation and behavior documentation as needed
3. Variability Guide
   - Points where system can be parameterized(reused) or reconfigured in such cases including support for: plug-ins/add-ons and different OS versions
4. Other Information 
   - Description and rationale for important design decisions
   - Context diagram
5. Parent View
   - Indicates which view this current view refines, if applicable

## 1.2 Architecture Background

### 1.2.1 Problem Background
The Mr. ED system architecture is designed to address challenges in healthcare efficiency and accessibility. Security concerns pushed us to avoid storing any sensitive data such as patient accounts or medical history, reducing the risk of breaches and attacks. Availability was prioritized through redundancy and monitoring mechanisms to ensure consistent reliability. Simplicity was a key focus, enabling an intuitive user experience for patients, healthcare professionals, and administrators while maintaining operational efficiency.

### 1.2.2 System Overview
The Mr. ED system is a digital healthcare management platform aimed at streamlining triage appointment scheduling, and communication between patients and healthcare providers. By integrating severity-based assessments, dynamic appointment and waitlist management, and real-time notifications, the system reduces emergency department congestion, ensures timely medical care, and enhances patient satisfaction. The architecture supports the seamless integration of multiple user roles, including hotline nurses, general practitioners, and emergency department managers.

### 1.2.3 Context
Goals:
- Enhance emergency response efficiency and reduce patient waiting times.
- Enable digital triage and scheduling for improved accessibility to care.
  
Lifecycle Role:
- Facilitates modular, iterative development for easier maintenance and scalability.
- Provides clear inputs (e.g., patient symptoms) and outputs (e.g., triage results) to streamline operations.
  
Adaptability:
- Modular components ensure the system can evolve with changing healthcare requirements.
- Secure communication channels support seamless data exchange between stakeholders.

### 1.2.4 Driving Requirements
#### Functional Requirements:
- Enable symptom submission, triage results delivery, and appointment scheduling.
- Allow hotline nurses to manage call summaries and guide patients.

#### Quality Attributes:
- High Availability: Redundancy and monitoring ensure continuous system operation.
- Security: Avoid persistent sensitive data to minimize vulnerabilities.
- Scalability: Modular design supports concurrent interactions without performance degradation.

#### Design Constraints:
- Use simple, lightweight storage solutions (e.g., text files) instead of complex databases.
- Maintain a user-friendly interface to ensure accessibility for all roles.

### 1.2.5 Solution Background
The architecture aligns with the system's goals of reliability, simplicity, and security by utilizing severity-based triage, which prioritizes critical cases and reduces emergency department waiting time. Security concerns led to the exclusion of patient accounts and centralized medical history, simplifying data handling while minimizing risks. The modular design ensures scalability and flexibility, allowing for incremental updates and accommodating future needs.

### 1.2.6 Architectural Approaches
The architecture employs key design patterns to enhance functionality and maintainability. Severity-based triage, implemented through the "Chain of Responsibility", escalates cases from hotline nurses to general practitioners and emergency department managers based on severity. The "Observer" pattern facilitates real-time notifications to patients, while the "Decorator" pattern dynamically assigns nurse specializations for targeted care. Alternatives like persistent patient accounts or centralized medical histories were rejected due to their complexity and potential security vulnerabilities.

### 1.2.7 Analysis Results
Testing and analysis confirm that the Mr. ED system meets its intended goals and performs reliably under various conditions. Stress testing demonstrated that the triage and waitlist systems can handle concurrent patient submissions without performance degradation. Failure scenario testing validated the effectiveness of backup mechanisms, ensuring data persistence during unexpected system crashes. Heartbeat monitoring successfully detected anomalies, enhancing the system's availability. Usability testing showed that patients and healthcare professionals could navigate workflows like triage and scheduling with minimal guidance, validating the architecture's focus on simplicity and user-centric design.

### 1.2.8 Mapping Requirements to Architecture
- Virtual Triage: Processes symptoms and prioritizes cases based on severity.
- Triage Engine and Waitlist Manager: Schedule appointments and update waitlists dynamically.
- Nurse Hotline Module: Provides call summaries to hotline nurses for effective patient guidance.
- High Availability: Achieved via redundancy, backups, and heartbeat monitoring.
- Security: Focuses on current symptoms rather than persistent sensitive data.


## 1.3 Views
Analysts need a good amount of detail in module and C&C views and also a detailed focus on the allocation views.

### 1.3.1 Class Module View
#### 1.3.1.1 Primary Graphical Presentation

![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/EliorWork/Milestone_4/Class_Module_View_.drawio.png)

 ## **1.3.1.1 Primary Graphical Presentation**
- Patients interact with Mr.Ed's system by inputting their symptoms and personal details.
- The system evaluates the severity of the patient's condition and forwards them to the appropriate medical professional (e.g., doctor, emergency care, or nurse) using the **Responsibility Chain Triage Handler**.
- The graphical interface ensures that patients can see estimated wait times, the nearest hospital, and their current triage status.

---

## **1.3.1.2 Primary Graphical Presentation Element Catalog**

| **Element Name**               | **Textual Description Including Explanation of Element and its Properties**                                                                                   |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Patient**                    | Represents the individual seeking medical assistance. Attributes include Address, PHN, DOB, and Symptoms.                                       |
| **Hotline Nurse**              | Assists patients with non-emergency issues or escalates cases to a doctor or emergency care. Includes attributes like Availability and Contact.|
| **ED Manager**                 | Manages emergency department resources, oversees patient queues, and updates hospital capacity information in real time.                            |
| **General Practitioner**       | Handles detailed diagnoses and follow-up care for patients referred from the triage process.                                   |
| **Mr. ED Main**                | Central system responsible for managing patient records, tracking hospital wait times, and providing interface elements like maps and waitlists. |
| **HospitalLocalizer**          | Identifies the hospital closest to the patient’s location using geolocation and distance calculation algorithms.             |
| **ResponsibilityChain.TriageHandler** | Allocates patients to queues based on injury severity. Configurable logic for prioritizing cases dynamically based on evolving circumstances.   |

---

## **1.3.1.3 Variability Guide**

| **Aspect**                   | **Description**                                                                                                                                 |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Role Extensions**         | New roles (e.g., mental health specialist or telemedicine consultant) can be added|
| **Symptom Attributes**      | Additional fields (e.g., symptom onset, pain scale, or pre-existing conditions) can be incorporated to improve triage accuracy.                               |
| **Triage Workflow**         | The triage logic supports custom rules for prioritization, such as age-based adjustments or comorbidity considerations.                                            |
| **Deployment Flexibility**  | Mr.Ed can be deployed on multiple platforms, including cloud-based, hybrid, or local on-premises environments.                                                |
| **Notification Configuration** | Notification settings for medical staff can be tailored by adding options for urgency level, preferred channels (e.g., mobile app, SMS, email), and response deadlines. |
| **Localization Support**    | The system can be adapted for different languages and regional requirements, including healthcare regulations and metric/imperial units.                        |
| **Interface Customization** | The graphical interface can be customized to match organizational branding or enhanced with accessibility features (e.g., screen reader compatibility).          |


#### 1.3.1.4 Other Information 
### **Important Design Decisions**

- **Inheritance-Based User Roles**  
  Simplifies code reuse and extension for future roles by utilizing inheritance hierarchies to define user-specific behaviors and attributes.

- **Centralized Triage Management**  
  Ensures consistency in handling patient cases and storing medical data by consolidating triage logic and patient information in a central system.

- **Flexible Symptom Handling**  
  Enables editing and updating symptoms dynamically to capture evolving patient conditions and ensure accurate diagnosis and triage.

---

### **Rejected Alternatives**

- **Single User Entity**  
  Combining all user roles into a single entity was rejected due to scalability limitations and challenges in handling role-specific behaviors effectively.

- **Manual Workflow**  
  Automating triage workflows using the Triage Application was preferred to enhance efficiency, reduce processing time, and minimize human error.

#### 1.3.1.5 Parent View
Not applicable.


### 1.3.2 C&C View
#### 1.3.2.1 Primary Graphical Presentation
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M4/C%26C.drawio.png)
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M4/C%26CKey.drawio.png)
#### 1.3.2.2 Primary Graphical Presentation Element Catalog
| Element Name | Textual Description Including Explanation of Element and its Properties                                                               |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------|
| Patient   | User wishing to receive medical attention. Provides personal info/summary and severity and can view hospital distances and wait times.|
| HN        | User who provides medical attention to patient over the phone. Can specialize in different medical fields. Views call summaries.      |
| GP        | User who provides medical attention to patient via in person appointments scheduled by Mr. ED. Can redirect patients to ER.           |
| EDM       | User who oversees their emergency department and patients in the emergency department. Can view emergency department statistics.      |
| call_summaries | Holds the call summaries [1.6.1] of patients so that the hotline nurses can reference these summaries.                     |
#### 1.3.2.3 Variability Guide
To be decided. 
#### 1.3.2.4 Other Information 
We made the choice to use a non-.db file for call_summaries due to the simplicity and anticipated load requirements of the system.
#### 1.3.2.5 Parent View
Not applicable.

### 1.3.3 Allocation View
#### 1.3.3.1 Primary Graphical Presentation
![allocation view](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone4/AllocationView.drawio.png)
![allocation view key](https://github.com/SENG-350-2024-fall/Team9/blob/main/OliverWork/Milestone4/AllocationViewKey.drawio.png)

#### 1.3.3.2 Primary Graphical Presentation Element Catalog
| Element Name | Textual Description Including Explanation of Element and its Properties                                |
|--------------|--------------------------------------------------------------------------------------------------------|
| DB Server    | The database server where we will store all of our information about patients and their symptoms, status, and medical information.  |
| Patient Client| The device that the patient will use to access the Mister ED application or make calls to the hotline nurse. This could be a computer, phone, or tablet. |
| Web Server   | This is where the users can make requests to the system to access information or features.                                          |
| Nurse Client | The device that the nurse is using to access system, as well as make phone calls to the patients.                                   |
| General Practitioner Client | The machine that the general practitioner will use to access the Mister ED system. Ideally, this would be some type of computer, whether that be a PC or a laptop. |
| Emergency Room Manager Client | The device that the emergency room manager will use to access the Mister ED system. Ideally, this would be some type of computer, whether that be a PC or a laptop. |

#### 1.3.3.3 Variability Guide
We are currently using a non-.db file as our database to store information. But, if we want to scale up the system, then we would have to use a different type of storage, such as a MySQL database.

#### 1.3.3.4 Other Information 
We use port 80 for our https communications as this is the default port for https.

#### 1.3.3.5 Parent View
Not applicable.

## 1.4 Mapping Between Views
| C&C View | Allocation View                                                            |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------|
| component: Patient   | Patient Client |
|component: HotlineNurse        | Nurse Client      |
| component: GeneralPractitioner        | General Practitioner Client           |
| component: EDManager      | ED Manager Client      |
| component: MainPage | Web Server                     |
| component: ResponsibilityChain| Web Server|
| component: DecoratorComponents| Web Server |
| component: HospitalLocalizer| Web Server|
| call_summaries| DB Server|

| Class Module View | C&C View                                                           |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------|
| Mr. ED Main   | component: MainPage |
|ED Manager        | component: EDManager      |
| Patient       | component: Patient           |
| Hotline Nurse      | component: HotlineNurse      |
| General Practitioner | component: GeneralPractitioner                     |
| Hospital Localizer| component: HospitalLocalizer|
| ResponisibilityChain.TriageHandler| component: ResponsibilityChain |

| Class Module View | Allocation View                                                           |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------|
| Mr. ED Main   | Web Server |
|ED Manager        | Emergency Room Manager Client      |
| Patient       | Patient Client           |
| Hotline Nurse      | Hotline Nurse Client      |
| General Practitioner | General Practitioner Client                     |
| Hospital Localizer| Web Server|
| ResponisibilityChain.TriageHandler| Web Server |

## 1.5 Referenced Materials
| Short Name  | Reference |
|-------------|------------------|
| [Bass 2012] | Bass, Clements, Kazman, [Software Architecture in Practice, third edition](insights.sei.cmu.edu/library/software-architecture-in-practice-third-edition/). Addison Wesley, 2012. |

## 1.6 Acronym Definitions & Glossary
### 1.6.1 Call Summary
A call summary is a note that a patient, who will be calling the nurse hotline, provides that briefly describes their condition and any other reasons why they may be calling the nurse hotline. 
### 1.6.2 Other Acronym Definition or Glossary Entry
TBD.

# 2. Plan and conduct the review of the software architecture package
As discussed in class, architecture and architecture documentation packages should be reviewed to ensure they are fit for purpose. 
Therefore, we plan to conduct a review of our architecture and architecture documentation package using the 6-step review process as follows.<br>

## 2.1 Establish purpose of review
### 2.1.1 Purpose Description
The purpose of this review is to review the suitability of our architecture documentation to support use of the architecture for its intended purpose. Specifically, we want to know if a new software developer can use our architecture documentation package to familiarize themself with the software of our Mr. ED system. Additionally, we want to know if an architecture analyst can use our architecture documentation package to conclude that our architecture either does or does not meet certain critical quality attribute requirements.<br>
### 2.1.2 Purpose Scenarios
#### 2.1.2.1 Developer Scenario
Given that a new developer needs to implement functionality for a new feature or maintain existing code, when this developer reads through our architecture documentation package, then this developer should have acquired the necessary information to carry out their implementation or maintenance task.<br>
#### 2.1.2.2 Analyst Scenario
Given that an architecture analyst needs to assess if our architecture meets critical quality attribute requirements, when this analyst reads through our architecture documentation package, then this analyst should have acquired the necessary information to complete their assessment.<br> 
### 2.1.3 Goals 
Developer Goal: The new software developer becomes familiar with the software of our Mr. ED system.<br>
Analyst Goal: The architecture analyst completes their assessment.<br>
### 2.1.4 Outcomes
We have two anticipated outcomes of this review. The first outcome is that we decide that our architecture documentation package either is or is not suitable for supporting the use of the architecture for its intended purpose. The second outcome is that we record the list of problems in our architecture documentation package that prevent the software developer or architecture analyst from using the package to successfully performing their job.<br>
### 2.1.5 Stakeholders 
The stakeholders for the this architecture documentation package review are as follows.<br> 
- Architecture Analyst 
- Software Architect
- Software Developer 

## 2.2 Establish the subject of the review
The subject of the this architecture documentation package review is Section 1 of our Milestone 4 GitHub Wiki.<br>

## 2.3 Build or adapt appropriate question sets
We plan the review of our architecture documentation package with the question set as follows.<br>
### 2.3.1 Question set name 
Supporting development.<br>
### 2.3.2 Question Set Purpose
Use this question set to determine whether the architecture documentation contains enough information to “drive” an conforming inspection, implementation or maintenance task. This helps ascertain whether you, an architecture analyst or new developer have sufficient information to do your job and know when your job is completed. The focus is less on analysis and more on comprehension and completeness of the architecture documentation.<br>
### 2.3.3 Stakeholders and concerns
Architecture analysts are concerned with how to conclude their assessment of the architecture.<br>
Architects are concerned with whether the architecture documentation is ready to pass to software developers.<br> 
Software Developers are concerned with when to enter test.<br> 
### 2.3.4 Questions
- Can you determine a test approach for the set of implementation units?
- Can you determine approaches for error handling, resource management, human-computer interaction, data management and persistence, variation and variability (e.g., across a product line or evolution over time), etc.? 
- Can you tell how solid each decision is? 
- Can you tell what needs to change as the result of entering a new cycle? 
- Do you understand how conformance to the AD will be determined? 
- Can you determine which units can be cost-effectively tested in isolation? 
- For each unit, can you determine what is needed (e.g., data, special hardware, other units) to test it? 
- For each unit, can you determine what constitutes test success criteria? 
- Can you test the system as a whole? 
- Can you identify open, partially resolved, or unresolved issues in the AD? 
- Can you determine what is likely to change and how it impacts your design?
### 2.3.4a Respondents
Testers or architecture analysts as applicable.<br>
### 2.3.4b Expected Answers
In all cases, our stakeholders should provide a convincing argument that the architecture documentation captures the important artifacts that allow one to implement our architecture. In addition to producing satisfactory answers, our respondents should note the ease or difficulty in using the architecture documentation to answer the questions.<br>
### 2.3.4c Criticality
Questions revealing incompleteness or misunderstanding of the review subject are the most critical. In this case, the architecture documentation is treated as a blueprint from which to build our system or to which our built system must conform.<br>

## 2.4 Plan the details of the review
We will perform full-reviews in class time on three days: Nov. 19, Nov. 20 and Nov 22. We will conduct this review three times with the members of three other SENG 350 groups on each of the three different days. Results of the review will be communicated in Section 2.6.<br>

## 2.5 Perform the review
We will perform the review as described in Section 2.4 as applicable.<br>

## 2.6 Analyze and summarize results
### 2.6.1 Analysis and Summarization
The analysis and summary of the results of the review, after performing the review as detailed in Section 2.4, is as follows.<br>
#### 2.6.1.1 Results of Review on Nov. 19
- Can you determine a test approach for the set of implementation units?
  - Yes, testing via command line input. 
- Can you determine approaches for error handling, resource management, human-computer interaction, data management and persistence, variation and variability (e.g., across a product line or evolution over time), etc.? 
  - Yes, use parsing approach to ensure user command line input is appropriate. 
- Can you tell how solid each decision is? 
  - When rationale was provided, yes. 
- Can you tell what needs to change as the result of entering a new cycle? 
  - Did not understand the question.
- Do you understand how conformance to the AD will be determined? 
  - Did not understand the question. 
- Can you determine which units can be cost-effectively tested in isolation? 
  - Yes, each actor class can be tested insolation.
- For each unit, can you determine what is needed (e.g., data, special hardware, other units) to test it? 
  - No, such testing requirements are not clear.
- For each unit, can you determine what constitutes test success criteria? 
  - No, such testing requirements are not clear.
- Can you test the system as a whole? 
  - Yes, by doing black-box testing on Main.java.
- Can you identify open, partially resolved, or unresolved issues in the AD? 
  - No, not until the AD is complete. 
- Can you determine what is likely to change and how it impacts your design?
  - Did not have time for this question.
#### 2.6.1.2 Results of Review on Nov. 20
- Can you determine a test approach for the set of implementation units?
  - Review cancelled NA.
- Can you determine approaches for error handling, resource management, human-computer interaction, data management and persistence, variation and variability (e.g., across a product line or evolution over time), etc.?
  - Review cancelled NA.
- Can you tell how solid each decision is?
  - Review cancelled NA.
- Can you tell what needs to change as the result of entering a new cycle? 
  - Review cancelled NA.
- Do you understand how conformance to the AD will be determined?
  - Review cancelled NA.
- Can you determine which units can be cost-effectively tested in isolation? 
  - Review cancelled NA.
- For each unit, can you determine what is needed (e.g., data, special hardware, other units) to test it? 
  - Review cancelled NA.
- For each unit, can you determine what constitutes test success criteria? 
  - Review cancelled NA.
- Can you test the system as a whole? 
  - Review cancelled NA.
- Can you identify open, partially resolved, or unresolved issues in the AD? 
  - Review cancelled NA.
- Can you determine what is likely to change and how it impacts your design?
  - Review cancelled NA.
#### 2.6.1.3 Results of Review on Nov. 22
- Can you determine a test approach for the set of implementation units?
  - Yes, by implementing unit tests for each component.
- Can you determine approaches for error handling, resource management, human-computer interaction, data management and persistence, variation and variability (e.g., across a product line or evolution over time), etc.?
  - Yes, with continuous monitoring with a system heartbeat status.
- Can you tell how solid each decision is?
  - The scope of the project is well-organized and concise. 
  - The decisions made aren't elaborate, but it makes sense. 
  - Monitoring systems such as heartbeat helps with troubleshooting the system for errors and faults.
- Can you tell what needs to change as the result of entering a new cycle? 
  - Each component is well documented and they're able to be incrementally developed throughout multiple sprints.
- Do you understand how conformance to the AD will be determined?
  - Nah.
- Can you determine which units can be cost-effectively tested in isolation? 
  - Yes. For instance, the triage submissions, patients interacting with hotline nurses, and the hospital locator can be tested in isolation.
- For each unit, can you determine what is needed (e.g., data, special hardware, other units) to test it? 
  - A computer, a server, a backup server.
- For each unit, can you determine what constitutes test success criteria? 
  - The triage ticket has successfully been delivered to the nurse; when the patient and hotline nurse are functionally able to communicate through the application.
- Can you test the system as a whole? 
  - Partially, the application testing off of different scenarios of what is currently realized.
- Can you identify open, partially resolved, or unresolved issues in the AD? 
  - Yes, I can't fully understand the triage functionality based off of the AD. The GUI is partially resolved - still a work in progress.
- Can you determine what is likely to change and how it impacts your design?
  - Yes, the heartbeat monitoring has the potential to change. Also, the backup server may be obsoleted, as it seems unnecessary.
### 2.6.2 Analysis and Comparison
After conducting the review with the other SENG 350 groups as detailed in Section 2.4, we analyzed and compared the review results and made the following three conclusions. Firstly, we determined that we need to be more explicit in explaining the rationale for design decisions. Secondly, we learned that we must ensure that the reviewee can understand how conformance to the AD will be determined. Lastly, we realized that some of the difficulty some reviewees had in providing responses to the question set questions was due to the reviewee's knowledge gaps.


# 3. Updated Design Diagrams and System Description

## 3.1
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M4/M4_Mister_ED_ClassDiagram.drawio.png)<br>
For the final version of our Mr. ED system's class diagram, we made the changes as follows:
- Added the class HospitalLocalizer to better represent the source of hospital distance and hospital wait time data.
- Added "..." to class method fields where we omitted some of the class's methods due to triviality of those methods and to improve diagram readability. 
- Added the method clone() to the patient class to indicate that the Patient class uses the prototype design pattern.
- Added the SanityCheck, Backup and Heartbeat classes, which all include getSingletonInstance(), showing the classes use the singleton design pattern.
- Added the DecoratorComponents.NurseDecorator class to indicate that our system implements the design decorator pattern on the HotlineNurse class.
- Added the ObserverComponents.MrEDNotifier class to indicate that our system implements the design observer pattern on the Patient class.
- Added the ResponsibilityChain.TriageHandler class to show that our system implements the chain of responsibility by delegating handled patients.

## 3.2 General Practitioner (GP) Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M4/V3_GP_SequenceDiagram.drawio.png)<br>
We modified the Milestone 3 GP sequence diagram by aligning the sequence flow to illustrate that the GP will remove patients either after a successful appointment or after a brief appointment where the GP overrides the patient to the ER as needed. 

## 3.3 General Practitioner (GP) Sequence Diagram
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M4/V4_GP_States.drawio.png)<br>
Modified the Milestone 3 GP state diagram by aligning the states and transitions to illustrate that the GP will remove patients either after a successful appointment or after a brief appointment where the GP overrides the patient to the ER as needed. 


# 4. Finish the implementation of your system
The specifications of the remaining implementation goals are as follows in the subsections below.
## 4.1 ED Manager Print Statements
### 4.1.1 Goal Specification
Replace some ED manager print statements with more concrete functionality
### 4.1.2 Goal Completion
Goal complete.
### 4.1.3 Goal Shifting 
This goal was not shifted from a previous sprint, NA. 

## 4.2 General Practitioner Override
### 4.2.1 Goal Specification
Code for general practitioner overriding appointments and sending a patient straight to the ER
### 4.2.2 Goal Completion
Goal complete
### 4.2.3 Goal Shifting 
This goal was shifted from a previous sprint because, due to a lapse in communication, we thought this item had been addressed but it wasn't.
<br>Goal Completion Date: 2024-12-01

## 4.3 csv Queues 
### 4.3.1 Goal Specification
Update queues to use a csv so that updates to the queue persist through different runs. 
Includes retrieving Patient objects from csv for patient Notifier, GP and EDM.
### 4.3.2 Goal Completion
Goal complete.
### 4.3.3 Goal Shifting 
This goal was not shifted from a previous sprint, NA. 

## 4.4 Hotline Nurse
### 4.4.1 Goal Specification
Code hotline nurse autoLogPatientCall() and directPatientAfterCall()
### 4.4.2 Goal Completion
Goal complete. 
### 4.4.3 Goal Shifting 
This goal was shifted from a previous sprint because, due to a lapse in communication, we thought this item had been addressed but it wasn't.
<br>Goal Completion Date: 2024-11-25

## 4.5 Patient Notifications
### 4.5.1 Goal Specification
Code more specific notifications for communicating info to patients
### 4.5.2 Goal Completion
Goal complete.
### 4.5.3 Goal Shifting
This goal was not shifted from a previous sprint, NA.

## 4.6 Double Check Code
### 4.6.1 Goal Specification
Check anything we may have missed looking over in the previous milestones and/or improving code quality. 
### 4.6.2 Goal Completion
Code maintenance is an ongoing progress. Thus, we will never be able to truly say we have fully completed double checking our code.
### 4.6.3 Goal Shifting 
This goal was not shifted from a previous sprint, NA. 

## 4.7 Code GUI 
### 4.7.1 Goal Specification 
Code GUI for system.
### 4.7.2 Goal Completion
Did not complete GUI for system, due to time constraints.
### 4.7.3 Goal Shifting 
This goal was not shifted from a previous sprint, NA. 


# 5. Contributions
## Amir Abdullahi
- Did 1.1 Documentation Roadmap & Overview
- Did 1.3.2 C&C View 
- Did 2. Plan and conduct the review of the software architecture package
- Did 3. Design Diagrams and System Description
- Did 4.4 Hotline Nurse goal and 4.5 Patient Notifications goal
## Elior Desage
- Built the software architecture document.
- Did 1.3.1 Class Module View
## Justin Paetkau
- Did 4.1 ED Manager Print Statements goal, 4.2 General Practitioner Override goal and 4.3 csv Queues goal, made other general changes to the database 
## Oliver Goodrum
- Did 1.4 Mapping Between Views 
- Did 1.3.3 Allocation View