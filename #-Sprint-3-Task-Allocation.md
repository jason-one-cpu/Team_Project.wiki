# Sprint 3 Task Allocation

## Sprint 3 Team Responsibilities

The following task allocation is based on the team discussion for Sprint 3 implementation and feedback response.

| Team member | Main Sprint 3 responsibility | Supporting work |
|---|---|---|
| Sun Zixuan | Backend development, database extension, GPS simulation, manager APIs | SQLite schema, route generation, store and scooter management endpoints, backend tests |
| webb | Technical exploration, map behaviour, business logic review | Leaflet/OpenStreetMap support, store-based rental flow, GPS and battery simulation ideas |
| sfd23 | Frontend implementation, manager portal interface, documentation | Products map UI, booking page redesign, booking history route view, wiki updates |

## Work Allocation Principles

The team agreed to follow these principles during Sprint 3:

- Keep customer-facing and manager-facing features clearly separated.
- Prioritise features that improve the realism of the e-scooter business model.
- Keep the interface language consistent in English.
- Record important technical decisions in wiki and meeting notes.
- Maintain automated tests while adding new backend functionality.
- Avoid deleting or modifying data that is connected to active bookings.

## Detailed Task Allocation

### Sun Zixuan

Main tasks:

- extend the SQLite schema for stores and GPS logs
- implement nearby store generation
- implement GPS and battery simulation
- implement store creation, update, and deletion APIs
- implement scooter creation, price update, and deletion APIs
- add backend validation for manager-only actions
- update automated tests for Sprint 3 backend functions

### webb

Main tasks:

- review the map-based customer flow
- support technical decisions around store-based browsing
- review assumptions for GPS and battery simulation
- check whether the business model fits the project brief
- help identify risks in route generation, store operations, and pricing

### sfd23

Main tasks:

- integrate the real map into the Products page
- display pickup stores instead of individual scooters
- implement the right-side available scooter list
- redesign Create Booking with start and end time
- add estimated duration and cost display
- display route maps inside Booking History
- reorganise Manager Portal navigation
- implement User Manager order dropdown
- maintain Sprint 3 wiki documentation

## Collaboration Points

The team identified the following shared areas:

- frontend and backend integration for stores and scooters
- route display based on backend GPS logs
- testing manager operations from both UI and backend perspectives
- keeping documentation aligned with actual implementation

## Review Plan

Sprint 3 progress should be reviewed through:

- GitHub issue status
- short team meetings
- updated wiki pages
- automated test results
- manual demo checks for customer and manager flows

## Expected Sprint 3 Demo Roles

Suggested demo roles:

- Sun Zixuan: explain backend, SQLite, manager APIs, and testing
- webb: explain design decisions and business model improvements
- sfd23: demonstrate customer map flow, booking route view, and manager portal UI
