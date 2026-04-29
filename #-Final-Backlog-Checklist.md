## Status Key

- `Completed`: implemented and demonstrated in the current system
- `Mostly completed`: implemented in a practical form, with only minor limitations
- `Partially completed`: addressed in part, but not fully evidenced or not fully developed

## Functional and Non-Functional Backlog Status

| ID | Description | Type | Priority | Final status | Notes |
|---|---|---|---|---|---|
| 1 | Support user accounts and user login | F | 1 | Completed | Customer registration and login are implemented. Manager login is supported through the admin account. |
| 2 | Option to store customer's card details for quicker bookings | F | 2 | Completed | Masked card details and tokenised card data can be stored and reused. |
| 3 | If ID 2: good security for user accounts | NF | 2 | Completed | Passwords are hashed and card details are not stored in full. |
| 4 | View hire options and cost: 1hr, 4hrs, 1day, 1week | F | 1 | Mostly completed | The system supports these rental categories in pricing and reporting, although the customer UI uses start/end time instead of only fixed buttons. |
| 5 | Book an e-scooter; select e-scooter ID and hire period | F | 1 | Completed | Customer selects store, scooter, and hire period. |
| 6 | Handle card payment for booking (simulated) | F | 1 | Completed | Simulated payment is now part of the booking flow. |
| 7 | Send booking confirmation via email | F | 2 | Completed | Simulated confirmation email records are generated and stored. |
| 8 | Store booking confirmation and display on demand | F | 1 | Completed | Booking history stores and displays confirmation information. |
| 9 | (Staff) Take bookings for unregistered users | F | 2 | Completed | Manager can create walk-in bookings for guest customers. |
| 10 | ID5: Update e-scooter status from available to unavailable | F | 2 | Completed | Scooter availability updates during booking, ending, and cancellation. |
| 11 | ID5: Option to extend current booking | F | 2 | Completed | Active bookings can be extended. |
| 12 | Cancel booking | F | 1 | Completed | Manager can cancel active bookings. |
| 13 | Send short feedback for issues/faults | F | 2 | Completed | Customer issue reporting is implemented. |
| 14 | If ID13: Prioritise feedback | F | 3 | Completed | Issue priority is assigned and can be escalated. |
| 15 | If ID14: View high priority issues | F | 3 | Completed | Manager has a separate high-priority issue view. |
| 16 | Configure e-scooter details and costs | F | 1 | Completed | Manager can add scooters, edit price, and manage stores. |
| 17 | Display scooter list availability: availability/location if available | F | 2 | Completed | Availability is shown through the store map and store scooter list. |
| 18 | Display the five scooter locations on a visual map | F | 2 | Completed | The map is implemented with Leaflet and OpenStreetMap. |
| 19 | View weekly income for rental options | F | 1 | Completed | Manager statistics page includes weekly income grouped by booking type. |
| 20 | View combined daily income over a week duration | F | 2 | Completed | Manager statistics page includes daily income across the last seven days. |
| 21 | If ID 19, 20: plot weekly income graphically | F | 2 | Completed | Statistics page includes chart-style graphical summaries. |
| 22 | Discount applied for frequent users, students, senior citizens | F | 2 | Completed | Discount logic is implemented and shown in booking estimate and stored bookings. |
| 23 | Support usage by multiple clients simultaneously | F | 2 | Partially completed | The threaded server architecture supports multiple sessions, but formal concurrent stress evidence is limited. |
| 24 | Provide a responsive user interface | NF | 2 | Mostly completed | Responsive layout rules are implemented for smaller screens. |
| 25 | Address issues of accessibility (colour & font choices, etc) | NF | 2 | Mostly completed | Focus visibility, reduced motion, and clearer control grouping were added, with room for further review. |

## Final Comment

The final system covers all priority 1 items and a large proportion of priority 2 and 3 items. The remaining limitations are mainly around deeper non-functional evidence rather than missing core business functionality.
