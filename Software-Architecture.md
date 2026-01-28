Diagrams: Include Domain Model and Component Diagram

Library Analysis: Document external libraries (like the Google Calendar API or Google Maps API) and justify them by analyzing pros and cons.

Design Patterns: Document the patterns used (e.g., Singleton, Observer) and how they evolved.

# Diagrams

## Basic Domain Model

<img width="558" height="900" alt="SOEN 390 Domain Model" src="https://github.com/user-attachments/assets/c28ae3fb-e654-4272-b725-5b20d5494eea" />


## Component Diagram

<img width="773" height="575" alt="Campus Navigation System" src="https://github.com/user-attachments/assets/59b25094-12b4-4a4d-8742-840477384ca4" />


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