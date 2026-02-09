# User Stories and Acceptance Criteria
Link to the user stories: https://github.com/yassineAbdellatif/Git-happens/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22user%20story%22

## EPIC 1: Explore the Campus Map
1. As a student, I want to view maps for both SGW and Loyola campuses, so that I can navigate both locations.
> Acceptance Criteria: The map view must include a clear distinction between the SGW and Loyola campus areas. The user must be able to pan and zoom across the combined map area.
2. As a user, I want campus buildings to be visually distinct from city buildings on the map, so that I can easily identify university property.
> Acceptance Criteria: Campus buildings must be represented with a distinct shape and color compared to non-campus buildings.
3. As a user, I want a toggle button, so that I can easily switch the map view focus between the SGW and Loyola campuses.
> Acceptance Criteria: A visible button or control must exist to switch the primary view focus. Clicking the control must immediately center the map on the selected campus.
4. As a user, I want the map to show my current location and highlight the building I am currently in, so that I know exactly where I am on campus.
> Acceptance Criteria: The app must use location services to display the user's current location with a marker. If the user is inside a campus building, that building's shape must be highlighted.
5. As a user, I want to see additional information for each building via a pop-up, so that I can learn about the building (e.g., name, services).
> Acceptance Criteria: Tapping/clicking a building on the map must display a non-obstructive pop-up box with building details.

## EPIC 2: Outdoor Directions
1. As a user, I want to select start and destination buildings by clicking on the map or typing their names, so that I can generate a route.
> Acceptance Criteria: Users must be able to input building names in a search bar to select start/destination. Users must be able to click on a building on the map to select it as start/destination.
2. As a user, I want to be able to set my current location as the start building, so that I can quickly generate directions from where I am.
> Acceptance Criteria: A "Use Current Location" button/option must be available for the start point selection. This must automatically populate the start point based on US-1.4.
3. As a user, I want the directions to be displayed on the map using a recognizable route line, so that I can follow the path.
> Acceptance Criteria: The route must be clearly drawn on the map using a distinct line colour/style. The route generation must use the Google Maps API.
4. As a user, I want to generate directions between SGW and Loyola campuses, so that I can plan travel across the city.
> Acceptance Criteria: The system must successfully calculate and display routes where the start is on one campus and the destination is on the other.
5. As a user, I want to select different transportation modes (Walk, Car, Public Transportation), so that I can choose the most convenient way to travel.
> Acceptance Criteria: A selection mechanism (e.g., radio buttons or a dropdown) must allow the user to choose between "Walk," "Car," and "Public Transportation." The route and estimated time must update based on the selection.
6. As a student, I want to see a route option that includes the Concordia Shuttle Service, so that I can rely on a free, time-aware, and location-aware transit option between campuses.
> Acceptance Criteria: The app must access real-time or scheduled shuttle information. The shuttle route must be offered as a transportation option and show the next expected departure/arrival time.

## EPIC 3: Directions to next class
1. As a student, I want to connect the app to my Google Calendar, so that the app can access my class schedule.
> Acceptance Criteria: A secure sign-in process must be implemented for Google Calendar API access. The app must successfully retrieve the user's list of calendars.
2. As a student, I want to select one or more calendars containing my courses, so that the app uses the correct schedule.
> Acceptance Criteria: A list of retrieved Google Calendars must be displayed, allowing the user to select which ones to include for class tracking.
3. As a student, I want the app to find the location of the classroom for my next (upcoming) calendar event, so that I don't have to manually search for it.
> Acceptance Criteria: The app must parse the event details (e.g., summary, location field) to identify the classroom number and building. It must identify the upcoming class based on the current time.
4. As a student, I want the app to generate directions to my next class based on my current time and location, so that I can quickly find my way.
> Acceptance Criteria: When the user is within a reasonable time window of their next class, a prompt/button must be available to generate directions from the user's current location to the classroom's building (or room if indoor mapping is available).

## EPIC 4: Indoor Directions
1. As a user, I want to be able to locate specific rooms (as start or destination) on indoor maps for a specific floor, so that I can navigate inside a building.
> Acceptance Criteria: A floor-plan view must be available when viewing a building. Rooms must be searchable and selectable as start or destination points within this view.
2. As a user, I want the directions to show the shortest path between rooms, so that I can get to my destination as quickly as possible.
> Acceptance Criteria: The generated indoor route must calculate and display the geometrically shortest path based on the available hallways and corridors.
3. As a user with disabilities, I want the app to show directions that avoid stairs and use elevators/ramps, so that I can access all areas of the campus.
> Acceptance Criteria: A toggle or preference setting must exist for "Students with Disabilities" or "Wheelchair Accessible Route." When active, the route calculation must prioritize accessible paths.
4. As a user, I want points of interest like washrooms, water fountains, stairs, and elevators to be highlighted on the indoor map, so that I can easily find them.
> Acceptance Criteria: Clearly recognizable icons must be placed on the floor plan for each point of interest type. Tapping the icon must display brief information.
5. As a user, I want to see directions between rooms on different floors within the same building, so that I can navigate vertically.
> Acceptance Criteria: The route must include instructions for using stairs or elevators (based on US-5.3 preference) to change floors. The route must be continuous across floor plans.
6. As a user, I want indoor directions from one building to another, including routes from SGW to Loyola, so that the indoor map integrates with the outdoor navigation.
> Acceptance Criteria: The directions feature must integrate the indoor route from the start room to the building exit, the outdoor route (using EPIC 2), and the indoor route from the destination building entrance to the destination room.

## EPIC 5: Outdoor points of interest
1. As a user, I want the map to show the nearest X outdoor points of interest (e.g., restaurants, coffee shops), so that I can find food and services near me.
> Acceptance Criteria: The user must be able to specify a type of POI (e.g., "coffee"). The app must display a list or markers for the X nearest POIs based on the user's current location or map center.
2. As a user, I want to show directions to a selected outdoor point of interest, so that I can navigate there.
> Acceptance Criteria: Selecting a POI marker or list item must allow the user to generate an outdoor route from their current location to the POI.
