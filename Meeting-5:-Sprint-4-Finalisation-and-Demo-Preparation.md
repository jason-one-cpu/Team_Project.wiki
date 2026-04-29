**Date:** 2026-04-29  
**Attendees:** Sun Zixuan, webb, sfd23  
**Absences:** None

## Meeting Purpose

To review Sprint 4 work, confirm final backlog progress, discuss the remaining risks before submission, and prepare the final demonstration and supporting evidence.

## Discussion Summary

### 1. Sprint 4 Achievements

The team reviewed the work completed in Sprint 4. The project now includes:

- secure password storage
- simulated card payment during booking
- saved-card support for faster future bookings
- simulated booking confirmation email records
- booking extension support
- walk-in booking support for unregistered users
- issue escalation and high-priority issue view
- discount support for frequent users, students, and senior citizens
- a dedicated manager statistics page
- weekly rental-option income summaries
- daily income summaries across a week
- graphical presentation of statistics
- accessibility improvements
- expanded automated tests

### 2. Functionality Review

The team checked whether the Sprint 4 additions improved completion of the backlog:

- payment and confirmation now make the customer flow more realistic
- manager statistics now support business reporting requirements
- walk-in booking now supports the staff-assisted business case
- issue management is more operationally useful with escalation and filtered high-priority view
- discount logic supports different customer categories
- booking history now gives stronger evidence of payment, status, and confirmation handling

### 3. Security Review

The team discussed account security improvements:

- email remains the plain-text login identifier
- passwords are no longer stored as plain text
- password handling now uses hashing in both frontend and backend flow
- saved payment data stores masked information only

The team agreed that this is a more suitable final design than the earlier plain-text password storage.

### 4. Process Review

The Sprint 4 process focused on completion and evidence:

- checking backlog gaps from the marking criteria
- implementing high-value missing features
- updating tests after each major backend change
- preparing final wiki content
- checking README and startup instructions
- preparing for the final spoken demo

### 5. Team Management Review

The team agreed that Sprint 4 required more coordination than earlier sprints because some features affected both customer and manager flows.

Current task emphasis:

- Sun Zixuan focused on security, backend logic, statistics, and test stability
- webb focused on business logic review, feature realism, and final explanation
- sfd23 focused on frontend completion, accessibility, and final documentation

### 6. Challenges

The main challenges in Sprint 4 were:

- aligning password handling between frontend and backend
- adding payment-related UI without slowing down the booking flow
- deciding how to represent booking confirmation email in a simulated system
- keeping statistics consistent with new discount logic
- expanding manager functionality while keeping the interface understandable

### 7. Decisions Made

The team made the following final decisions:

- keep login email plain text but store passwords only as hashed values
- keep payment simulated rather than integrating a real payment provider
- store only masked card details and tokenised card identifiers
- present statistics as a dedicated manager section
- keep walk-in booking manager-only
- use tests and wiki evidence as part of final submission support

## Action Items

| Team member | Action item | Priority |
|---|---|---|
| Sun Zixuan | Recheck backend test status before final submission | High |
| Sun Zixuan | Review final backlog checklist and confirm completed items | High |
| webb | Review final presentation wording for business logic and reporting | High |
| webb | Help confirm that the final demo order is clear and realistic | Medium |
| sfd23 | Update Sprint 4 wiki pages and screenshots | High |
| sfd23 | Prepare final demo screenshots and live demo switching points | High |
| sfd23 | Make final README and wiki wording consistent | Medium |

## Final Demo Plan

The team agreed on the following suggested final demo order:

1. Customer login and registration
2. Products page with map and store-based scooter selection
3. Create Booking with payment and discount estimate
4. Booking history with route map
5. Manager store and scooter management
6. Walk-in booking
7. Issue escalation and high-priority issue view
8. Statistics page
9. Automated test result

## Meeting Conclusion

Sprint 4 brought the project to a much more complete and presentation-ready state. The main remaining work is now evidence preparation, demo smoothness, and final documentation consistency rather than major functional development.
