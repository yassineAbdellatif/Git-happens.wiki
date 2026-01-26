## Personas: Potential Users (Students, Faculty, Staff, Visitors, People with Disabilities)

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


## Equity Research and Accessibility: How we plan to support users with different disabilities using our app.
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
