## Overview

CityHop is an e-scooter hiring application with separate customer and manager workflows.

The system provides:

- customer registration and login
- map-based scooter booking
- booking history and route viewing
- issue reporting
- manager tools for store, scooter, user, issue, and statistics management

## Startup

### Start the project

From the project root, run:

```powershell
python backend/server.py
```

Then open:

```text
http://127.0.0.1:8000
```

### Run tests

```powershell
python -m unittest discover -s tests -v
```

## Default Accounts

### Manager

- username/email: `admin`
- password: `admin`

### Demo customer

- email: `demo@cityhop.app`
- password: `demo`

## Customer User Guide

### 1. Register

The customer can:

- choose account type
- enter name, email, and password
- create a new customer account

Available account types:

- standard
- student
- senior citizen

### 2. Login

The customer enters:

- email
- password

After login, the customer enters the Customer Portal.

### 3. Browse scooters

In the Products page:

- view pickup stores on the map
- allow browser geolocation or use the default fallback location
- select a store
- view available scooters for that store on the right side
- choose a scooter and press `Book`

### 4. Create a booking

In Create Booking:

- review the selected scooter
- choose start time
- choose end time
- review estimated duration
- review estimated cost
- complete the simulated card payment
- optionally save masked card details for faster future booking

### 5. Payment and discounts

The customer can:

- use a new simulated card
- reuse a saved card if available

Possible discounts:

- frequent user discount
- student discount
- senior discount

The booking estimate section shows the current discount effect.

### 6. Booking history

In Booking History:

- see only the current customer's bookings
- review booking time, price, status, and confirmation info
- extend an active booking
- end an active booking
- open route tracking for a booking

### 7. Report an issue

In Issues:

- choose a scooter
- write a short issue description
- submit the issue

The issue is stored for manager review and may be prioritised.

## Manager User Guide

### 1. Login

Managers cannot register through the public form.

They must log in using the manager account.

### 2. Store Manager

Managers can:

- create a store by clicking a point on the map
- edit store name and coordinates
- delete stores if they have no scooters with active bookings

### 3. Scooter Manager

Managers can:

- select a store
- add a scooter to that store
- set scooter battery
- set scooter hourly price
- update scooter hourly price
- delete scooters if they do not have active bookings

### 4. User Manager

Managers can:

- view registered users
- expand a user row to view the user's order history
- create a walk-in booking for an unregistered guest

### 5. Issue Manager

Managers can:

- view all reported issues
- escalate an issue to High priority
- resolve an open issue
- review high-priority issues in a separate list

### 6. Statistics

Managers can:

- view weekly income grouped by rental option
- view combined daily income over the latest seven days
- inspect graphical chart views for both summaries

## Notes and Limitations

- payment and email are simulated for coursework purposes
- route and battery updates are simulated and stored in SQLite
- map display depends on internet access for Leaflet/OpenStreetMap tiles
- multi-client access is supported by the architecture, but advanced stress testing is limited
