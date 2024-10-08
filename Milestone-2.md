1. Incremental Construction

* Milestone 2
* Milestone 3
* Milestone 4

# 2. Class Diagram - Amir<br>
![Diagram Description](https://github.com/SENG-350-2024-fall/Team9/blob/main/AmirWork/M2_ClassDiagram.drawio.png)<br>
In the Class Diagram for the Mr. ED system, the Hotline Nurses interact with the system through receiving calls placed by patients. The Mr. ED system categorizes Hotline Nurses as hospital employees. When a patient makes a call, the system pairs the customer with one of the Hotline Nurses in the hospital employees group, then the patient and hotline nurse can conduct their call. In the next class, the ED Manager interacts extensively with the Mr. ED system by their use cases. All the supported methods for the ED Manager class only require the ED Manager to access the relevant sub-system within the application with no need for the ED Manager to retrieve additional data from elsewhere. The ED Manager methods include adjustEDWaitlist(), reorganizeAppointments() and toggleWaitRoomCapacity() which involves viewing and changing the wait time if the ED Manager desires a change in the wait time, per the ED Manager use cases. Affected persons will have access to updated information from any changes the ED manager makes in the system. autoScheduleStaffShifts() relies on the system recognizing the dynamic staffing needs of the ED and eventually contacting staff if needed as shown in the ED Manager use case diagram. Overall, the process of the ED manager performing these operations does indirectly regulate the behavior of the patients. Therefore, the Patient and ED manager classes share a “manages” relationship in the diagram going from ED Manager to patient. Moving on to the General Practitioner(GP) class the majority of the GP actions relate , <br>  

3. Collaboration Diagram - Justin

4. Sequence Diagrams(group a)

5. Activity Diagram(group a)

6. State Machine Diagrams (group a)

7. Data Flow Diagrams - Oliver

8. Entity Relationship Diagram - Elior

9. Component Diagram - Justin

10. Deployment Diagram - Justin

11. Contributions