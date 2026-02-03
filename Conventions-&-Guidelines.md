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
Branches must follow the format: type/epic_title/task
* Types: `feature`, `fix`, `docs`, `refactor`...
> `feature/outdoor-directions/route-input-selection`, `fix/explore-the-campus-map/building-details-modal`
## Commit messages
You should link display detailed and clear information concerning your changes and updates.