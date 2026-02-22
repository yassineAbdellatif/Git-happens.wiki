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

# 4.6 Design Patterns
## MVC Pattern
* **What:** We have model, view, and controller classes
* **Where:** `mapService.ts`, `mapController.ts`, `mapRoutes.ts`.
* **Why:** 
> * Separation of concerns makes testing and expansion much easier
> * Testing can be done independently on `mapService.getDirections()`
* **Extension:**
> * Making modifications is much easier as well. If we need to switch from Google Maps to Mapbox, all we need to modify is `mapService.ts`

## Service Layer Pattern
* **What:** Abstraction layer between UI and backend APIs.
* **Where:** `mapApiService.ts` (frontend) and `mapService.ts` (backend) are our service layers so far.
* **Why:** 
> *  Used for testability, services can be mocked easily.
> * UI components don't know about API details (routes, authentication, response formats), which keeps separation of concerns.
> * Timeouts, retries and error messages are centralized in one place.
> * This patterns allows to change backend endpoints without touching UI code.
* **Extension:**
> * Google Auth Integration: possibility to add `authService.ts` that handles Google OAuth token refresh and caching so UI never touches auth logic.
> * Mappedin Indoor Maps: possibility to create `indoorMapService.ts` that abstracts Mappedin API calls so there is a seamless swap from outdoor to indoor mapping.
> * Multi-Provider Support: switch between Google Maps <-> Mappedin without UI knowing.

## Adapter Pattern
* **What:** Transorming third-party API responses into standardized internal format.
* **Where:** `processedRoute` object from Google Maps response.
* **Why:** 
> *  Different providers (Google Maps, Mappedin) have different features and adapter fills the gaps.
> * If Google Maps API changes, only the adapter breaks, not the entire app.
> * Components expect the same properties regardless of the source (`polyline, steps, distance, duration`) which makes up a consistent interface.
* **Extension:**
> * With adapter, adding Mappedin only requires creating `indoorMapAdapter.ts` and updating route selection logic to choose adapter based on destination. We won't need component changes.

## Custom Hooks Pattern
* **What:** creating reusable logic that can utilize built-in hooks.
* **Where:** `useMapLogic.ts`, which encapsulates all map-related state and logic.
* **Why:** 
> *  Reusability: multiple components can use same hook (list view, map view, AR view).
> * Testability: `useMapLogic` is pure logic that's easy to test.
> * It's easy to add indoor map logic without touching existing code.
* **Extension:**
> * We can add useIndoorMap and useAuth for future implementation without modifying the already existing code for outdoor directions, which follows the open/closed principle.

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
