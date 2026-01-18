# User Stories and Acceptance Criteria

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


