# Meeting 4: Sprint 3 Review and Outcomes

**Date:** 2026-04-19  
**Attendees:** Sun Zixuan, webb, sfd23  
**Absences:** None

## Meeting Purpose

To review the work completed during Sprint 3, check progress against the Sprint 3 plan, discuss issues encountered during implementation, and identify the next steps for Sprint 4.

## Discussion Summary

### 1. Sprint 3 Achievements

The team reviewed the main achievements completed during Sprint 3. Compared with Sprint 2, the system now has a more realistic customer journey and a more complete manager-side workflow.

Completed Sprint 3 work includes:

- real map integration using Leaflet and OpenStreetMap
- store-based scooter browsing
- customer location marker with fallback location
- nearest-store selection
- selected-store scooter list
- redesigned Create Booking page
- start time and end time selection
- estimated duration and estimated cost
- GPS and battery route simulation
- route display inside Booking History
- reorganised Manager Portal
- Store Manager, Scooter Manager, User Manager, and Issue Manager sections
- store creation, editing, and deletion
- scooter creation, price editing, and deletion
- user order dropdown in User Manager
- restored and extended automated tests

### 2. Functionality Review

The team checked the Sprint 3 functionality against the planned backlog focus.

The customer side now supports:

- viewing pickup stores on a real map
- seeing the customer's current or default location
- selecting a store and viewing available scooters
- booking a selected scooter for a time range
- viewing estimated cost before confirming the booking
- checking booking history
- viewing generated route information for bookings

The manager side now supports:

- manager-only login using the default admin account
- separated manager navigation
- store management
- scooter management
- user management
- issue management

### 3. Code and Testing

The team reviewed the current test status. The automated backend tests now cover both Sprint 2 regression behaviour and Sprint 3 extensions.

The current test suite includes coverage for:

- customer registration and login
- session restore and logout
- booking creation and ending
- manager booking cancellation
- price update permissions
- issue submission and resolution
- nearby store generation
- store creation, editing, and deletion
- scooter creation, price update, and deletion
- generated booking route data
- static frontend delivery

Latest result:

```text
Ran 23 tests
OK
```

### 4. Process Review

The team agreed that the Sprint 3 process was more implementation-heavy than Sprint 2. The main process activities were:

- converting feedback into actionable Sprint 3 tasks
- updating wiki records
- using issues to describe Sprint 3 work
- checking the interface against tutor feedback
- improving test evidence after new backend functions were added

The team also agreed that recording decisions early helped keep the scope clearer, especially when separating customer and manager functions.

### 5. Team Management Review

The team discussed collaboration during Sprint 3:

- Sun Zixuan focused mainly on backend, database, manager APIs, and testing.
- webb supported technical direction, map-related decisions, and business model review.
- sfd23 focused mainly on frontend pages, manager portal layout, user-facing flows, and documentation.

The team agreed that the work was more clearly divided than in earlier stages. However, some features still required close coordination between frontend and backend, especially store management and route display.

### 6. Challenges Encountered

The team identified several challenges:

- map display needed resizing and default-location handling
- browser geolocation may fail or be denied, so fallback behaviour was necessary
- the booking flow had to be redesigned after changing from scooter-list browsing to store-based browsing
- route maps needed to be shown inside each booking card rather than as a separate page section
- manager navigation needed to be separated from customer navigation
- user order dropdown required a stable implementation
- delete actions needed safeguards to avoid breaking active bookings

### 7. Decisions Made

The team made the following decisions:

- The project should continue using a store-based scooter-sharing model.
- Customer and manager interfaces should remain separated.
- The Manager Portal should be organised around operational tasks rather than customer pages.
- GPS and battery data will remain simulated but stored persistently in SQLite.
- Store and scooter deletion should be blocked when active bookings are involved.
- Sprint 4 should focus on polish, documentation, demo preparation, and final evidence.

## Action Items

| Team member | Action item | Priority |
|---|---|---|
| Sun Zixuan | Review backend stability and ensure tests remain passing before Sprint 4 demo | High |
| Sun Zixuan | Prepare explanation of SQLite tables, GPS logs, and manager APIs | Medium |
| webb | Review business model explanation and map-based customer flow for presentation | High |
| webb | Suggest any final improvements to scooter/product presentation | Medium |
| sfd23 | Update Sprint 3 wiki pages and outcomes | High |
| sfd23 | Prepare screenshots for Products, Booking History, Manager Portal, and tests | High |
| sfd23 | Organise final demo order for Sprint 4 preparation | Medium |

## Next Sprint Plan

Sprint 4 should focus on final refinement rather than major new functionality.

Planned Sprint 4 focus:

- improve UI consistency and responsiveness
- prepare final demo script
- collect screenshots and testing evidence
- review README and project startup instructions
- check wiki records, issues, and meeting minutes
- add final safety or liability notes if needed
- fix bugs found during final demo rehearsal

## Meeting Conclusion

Sprint 3 successfully moved the system from a basic working prototype toward a more realistic scooter-sharing platform. The main remaining work is to polish the interface, prepare final evidence, and ensure the project can be demonstrated clearly and reliably in Sprint 4.
