(to do: Design Patterns: Document the patterns used (e.g., Singleton, Observer) and how they evolved.)

# Diagrams

## Basic Domain Model

<img width="558" height="900" alt="SOEN 390 Domain Model" src="https://github.com/user-attachments/assets/c28ae3fb-e654-4272-b725-5b20d5494eea" />


## Component Diagram

<img width="773" height="575" alt="Campus Navigation System" src="https://github.com/user-attachments/assets/59b25094-12b4-4a4d-8742-840477384ca4" />

## Class Diagram

<img width="670" height="752" alt="Screenshot 2026-02-01 at 6 10 11 PM" src="https://github.com/user-attachments/assets/70152793-7395-4795-9d7e-ae6704ce6bf6" />


# External Libraries Analysis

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
