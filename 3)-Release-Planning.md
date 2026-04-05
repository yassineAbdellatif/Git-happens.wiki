# Sprint 1 Summary
This sprint focused primarily on establishing the project foundation rather than developing features. We worked on the repository setup, CI configuration, backlog creation, and initial architectural (component diagram, domain model, libraries comparison) and UI design. 
During the sprint, we faced challenges related to defining the right tech stack for the project. But after some research and discussions with the team, we decided to go with a beginner friendly choice, to ensure the best developer performance.
no major functional features were implemented during this sprint, and feature development stories were intentionally pushed back to Sprint 2 to ensure a stronger technical and design foundation. We were also starting classes so we needed time to adapt to our new schedules as most of us have a busy semester. However, design-related tasks such as mockups, persona definitions, and architecture exploration were achieved.
Overall, this sprint helped the team better understand the project requirements and set up the necessary infrastructure for efficient development in upcoming sprints. 

## Retrospective
> * **Keep Doing:** Weekly meetings (Monday, Thursday).
> * **Start Doing:** More detailed task descriptions, More efficient weekly meetings.
> * **Stop Doing:** N/A
> * **Do More Of:** Better communication between team members, Being more active on the group server and in the tasks.
> * **Do Less Of:** N/A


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
> * **Keep Doing:** PPT presentations for weekly meetings, Directly assigning work to team members, Setting deadlines for tasks, Participation and engagement during meetings.
> * **Start Doing:** Starting tasks earlier, Going through UI prototypes during weekly meetings, Equal division of the work by USP among team members, Split PRs into smaller ones (~300 lines) so it's easier to review.
> * **Stop Doing:** Working on the project before task assignment, Working in silos for too long without syncing with the team.
> * **Do More Of:** Better communication concerning tasks progression, Following naming conventions for branches, Following the Github project board and tracking progress for issues, Testing features incrementally, Adding reviews and comments in the PR discussion on Github.
> * **Do Less Of:** Long meetings without clear outcomes.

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
> * **Keep Doing:** 
>> * Project Lead Slide Decks (PPT): Using visual presentations during weekly meetings has significantly improved engagement. It provides a clear source of truth for the status of the project and ensures everyone is on the same page regarding the remaining tasks for the sprint.
>> * GitHub Project Board Tracking: Continuing to use "In Progress" and "Blocker" labels. This is essential for a team of our size to visualize bottlenecks without needing to ping individuals constantly on Discord.
>> * Small PRs (<300 lines): Huge PRs are difficult to review and are where bugs usually hide. Smaller, frequent PRs make it easier for the team to provide meaningful feedback.
> * **Start Doing:** 
>> * 3-Day "Code Freeze" Grace Period: To address the issue of missed internal deadlines, we are implementing a "3-day grace period" before the sprint ends. All feature code must be pushed by this date. The final 3 days are strictly reserved for PR reviews, fixing UI bugs, and documentation.
>> * Pre-Merge UI Verification Demos: To prevent a repeat of Sprint 1 (where an entire EPIC was implemented without mockup alignment), assigned devs must now demo their screens during the weekly meeting or post a screenshot in the PR description before their PR can be merged.
> * **Stop Doing:**
>> * "Siloed" Development: We are stopping the practice of working on major features for days without pushing code. Even if a feature isn't finished, code should be pushed to a branch or "Draft PR" so the team can see the logic and ensure it aligns with the architectural standards.
>> * Skipping Peer Reviews: We must stop merging code without at least two team members reviewing it. This will prevent "big pushes" of code from entering the main branch without being scrutinized for potential refactoring needs.
> * **Do More Of:**
>> * Collaborative Status Updates: We want to move away from "one-way" meetings. During the weekly PPT, task owners should briefly explain their progress or blockers themselves. This increases accountability and ensures everyone is "mentally present" rather than just listening.
> * **Do Less Of:**
>> * Task Carry-Over: We need to reduce the number of tasks being pushed to the next sprint. By setting more realistic sub-deadlines and using the grace period, we aim to finish 100% of our committed tasks within the sprint window.
>> * Last-Minute Merges: We will reduce the volume of PRs created in the final 24 hours of a sprint.

# Sprint 4 Summary
This sprint was intended to finalize Epic 3 (Calendar & Schedule Integration) and begin Epic 4 (Campus Navigation & POIs). While we successfully closed out the Google Calendar integration and parsing logic, we encountered significant friction in our development workflow.
Due to a decrease in adherence to the "Small PR" and "Subtask Branching" conventions established in Sprint 3, several PRs exceeded the 300-line threshold, leading to slower review cycles and integration challenges. Additionally, while US-3.1, 3.2, and 3.3 are complete, a lack of synchronized communication resulted in US-4.1 (Campus POI) being only partially implemented. The remaining features for Epic 4 have been moved to the next sprint to ensure smoother and non rushed integration.

| Story ID | Description | Planned USP | Status |
|:---------|-------------|-------------|--------|
| US-3.2 | Calendar Selection| 11 | Done |
| US-3.3 | Next Class Parser | 18 | Done|
| US-4.1 | Indoor floor plans | 27 | 10 usp pushed to next sprint|
|UI| Menu integration | 3| pushed to next Sprint|
|Bug Fix| Bug fix for shuttle integration | 1| Done|
|**Total**|            | 60| 47|

**Project Velocity after Sprint 4:** 47 (47 of 60 USPs were completed, 13 USPs pushed to the next sprint)

<img width="650" height="390" alt="image" src="https://github.com/user-attachments/assets/2f38152f-7980-470d-b1f4-76274f5190c4" />


## Retrospective
> * **Keep Doing:** 
>> * Visual Slide Decks: Even with fluctuating attendance, the PPTs remains our "Single Source of Truth" for those who need to catch up on sprint goals.
>> * Automated Labels: GitHub Project Board labels ("Blocker", "In Progress") continue to be the most reliable way to track task status.
>> * Automated PR templates for more details.
> * **Start Doing:** 
>> * Strict Convention Enforcement: We will re-implement the rule that PRs need to follow the one branch per subtask convention.
>> * Mandatory Design Pattern Documentation: To improve code maintainability, developers must explicitly mention the design patterns used in the PR description and commit messages.
>> * Meeting Accountability: If a team member cannot attend the weekly meeting, they must post a status update in the Discord channel prior to the meeting time.
> * **Stop Doing:**
>> * Consolidated "Mega-PRs": We must stop merging code that combines multiple features into one branch. This bypasses our "Small PR" rule and makes it hard to isolate bugs.
>> * Last-Minute Development: Starting tasks within 48 hours of the sprint deadline is causing a bottleneck in the review process and preventing us from reaching 100% velocity.
> * **Do More Of:**
>> * Proactive Communication: We need to increase responsiveness on Discord. Waiting 2+ hours for a reply on a blocking issue is stalling the project's progress.
>> * Peer-Review Diligence: Taking the time to actually test the code in the PR rather than just "looks good to me" to ensure the logic is sound.
> * **Do Less Of:**
>> * Convention Drift: We need to stop straying from the architectural standards we agreed upon in Sprint 3.
>> * Unplanned Task Pushing: We must reduce the habit of pushing core features to the next sprint by starting work earlier in the cycle.

# Sprint 5 Summary
This sprint focused on the implementation of half of Epic 4 and the initial setup for Epic 5 (Nearby Search). After the "convention drift" experienced in Sprint 4, the team made a concerted effort to return to our core architectural standards.
We successfully finalized the Indoor Floor Plans and Indoor Pathfinding logic, which were major technical hurdles. Communication reached an all-time high this sprint; team members were significantly more responsive on Discord and proactive in aligning their work with the mockups. However, the "3-Day Code Freeze" remains a challenge to respect due to identification of bugs and lack of team synchronization. While we achieved a higher volume of completed tasks compared to previous sprints, the accessibility toggle and the full suite of POI directions have been carried over to ensure they are polished rather than rushed.


| Story ID | Description | Planned USP | Status |
|:---------|-------------|-------------|--------|
| US-3.4 | Generate Directions to next class| 5 | Done |
| US-4.1 | Indoor Floor Plans| 15 | Done |
| US-4.2 | Indoor Pathfinding | 11 | Done|
| US-4.3 | Add the global accessibility preference toggle | 6 | 6 usp pushed to next sprint|
| US-4.4 | Indoor POI Icons | 13 | 6 usp pushed to next sprint|
|US-5.1| Nearby POI Search | 11| in progress|
|US-5.2| POI Directions | 3| in progress|
|Epic 4 various tasks| setup, refactoring, bug fix, ui | 29| Done|
|**Total**|            | 93| 21 remaining|

**Project Velocity after Sprint 5:** 72 (72 of 93 USPs were completed, 21 USPs pushed to the next sprint)

<img width="650" height="390" alt="image" src="https://github.com/user-attachments/assets/17b3ec34-81b9-4c4c-9ee6-692e8db7f3fa" />


## Retrospective
> * **Keep Doing:** 
>> * Proactive Discord Syncing: The increased responsiveness has drastically reduced the time tasks spend being blocked.
>> * Mockup Alignment: Consistently checking the UI against the mockups before pushing has resulted in much higher quality PRs and less visual debt.
> * **Start Doing:** 
>> * "Internal Demo" Deadline: Instead of a hard code freeze, we’ll aim to have a "functional demo" ready 2 days before the deadline. It doesn't have to be bug-free, but the core logic should be visible so we can spot integration issues early.
>> * Mandatory Design Pattern Documentation: To improve code maintainability, developers must explicitly mention the design patterns used in the PR description and commit messages.
> * **Stop Doing:**
>> * We need to stop staying silent when we're stuck. If a bug takes more than 2 hours to fix, just ask for help! Maybe someone else has already seen that error.
> * **Do More Of:**
>> * Modular Commits: Keeping commits small and specific to a single subtask for easier rollbacks.
>> * Documentation during Dev: Updating the design pattern + refactoring documentation as logic changes, rather than waiting until the end of the sprint.
> * **Do Less Of:**
>> * Ambiguous Status Updates: stop "I'm almost done"—provide specific details on what is left (e.g., "Logic is done, just need to fix the marker styling").
>> * Manual Testing: We should stop manually clicking through the entire app to test one small change. If we can use a quick console.log or a focused test-id, it saves us a lot of time.

# Sprint 6 Summary
Sprint 6 was dedicated to finalizing epics 3, 4 and 5. Following the retrospective from Sprint 5, the team successfully implemented a functional demo 2 days before the deadline. Although it is not bug free, it already demonstrates the core functionalities. We successfully integrated the Accessibility Toggle, ensuring the Indoor Pathfinding logic now respects wheelchair-accessible routes. The team also finalized the Nearby POI Search, allowing users to filter for cafes, washrooms, and study spots near their current location. The team made significant efforts in starting implementation earlier in the sprint cycle to maintain a healthier burndown chart. However, the final 72 hours of the sprint saw a bottleneck in PR reviews. This was due to external academic pressures and overlapping project deadlines, which slowed down our pipeline despite the code being functionally complete.

| Story ID | Description | Planned USP | Status |
|:---------|-------------|-------------|--------|
| US-3.4 | Generate Directions to next class| 12 | Done |
| US-4.3 | Add the global accessibility preference toggle | 6 | Done |
| US-4.4 | Indoor POI Icons | 24 | Done|
|  US-4.5 | Multi-Floor Navigation | 10 | Done|
|  US-4.6 | Seamless In/Out Routing | 16 | 13 remaining|
|US-5.1| Nearby POI Search | 11| Done|
|US-5.2| POI Directions | 3|Done|
|Various tasks| setup, refactoring, bug fix, ui | 16| Done|
|**Total**|            | 98| 13 remaining|

**Project Velocity after Sprint 5:** 85 (85 of 98 USPs were completed)

<img width="650" height="390" alt="image" src="https://github.com/user-attachments/assets/d74e623c-eb22-47ed-a729-6a65c6b6683e" />


## Retrospective
> * **Keep Doing:** 
>> * Internal Demo Target: Having the core logic visible 2 days before the deadline was a game-changer. It allowed the team to prove the Indoor Pathfinding and Accessibility Toggle worked before the final rush.
>> * Early Implementation Kickoff: Starting the heavy lifting earlier in the cycle resulted in a much healthier burndown chart for the first 10 days of the sprint compared to previous rounds.
> * **Start Doing:** 
>> * Review Hours: To combat the 72-hour PR bottleneck, we should schedule two 1-hour slots in the final week where the whole team hops on Discord specifically to clear the PR queue together.
>> * Academic Calendar Sync: Everyone should flag their "dark days" (midterms, big assignments). This helps us load-balance tasks so PR reviews don't fall on the person with the most exams.
> * **Stop Doing:**
>> * We cannot wait until the code is 100% functionally complete to start the review process. If a sub-module is done, PR it immediately.
>> * We should stop leaving "bridge" logic (tasks that connect two systems) for the final days.
> * **Do More Of:**
>> * Cross-Functional Reviews: Having members from the POI team review Pathfinding code (and vice-versa) to ensure the Nearby POI Search and Directions stay integrated.
>> * Modular PRs: Break big tasks into even smaller PRs so it's easier to advance in the implementation.
> * **Do Less Of:**
>> * Passive Reviewing: Don't just wait for a notification. If you see a PR is open and you have 15 minutes between classes, take a look.
>> * Manual Testing: We are still spending a lot of time "clicking through" to make sure our features work. We need to lean more on the unit tests we've discussed.
