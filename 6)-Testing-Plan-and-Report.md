### US-1.1: [Dual Campus Map Visualization](https://github.com/yassineAbdellatif/Git-happens/issues/2)

### US-1.2: [Campus Building Overlays](https://github.com/yassineAbdellatif/Git-happens/issues/3)

### US-1.3: [Campus Toggle Switch](https://github.com/yassineAbdellatif/Git-happens/issues/4)
![campus_toggle](https://github.com/user-attachments/assets/2478fb63-95cb-4542-8c23-4aa79343ae78)

### US-1.4: [Live location $ Geofencing](https://github.com/yassineAbdellatif/Git-happens/issues/5)

### US-1.5: [Building Details Modal](https://github.com/yassineAbdellatif/Git-happens/issues/6)
![directions](https://github.com/user-attachments/assets/f2ef84e6-6751-464e-8bbe-091a484c90c2)

## 1. Testing Scope

### Included
- Backend unit tests
- Frontend utility unit tests
- Integration tests (API and full-stack)
- End-to-end (E2E) tests using Maestro
- Service layer logic (Google Maps API interaction)
- Controller layer request handling
- Frontend utility logic (polyline decoding, geofencing, campus data)
- Configuration and environment variable handling
- Frontend → Backend communication validation
- External dependencies mocked using Jest

### Excluded
- React Native UI component unit tests
- Map rendering validation (Google Maps / MapView)
- Real external API calls (Google Maps API)
- Third-party library internal logic (Expo, Google Maps SDK)

---

## 2. Testing Tools & Setup

- **Testing framework:** Jest  
- **Language:** TypeScript  
- **E2E framework:** Maestro  
- **HTTP client mocking:** Axios (Jest manual mock)  
- **Mobile platform:** Android Emulator (Expo Go)  

**Test execution commands:**

```bash
npm test                    # Unit tests
npm run test:integration    # Integration tests
npm run test:all            # Full test suite

npm run maestro:test        # E2E tests (must have emulator running)

```

---

## 3. Mocking Strategy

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

## 4. Unit Tests Description

### 4.1 Map Service – `getDirections`

The service layer is tested to validate the construction of Google Maps API requests and response handling.

**Tested behaviors:**
- Correct URL generation for different transportation modes
- Special handling of `SHUTTLE` mode (mapped to `transit`)
- Automatic lowercase conversion for other modes
- Correct return of Axios response data
- Proper propagation of Axios errors

---

### 4.2 Map Controller – `getRoute`

The controller layer is tested to verify correct interaction with the service layer and proper HTTP responses.

**Tested behaviors:**
- Successful response with valid query parameters
- Correct invocation of the service layer
- HTTP 500 response when the service throws an error
- Graceful handling of missing query parameters

---

### 4.3 Configuration – `config`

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

## 5. Test Results

- **Unit Tests:** 32 tests passing  
- **Integration Tests:** 15 tests passing  
- **E2E Tests:** 4 user flows passing  
- No failing tests  
- Test coverage spans backend logic, frontend utilities, and full-stack flows

---

## 6. Limitations & Future Work

- Add unit tests for React Native UI components
- Introduce visual regression testing for map rendering
- Expand E2E test coverage for edge-case user flows
- Improve testID support by migrating from Expo Go to a development client
- Enforce coverage thresholds in the CI/CD pipeline

## 7. Expanded results

### Unit Testing Coverage

| File                     | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
|--------------------------|---------|----------|---------|---------|------------------|
| All files                | 90      | 80       | 66.66   | 90.19   |                  |
| backend/src/config       | 100     | 100      | 100     | 100     |                  |
| └─ config.ts             | 100     | 100      | 100     | 100     |                  |
| backend/src/controllers  | 100     | 100      | 100     | 100     |                  |
| └─ mapController.ts      | 100     | 100      | 100     | 100     |                  |
| backend/src/routes       | 100     | 100      | 100     | 100     |                  |
| └─ mapRoutes.ts          | 100     | 100      | 100     | 100     |                  |
| backend/src/services     | 40      | 0        | 0       | 37.5    |                  |
| └─ mapService.ts         | 40      | 0        | 0       | 37.5    | 7-14             |
| frontend/src/constants   | 100     | 100      | 100     | 100     |                  |
| └─ buildings.ts          | 100     | 100      | 100     | 100     |                  |
| frontend/src/utils       | 100     | 100      | 100     | 100     |                  |
| ├─ geofencing.ts         | 100     | 100      | 100     | 100     |                  |
| └─ polylineDecoder.ts    | 100     | 100      | 100     | 100     |                  |

### Integration Testing Coverage

| File               | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
|-------------------|---------|----------|---------|---------|------------------|
| All files          | 79.31   | 33.33    | 50      | 80      |                  |
| config             | 100     | 50       | 100     | 100     |                  |
| └─ config.ts       | 100     | 50       | 100     | 100     | 5-10             |
| controllers        | 100     | 100      | 100     | 100     |                  |
| └─ mapController.ts| 100     | 100      | 100     | 100     |                  |
| routes             | 100     | 100      | 100     | 100     |                  |
| └─ mapRoutes.ts    | 100     | 100      | 100     | 100     |                  |
| services           | 40      | 0        | 0       | 37.5    |                  |
| └─ mapService.ts   | 40      | 0        | 0       | 37.5    | 7-14             |

