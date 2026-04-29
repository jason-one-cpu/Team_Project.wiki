## Overview

The project uses SQLite as the main persistent storage layer. The database is automatically created when the application starts if the database file does not already exist.

The system currently stores information for:

- users
- stores
- scooters
- bookings
- issues
- GPS logs
- email logs
- pricing rules

## Entity Summary

### Users

The `users` table stores registered account information.

Important fields:

- `code`: unique account code
- `role`: customer or manager
- `name`
- `email`
- `password`: hashed value, not plain text
- `account_type`: standard, student, or senior
- `card_brand`
- `card_last4`
- `card_token`

Purpose:

- login and role control
- discount eligibility
- faster repeat booking through saved masked card details

### Stores

The `stores` table stores pickup and operational store locations.

Important fields:

- `id`
- `name`
- `latitude`
- `longitude`

Purpose:

- map-based pickup-store browsing
- manager-side store operations

### Scooters

The `scooters` table stores each scooter and its current operational state.

Important fields:

- `code`
- `store_id`
- `location`
- `latitude`
- `longitude`
- `battery`
- `hourly_price`
- `available`

Purpose:

- customer booking selection
- fleet availability display
- route starting point
- manager price and fleet control

### Bookings

The `bookings` table stores rental activity.

Important fields:

- `customer_name`
- `customer_email`
- `is_guest`
- `scooter_code`
- `start_time`
- `end_time`
- `start_latitude`
- `start_longitude`
- `start_battery`
- `duration_hours`
- `price`
- `status`
- `payment_status`
- `payment_method`
- `discount_type`
- `discount_rate`
- `confirmation_reference`
- `confirmation_email_status`

Purpose:

- booking history
- revenue calculation
- route generation
- payment evidence
- guest/walk-in support
- statistics and reporting

### Issues

The `issues` table stores customer-reported problems.

Important fields:

- `scooter_code`
- `description`
- `priority`
- `status`

Purpose:

- issue reporting
- escalation
- manager filtering for high priority issues

### GPS Logs

The `gps_logs` table stores simulated route history.

Important fields:

- `booking_id`
- `logged_at`
- `latitude`
- `longitude`
- `battery`

Purpose:

- route playback
- battery tracking over time
- history evidence for bookings

### Email Logs

The `email_logs` table stores simulated booking confirmation messages.

Important fields:

- `booking_id`
- `recipient`
- `subject`
- `body`
- `status`
- `sent_at`

Purpose:

- simulated confirmation workflow
- evidence for booking confirmation feature

### Prices

The `prices` table stores default duration-based pricing reference values.

Important fields:

- `duration_hours`
- `price`

Purpose:

- support standard rental categories
- support manager pricing configuration

## Relationships

The main logical relationships are:

- one store can contain many scooters
- one scooter can appear in many bookings over time
- one booking belongs to one scooter
- one booking can generate many GPS logs
- one booking can generate one or more email logs
- one user can create many bookings
- one scooter can receive many issue records

## Data Modelling Decisions

The team made the following design decisions:

- keep the schema simple enough for a coursework-scale project
- use SQLite for easy local startup and demonstration
- store route history in a separate table instead of recalculating from scratch each time
- keep user email in plain text for login identification, but hash password storage
- store only masked card information and token data rather than raw card numbers
- support both registered bookings and manager-created guest bookings

## Data Integrity Controls

Important controls in the current design:

- manager registration is blocked from the public form
- active bookings prevent unsafe store or scooter deletion
- scooter availability is updated when bookings are created, ended, or cancelled
- issue escalation and resolution update issue state explicitly
- seeded accounts are created through the same password hashing logic

## Evidence

The SQLite schema and initialisation logic are implemented in:

- `backend/server.py`

This file also contains database migration-style checks for later schema additions during the sprint process.
