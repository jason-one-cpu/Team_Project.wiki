Sprint 4 focused on completing important business features, improving security and accessibility, and preparing the system for final demonstration. Compared with Sprint 3, the project now has a more complete business workflow covering payment, booking confirmation, walk-in bookings, issue prioritisation, discount rules, and manager-side reporting.

## Completed Work

### Secure Account Handling

Sprint 4 improved the way passwords are stored:

- account emails remain stored in plain text for login purposes
- user passwords are no longer stored as plain text
- the frontend hashes the entered password before sending it
- the backend hashes the received password again for storage
- stored passwords are verified through hashed comparison
- existing seeded accounts are created through the same secure storage flow

This means the database no longer stores plain text passwords.

### Payment and Faster Rebooking

The booking page now includes a simulated card payment step:

- customers can enter cardholder name, card number, expiry, and CVV
- customers can choose to store masked card details for future use
- stored payment information keeps card brand, last four digits, and a token
- full card numbers are not stored in the database
- customers can later reuse the saved card for quicker booking

### Booking Confirmation

Sprint 4 also added simulated booking confirmation support:

- each booking generates a confirmation reference
- the system writes a simulated email log entry to SQLite
- booking history shows confirmation email status
- booking history can display the confirmation reference

### Walk-in Booking for Unregistered Users

The manager portal now supports walk-in customers:

- manager can create a booking for an unregistered customer
- manager enters guest name and email
- manager selects a store and available scooter
- manager enters booking start and end time
- manager completes the booking with simulated card payment

This supports the project requirement for staff-assisted booking.

### Extend Current Booking

Active bookings can now be extended:

- customer booking history shows an Extend option for active bookings
- the user can add extra hire time
- the system updates booking duration, price, and end time
- extension respects the current pricing logic

### Discounts

Sprint 4 introduced discount handling:

- frequent users receive a discount if weekly usage reaches the configured threshold
- student accounts receive a student discount
- senior accounts receive a senior discount
- the booking estimate section shows which discount is currently applied
- the final stored booking record includes discount type and rate

### Issue Prioritisation

Issue handling is now more complete:

- issue priority is assigned automatically from the submitted description
- manager can escalate an issue to High priority
- manager can still resolve open issues
- manager portal now has a separate view for high priority open issues

### Statistics Page

A dedicated Statistics section was added to the manager portal.

It now shows:

- weekly income grouped by rental option
- combined daily income over the latest seven days
- booking counts associated with each summary
- chart-style graphical presentation for weekly rental-option income
- chart-style graphical presentation for daily income over one week

This makes the manager reporting view easier to explain during demo and helps satisfy the reporting-related backlog items.

### Accessibility Improvements

Sprint 4 also improved accessibility and clarity:

- keyboard focus states are more visible
- payment and action areas are grouped more clearly
- reduced-motion support was added
- labels and feedback areas were improved for clearer interaction

## Testing Status

The automated backend test suite was expanded again in Sprint 4.

The current test suite covers:

- customer registration
- manager registration restriction
- login validation
- session restore and logout
- booking creation
- ending bookings
- extending bookings
- walk-in booking creation
- manager cancellation
- saved-card reuse
- price permissions
- issue submission, escalation, and resolution
- nearby store generation
- manager store creation, editing, and deletion
- manager scooter creation, price update, and deletion
- generated booking route data
- weekly statistics output
- static frontend delivery

Latest result:

```text
Ran 29 tests
OK
```

## Challenges and Resolutions

The main Sprint 4 challenges were:

- aligning frontend password hashing with backend password verification
- introducing payment fields without making the booking form too heavy
- storing faster-booking card information without storing full card details
- keeping booking statistics aligned with discounts and time-based bookings
- expanding manager functionality without making the portal confusing

The team resolved these issues by:

- normalising password handling on both frontend and backend
- keeping payment simulated and lightweight
- storing only masked card data and a token
- calculating reports on the backend rather than the frontend
- placing reporting in a dedicated manager section

## Lessons Learned

The main lessons from Sprint 4 were:

- security-related changes need consistent handling between frontend and backend
- business features such as discounts and payment have to be reflected in reporting as well
- separate manager sections make operational features easier to explain
- final sprint work is not only about adding features, but also about making them presentation-ready
- automated tests are especially valuable when final sprint changes affect login and booking logic

## Final Sprint Position

By the end of Sprint 4, the system includes:

- customer registration and login
- secure password storage
- store-based scooter browsing on a real map
- simulated payment and booking confirmation
- booking history and route tracking
- booking extension
- issue reporting and high-priority issue handling
- walk-in booking support
- manager statistics and reporting
- manager store, scooter, user, and issue tools

The remaining work is mostly final evidence preparation rather than major functional development.