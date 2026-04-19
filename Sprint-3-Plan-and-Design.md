# Sprint 3 Plan and Design

## Sprint Goal

The goal of Sprint 3 is to extend the working Sprint 2 system into a more realistic e-scooter hiring platform.

Sprint 2 delivered the first working customer and backend flow. Sprint 3 focuses on improving the customer map experience, adding route and battery simulation, and expanding the manager-side tools for store, scooter, user, and issue management.

## Sprint 3 Priorities

The team agreed that the highest-priority tasks for Sprint 3 are:

- real map integration using Leaflet and OpenStreetMap
- store-based scooter browsing
- customer location display with fallback location
- booking flow redesign with selected scooter and time range
- simulated GPS and battery history for bookings
- route display inside booking history
- manager portal reorganisation
- store manager functions
- scooter manager functions
- user manager order inspection
- issue manager continuation
- expanded backend testing

## Selected Backlog Focus

The following backlog items are the most relevant for Sprint 3:

- Show scooter pickup locations to customers
- Support store-based scooter selection
- Book a scooter for a selected time period
- Display booking history and route information
- Simulate GPS and battery updates for scooter usage
- Allow managers to manage stores
- Allow managers to manage scooters and hourly prices
- Allow managers to view user booking records
- Allow managers to handle reported issues
- Improve test coverage for new backend functions

## Sprint 3 Deliverables

By the end of Sprint 3, the team aims to produce:

- a real map on the Products page
- pickup store markers instead of individual scooter markers
- a right-side list of scooters available at the selected store
- automatic nearest-store selection
- customer location marker with a default fallback position
- a Create Booking page using start time and end time
- automatic estimated duration and estimated cost
- booking route display inside the selected booking history card
- lazy GPS and battery simulation stored in SQLite
- a reorganised Manager Portal
- Store Manager, Scooter Manager, User Manager, and Issue Manager sections
- store creation, editing, and deletion
- scooter creation, price editing, and deletion
- user order dropdown in User Manager
- updated automated tests

## System Design Direction

### Architecture

The project continues to use a client-server architecture:

- frontend: HTML, CSS, and JavaScript
- backend: Python standard library HTTP server
- database: SQLite
- map layer: Leaflet and OpenStreetMap

The project still avoids Flask or other backend web frameworks.

### Customer Interface Direction

The customer interface should become more realistic and map-driven:

- the customer sees pickup stores on a real map
- the system attempts to locate the customer through the browser
- if location access fails, the app uses a default location for testing
- customers select a store, then choose a scooter from that store
- customers create a booking using start and end times
- customers can inspect route history from booking history

### Manager Interface Direction

The manager interface should no longer reuse customer navigation. It should be organised around operational tasks:

- Store Manager
- Scooter Manager
- User Manager
- Issue Manager

This makes the manager portal closer to the real operational needs of an e-scooter business.

### Database Direction

Sprint 3 extends the database to support:

- stores
- scooter location and hourly price
- GPS logs
- booking start and end times
- generated GPS and battery history

The backend should store generated route data rather than regenerating a different route each time.

### Testing Direction

Sprint 3 testing should keep all Sprint 2 regression tests and add tests for:

- nearby store generation
- manager store creation
- manager store editing
- manager store deletion
- manager scooter creation
- manager scooter deletion
- individual scooter hourly price updates
- booking route data generation

## Risks and Controls

### Risks

- map features may depend on network access
- geolocation may be blocked by browser permissions
- manager functions may accidentally affect active bookings
- GPS simulation could generate inconsistent route data
- the interface may become too complex if customer and manager flows are mixed

### Controls

- provide a default customer location for demos
- keep customer and manager navigation separate
- block deletion of stores or scooters with active bookings
- generate GPS data only when queried and store it in SQLite
- keep automated tests for important backend behaviour

## Planned Evidence for Sprint 3

The team plans to record Sprint 3 progress through:

- GitHub issues under the Sprint 3 milestone
- updated wiki pages
- screenshots of the map-based Products page
- screenshots of Create Booking and Booking History route view
- screenshots of the Manager Portal sections
- automated test output
- meeting records and task allocation notes
