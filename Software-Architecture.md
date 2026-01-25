Diagrams: Include Domain Model and Component Diagram

Library Analysis: Document external libraries (like the Google Calendar API or Google Maps API) and justify them by analyzing pros and cons.

Design Patterns: Document the patterns used (e.g., Singleton, Observer) and how they evolved.

# Diagrams

## Basic Domain Model

Link to mermaid live editor: [Mermaid Live Editor](https://mermaid.ai/play?utm_medium=toggle&utm_source=mermaid_live_editor#pako:eNqNVctu2zAQ_BVCQIA-kEN7FIwAjt0UBtJEiNubLzS1lghQJEsu3bhp_r2rh2VKkZPoIAjc5exwdpZ6SoTJIUkTobj3S8kLx6uNZvQ0K-yXB8ee2pX6-bxGJ3XBAq2vltH6whiXS80RPBPBOdCYGS9RGh1lzYUA7-VWKomHzJmdVMCsgx3QBgpFqcHmBHZrBK8xPnxsQ88bPaa3FiXkgXAmaHoTnIBo_VZ6ZMEKU1H4255YxjULwDt4xEWN_UblBa9s8FM1RRMZiDOI3PEqZoSmKBS0cGdqXQep8hpgotq2iw3qZUYdCqOZL7mNa10bo4BrJv2xESoO-9L8WemdyYwN9gyXG0WNHhCRGpmCPaiX5HZ1cqa4XlW8gEm8o8wx5Gw233p0XODV1UtQPdRvYLzT97tOPeKy0jkBTDE61nbGVFOdxYOdhrwPWGNm96tpqyAUxh2iCEnGkTlioItJxAcTcNLrJBg14QfN89jvlmO5hqIauX3b6ZJLz9uJvHESdK4Og5HQQGxgKR2IWpZzJl2XAVHBGtxeiiHBJe3_KStgmoZrCZY7DC5mGankOxg0dlTm4oI9gGpa40tpu5M0F9Qm-bJJ2OVl9zG4FVJWcU3uG-Z_ivO7WU4ZPFpl3Guprfopc_A7gD_K2b47mIhMvbUf3pTsqZFL7V9Lj6RImaeL1ASdD8r0gKOd7WSmrORderswyhp5fEyql7rP-N4YQMm__HSX98HZPwIeQk5lnA41FT0eKGbQ6jwSP2LtkUzk5_i-bDJ1n3vqbW-RtyQa_5_6zn2N640GoFFW08xAfn1Inv8D8TBIiw)

![Mermaid Chart - Create complex, visual diagrams with text -2026-01-24-214653](https://github.com/user-attachments/assets/807cb54a-6a4e-49f6-8365-0db158242032)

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