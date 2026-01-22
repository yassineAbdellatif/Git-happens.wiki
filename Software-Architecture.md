Diagrams: Include Domain Model and Component Diagram

Library Analysis: Document external libraries (like the Google Calendar API or Google Maps API) and justify them by analyzing pros and cons.

Design Patterns: Document the patterns used (e.g., Singleton, Observer) and how they evolved.

#Diagrams

##Basic Domain Model

```mermaid
classDiagram
    class User {
        +String userID
        +Coordinates currentPosition
        +AccessibilityProfile preferences
        +updateLocation()
    }

    class UserSchedule {
        +String source
        +List upcomingEvents
        +getNextClassLocation()
    }

    class Campus {
        +String campusID
        +String campusName
        +toggleCampus()
    }

    class Building {
        +String buildingID
        +Polygon shape
        +Boolean isAccessible
        +showInfoPopup()
    }

    class Floor {
        +int level
        +String floorPlanImage
    }

    class Location {
        +String name
        +Coordinates coordinates
        +Boolean isAccessible
    }

    class IndoorLocation {
        +String roomID
        +String type
    }

    class OutdoorPOI {
        +String category
        +float rating
    }

    class Route {
        +String travelMode
        +List pathSegments
        +boolean disabilityFriendly
        +generateDirections()
    }

    class ShuttleService {
        +DateTime nextDeparture
        +getLiveStatus()
    }

    %% Relationships (multiplicity as labels)
    User -- UserSchedule : 1..1
    User -- Campus : explores
    User -- Route : requests

    Campus -- Building : 1..*
    Campus -- OutdoorPOI : 1..*

    Building -- Floor : 1..*
    Floor -- IndoorLocation : 1..*

    %% Inheritance
    Location <|-- IndoorLocation
    Location <|-- OutdoorPOI
    Location <|-- Building

    Route -- Location : startsAt
    Route -- Location : endsAt

    UserSchedule -- IndoorLocation : references
    Campus -- ShuttleService : 2..1

Link to mermaid live editor: [Mermaid Live Editor](https://mermaid.live/edit#pako:eNqNVW1P2zAQ_iuWJaS9FETLWkqEkKAdUyUGFd2-TP3iJtfEkmNnfmEU1v--y0tTJwRGPkSO7-65x3fPOc80VBHQgIaCGTPlLNYsXUqCT7FDfhrQ5LncyZ_PC6u5jInD_dnU258opSMumQVDQqc1SDtXhluupOd1GYZgDF9xwe1mrtWaCyCZhjVgAJo8V5dFCHajQpZjfPhYmrZL2aa3CBOIHOJ00DTK6RC8_RtuLHFZqFI0f31Aln7OGOwtPNpJjv2fzBOWZs505QwLS6M4DcstS31GVsWxgBLulVxXjosoB-jItqpsjXxzJTaxksQkLPNzXSklgEnCza4RwjebRP2ZybWaq8xlr3C5FtjoBhEuLRHwAOIluXXuPBdMzlIWQyfersw-5Pn55cpYzUJ7cfESVDbr1xDefv2uU7e4zGSEAF2Mdrm1UmlXZ-0m64a8czbHnN_NuqViIVZ641mwZMwSjQxk3Il4r5zt1DoWDJvwHee5rfeM2WQBcdpS-6qqS8QNKyfyWnOQkdg0RkICsoEp1xDmZXlNpIvEWStgAfqBh02CU4z_wVMgEodrChnT1mlozt0Nf4CFZbZjCA4OyD2Ioicm4Vl1hOJmWtL-kpLDw2rRuA4CkjKJsnvDvxrigMBjJpR-y7Use0A0_HZgdnUs3xWMF_EJF_XUBqhLaRmX5i13TykBMXiDKiejRpoasBVZjmRAEla5lxstr5a426TqUtce34rOC_7E9pd4bTz_i8BNyC6P_aG6rLsD-QzKOpeU6-J7rI1F9ZhL-z5vVHPtu-9tLZFWj1-UqP1jqjs38MNayi8qK3FYILra0B6NNY9oYLWDHk1Bpyz_pMV8LKlNAG8zGuAygjVzwi7pUm4xLGPyF942u0iUQ5zQYM2Ewa_y51j9r2sXPC3oCerG0mB0VkDQ4Jk-0qA_PDka9L8M-8ej8cnp2XG_Rzc0GI6OzsbD8ag_HHwZnPTH49G2R5-KpMdH49Ph9h8gH36H)


# Libraries (Pros and Cons)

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