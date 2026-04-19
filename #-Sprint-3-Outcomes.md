# Sprint 3 Outcomes

## Summary

Sprint 3 extended the Sprint 2 prototype into a more realistic e-scooter hiring system. The team focused on map-based customer browsing, realistic booking information, GPS and battery simulation, and a more complete manager portal.

The sprint also responded to feedback about interface consistency, business model clarity, scooter location, battery monitoring, and manager-side operational needs.

## Completed Work

### Customer Map and Store Browsing

The Products page was redesigned around a real interactive map:

- Leaflet and OpenStreetMap were integrated.
- The map now shows pickup stores instead of individual scooters.
- The customer can see a current or default location marker.
- If browser location is unavailable, the app uses a default testing location.
- The system selects the nearest store when the customer enters the Products page.
- Clicking a store displays available scooters in a right-side list.
- Each available scooter has a Book button.

### Booking Flow

The Create Booking page was simplified and aligned with the map-based flow:

- the scooter dropdown was removed
- the page now uses the scooter selected from the store list
- the customer selects a start time and an end time
- the app calculates estimated rental duration
- the app calculates estimated cost based on scooter hourly price
- unnecessary summary fields were removed from the booking page

### Booking History and Route View

Booking History was improved:

- customers only see their own booking history
- each booking can show a route map
- route maps are hidden by default
- the selected booking expands to show the route inside the booking card
- only one route map is shown at a time
- the booking history list is scrollable to avoid a very long page

### GPS and Battery Simulation

The backend now simulates scooter movement and battery updates:

- GPS logs are stored in SQLite
- route data is generated only when queried
- new route points continue from the latest stored point
- route points are generated at simulated one-minute intervals
- adjacent points are generated within a realistic distance range
- battery values are stored alongside GPS points

### Manager Portal

The Manager Portal was reorganised into task-focused sections:

- Store Manager
- Scooter Manager
- User Manager
- Issue Manager

The manager no longer sees customer navigation items such as Products, Booking History, and Issues.

### Store Manager

Store Manager now supports:

- creating stores by selecting a point on the map
- clicking an existing store to load its information into the form
- editing store name and coordinates
- deleting stores
- blocking deletion if the store has scooters with active bookings

### Scooter Manager

Scooter Manager now supports:

- selecting a store
- adding scooters to a store
- setting scooter battery level
- setting scooter hourly price
- editing individual scooter hourly price
- deleting scooters
- blocking deletion if the scooter has an active booking

### User Manager

User Manager now supports:

- viewing registered users
- expanding each user to see their booking orders
- showing scooter id, booking time range, price, and booking status

### Issue Manager

Issue Manager continues to support:

- viewing reported problems
- resolving open issues

## Testing Status

The automated backend test suite was restored and extended after Sprint 3 implementation.

The current test suite covers:

- customer registration
- login validation
- session restore and logout
- booking creation
- ending bookings
- manager cancellation
- price permissions
- issue reporting and resolution
- nearby store generation
- manager store creation
- manager store editing
- manager store deletion
- manager scooter creation
- manager scooter deletion
- individual scooter hourly price update
- generated booking route data
- static frontend delivery

Latest test result:

```text
Ran 23 tests
OK
```

## Issues and Challenges

The team encountered several challenges during Sprint 3:

- map display required careful handling because Leaflet needs the container size to be recalculated after page changes
- browser geolocation required fallback logic for denied or unavailable permissions
- manager and customer navigation had to be separated to avoid confusing the interface
- route display needed to be placed inside the relevant booking card rather than below the whole list
- user order dropdown required a stable implementation that did not conflict with page re-rendering
- deletion logic needed safeguards to protect active bookings

## Lessons Learned

The main lessons from Sprint 3 were:

- map-based features make the system feel more realistic, but they need fallback behaviour for demos
- separating customer and manager interfaces makes the project easier to explain
- generated data should be stored in the database so results remain consistent
- automated tests are useful for checking that new manager features do not break existing booking functions
- simple UI interactions are often more reliable than overly complex dynamic behaviour

## Next Steps for Sprint 4

The likely next steps for Sprint 4 are:

- improve UI polish and responsiveness
- add clearer safety or liability information
- improve business model explanation in documentation
- add more manual testing evidence and screenshots
- prepare the final demo flow
- review GitHub issues, wiki records, and meeting minutes before submission
