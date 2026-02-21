# Sprint 1 Summary
This sprint focused primarily on establishing the project foundation rather than developing features. We worked on the repository setup, CI configuration, backlog creation, and initial architectural (component diagram, domain model, libraries comparison) and UI design. 
During the sprint, we faced challenges related to defining the right tech stack for the project. But after some research and discussions with the team, we decided to go with a beginner friendly choice, to ensure the best developer performance.
no major functional features were implemented during this sprint, and feature development stories were intentionally pushed back to Sprint 2 to ensure a stronger technical and design foundation. We were also starting classes so we needed time to adapt to our new schedules as most of us have a busy semester. However, design-related tasks such as mockups, persona definitions, and architecture exploration were achieved.
Overall, this sprint helped the team better understand the project requirements and set up the necessary infrastructure for efficient development in upcoming sprints. 

## Retrospective
| Category        | Action Item                                           |
|-----------------|-------------------------------------------------------|
| Keep Doing      | Weekly meetings (Monday, Thursday)|
| Start Doing     | More detailed task descriptions, More efficient weekly meetings|
| Stop Doing      | N/A|
| Do More Of      | Better communication between team members, Being more active on the group server and in the tasks|
| Do Less Of      | N/A|


# Sprint 2 Summary
This sprint focused on implementing epics 1 and 2. While progress was made on core development tasks, the sprint was significantly impacted by communication and coordination challenges with the team. Tasks were assigned later than planned, which led to uneven workload distribution and limited opportunities for early feedback. In one instance, a large portion of an epic was implemented independently and shared with the rest of the team only after completion, which created integration and alignment issues. As a result, the implemented application diverged notably from the previously designed UI mockups. Additonally, early sprint meetings lacked structure and efficiency, which further slowed coordination and decision-making. In response to these challenges, some planned stories were pushed back to future sprints to allow time for refactoring, better task breakdown, and realignment with the intended design. Despite these difficulties, the sprint highlighted the need for clearer communication, earlier task assignment, and more structured meetings, which will be addressed in subsequent sprints. 

| Story ID | Description | Planned USP | Status |
|:---------|-------------|-------------|--------|
| US-1.1 | Dual Campus Map Visualization | 5 | Done |
| US-1.2 | Campus Building Overlays| 8 | Done |
| US-1.3 | Campus Toggle Switch| 8 | Done |
| US-1.4 | Live location & Geofencing | 14 | Done |
| US-1.5 | Building Details Modal| 5 | Done |
| US-2.1 | Route Input Selection | 13 | Done |
| US-2.2 | “Current Location” Quick-Select | 8 | Done |
| US-2.3 | Route Visualization | 14 | Done |
| US-2.4 | Inter-Campus Routing | 6 | Done |
| US-2.5 | Transport Mode Selector | 9 | Done|
| US-2.6 | Shuttle Service Integration | 24 | Some subtasks pushed to Sprint 3 |
|**Total**|            | 114| 103|

**Project Velocity after Sprint 2:** 103 (103 of 114 USPs were completed, 11 USPs pushed to the next sprint)

<img width="650" height="390" alt="image" src="https://github.com/user-attachments/assets/91f73a1f-a883-40ec-969c-01a706de411d" />

## Retrospective
| Category        | Action Item                                           |
|-----------------|-------------------------------------------------------|
| Keep Doing      | PPT presentations for weekly meetings, Directly assigning work to team members, Setting deadlines for tasks, Participation and engagement during meetings      |
| Start Doing     | Starting tasks earlier, Going through UI prototypes during weekly meetings, Equal division of the work by USP among team members, Split PRs into smaller ones (~300 lines) so it's easier to review |
| Stop Doing      | Working on the project before task assignment, Working in silos for too long without syncing with the team|
| Do More Of      | Better communication concerning tasks progression, Following naming conventions for branches, Following the Github project board and tracking progress for issues, Testing features incrementally, Adding reviews and comments in the PR discussion on Github   |
| Do Less Of      | Long meetings without clear outcomes     |

# Sprint 3 Summary
This sprint was dedicated to completing the remaining shuttle service integration from Sprint 2, refactoring the UI implemented so far to better match the mockups, and implementing Epic 3 (Calendar & Schedule Integration). Following the "silo" issues encountered in the previous sprint, our primary focus was on collaborative integration and UI consistency.
We successfully implemented the shuttle feature and schedule data. To avoid the divergence from mockups seen in previous sprints, we spent most of this one refactoring the campus guide app. We also adopted the "Small PR" rule by implementing a new convention for branch creation: creating the branch from the subtask not the user story. This significantly improved our code review quality and allowed us to catch integration bugs before they merged into the release_two branch. However, this sprint, most of us had projects due and midterms so we faced some minor delays in completing planned tasks and features. But overall, the team has improved communication and we are doing better on following the mockups. 

| Story ID | Description | Planned USP | Status |
|:---------|-------------|-------------|--------|
|US-2.6| Shuttle Service Integration | 11 | Done |
| US-3.0 | Google Calendar API Setup | 2 | Done |
| US-3.1 | Google Calendar Auth| 11 | Done |
| US-3.2 | Calendar Selection| 11 | pushed to next sprint |
| US-3.3 | Next Class Parser | 18 | pushed to next sprint|
|UI/Enhancement| Refactoring and bug fix tasks | 21| 3 usp pushed to next Sprint|
|**Total**|            | 74| 37|

**Project Velocity after Sprint 3: 37 (37 of 74 USPs were completed, 37 USPs pushed to the next sprint)

<img width="650" height="390" alt="image" src="https://github.com/user-attachments/assets/c820455f-898e-4fc1-a5df-1db904906017" />


## Retrospective
| Category        | Action Item                                           |
|-----------------|-------------------------------------------------------|
| Keep Doing      | * Project Lead Slide Decks (PPT): Using visual presentations during weekly meetings has significantly improved engagement. It provides a clear source of truth for the status of the project and ensures everyone is on the same page regarding the remaining tasks for the sprint.
* GitHub Project Board Tracking: Continuing to use "In Progress" and "Blocker" labels. This is essential for a team of our size to visualize bottlenecks without needing to ping individuals constantly on Discord.|
| Start Doing     | Briefly showing our screens during weekly meetings before merging to make sure they actually match the mockups. |
| Stop Doing      | No more working on major features for days without pushing any code or updating the group on Discord, not giving any updates concerning your task progression, waiting until the deadline to work on your tasks, not reviewing PRs assigned to you|
| Do More Of      | Breaking down big features into smaller chunks (under 300 lines) so the rest of the team can actually understand what was changed, tagging specific team members in GitHub comments for urgent blockers.|
| Do Less Of      | Big merges at the very end of the sprint that lead to merge conflicts and UI bugs.|

