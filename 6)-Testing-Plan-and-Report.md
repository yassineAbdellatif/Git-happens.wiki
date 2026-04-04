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
### US-1.1: [Dual Campus Map Visualization](https://github.com/yassineAbdellatif/Git-happens/issues/2)

### US-1.2: [Campus Building Overlays](https://github.com/yassineAbdellatif/Git-happens/issues/3)

### US-1.3: [Campus Toggle Switch](https://github.com/yassineAbdellatif/Git-happens/issues/4)

### US-1.4: [Live location $ Geofencing](https://github.com/yassineAbdellatif/Git-happens/issues/5)
![geofencing](https://github.com/user-attachments/assets/27c078ec-5c79-4c73-b67c-48cf3e81eba3)

https://github.com/user-attachments/assets/28e3c161-53bd-47e4-9c7a-7df2154275cb


### US-1.5: [Building Details Modal](https://github.com/yassineAbdellatif/Git-happens/issues/6)
### US-2.5: Transport Mode Selector
### US-2.3: Route Visualization
### US-2.2: "Current Location" Quick-Select
### US-2.1: Route Input Selection
### US-2.4: Inter-Campus Routing 
https://github.com/user-attachments/assets/c7e4c168-6ed6-486c-a311-be5e599bacad


### US-3.4: Generate Directions to Next Class  
### US-3.3: Next Class Parser  
### US-3.2: Calendar Selection  
![calendar](https://github.com/user-attachments/assets/f7757e19-71b7-4f3a-9f4a-a2684acd03e6)

### US-3.1: Google Calendar Auth
![googleauth](https://github.com/user-attachments/assets/7986475a-571e-4ca6-b2a2-c68ae0254278)

### US-2.6: Shuttle Service Integration
<img width="360" height="801" alt="image" src="https://github.com/user-attachments/assets/14f8545d-9ef9-4570-9c69-b79191d9a0b5" />

### US-5.2: POI Directions  
### US-5.1: Nearby POI Search
<img width="403" height="835" alt="image" src="https://github.com/user-attachments/assets/7ef157b3-de54-4016-aa4c-8db0938506c0" />


### US-4.6: Seamless In/Out Routing  
### US-4.5: Multi-Floor Navigation  
### US-4.4: Indoor POI Icons  
### US-4.3: Accessibility Toggle  
### US-4.2: Indoor Pathfinding  
### US-4.1: Indoor Floor Plans
https://github.com/user-attachments/assets/ae8b0a6e-56fd-4ff0-b94b-3a69ab248a72




# 6.5 Usability Testing

## 6.5.1 Metrics

The following metrics were used to evaluate the usability of the application during testing.

**Task Completion Rate (TCR)**  
Definition: Percentage of tasks successfully completed without assistance.  
Formula: (Tasks completed / Total tasks) × 100  
Target: ≥ 80%  
**Result:** ~100% across all tasks (all users completed all tasks successfully).

**Time on Task (ToT)**  
Definition: Average time required for a user to complete a task.  
Target: ≤ 60 seconds for main tasks.  
**Result:** Most tasks were completed within the target time. Slightly higher times were observed when users searched for specific buildings.

**Error Rate (ER)**  
Definition: Number of incorrect actions divided by the total number of actions performed during a task.  
Formula: (Errors / Total actions) × 100  
Target: ≤ 15%  
**Result:** Low overall error rate. Most errors were minor mis-clicks (1–2 per user), primarily when interacting with the sliding menu.

**System Usability Scale (SUS)**  
Definition: Standard 10 question usability survey that produces a score from 0 to 100 and measures overall usability perception.  
Target: ≥ 68 (industry average), goal ≥ 75.  
**Result:** High usability perception (estimated ≥ 80 based on user feedback and satisfaction ratings).

**Navigation Depth**  
Definition: Average number of taps required to complete a task within the application.  
Target: ≤ 3 taps.  
**Result:** Within target for most tasks, with slightly higher depth when navigating building selection.

**User Satisfaction Rating**  
Definition: Post task rating on a scale from 1 to 5 where 1 represents very difficult and 5 represents very easy.  
Target: ≥ 4.0 average.  
**Result:** High satisfaction (average ≈ 4.5–5.0).

---

## 6.5.2 Tools

Several usability testing tools were used to conduct and analyze the tests. Tools such as Maze, UserTesting, Lookback, and Firebase Analytics were considered because they provide automated usability reports and detailed analytics about user behavior, including mis-clicks, heatmaps, task completion time, and engagement metrics.

### Selected Tools

**Maze**  
[Maze](https://t.maze.co/508773770?guerilla=true) was used as the primary usability testing tool. It allowed the team to create structured usability tests using interactive prototypes and automatically collect quantitative metrics such as task success rate, mis-clicks, heatmaps, and time on task.

**Figma (Prototype Mode)**  
Figma was used to design high-fidelity mockups of the application. Its prototype functionality was used to simulate user flows, which were then integrated into Maze for usability testing.

**Interviews**  
Post-test interviews were conducted with participants after completing the usability tasks. These interviews were used to gather qualitative feedback about user experience, including perceived difficulties, confusion points, and overall satisfaction with the interface.

### Justification

Maze was chosen because it provides automated usability testing capabilities while remaining accessible for academic use. By combining Maze with Figma prototypes, the team simulated realistic user interactions without developing a fully functional application.

Interviews complemented the quantitative data collected by Maze by providing deeper insights into user behavior, reasoning, and perceptions. This allowed the team to better understand the causes behind errors, mis-clicks, and delays observed during testing, leading to more informed design improvements.

---

## 6.5.3 User group characteristics/Load characteristics

The usability testing involved participants who closely represent the intended users of the application.

### Target Users

The application is designed for Concordia University students who need to navigate campus buildings and transportation services.

Typical characteristics of the target users include:

- Age range between 18 and 35  
- Smartphone users  
- Students from both SGW and Loyola campuses  
- Individuals with different levels of technical experience  

### Test Group

The usability test included 12 participants.

Participants included:

- Undergraduate and graduate students  
- Students from different academic programs such as Engineering, Business, Arts, and Computer Science  
- Individuals with varying levels of technical expertise (high, medium, and low)  
- Both new and experienced Concordia students  

### Justification

These participants represent the primary audience of the application. Since Concordia students are the intended users, selecting participants from this group ensured that the testing environment reflected realistic usage scenarios.

---

## 6.5.4 Test results

The usability testing sessions were conducted using Maze with interactive prototypes created in Figma. Participants completed predefined tasks directly within the Maze platform.

The following tasks were used during testing:

1. Open the menu and select outdoor mapping → Starting from Hall Building, go to Vanier Library → Start navigation → End route → Change campuses → Enable satellite view  
2. Go from room H-865 to H-849 in the Hall Building  
3. Find the 5 nearest coffee shops  
4. Connect to a calendar  

During these tasks, the following metrics were collected by Maze:

- Task completion success  
- Time required to complete each task  
- Navigation paths and depth  
- Mis-clicks and error rates  
- Heatmaps showing user interaction patterns  

**Results Summary:**

- All 12 users successfully completed all tasks (≈100% completion rate)  
- Most users completed tasks without errors, with occasional 1–2 mis-clicks  
- The majority of mis-clicks occurred when opening the sliding menu  
- Tasks involving building selection took slightly longer than others  
- Heatmaps showed repeated interaction attempts on the menu area, indicating discoverability issues  

Post-test interviews indicated strong overall usability and a positive user experience.

<img width="1758" height="762" alt="image" src="https://github.com/user-attachments/assets/8c9b9a43-a683-4dc8-a11a-37f5080eb36a" />
<img width="1760" height="805" alt="image" src="https://github.com/user-attachments/assets/d270933f-9e7a-4ab0-895c-d04093958cfe" />


---

## 6.5.5 Analysis and actions

After analyzing the collected data from Maze and interview responses, several usability issues and improvement opportunities were identified.

The analysis highlighted:

- Minor but consistent mis-clicks caused by the sliding menu interaction  
- Slightly increased task time when searching or selecting buildings  
- Occasional hesitation when locating key features  

Based on this analysis, the following UI improvements were implemented:

- **Menu redesign:** The sliding menu was replaced with a clearly visible [button](https://github.com/yassineAbdellatif/Git-happens/issues/132)  , significantly reducing mis-click rates and improving accessibility  
- **Improved building search:** A smarter search system was introduced, including auto-suggestions, partial name matching, recent searches, and prioritization of frequently selected buildings, reducing the time required to find locations  
- **Enhanced visual hierarchy:** Important actions such as navigation start and campus switching were made more prominent through clearer icons and labels  
- **Reduced interaction steps:** Some flows were simplified to minimize navigation depth  

After implementing these improvements, internal testing showed a noticeable reduction in mis-clicks and faster task completion times, particularly for menu interactions and building selection.
