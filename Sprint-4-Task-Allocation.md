## Sprint 4 Team Responsibilities

The following task allocation is based on the final sprint priorities and the current structure of the project.

| Team member | Main Sprint 4 responsibility | Supporting work |
|---|---|---|
| Sun Zixuan | Backend security, payment logic, booking extension, statistics APIs, test coverage | SQLite schema updates, password hashing, email logs, walk-in booking endpoint, discount and reporting logic |
| webb | Business logic review, reporting interpretation, backlog alignment | Review discount rules, issue prioritisation logic, statistics meaning, and final demo explanation |
| sfd23 | Frontend payment flow, statistics page, manager UI completion, wiki updates | Booking UI changes, statistics charts, accessibility polish, final screenshots and documentation |

## Work Allocation Principles

The team agreed to follow these principles during Sprint 4:

- prioritise completion of high-value backlog items over experimental features
- keep the final system easy to demonstrate
- separate customer-facing and manager-facing controls clearly
- improve security and accessibility without overcomplicating the architecture
- document all final changes clearly in wiki pages and meeting notes
- keep automated tests updated as features are completed

## Detailed Task Allocation

### Sun Zixuan

Main tasks:

- update the SQLite schema for secure password and payment-related fields
- implement password hashing and login verification changes
- implement simulated payment processing
- implement saved card storage using masked details and tokens
- implement booking confirmation email logging
- implement walk-in booking for unregistered users
- implement booking extension support
- implement discount calculation logic
- implement weekly statistics and chart-ready data output
- update backend tests for Sprint 4

### webb

Main tasks:

- review whether Sprint 4 features satisfy the intended scooter business model
- check whether reporting outputs match the backlog wording
- review the discount rules for frequent users, students, and senior citizens
- review issue priority behaviour and whether it is realistic
- help validate final sprint backlog status against completed features

### sfd23

Main tasks:

- add payment fields to the booking page
- add saved-card reuse flow
- show booking confirmation details in booking history
- add booking extension controls
- add a dedicated manager statistics page
- display weekly rental-option income and daily income summaries
- add chart-based statistics presentation
- add a manager walk-in booking form
- improve accessibility and responsive details
- maintain Sprint 4 documentation and meeting records

## Shared Collaboration Points

The team identified the following shared areas:

- frontend and backend coordination for payment and saved-card behaviour
- alignment between discount logic and UI estimate display
- coordination between booking data and manager reporting
- verification that security changes do not break demo accounts
- final backlog checklist review

## Review Plan

Sprint 4 work should be reviewed through:

- GitHub issue completion status
- final manual demo rehearsal
- automated test output
- updated Sprint 4 wiki pages
- final backlog checklist
- screenshots prepared for report and demonstration

## Expected Sprint 4 Demo Roles

Suggested demo roles:

- Sun Zixuan: explain password security, backend logic, statistics, and testing
- webb: explain business logic decisions, discounts, and reporting meaning
- sfd23: demonstrate customer booking/payment flow, statistics page, and manager features
