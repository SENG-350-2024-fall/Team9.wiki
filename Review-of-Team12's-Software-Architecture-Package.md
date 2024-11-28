# Question Set Responses
1. What specific tasks or decisions do you need this architecture to support?
    - I need to be able to determine how your architecture conforms to this AD.
2. Does the module view clearly define the components of the system? Are their responsibilities and dependencies sufficiently described?
    - I can clearly understand the relationships for the bi-directional relationships (⇄). But, not for the uni-directional relationships (→) maybe add some labels to the arrows.  
3. Does the C&C view provide sufficient detail on runtime interactions (e.g., data flow, sequence of operations, and API interactions)? Are any interactions unclear or missing?
    - I can't tell where the start point of the flow would be. Also, some of the ball and socket relationships seem to be inverted incorrectly. 
4. Does the allocation view describe how the architecture maps to physical or virtual resources (e.g., deployment, hosting, servers)? Is this info sufficient for your analysis?
    - The view described resource mapping well, it is sufficient for a potential analysis.
5. Are scalability and performance considerations addressed in the SAD (e.g., how the system will handle increased users)? Do you have any concerns about these aspects?
    - I can't anticipate how this system will handle increased users.
6. Are security concerns (e.g., data protection, authentication) addressed in the documentation? If not, how might this impact your analysis?
    - Apart from the mention of user login, I don't see much other reference to security concerns. If and only if it is your intention for user login authentication to be the only security method, than this does not disrupt my analysis.
7. Does the documentation include diagrams that are easy to understand and adhere to conventions? Are there specific diagrams that need improvement?
    - Mostly, yes. But, in your C&C View, I think you must address the fact that some of the ball and socket relationships seem to be inverted incorrectly. Also, in your Top Level Module Uses View the uni-directional relationships need clarification. 
8. Do you find the documentation sufficient for identifying risks, gaps, or areas for improvement in the architecture?
    - Yes, except for in the C&C due to mis-inverted ball-socket relationships and in the Top Level Module Uses View due to ambiguous uni-directional relationships.
9. Are there any tasks you cannot perform effectively due to missing, unclear, or overly complex details in the SAD?
    - Would not be able to see how architecture conforms to C&C and Top Level Module Uses views. This is because of the following 2 reasons. 1. In the Top Level Module Uses View, the uni-directional relationships need clarification. 2. In your C&C View some of the ball and socket relationships seem to be inverted incorrectly.
10. Do you agree with the prioritization of concerns in the documentation (e.g., security > scalability > performance)? If not, why?
    - Yes.