# 4.1 Overview of the Architecture
The Campus Navigation System follows a layered architecture composed of three main layers: the presentation layer, the business logic layer, and the data/integration layer. This structure separates user interaction, navigation decision-making, and data access responsibilities, improving maintainability and extensibility.  
The presentation layer contains the mobile user interface, which allows users to view maps, request routes, and manage accessibility preferences. The interface does not perform navigation computations and instead forwards requests to the underlying logic layer.  
The business logic layer implements the core functionality of the system. It generates routes by combining user location, accessibility constraints, campus spatial information, and available transportation modes. This layer determines how indoor paths, outdoor navigation, and shuttle transportation are merged into a single route. By isolating system rules from the interface and external data sources, routing algorithms can evolve without affecting other parts of the application.  
The data and integration layer provides persistent storage and external information. Firestore stores campus structures and real-time updates, while external mapping and transit services supply specialized routing and scheduling data. This layer abstracts third-party dependencies from the rest of the system.  
A layered architecture was chosen because the system integrates multiple independent concerns: user interaction, navigation computation, and real-time external data. Separating these responsibilities reduces coupling and allows new transportation providers or navigation features to be added without modifying the user interface or core logic.

# 4.2 Domain Model

<img width="558" height="900" alt="SOEN 390 Domain Model" src="https://github.com/user-attachments/assets/c28ae3fb-e654-4272-b725-5b20d5494eea" />


# 4.3 Component Diagram

<img width="773" height="575" alt="Campus Navigation System" src="https://github.com/user-attachments/assets/59b25094-12b4-4a4d-8742-840477384ca4" />

# 4.4 ER Diagram
N/A

# 4.5 Class Diagram

<img width="670" height="752" alt="Screenshot 2026-02-01 at 6 10 11 PM" src="https://github.com/user-attachments/assets/70152793-7395-4795-9d7e-ae6704ce6bf6" />

# 4.6 Design Patterns
will add in sprint 3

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
