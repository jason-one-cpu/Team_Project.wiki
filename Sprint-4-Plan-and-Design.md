## Sprint Goal

The goal of Sprint 4 is to complete the final project version by polishing the user experience, finishing high-value backlog items, improving security and accessibility, and preparing the system for final demonstration and submission.

Sprint 3 delivered the real map flow, route simulation, and the first full manager portal. Sprint 4 focuses on business completeness, operational reporting, payment and booking refinement, and final project evidence.

## Sprint 4 Priorities

The team agreed that the highest-priority Sprint 4 tasks are:

- add simulated card payment to the booking flow
- support saved customer card details with protected storage
- hash all passwords instead of storing plain text
- send simulated booking confirmation emails
- support staff bookings for unregistered walk-in customers
- allow active bookings to be extended
- prioritise issues and show high priority issues separately
- apply discounts for frequent users, students, and senior citizens
- add a dedicated statistics page for manager reporting
- improve accessibility and responsive behaviour
- update tests, wiki records, and final backlog status

## Selected Backlog Focus

Sprint 4 mainly addresses the following backlog items:

- ID 2: store customer card details for quicker bookings
- ID 3: improve security for user accounts
- ID 6: simulated card payment
- ID 7: booking confirmation email
- ID 9: staff bookings for unregistered users
- ID 11: extend current booking
- ID 14: prioritise issues
- ID 15: view high priority issues
- ID 19: weekly income for rental options
- ID 20: combined daily income over a week
- ID 21: graphical weekly statistics
- ID 22: discount policies for selected user groups
- ID 25: accessibility improvements

## Sprint 4 Deliverables

By the end of Sprint 4, the team aims to produce:

- a booking page with a simulated card payment step
- optional saved card reuse for registered customers
- password hashing for all stored user passwords
- simulated confirmation email records stored in SQLite
- a manager-side form for walk-in customer bookings
- active booking extension support
- high priority issue escalation and filtered manager view
- a dedicated manager statistics page
- weekly income by rental option
- daily combined income across the latest seven days
- graphical charts for financial summaries
- discount handling for frequent users, students, and senior citizens
- improved keyboard focus visibility and reduced-motion support
- final backlog checklist and updated wiki evidence

## System Design Direction

### Architecture

The project remains a client-server system:

- frontend: HTML, CSS, and JavaScript
- backend: Python standard library HTTP server
- database: SQLite

The backend continues to avoid external frameworks such as Flask.

### Security Direction

Sprint 4 improves account security in two ways:

- passwords are no longer stored in plain text
- customer payment details are stored only as masked card data and hashed card tokens

The system keeps account emails in plain text for login and management purposes, but password storage is now hashed.

### Booking and Payment Direction

The booking flow should now feel closer to a real rental product:

- the customer selects a scooter from the map flow
- the customer enters start and end time
- the system shows estimated duration and estimated cost
- the customer completes a simulated card payment
- the customer may save masked card details for future bookings
- the system stores a booking confirmation record and simulated email log

### Manager Operations Direction

The manager portal should cover final operational tasks:

- store management
- scooter management
- user management
- issue management
- staff booking support
- reporting and statistics

The statistics page is introduced as a separate manager section instead of mixing reports into the existing dashboard cards.

### Reporting Direction

Sprint 4 reporting should support the business model more clearly:

- rental income by booking type
- combined daily income across a weekly period
- graphical summaries for easy demo explanation
- visible issue priority handling

### Accessibility Direction

Sprint 4 improves accessibility by:

- clearer keyboard focus states
- better separation of controls
- reduced motion support
- consistent English wording and clearer labels

## Risks and Controls

### Risks

- payment-related UI could complicate the booking flow
- password hashing could break existing demo login accounts
- new discount logic could make statistics inconsistent
- manager walk-in bookings could bypass normal user logic
- added reporting UI could make the manager portal too crowded

### Controls

- keep payment simulated and lightweight
- seed demo accounts through the same hashing logic as normal accounts
- calculate discounts and reporting on the backend
- keep walk-in bookings manager-only
- separate reporting into a dedicated statistics section
- preserve automated tests as regression protection

## Planned Evidence for Sprint 4

The team plans to record Sprint 4 through:

- updated GitHub issues and milestone status
- Sprint 4 wiki pages
- screenshots of payment flow, statistics page, and manager tools
- screenshots of high priority issue handling
- screenshots of walk-in booking support
- test results for security, booking, and statistics features
- final backlog checklist and meeting record
