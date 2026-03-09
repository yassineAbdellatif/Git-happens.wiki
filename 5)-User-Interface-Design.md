# 5.1 Personas

### Persona 1: Alex Martin 
> "I need to find my next lecture fast so I'm not the person walking in late and interrupting everyone."
 
**User Type:** Undergraduate Student  (High Frequency User)

**Background:**  
Alex is a second-year student attending classes across two campuses. They often move between buildings and have limited time between lectures.

**Goals:**
- Quickly find classrooms and lecture halls.
- Locate nearby cafes and quiet study/rest spots.
- Navigate efficiently between campuses using the fastest route.

**Frustrations:**
- Confusing building layouts and indoor numbering systems.
- Inaccurate "estimated walking times" on generic map apps.
- Time wasted asking for directions and wandering around large buildings.

**Key Tasks:**
- Class Search: Input a room code and receive a door-to-door route.
- POI (Point of Interest) Discovery: Filter the map on food options near their current building.
- Schedule Sync: View the best option to reach their next class.

---

### Persona 2: Dr. Priya Sharma 
> "I have to spend a lot of time guiding visiting professors and guest speakers for conferences; I need a way to share my location in order to guide them."

**User Type:** Faculty Member  

**Background:**  
Dr. Sharma teaches at both campuses and frequently hosts guest lectures, meetings, and visiting researchers who are unfamiliar with the university.

**Goals:**
- Locate classrooms and offices quickly.
- Share precise directions with visitors or students via digital links.
- Identify accessible routes and entrances for guests with special needs.

**Frustrations:**
- Visitors and guest speakers getting lost, leading to delayed meetings.
- Poor or outdated signage inside campus buildings.

**Key Tasks:**
- Location Sharing: Generate and send a shareable link of a location.
- Building discovery: Search for a specific classroom or offices across campuses.
- Accessibility Verification: Identify accessible entrances and routes.

---

### Persona 3: Michael Chen  
> "I want to be able to show a student exactly where to go on their own phone, so they feel confident navigating the campus themselves."

**User Type:** Administrative Staff/ Student Services

**Background:**  
Michael works in student services and assists new students, parents, and visitors every week, especially during orientation and exam seasons.

**Goals:**
- Provide accurate directions to any room or service on either campus.
- Empower students to navigate independently to reduce the volume of walk-in inquiries.
- Stay updated on temporary path closures or elevator maintenance to provide reliable advice.

**Frustrations:**
- Answering the same navigation questions repeatedly.
- Giving inaccurate or inaccessible directions.

**Key Tasks:**
- Accessibility Verification: Identify accessibility services or inaccessible routes like gender-neutral bathrooms, accessible entrances, elevators, ramps, constructions, maintenance, etc.


---

### Persona 4: Sarah Johnson  
> "It's a big campus, and I don't want to wander around looking lost. I just want to find the parking lot, public transportation, the event halls and classrooms, and a coffee shop in between."

**User Type:** Campus Visitor  

**Background:**  
Sarah is visiting Concordia University for the first time to attend a conference on Equity, Diversity, and Inclusion in engineering.

**Goals:**
- Find specific event locations easily without needing to read complex and confusing building layouts. 
- Locate essential amenities like restrooms, accessible public transportation, cafes, restaurants, etc.
- Understand the logistics of moving between the two campuses.

**Frustrations:**
- Anxiety caused by the unfamiliar campus and people, leading to hesitation to ask for directions.
- Confusion regarding the university's shuttle schedule and pickup spots.

**Key Tasks:**
- POI (Point of Interest Search): Use the search bar to find the nearest restaurants, cafes, etc., and how to reach them using public transportation.
- Step-by-Step Navigation: Follow a visitor-friendly route to avoid the confusing numbering of the indoor rooms.
- Shuttle Integration: Check the "Campus Shuttle" tab to see the arrival/departure times and how to reach the pickup point from the current location.

---

### Persona 5: Maya Lee
> "I need to know the routes which are wheelchair friendly and involve ramps and elevators to make it to my classes on time."
 
**User Type:** Student with Mobility Issues  

**Background:**  
Maya is a graduate student who primarily uses a wheelchair to move between her classes and the two campuses.

**Goals:**
- Generate navigation routes that strictly follow wheelchair accessible paths.
- Avoid hidden barriers like heavy manual doors, steps etc.
- Identify the accessible restrooms and elevators on every floor.

**Frustrations:**
- Buildings with no accessible entrance.
- Elevators that are out of service without prior notice.

**Key Tasks:**
- Facility Filtering: Search for accessible restrooms, entrances, and study spots within a specific building.
- Accessible Pathfinding: Toggle a "wheelchair mode" to filter out all stairs and escalators.

---

### Persona 6: Daniel Lopez
> "I want to navigate between my two campuses independently without needing to rely on others for every turn."
 
**User Type:** Student with Visual Impairment  

**Background:**  
Daniel uses screen readers and relies on accessible navigation tools. He frequently commutes between campuses and needs high-accuracy routing.

**Goals:**
- Navigate the campus independently.
- Receive audio-based directions.
- Avoid inaccessible routes or temporary obstacles like construction.

**Frustrations:**
- Digital maps that are not compatible with screen readers.
- Lack of or delayed auditory/haptic feedback when reaching a destination or turn.
- Small UI targets (buttons/text) that are difficult to interact with.

**Key Tasks:**
- Voice Navigation: Use voice commands to search for classrooms and specific points of interest.
- Accessible Routing: Request a route that specifically uses ramps, elevators, and tactile paving.
- Interface Adjustment: Modify display settings for high contrast or screen reader optimization.


# 5.2 Equity
To ensure our campus guide is inclusive to all users, the following features will be integrated in our system:

### Accessibility Implementation Matrix

| Accessibility Category | Potential Barriers | Implementation Strategy / Feature |
| :--- | :--- | :--- |
| **Visual Impairment** | Inability to use visual maps or read small UI text. | **Screen Reader Optimization** and **Voice-Guided Navigation** for indoor/outdoor paths . |
| **Colorblindness** | Difficulty distinguishing color-coded building zones or transit lines. | **Redundant Coding:** Using unique patterns (dots vs. solid lines) and icons to differentiate routes, ensuring information is not conveyed by color alone. |
| **Motor Disabilities** | Difficulty with "pinch-to-zoom" gestures or small buttons. | **Adaptive UI:** Large touch targets and support for voice-activated commands to search for locations. |
| **Hearing Impairment** | Missing audio alerts for navigation cues or shuttle arrivals. | **Visual & Haptic Feedback:** On-screen banners and vibration patterns to signal turns or arrival at a destination. |
| **Mobility Challenges** | Physical barriers like stairs, steep inclines, or narrow entrances. | **Accessible Pathfinding:** A dedicated "Wheelchair Friendly" toggle to prioritize routes with ramps and elevators. |
| **Literacy & Language** | Complex jargon or language barriers for international visitors. | **Icon-Based UI:** Utilizing universal standard symbols and multi-language support. |
| **Marginalized Groups** | Safety concerns or lack of inclusive facilities. | **Inclusive POI Mapping:** Clearly identifying gender-neutral restrooms, routes that avoid construction, etc. |

# 5.3 Mockups
## To be implemented in Sprint 2
### Before the PO meeting
<div><img width="605" height="660" alt="image" src="https://github.com/user-attachments/assets/5f170341-07a6-4b8f-b96c-f6d4e39b38fe" /></div>

### After getting feedback from the PO
<div><img width="376" height="470" alt="Opening page mockup" src="https://github.com/user-attachments/assets/f69e8414-1d8a-4462-b868-2f15a8461fa2" /></div>

<div><img width="570" height="515" alt="US1.1, 1.2, 1.3 mockup (SWG)" src="https://github.com/user-attachments/assets/bbc21113-63c7-4ae9-a458-ad6ebd430e99" /></div>

<div><img width="562" height="526" alt="US1.1, 1.2, 1.3 mockup (Loyola)" src="https://github.com/user-attachments/assets/303bb66e-11af-4033-b455-236dd4d92593" /></div>

<div><img width="572" height="504" alt="US1.4 mockup" src="https://github.com/user-attachments/assets/59f41e94-e906-4c2e-92b8-dbe0612c9d7c" /></div>

<div><img width="590" height="512" alt="US1.5, 2.1 mockup" src="https://github.com/user-attachments/assets/f7b10c92-96bc-48c8-9b8b-242e2af6f1a8" /></div>

<div><img width="562" height="543" alt="US2.1 mockup" src="https://github.com/user-attachments/assets/522c4ae8-e926-4b7d-a94f-03fe6049cc14" /></div>

<div><img width="500" height="523" alt="US2.2, 2.5 mockup" src="https://github.com/user-attachments/assets/0e49feea-cf8e-41d2-be5b-c59853f54fbd" /></div>

<div><img width="517" height="521" alt="US2.3 mockup" src="https://github.com/user-attachments/assets/8fe2cc1e-f924-4b3b-9b9c-10b86745c91e" /></div>

<div><img width="385" height="518" alt="US2.4 mockup" src="https://github.com/user-attachments/assets/d49eafdb-c049-49c9-803d-a05240331699" /></div>

<div><img width="600" height="545" alt="US2.6 mockup" src="https://github.com/user-attachments/assets/5133b0b0-d4d3-4eca-91cb-329192174f9c" /></div>

## To be implemented in Sprint 4

<div><img width="490" height="527" alt="Menu page mockup" src="https://github.com/user-attachments/assets/7c6e322c-ef3f-4089-84ed-8a02177ce401" /></div>

<div><img width="455" height="523" alt="US3.1 mockup" src="https://github.com/user-attachments/assets/1e4a6727-7a41-495b-98ee-360c9c46b346" /></div>

<div><img width="382" height="500" alt="US3.2 mockup" src="https://github.com/user-attachments/assets/c0f56502-9543-42da-8247-fa1fb84707e7" /></div>

<div><img width="515" height="534" alt="US3.3" src="https://github.com/user-attachments/assets/48ba7938-9f9b-4940-a641-fba3e3e2a448" /></div>

<div><img width="377" height="534" alt="US3.3, 3.4" src="https://github.com/user-attachments/assets/1ea3a792-7e55-4266-9739-f503517406bc" /></div>

<div><img width="630" height="534" alt="US4.1" src="https://github.com/user-attachments/assets/8172e2a7-fb86-405e-bf99-b7b2f1aa08a2" /></div>

<div><img width="580" height="600" alt="US4.2, 4.5 departure floor" src="https://github.com/user-attachments/assets/7cced10f-488a-4fab-a7ea-640618882521" /></div>

<div><img width="640" height="550" alt="US4.2, 4.5 destination floor" src="https://github.com/user-attachments/assets/ff75816b-2740-479c-ae61-a9495f5f08f3" /></div>

<div><img width="640" height="600" alt="US4.2, 4.5 accessibility toggle on" src="https://github.com/user-attachments/assets/799404b5-2b1d-4241-bbe7-dbb58f44068d" /></div>

<div><img width="1948" height="700" alt="Menu page refined mockup" src="https://github.com/user-attachments/assets/8b5cfb0e-35e9-4847-a2f6-c7e99f6c99f4"/></div>

<div><img width="515" height="534" alt="US4.4" src="https://github.com/user-attachments/assets/8ec56404-1529-4953-9786-dfd7cd328083" /></div>

## To be implemented in Sprints 5, 6

<div><img width="416" height="500" alt="image" src="https://github.com/user-attachments/assets/b0a16af8-a5ba-4947-b79c-59661c657d5c" /></div>

<div><img width="666" height="500" alt="image" src="https://github.com/user-attachments/assets/61eb0928-0f5a-43c8-ad01-acac208e6d71" /></div>

<div><img width="371" height="500" alt="US6.2" src="https://github.com/user-attachments/assets/e71ce166-64f7-49bc-843e-216ddb2e8004" /></div>
