(to do: Design Patterns: Document the patterns used (e.g., Singleton, Observer) and how they evolved.)

# Diagrams

## Basic Domain Model

<img width="558" height="900" alt="SOEN 390 Domain Model" src="https://github.com/user-attachments/assets/c28ae3fb-e654-4272-b725-5b20d5494eea" />


## Component Diagram

<img width="773" height="575" alt="Campus Navigation System" src="https://github.com/user-attachments/assets/59b25094-12b4-4a4d-8742-840477384ca4" />

## Class Diagram

<img width="670" height="752" alt="Screenshot 2026-02-01 at 6 10 11 PM" src="https://github.com/user-attachments/assets/70152793-7395-4795-9d7e-ae6704ce6bf6" />


# Libraries (Pros and Cons) (compare with others and explain choices for the project)

## Firebase Authentication
Pros 

1. Very easy and fast to implement: 
With Firebase authentication, very minimal backend code is needed to implement user authentication. Firebase Authentication provides backend services, easy-to-use SDKs, and ready-made UI libraries to authenticate users. 

2. Security: 
Handles password hashing, token management, and session security.

3. Multiple sign-in methods: 
Firebase authentication allows user authentication through various providers, such as email, Apple, Google, GitHub, and more.

4. Scaling: 
Works well for both large and small apps. 

5. Easy Integration: 
Works very smoothly with Firestore, Realtime DB, and other Firebase tools.

Cons

1. Limited Customization: 
Custom or very advanced authentication flows can be difficult to implement. 

2. Costs: 
If the application becomes very large, costs can increase if an upgrade is needed from the offered free tier plan. 

3. Less control over backend

4. No offline authentication for new logins 

## Mappedin
Pros

1. Built for indoor navigation:
Mappedin is specifically designed for indoor mapping, making it very suitable for building layouts such as a university campus.

2. Built-in indoor routing:
Directly provides shortest-path navigation, and accessibility-friendly paths.

3. Interactive maps:
Supports clickable rooms, and points of interest.

4. Cross-platform SDK support:
Integrates well with mobile applications and can be used alongside React Native.

Cons

1. Cost:
Using advanced Mappedin features may require purchasing a paid plan.

2. Limited customization of core algorithms:
Indoor routing and map behavior are controlled by the SDK, offering less flexibility for customizing navigation logic.

## Google Maps API
Pros

1. Industry Standard for Navigation
Provides high-quality, real-time data for estimated duration and distance to meet the outdoor directions feature requirements.

2. Easy React Native Integration
React Native maps is built to work natively with Google Maps on any platforms. (iOS and Android)

Cons

1. Usage Costs and API limitations
Costs can increase from the free tier plan if there is a heavy usage on Directions and Places API. 

2. No Native Concordia Shuttle Bus Schedule
Google Maps API does not support Concordia's Shuttle Bus schedule. We will have to find a way to integrate Shuttle Bus schedules separately from the API.

## Firestore Cloud
Pros

1. Optimized for Campus Data
Firestore uses document-collection model. This is ideal for storing campus data by layer. For example, the "Buildings" collection can contain documents for each building. (Hall, JMSB, Loyola, etc.) Then the same collection may contain sub-collections for specific floor plans.

2. Real Time Synchronization
Firestore provides real-time listeners, which should facilitate the shuttle service integration.
For example, if the shuttle bus has a change in database, the UI on the student's phone will update without needing a refresh.

3. Easy Authentication
Firebase simplifies Authentication for connecting to Google Calendars.

Cons
1. Document Size
Each document (building's data) is limited to 1 MiB. (Approx. 1048 kb)
If the building data is highly detailed for every room and floor, this limit may be exceeded. However, for the scope of our project, we believe that this is not an issue.

2. Cost Model
Pricing is based on number of reads, writes, and deleted rather than total bandwidth.
Some features such as Getting Directions may fetch large list of buildings, which may become very expensive. Instead, we use a different approach by using Mappedin and Google Maps API.

## Firestore VS. Mappedin
Both Firestore and Mappedin allows us to store and manage Points of Interest.
- Mappedin allows us the manage location details directly within Mappedin's own dashboard.
- Firestore stores the same data in a document-collection format.

### Key Differences
1. Navigation
Mappedin automatically calculates the shortest path between POIs.
Firestore requires that pathfinding algorithms are manually implemented.

Thus, Mappedin will be optimal in navigation-related features. 

2. Dynamic Data Control
Mappedin handles static infos better. (e.g. Library hours)
Firestore is great at handling dynamic data. Making it easier to control variables such as shuttle bus.

### Hybrid Approach
We will use both platforms together to get the best of both.
Mappedin to store POIs and navigations between them.
Firestore to store complex and dynamic data.

## Firebase VS. Node.js + Express

### Tradeoffs
#### Firebase
Firebase offers a serverless backend, making the authentication easier and has a noSQL database.
This allows us for faster prototyping as well as easier Google Calendar Authentication.

However, for this simplicity, Firebase does not support all of complex API calls and others we will be implementing in our project.

#### Node.js + Express
This is where **Node.js + Express** shines.
Node.js + Express does not have any limits on logic. This allows for limitless execution time which is present in cloud functions.

Given that the team will be using Jest, Node.js + Express will be easier to test over BaaS.

### Hybrid Approach
We are considering on utilizing both Firebase and Node.js + Express.
Firebase for the simple setup and services they offer.
Node.js + Express for other backend functions that we will need to code ourselves.

# APIs

Concordia Open Data API vs Google Calendar API

We chose to go with the Google Calendar API because it is reliable, well-documented, and easy to integrate into applications. It allows developers to create, read, update, and delete calendar events programmatically, which is good for creating the features of our application.It works seamlessly across web, mobile, and desktop platforms.

# Rejected Alternatives
### Mapbox (vs Google Maps)
Reason for rejection: Google Maps provides more reliable routing and public transit support for our use case.

### AWS/SQL (vs Firebase)
Reason for rejection: Firebase allows faster development and simpler authentication.