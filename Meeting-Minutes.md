# Meeting 1 : Sprint 1

**Date:** 2026-04-09

**Attendees:** Sun Zixuan, webb, sfd23

**Absences:** None

### Discussion

- discussed CW1 requirements
- reviewed the Belbin role balance of the team
- agreed to prepare the initial project repository structure
- agreed to document Sprint 1 planning and initial design

### Decisions

- use the repository to organise project materials from the start
- create documentation pages for sprint planning, outcomes, and meeting records
- track Sprint 1 tasks clearly through GitHub after upload

### Action Items

- Sun Zixuan: oversee Sprint 1 coordination and organise task structure
- webb: support technical exploration and design notes
- sfd23: maintain documentation completeness and meeting records


# Meeting 2: Sprint 2 Preparation

**Date:** 2026-04-12  
**Attendees:** Sun Zixuan, webb, sfd23  
**Absences:** None

## Meeting Purpose

To review what the project requires overall, confirm that Sprint 1 mainly covered role analysis, repository setup, issue tracking, wiki preparation, and team organisation, and prepare the team for Sprint 2 implementation work.

## Discussion Summary

### 1. Review of project scope

The team reviewed the overall coursework expectations and agreed that the project is not only a simple demo page. It should develop into a complete e-scooter hiring system with both customer-side and manager-side functionality. The team recognised that the final project should include a booking flow, issue reporting, management functions, persistent data handling, and evidence of engineering process such as testing and documentation.

### 2. Clarification of Sprint 1 outcomes

The team agreed that Sprint 1 was mainly used for preparation tasks rather than full implementation. Its main outcomes were:

- Belbin role analysis and team reflection
- role allocation and project responsibilities
- repository structure setup
- issue tracker and wiki setup
- meeting record preparation
- initial planning and project direction

The team therefore decided that the implementation-focused GitHub issue list should begin from Sprint 2.

### 3. Sprint 2 priorities

The team agreed that Sprint 2 should focus on the first meaningful functional version of the system. The priority items identified were:

- database schema design
- lightweight backend structure
- user registration and login
- scooter availability view
- booking creation flow
- booking summary and history
- issue reporting
- initial manager dashboard
- basic test case preparation

### 4. Sprint 3 priorities

The team agreed that Sprint 3 should focus on strengthening the core business flow and making the system more complete. Planned work includes:

- booking cancellation or end-booking
- manager issue handling
- price configuration
- improvement of customer and manager data views
- expanded testing
- continued progress documentation

### 5. Sprint 4 priorities

The team agreed that Sprint 4 should focus on improvement, presentation quality, and final readiness. Planned work includes:

- scooter location visualisation
- revenue statistics and chart view
- responsive design improvement
- expanded testing and bug fixing
- final demo preparation

### 6. Team management considerations

The team discussed several process risks for the next sprint:

- communication must remain clear because the group is small
- decisions should be documented to avoid confusion later
- time management is important because implementation tasks are now increasing
- technical choices should remain realistic and not become too complex too early

The team agreed to continue using GitHub issues, wiki records, and regular meetings to keep work visible and manageable.

## Decisions Made

- Sprint 2 will begin the main implementation stage of the project.
- The GitHub issue list for future work will start from Sprint 2 rather than Sprint 1.
- Core customer booking flow and initial manager functions are the highest priority for Sprint 2.
- Sprint 3 will focus on strengthening the core product flow and making the system more complete.
- Sprint 4 will focus on polish, presentation quality, and final readiness.
- Meeting records and issue tracking will continue to be used as evidence of project process.

## Action Items

- **Sun Zixuan:** lead Sprint 2 coordination, backend structure, and booking-related implementation planning.
- **webb:** support technical exploration, scooter display improvements, and manager dashboard design.
- **sfd23:** maintain documentation, support issue reporting features, and prepare test cases for Sprint 2.

## Next Sprint Plan

For Sprint 2, the team will first create GitHub issues for the agreed implementation tasks, assign responsibilities, and begin work on the database structure, backend logic, and first complete booking flow. The goal is to have a more functional system that can demonstrate clear progress in code, test thinking, and demo readiness.

# Meeting 3: Sprint 3 Feedback and Planning

**Date:** 2026-04-14  
**Attendees:** Sun Zixuan, webb, sfd23  
**Absences:** None

## Meeting Purpose

To review the latest tutor feedback, clarify which business model the project should emphasise, and convert the feedback into practical Sprint 3 tasks.

## Discussion Summary

### 1. Interface language consistency

The team reviewed the feedback that the interface currently mixes Chinese and English. It was agreed that the user-facing interface should use **English only** so that the system is clear and consistent during presentation.

### 2. Clarifying the business model

The team discussed the two business patterns mentioned in the feedback:

- sharing scooters
- walk-in and rent

After review, the team agreed that the current prototype is much closer to a **sharing scooter** platform. For this reason, Sprint 3 should mainly strengthen this model rather than divide effort equally across both directions.

### 3. GPS and battery visibility

The team agreed that live scooter location and battery visibility are important for the sharing model. Although the project does not use real scooter hardware, the prototype should simulate this idea more clearly through:

- map-based scooter display
- battery visibility
- more realistic manager-side fleet awareness

### 4. Customer flow improvements

The team discussed how the booking and return flow should become more realistic. It was agreed that the current flow should be extended by planning for:

- return location checks
- return condition checks
- issue reporting during return
- better handling of battery-aware return information

### 5. Registration and business context

The team noted the feedback about different business contexts. The group decided to keep the current project in a **UK-oriented context** rather than a China real-name registration context. Therefore, future account-flow improvements should reflect card-based or payment-oriented assumptions rather than real-name verification.

### 6. Manager responsibilities

The team discussed the need for a stronger management perspective. It was agreed that manager-side work should increasingly reflect:

- fault vehicle management
- battery-aware fleet decisions
- deployment and collection thinking
- operational visibility rather than only static summaries

### 7. Scooter product presentation

The team agreed that the booking and scooter selection interface should be improved so that scooters feel more like products. Suggested improvements include:

- scooter image support
- richer scooter descriptions
- clearer performance information
- model-specific price changes

### 8. Safety and responsibility

The team agreed that some form of safety responsibility statement should be prepared, even if the prototype only presents it at a simple level. This may include:

- disclaimer text
- reminder of safe and lawful use
- basic statement about responsibility and risk

## Decisions Made

- The interface should use English consistently.
- Sprint 3 should mainly follow the **sharing scooter** business model.
- Map-based scooter location visibility is now a Sprint 3 priority.
- Battery and fleet state should become more visible to both customers and managers.
- The booking end flow should be improved toward a more realistic return process.
- Scooter product presentation should become richer and more commercial.
- A safety or liability statement should be prepared.

## Action Items

- **Sun Zixuan:** refine backend and logic planning for booking return, manager operations, and data support for fleet state.
- **webb:** improve map and scooter presentation, and support more realistic product display.
- **sfd23:** update Sprint 3 documentation, meeting records, and language consistency checks across the interface.

## Next Sprint Plan

The team will use Sprint 3 to move the project from a basic working prototype toward a more realistic scooter-sharing system. The immediate goal is to improve language consistency, map-based fleet visibility, scooter presentation, booking return logic, and manager-side operational awareness.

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

