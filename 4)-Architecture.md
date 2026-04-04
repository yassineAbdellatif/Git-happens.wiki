# 4.1 Overview of the Architecture
The Campus Navigation System follows a layered architecture composed of three main layers: the presentation layer, the business logic layer, and the data/integration layer. This structure separates user interaction, navigation decision-making, and data access responsibilities, improving maintainability and extensibility.

The presentation layer consists of the mobile user interface responsible for displaying maps, requesting routes, and managing accessibility preferences. It does not perform navigation computations and delegates all processing to the logic layer.

The business logic layer implements the core navigation behavior of the system. It computes routes by combining user location, accessibility constraints, campus spatial information, and available transportation modes, and determines how indoor paths, outdoor navigation, and shuttle transportation are merged into a single route. Isolating system rules from the interface allows routing algorithms to evolve independently from the user interface.

The data and integration layer provides persistent storage and external information sources. Firestore stores campus structures and real-time updates, while external mapping and transit services supply routing and scheduling data. This layer encapsulates third-party dependencies and prevents them from affecting higher-level components.

A layered architecture was selected because the system integrates multiple independent concerns: user interaction, navigation computation, and real-time external data. Separating these responsibilities reduces coupling and enables new transportation providers or navigation features to be added without modifying the user interface or core logic.

# 4.2 Domain Model

<img width="558" height="900" alt="SOEN 390 Domain Model" src="https://github.com/user-attachments/assets/c28ae3fb-e654-4272-b725-5b20d5494eea" />


# 4.3 Component Diagram

<img width="773" height="575" alt="Campus Navigation System" src="https://github.com/user-attachments/assets/59b25094-12b4-4a4d-8742-840477384ca4" />

# 4.4 ER Diagram
N/A

# 4.5 Class Diagram

<img width="670" height="752" alt="Screenshot 2026-02-01 at 6 10 11 PM" src="https://github.com/user-attachments/assets/70152793-7395-4795-9d7e-ae6704ce6bf6" />

# 4.6.1 Design Patterns
## 4.6.1 Design Patterns

### MVC Pattern
* **What:** We have model, view, and controller classes
* **Where:** `mapService.ts`, `mapController.ts`, `mapRoutes.ts` for outdoor routing; extended with `getNearbyPlaces` controller for places discovery
* **Why:** 
  * Separation of concerns makes testing and expansion much easier
  * Testing can be done independently on `mapService.getDirections()`
  * Easy to swap API providers (Google Maps → Mapbox, Google Places → other providers)
* **Extension:**
  * Making modifications is much easier. If we need to switch from Google Maps to Mapbox, all we need to modify is `mapService.ts`
  * Nearby places logic is isolated in dedicated controller/service for easy updates

### Service Layer Pattern
* **What:** Abstraction layer between UI and backend APIs, plus internal service abstractions
* **Where:** 
  * Frontend: `mapApiService.ts` (routes, directions, places)
  * Backend: `mapService.ts`, `placesService.ts` (outdoor/indoor navigation)
* **Why:** 
  * Used for testability, services can be mocked easily
  * UI components don't know about API details (routes, authentication, response formats)
  * Timeouts, retries and error messages are centralized in one place
  * Enables API endpoint changes without touching UI code
* **Extension:**
  * Google Auth Integration: `authService.ts` handles Google OAuth token refresh and caching
  * Indoor Maps: `floorPlanService.ts` manages floor plan registry and graph data normalization
  * Places Service: `placesService.ts` abstracts location-based discovery with configurable radius/limits

### Facade Pattern
* **What:** Simplified interface to complex third-party APIs
* **Where:** `getNearbyPlaces` endpoint provides clean abstraction over Google Places Nearby Search API
* **Why:**
  * Hides API complexity from consumers (parameter validation, response normalization)
  * Easy to add caching, rate limiting, or fallback strategies
  * If Google Places changes, only this facade needs updates
* **Extension:**
  * Can add venue rating filters, accessible place indicators
  * Future: hybrid facade combining multiple provider APIs

### Adapter Pattern
* **What:** Transforming third-party API responses into standardized internal format
* **Where:** 
  * `processedRoute` object from Google Maps response
  * `ParsedLocation` adapter for calendar location strings
  * Floor plan node/edge structures for consistent internal representation
* **Why:** 
  * Different providers have different features; adapter fills the gaps
  * If Google Maps API changes, only the adapter breaks, not the entire app
  * Components expect the same properties regardless of source
* **Extension:**
  * By using this pattern, if we later add hybrid navigation, we can create `HybridRouteAdapter` that stitches Google's outdoor polylines and our local indoor coordinates
  * Place data normalization adapter handles varied Google Places response formats

### Custom Hooks Pattern
* **What:** Reusable logic that can utilize built-in hooks
* **Where:** 
  * `useMapLogic.ts` - encapsulates shuttle routing logic
  * `useIndoorNavigation.ts` - manages indoor floor plan state and navigation
* **Why:** 
  * Reusability: multiple components can use same hook (list view, map view, AR view)
  * Testability: hooks are pure logic that's easy to test
  * Open/closed principle: easy to add new features without modifying existing hooks
* **Extension:**
  * `useIndoorNavigation` encapsulates floor selection, room search, and pathfinding state
  * Can add `useNearbyPlaces` hook for place discovery and filtering
  * `useAccessibility` hook for accessible route/place filtering

### Module Pattern
* **What:** Encapsulating related functionality into dedicated modules
* **Where:** 
  * Style modules: `NextClassCard/styles/`, `IndoorMapScreen/styles/`
  * Service modules: isolated business logic by concern
* **Why:** 
  * Improves file organization and reusability
  * Makes styles reusable across components
  * Reduces component file complexity
* **Extension:**
  * Continue extracting styles into modules by feature
  * Create utility modules for common algorithms (pathfinding, distance calculation)

### Graph Data Structure Pattern
* **What:** Node-edge graph representation for indoor navigation
* **Where:** Floor plan JSON files (cc1.json, hall.json) with nodes (rooms, doorways, stairs, etc.) and weighted edges
* **Why:**
  * Enables A* pathfinding for optimal indoor routes
  * Flexible: supports different node types (accessible washrooms, elevators, etc.)
  * Scalable: easy to add new buildings by following the same structure
* **Extension:**
  * Add temporal data (opening hours for doors/areas)
  * Add cost functions (prefer accessible routes, avoid stairs if needed)
  * Multi-floor pathfinding with elevator/stair connections

### E2E Testing with Environment Configuration
* **What:** Maestro automation framework for testing critical user journeys
* **Where:** `.maestro/` test flows + `EXPO_PUBLIC_E2E_BYPASS_AUTH` environment variable
* **Why:**
  * Validates full user workflows without manual testing
  * Auth bypass allows testing app features without UI-based sign-in delays
  * Secure: bypass only active in E2E test mode, not production
* **Extension:**
  * Add test flows for error scenarios (no network, invalid searches)
  * Performance testing with network throttling
  * Accessibility testing for navigation flows

# 4.6.2 Design Patterns over time in the project
| Design Pattern | Description (Modification/Addition) | Sprint | Commit Link |
|---|---|---|---|
| **MVC Pattern** | Enhanced Express backend server initialization with proper routing structure (mapRoutes.ts mounted on /api) and health endpoint, improving separation between routes, controllers, and services | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/e6015bce84134ce1ef1497a257042db12cceea83 |
| **MVC Pattern** | Added comprehensive backend route tests (mapRoutes.test.ts) validating Express Router configuration and HTTP method verification, enabling independent testing of controller layer | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/41c57e1fd8494ba2473c92cb70785478bfcbfc7b |
| **Service Layer Pattern** | Implemented `mapApiService.ts` as frontend abstraction layer with centralized axios configuration, timeout handling (10s), and error logging for all backend API communication | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/e6015bce84134ce1ef1497a257042db12cceea83 |
| **Service Layer Pattern** | Enhanced service layer with environment-based configuration by removing hardcoded branch names from SonarCloud config, enabling flexible deployment across environments | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/7f0bd804ee12868f199b60e0475761a4e2bc8bce |
| **Service Layer Pattern** | Enabled SonarCloud and Codecov PR comments infrastructure, extending service layer integration capabilities for CI/CD pipeline monitoring | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/e2b9d486b41cfe9fff76ecdacea9c0805656b127 |
| **Service Layer Pattern** | Added comprehensive API service tests (mapApiService.test.ts) with axios mocking, validating error handling, timeout configuration, and request parameter construction | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/41c57e1fd8494ba2473c92cb70785478bfcbfc7b |
| **Adapter Pattern** | Implemented `locationParser.ts` as adapter that transforms raw calendar location strings (from Google Calendar API) into standardized internal `ParsedLocation` format with building ID and room number | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/828e6eb9e2bcb2a072ea22681f9479642abdc24b |
| **Adapter Pattern** | Extended adapter pattern with comprehensive location parsing tests (locationParser.test.ts) supporting multiple input formats (building IDs, full names, embedded locations) and transforming them to consistent internal format | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/828e6eb9e2bcb2a072ea22681f9479642abdc24b |
| **Custom Hooks Pattern** | Refactored `useMapLogic.ts` hook to encapsulate shuttle routing logic using `buildShuttleRoute()` with strategy-based segment composition (WALKING/SHUTTLE modes) | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0 |
| **Custom Hooks Pattern** | Extended Custom Hooks Pattern with comprehensive shuttle logic tests (shuttleLogic.test.ts) validating reusable hook logic for campus detection, schedule calculations, and next shuttle info retrieval | Sprint 1 | https://github.com/yassineAbdellatif/Git-happens/commit/41c57e1fd8494ba2473c92cb70785478bfcbfc7b |
| **Service Layer Pattern + Error Handling** | Enhanced error handling strategy in calendar service using `Promise.allSettled` pattern to gracefully handle rejected calendar fetches with proper error logging instead of failing the entire operation | Sprint 2 | https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0 |
| **Service Layer Pattern + Strategy Pattern** | Refactored NextClassCard component status checking to use `supportedKinds` array strategy instead of multiple !== conditionals, moving status logic into data-driven approach within the service layer abstraction | Sprint 2 | https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0 |
| **Custom Hooks Pattern + Service Layer** | Reorganized component styles into dedicated folder structure (NextClassCard/styles/), improving separation of concerns and allowing styles to be reusable across hook-based components | Sprint 2 | https://github.com/yassineAbdellatif/Git-happens/commit/25be65b74177c1edf21bff319a2e91026e669dc0 |
| **Template Method Pattern** | Implemented the generic `handleSearch` function as a shared template for the search logic, that is used by the specific handlers `handleStartSearch` and `handleDestinationSearch` with their own arguments | Sprint 2 | https://github.com/yassineAbdellatif/Git-happens/pull/236/changes/a3921e1870c944439995a02fa84da39b0b483ac3 |
| **Composite Pattern** | Extracted the duplicated search results rendering block into a separate `SearchResults` React functional component with a clean props interface | Sprint 2 | https://github.com/yassineAbdellatif/Git-happens/commit/1830b196584a76faa6ce0dfb2816ef467b38d793 |
| **Module Pattern** | The StyleSheet part was moved out of the `IndoorMapScreen.tsx` component file into a dedicated `styles/IndoorMapScreenStyle.ts` module | Sprint 2 | https://github.com/yassineAbdellatif/Git-happens/commit/c12ea321632d909117514ddd66849e41f680a985 |
| **Strategy Pattern** | The `heuristic()` function encapsulates the distance estimation strategy used by A* (and could be swapped for weighted Euclidean later). The pathfinding engine `findPath()` delegates the cost estimation to this separate, swappable function rather than hardcoding the logic inline | Sprint 2 | https://github.com/yassineAbdellatif/Git-happens/commit/3c4334189bbdcd2a23a2d3c2ab0205431b0bdad7 |
| **Custom Hook Pattern** | Expanded the `useIndoorNavigation` React hook to encapsulate reusable states (`startResults`, `selectedStartNode`, etc.) and functions (`filterNodes`, `selectStartNode`, etc), separating their logic from the UI rendering | Sprint 2 | https://github.com/yassineAbdellatif/Git-happens/commit/bc96704bafef19e845d4a7183bfab0e678f873f7 |
| **Facade Pattern** | Implemented `getNearbyPlaces` controller and service methods providing a simplified interface to the Google Places Nearby Search API, abstracting the complexity of location-based place discovery | Sprint 3 | https://github.com/yassineAbdellatif/Git-happens/commits/release_three |
| **Data Validation & Transformation** | Added comprehensive nearby places API integration with parameter validation (location, type, radius, maxResults) and response data normalization returning structured place objects with ratings and accessibility info | Sprint 3 | https://github.com/yassineAbdellatif/Git-happens/commits/release_three |
| **Floor Plan Graph Data Structure** | Implemented node-edge based graph representation for indoor navigation (CC and Hall buildings) with support for different node types (rooms, doorways, washrooms, elevators, stairs, hallway waypoints) and weighted edges for pathfinding | Sprint 3 | https://github.com/yassineAbdellatif/Git-happens/commits/release_three |
| **E2E Testing Framework** | Added Maestro automation test flows for critical user journeys including authentication, building search, indoor navigation, campus toggle, calendar integration, and nearby POI discovery | Sprint 3 | https://github.com/yassineAbdellatif/Git-happens/commits/release_three |
| **Environment Configuration Pattern** | Integrated E2E test bypass flag (EXPO_PUBLIC_E2E_BYPASS_AUTH) to skip authentication during automated testing while maintaining security in production | Sprint 3 | https://github.com/yassineAbdellatif/Git-happens/commits/release_three |

# 4.7 External Libraries

The selection of external libraries and frameworks was driven by the project’s core requirements: **real-time campus navigation**, **cross-platform accessibility**, and **rapid development within a 2-week sprint cycle**.  
Below is an analysis of the libraries considered, their trade-offs, and the rationale behind our final choices.

---

## Mapping & Location Services

We required a solution that supports both **outdoor navigation** (campus-to-campus) and **indoor positioning** (room-to-room).

| Library | Pros | Cons |
|------|------|------|
| **Google Maps SDK** | Industry standard for outdoor routing; high accuracy; extensive Montreal transit data | Lacks native support for indoor floor plans or Concordia-specific shuttle schedules |
| **Mappedin SDK** | Purpose-built for indoor navigation; supports multi-floor routing and accessibility paths | Limited flexibility for outdoor routing; requires a paid tier for advanced customization |
| **Mapbox** | Highly customizable map styles; offline map support | Routing engine is less reliable for Montreal public transit compared to Google |

### Decision: Hybrid Approach (Google Maps + Mappedin)

We will use **Google Maps** for outdoor navigation between the **SGW** and **Loyola** campuses, and **Mappedin** for all indoor navigation requirements.

---

## Backend & Data Persistence

The backend must handle **semi-structured campus data** (points of interest, building hours) and **real-time updates** for the shuttle bus location.

| Technology | Pros | Cons |
|---------|------|------|
| **Firestore (NoSQL)** | Real-time synchronization; serverless (low maintenance); document-based model fits building hierarchies | 1 MiB document size limit; complex relational queries are difficult |
| **PostgreSQL (SQL)** | Strong data integrity; excellent for complex relational data and historical logging | Higher setup overhead; lacks native real-time push updates |
| **AWS DynamoDB** | High performance at scale; integrates with AWS ecosystem | Steeper learning curve for configuration and IAM permissions |

### Decision: Firestore (Firebase)

Firestore was selected due to its **real-time listeners**, which are essential for the *Live Shuttle* feature.  
Its document-collection model also maps naturally to the **building → floor → room** hierarchy used across the campus.

---

## Authentication

Secure user access is required for **personalized schedules**.

| Library | Pros | Cons |
|-------|------|------|
| **Firebase Auth** | Quick to implement; automatic password hashing and token management | Limited control over underlying authentication logic |
| **Auth0** | Highly extensible; professional-grade security and analytics | Overkill for a student project; limited free-tier active users |
| **AWS Cognito** | Highly scalable; native AWS integration | Time-consuming configuration; error-prone for beginners |

### Decision: Firebase Authentication

Firebase Authentication provides the **fastest path to a secure MVP**, allowing the team to focus on core features such as the **Campus Guide** rather than building authentication logic from scratch.

---

## External APIs

| API | Purpose | Rationale |
|---|---|---|
| **Google Calendar API** | Schedule Integration | Selected over Concordia’s Open Data API due to superior documentation and support for full CRUD operations on user calendars |
| **Concordia Open Data API** | Static Campus Information | Used as a supplementary data source for building codes and official campus coordinates |
