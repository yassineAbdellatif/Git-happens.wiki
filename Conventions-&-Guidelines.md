# Naming Conventions
## Files & Directories
* **Components/Screens:** use PascalCase
> `MapScreen.tsx`, `InfoCard.tsx`
* **Utilities/Hooks/Config:** use camelCase
> `useLocation.ts`, `apiService.ts`
* **Assets:** use snake_case
> `concordia_logo.png`, `map_marker.svg`

## Code Identifiers
* **Variables and Functions:** use camelCase
> `const userLocation=...`, `function fetchRoute() {...}`
* **Interfaces & Types:** use PascalCase
> `BuildingData`
* **Constants:** use UPPER_SNAKE_CASE
> `const MAX_ZOOM_LEVEL = 18`

# Git Workflow & Version Control
## Branch naming strategy
Branches must follow the format: type/US-X.X-description
* Types: `feature`, `fix`, `docs`, `refactor`...
> `feature/US-1.1-map-init`, `fix/US-3.2-calendar-crash`, `docs/US-0.0-update-readme`
## Commit messages
You should link commits to User Stories sub-tasks. This allows the burndown chart to display accurate information based on the project board.
* Format: `US-X.X <Description of change>`
> `US-1.2 Added polygon rendering for Hall building`, `US-3.1 Fixed crash on Google Sign-In button press`