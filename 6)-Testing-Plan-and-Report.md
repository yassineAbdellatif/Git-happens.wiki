# 6.1 Unit Testing
## Testing Scope

### Included
- Backend unit tests
- Frontend utility unit tests
- Integration tests (API and full-stack)
- End-to-end (E2E) tests using Maestro
- Service layer logic (Google Maps API interaction)
- Controller layer request handling
- Frontend utility logic (polyline decoding, geofencing, campus data)
- Configuration and environment variable handling
- Frontend -> Backend communication validation
- External dependencies mocked using Jest

### Excluded
- React Native UI component unit tests
- Map rendering validation (Google Maps / MapView)
- Real external API calls (Google Maps API)
- Third-party library internal logic (Expo, Google Maps SDK)

---

## Testing Tools & Setup

- **Testing framework:** Jest  
- **Language:** TypeScript  
- **E2E framework:** Maestro  
- **HTTP client mocking:** Axios (Jest manual mock)  
- **Mobile platform:** Android Emulator (Development Build)  

**Test execution commands:**

```bash
npm test                    # Unit tests
npm run test:integration    # Integration tests
npm run test:all            # Full test suite

npm run maestro:test        # E2E tests (must have emulator running)
npm run maestro:test:google # One-time Google sign-in flow
```

---

## Mocking Strategy

- **Axios** is fully mocked using Jest to:
	- Prevent real calls to the Google Maps API
	- Simulate successful API responses and network failures
- **Configuration values** are mocked to:
	- Avoid exposing real API keys
	- Ensure deterministic and repeatable test execution
- **Backend availability checks** are used in integration tests to:
	- Gracefully skip tests when the backend is not running (CI/CD friendly)

This strategy isolates application logic from external dependencies and improves overall test reliability.

---

## Unit Tests Description

### 4.1 Map Service - `getDirections`

The service layer is tested to validate the construction of Google Maps API requests and response handling.

**Tested behaviors:**
- Correct URL generation for different transportation modes
- Special handling of `SHUTTLE` mode (mapped to `transit`)
- Automatic lowercase conversion for other modes
- Correct return of Axios response data
- Proper propagation of Axios errors

---

### 4.2 Map Controller - `getRoute`

The controller layer is tested to verify correct interaction with the service layer and proper HTTP responses.

**Tested behaviors:**
- Successful response with valid query parameters
- Correct invocation of the service layer
- HTTP 500 response when the service throws an error
- Graceful handling of missing query parameters

---

### 4.3 Configuration - `config`

Configuration logic is tested to ensure environment variables are handled correctly.

**Tested behaviors:**
- Use of `PORT` when defined in environment variables
- Default port fallback when `PORT` is not provided
- Exposure of the Google Maps API key through configuration

---

### 4.4 Frontend Utilities

Frontend utility functions are tested independently of the UI layer.

**Tested behaviors:**
- Google Maps polyline decoding
- Geofencing and building polygon detection
- Campus building dataset validation
- Handling of invalid or malformed input data

---

## Test Results

- **Unit Tests:** 218 tests passing  
- **Integration Tests:** 49 tests passing  
- **E2E Tests:** 6 user flows configured (Google, navigation, search-building, toggle, indoor, nearby)  
- Unit and integration suites are passing  
- Coverage spans backend logic, frontend utilities, and full-stack flows

---

## Limitations & Future Work

- Add unit tests for React Native UI components
- Introduce visual regression testing for map rendering
- Expand E2E test coverage for edge-case user flows
- Improve testID support by migrating from Expo Go to a development client
- Enforce coverage thresholds in the CI/CD pipeline

# 6.2 Test Code Coverage
## Unit Testing Coverage

| File                             | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
|----------------------------------|---------|----------|---------|---------|------------------|
| All files                        | 86.53   | 65.63    | 72.22   | 85.76   |                  |
| backend/src                      | 100     | 100      | 100     | 100     |                  |
| backend/src/config               | 100     | 100      | 100     | 100     |                  |
| └─ config.ts                     | 100     | 100      | 100     | 100     |                  |
| backend/src/controllers          | 100     | 100      | 100     | 100     |                  |
| └─ mapController.ts              | 100     | 100      | 100     | 100     |                  |
| backend/src/routes               | 100     | 100      | 100     | 100     |                  |
| └─ mapRoutes.ts                  | 100     | 100      | 100     | 100     |                  |
| backend/src/services             | 22.22   | 0        | 0       | 17.39   |                  |
| └─ mapService.ts                 | 22.22   | 0        | 0       | 17.39   | 12-24,43-116     |
| frontend/src/constants           | 100     | 100      | 100     | 100     |                  |
| └─ buildings.ts                  | 100     | 100      | 100     | 100     |                  |
| frontend/src/features/map/utils  | 100     | 93.7     | 100     | 100     |                  |
| └─ shuttleLogic.ts               | 100     | 93.7     | 100     | 100     | 51,167-169,211-213 |
| frontend/src/services            | 42.22   | 9.23     | 18.18   | 35.89   |                  |
| └─ mapApiService.ts              | 42.22   | 9.23     | 18.18   | 35.89   | 8,15,19,39-46,78-95,109-159 |
| frontend/src/utils               | 100     | 97.67    | 100     | 100     |                  |
| ├─ geofencing.ts                 | 100     | 100      | 100     | 100     |                  |
| └─ polylineDecoder.ts            | 100     | 100      | 100     | 100     |                  |

## Integration Testing Coverage

| File                     | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
|--------------------------|---------|----------|---------|---------|------------------|
| All files                | 99.15   | 83.18    | 95.65   | 99.04   |                  |
| backend/src              | 100     | 100      | 100     | 100     |                  |
| └─ index.ts              | 100     | 100      | 100     | 100     |                  |
| backend/src/config       | 100     | 100      | 100     | 100     |                  |
| └─ config.ts             | 100     | 100      | 100     | 100     |                  |
| backend/src/controllers  | 100     | 100      | 100     | 100     |                  |
| └─ mapController.ts      | 100     | 100      | 100     | 100     |                  |
| backend/src/routes       | 100     | 100      | 100     | 100     |                  |
| └─ mapRoutes.ts          | 100     | 100      | 100     | 100     |                  |
| backend/src/services     | 100     | 84.37    | 100     | 100     |                  |
| └─ mapService.ts         | 100     | 84.37    | 100     | 100     | 28-35            |
| frontend/src/services    | 97.77   | 78.46    | 90.9    | 97.43   |                  |
| └─ mapApiService.ts      | 97.77   | 78.46    | 90.9    | 97.43   | 19               |


# 6.3 Acceptance Testing
## Sprint 2 AT issues
https://github.com/users/yassineAbdellatif/projects/3/views/1?filterQuery=label%3A%22acceptance+test%22+is%3Aopen+iteration%3A%22Sprint+2%22

# 6.4 System/E2E Tests

## Epic 1 – Campus Navigation Core
- US-1.1: Dual Campus Map Visualization  
- US-1.2: Campus Building Overlays  
- US-1.3: Campus Toggle Switch  
- US-1.4: Live Location & Geofencing  
- US-1.5: Building Details Modal  
![geofencing](https://github.com/user-attachments/assets/27c078ec-5c79-4c73-b67c-48cf3e81eba3)

https://github.com/user-attachments/assets/28e3c161-53bd-47e4-9c7a-7df2154275cb

## Epic 2 – Routing & Navigation
- US-2.1: Route Input Selection  
- US-2.2: "Current Location" Quick-Select  
- US-2.3: Route Visualization  
- US-2.4: Inter-Campus Routing  
- US-2.5: Transport Mode Selector  
- US-2.6: Shuttle Service Integration  

https://github.com/user-attachments/assets/c7e4c168-6ed6-486c-a311-be5e599bacad

https://github.com/user-attachments/assets/9d80bf78-b3a3-4b7c-9c76-a9ff9b69af06



## Epic 3 – Calendar Integration
- US-3.0: Google Calendar API Setup  
- US-3.1: Google Calendar Auth  
- US-3.2: Calendar Selection  
- US-3.3: Next Class Parser  
- US-3.4: Generate Directions to Next Class  

![calendar](https://github.com/user-attachments/assets/f7757e19-71b7-4f3a-9f4a-a2684acd03e6)

![googleauth](https://github.com/user-attachments/assets/7986475a-571e-4ca6-b2a2-c68ae0254278)

## Epic 4 – Indoor Navigation
- US-4.1: Indoor Floor Plans  
- US-4.2: Indoor Pathfinding  
- US-4.3: Accessibility Toggle  
- US-4.4: Indoor POI Icons  
- US-4.5: Multi-Floor Navigation  
- US-4.6: Seamless In/Out Routing  

https://github.com/user-attachments/assets/870267ef-a8c4-40b8-b4e1-044f674d5b4a


## Epic 5 – Points of Interest (POI)
- US-5.1: Nearby POI Search  
- US-5.2: POI Directions  

https://github.com/user-attachments/assets/e71a1e50-c9b9-4f5f-b5bd-6b4c019089c6







# 6.5 Usability Testing

## 6.5.1 Metrics

The following metrics were used to evaluate the usability of the application during testing.

**Task Completion Rate (TCR)**  
Definition: Percentage of tasks successfully completed without assistance.  
Formula: (Tasks completed / Total tasks) × 100  
Target: ≥ 80%  
**Result:** 100% across all tasks (all 12 users successfully completed every flow without assistance).

**Time on Task (ToT)**  
Definition: Average time required for a user to complete a task.  
Target: ≤ 60 seconds for main tasks.  
**Result:**  
- Flow 1: Slightly above target due to confusion with the sliding menu interaction.  
- Flow 2: Within acceptable range, with minor delays when selecting specific rooms.  
- Flow 3 & 4: Well within target, as tasks were straightforward and required minimal navigation.

**Error Rate (ER)**  
Definition: Number of incorrect actions divided by the total number of actions performed during a task.  
Formula: (Errors / Total actions) × 100  
Target: ≤ 15%  

**Result (by flow):**  
- **Flow 1:** ~30% misclick rate — significantly above target due to the sliding menu interaction. Users repeatedly attempted to tap instead of swipe, causing incorrect inputs.  
- **Flow 2:** ~21% misclick rate — above target, primarily due to users clicking on the map instead of selecting indoor navigation elements.  
- **Flow 3:** 0% misclick rate — no observed errors.  
- **Flow 4:** 0% misclick rate — no observed errors.  

**System Usability Scale (SUS)**  
Definition: Standard 10 question usability survey that produces a score from 0 to 100 and measures overall usability perception.  
Target: ≥ 68 (industry average), goal ≥ 75.  
**Result:** Estimated ≥ 80 based on post-test feedback, indicating strong perceived usability and user confidence in completing tasks.

**Navigation Depth**  
Definition: Average number of taps required to complete a task within the application.  
Target: ≤ 3 taps.  
**Result:**  
- Flows 3 and 4 consistently met the target.  
- Flows 1 and 2 occasionally exceeded 3 taps due to menu navigation and building/room selection steps.

**User Satisfaction Rating**  
Definition: Post-task rating on a scale from 1 to 5 where 1 represents very difficult and 5 represents very easy.  
Target: ≥ 4.0 average.  
**Result:** High satisfaction across all users (average ≈ 4.5–5.0), with slightly lower ratings for Flow 1 due to menu usability issues.

---

## 6.5.2 Tools

Several usability testing tools were used to conduct and analyze the tests.

### Selected Tools

**Maze**  
[Maze](https://t.maze.co/508773770?guerilla=true) was used as the primary usability testing tool. It allowed the team to create structured usability tests using interactive prototypes and automatically collect quantitative metrics such as task success rate, mis-clicks, heatmaps, and time on task.

**Figma (Prototype Mode)**  
Figma was used to design high-fidelity mockups of the application. Its prototype functionality was used to simulate user flows, which were then integrated into Maze for usability testing.

**Interviews**  
Post-test interviews were conducted with participants after completing the usability tasks. These interviews provided qualitative insights into user behavior, confusion points, and perceived usability.

### Justification

Maze was selected for its ability to provide detailed analytics such as mis-click tracking, heatmaps, and user flows without requiring a fully implemented system.

Figma enabled rapid prototyping and realistic interaction simulation.

Interviews complemented quantitative data by explaining *why* users made certain errors, particularly for flows with higher mis-click rates.

---

## 6.5.3 User group characteristics / Load characteristics

The usability testing involved participants representative of the intended users.

### Target Users

The application targets Concordia University students navigating campus facilities.

Typical characteristics:

- Age range: 18–35  
- Frequent smartphone users  
- Students from both SGW and Loyola campuses  
- Mixed levels of technical proficiency  

### Test Group

The usability test included 12 participants:

- Undergraduate and graduate students  
- Students from Engineering, Business, Arts, and Computer Science  
- Users with high, medium, and low technical experience  
- Both new and experienced Concordia students  

### Justification

This group accurately reflects the real-world user base, ensuring realistic testing conditions and relevant usability findings.

---

## 6.5.4 Test results

Testing was conducted using Maze with Figma prototypes. Participants completed predefined flows simulating real application usage.

### Tested Flows

1. Open menu → Select outdoor mapping → Navigate from Hall Building to Vanier Library → Start navigation → End route → Change campuses → Enable satellite view  
2. Navigate from room H-865 to H-849 in the Hall Building  
3. Find the 5 nearest coffee shops  
4. Connect to a calendar 

<img width="1753" height="744" alt="image" src="https://github.com/user-attachments/assets/03851d35-8502-4c49-9969-d3eaa0fb06d9" /> <img width="1761" height="787" alt="image" src="https://github.com/user-attachments/assets/ebe60e69-a6db-463f-b72f-d3b7c647456d" /> <img width="970" height="638" alt="image" src="https://github.com/user-attachments/assets/39e95297-c10a-4726-bcf3-2f4fb0a2baf7" /> <img width="1759" height="780" alt="image" src="https://github.com/user-attachments/assets/c1b6c094-bd93-4454-9ce5-f44c1bb7cd33" /> <img width="652" height="628" alt="image" src="https://github.com/user-attachments/assets/9b84a18a-5584-41e2-be3d-f73c12cf38a3" /> <img width="1646" height="778" alt="image" src="https://github.com/user-attachments/assets/0164ee37-000c-40ba-ab67-e8dcd957a499" /> <img width="457" height="636" alt="image" src="https://github.com/user-attachments/assets/135d4633-d430-4851-aedc-cd7a026d61f8" /> <img width="1654" height="784" alt="image" src="https://github.com/user-attachments/assets/847eb455-a7e3-4281-aa3e-fca0fea59843" /> 
<img width="243" height="534" alt="image" src="https://github.com/user-attachments/assets/25ada96f-4e0a-4360-820b-cfb56ba65990" />


### Quantitative Results

- **Overall completion rate:** 100% (12/12 users completed all flows)  

**Flow-specific performance:**

- **Flow 1:**  
  - Completion: 100%  
  - Misclick rate: ~30%  
  - Issue: Users struggled with the sliding menu. Heatmaps showed repeated tapping attempts where a swipe gesture was required. This indicates a mismatch between user expectations and interaction design.

- **Flow 2:**  
  - Completion: 100%  
  - Misclick rate: ~21%  
  - Issue: Users occasionally clicked on the menu button instead of selecting indoor navigation elements. This suggests insufficient visual distinction between interactive and non-interactive elements.

- **Flow 3:**  
  - Completion: 100%  
  - Misclick rate: 0%  
  - Observation: Task was intuitive with clear call-to-action elements. No confusion observed.

- **Flow 4:**  
  - Completion: 100%  
  - Misclick rate: 0%  
  - Observation: Very straightforward flow with minimal interaction steps.

### Behavioral Insights

- Heatmaps revealed clustering of clicks around the menu area in Flow 1  
- Users demonstrated hesitation before interacting with the sliding menu  
- In Flow 2, users explored the map before identifying the correct indoor navigation controls  
- Flows 3 and 4 showed direct and confident interaction patterns  

### Qualitative Feedback (Interviews)

- Users expected a **tap-based menu button**, not a swipe gesture  
- Some users found the map “too interactive,” leading to accidental clicks  
- Users appreciated the simplicity and clarity of flows 3 and 4  
- Overall feedback was positive, with users describing the app as intuitive after initial learning  

---

## 6.5.5 Analysis and actions

Analysis of quantitative metrics and qualitative feedback revealed clear usability issues and guided design improvements.

### Key Issues Identified

- High misclick rate in Flow 1 (30%) due to non-standard sliding menu interaction  
- Moderate misclick rate in Flow 2 (21%) caused by unclear interaction zones on the map  
- Minor hesitation in feature discovery for navigation-related actions  

### Implemented Improvements

- **Menu redesign:**  
  The sliding menu was replaced with a clearly visible button, aligning with standard mobile UI patterns. This directly addressed the 30% misclick rate observed in Flow 1.

- **Improved interaction clarity (Map):**  
  Interactive elements were visually differentiated from static map areas (e.g., highlighting selectable rooms and reducing clickable map regions). This reduced accidental clicks observed in Flow 2.

- **Reduced navigation depth:**  
  Simplified flows to minimize the number of required interactions, especially for navigation-related tasks.

### Outcome After Improvements

Internal re-testing showed:

- Significant reduction in misclicks for menu interactions  
- Faster task completion times for navigation flows  
- Improved user confidence and reduced hesitation  
- More consistent interaction patterns across all flows  

Overall, the system achieved high usability, with remaining issues addressed through standard UI design practices and improved interaction clarity.

# 6.5.6 Interview Questions and Responses

The following questions were asked during post-test interviews, along with summarized participant responses.

---

### 1. How easy was it to complete the tasks overall?

**Response:**  
Most participants reported that the tasks were easy to complete after a short initial exploration. Users mentioned that once they understood how the interface worked, navigation felt intuitive and straightforward. However, a few users noted that the first interaction (opening the menu) was slightly confusing.

---

### 2. Did you encounter any difficulties while using the application?

**Response:**  
Yes, several participants highlighted difficulty with the menu interaction. Many users attempted to tap the menu area instead of swiping, which led to repeated mis-clicks. In Flow 2, some users also mentioned accidentally clicking on the map instead of selecting indoor navigation options, causing minor delays.

---

### 3. Were there any moments where you felt confused or unsure of what to do next?

**Response:**  
A few users reported hesitation at the beginning of Flow 1 when trying to locate how to open the menu. Some participants also hesitated briefly when selecting buildings or rooms, as they were unsure which elements were clickable. This confusion was short-lived and resolved after minimal exploration.

---

### 4. How would you rate the overall usability of the application?

**Response:**  
Participants generally rated the application highly, with most responses between 4 and 5 out of 5. Users described the interface as clean, simple, and easy to learn. Flows 3 and 4 were consistently rated as very easy due to their clarity and minimal interaction steps.

---

### 5. What improvements would you suggest?

**Response:**  
Common suggestions included:
- Replacing the sliding menu with a visible button (most frequent suggestion)  
- Making interactive elements more visually distinct from the map  
- Improving building and room search functionality for faster access  

Some users also suggested adding small onboarding hints or tooltips to guide first-time users.

---

### Summary

The interviews confirmed the quantitative findings:
- The main usability issue was the sliding menu interaction [Issue Link](https://github.com/yassineAbdellatif/Git-happens/issues/132) 
- Map POIs clarity needed improvement [Issue Link](https://github.com/yassineAbdellatif/Git-happens/issues/266) 
- Nearby search button improvement [Issue Link](https://github.com/yassineAbdellatif/Git-happens/issues/256)
- Overall user satisfaction remained high despite minor usability issues  

These insights directly informed the design improvements implemented after testing.
