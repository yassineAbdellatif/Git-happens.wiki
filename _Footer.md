## 1. Testing Scope

### Included
- Backend unit tests only
- Service layer logic (Google Maps API interaction)
- Controller layer request handling
- Configuration and environment variable handling
- External dependencies mocked using Jest

### Excluded
- Frontend unit tests (not implemented yet)
- Integration and end-to-end tests
- Real external API calls

---

## 2. Testing Tools & Setup

- **Testing framework:** Jest  
- **Language:** TypeScript  
- **HTTP client mocking:** Axios (Jest manual mock)  
- **Test execution command:**

```bash
npm test
```

## 3. Mocking Strategy

- **Axios** is fully mocked using Jest to:
  - Prevent real calls to the Google Maps API
  - Simulate successful API responses and network failures
- **Configuration values** are mocked to:
  - Avoid exposing real API keys
  - Ensure deterministic and repeatable test execution

This strategy isolates backend logic from external dependencies and improves test reliability.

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

## 5. Test Results

- All backend unit tests pass successfully
- No failing tests
- Test coverage is currently limited to backend logic only

---

## 6. Limitations & Future Work

- Add unit tests for React Native frontend components
- Introduce integration tests between controllers and services
- Add automated code coverage reporting
- Expand test cases for invalid and edge-case inputs

