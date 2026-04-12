# Sprint 2 Plan and Design

## Sprint Goal

The goal of Sprint 2 is to begin the main implementation stage of the project and deliver the first meaningful functional version of the e-scooter hiring system.

This sprint focuses on turning the preparation work from Sprint 1 into actual system features, technical structure, and the first working customer and manager flows.

## Sprint 2 Priorities

The team agreed that the highest-priority tasks for Sprint 2 are:

- database schema design
- lightweight backend structure
- user registration and login
- scooter list and availability view
- booking creation flow
- booking history and booking summary
- issue reporting
- initial manager dashboard
- basic test case preparation

## Selected Backlog Focus

The following backlog items are the most relevant for Sprint 2:

- Support user accounts and user login
- View hire options and cost
- Book an e-scooter
- Store booking confirmation and display on demand
- Display scooter list availability
- Send short feedback for issues and faults
- Configure e-scooter details and costs
- View income-related information for management use

## Sprint 2 Deliverables

By the end of Sprint 2, the team aims to produce:

- an initial backend structure
- a first working booking flow
- a scooter availability view
- a basic issue reporting feature
- an initial manager-side dashboard
- documented test cases for key functionality
- updated GitHub issues, wiki pages, and meeting records

## System Design Direction

### Architecture

The team intends to build a client-server application. Sprint 2 should establish the first practical version of this structure.

The planned architecture includes:

- a customer-facing interface
- a manager-facing interface
- backend logic for users, scooters, bookings, and issues
- persistent storage for project data

### Data Model Direction

The database design in Sprint 2 should cover at least:

- users
- scooters
- bookings
- reported issues
- pricing information

The data model should be simple enough to implement within the sprint, but flexible enough to support later improvements in Sprint 3 and Sprint 4.

### Front-End Direction

The front end should aim to make the core customer flow easy to demonstrate:

- register or log in
- view scooters
- create a booking
- view booking information
- report an issue

The manager-side interface should provide:

- booking summary
- revenue summary
- fleet availability summary
- issue summary

### Testing Direction

Sprint 2 should begin structured testing rather than leaving testing until the final stage.

The first test focus should include:

- booking creation
- scooter availability updates
- issue submission
- basic account access flow

## Risks and Controls

### Risks

- the team may try to implement too many features too early
- technical choices may become too complex for the sprint timescale
- backend and frontend work may become disconnected
- documentation may fall behind implementation

### Controls

- keep Sprint 2 focused on core features
- document technical decisions clearly
- use GitHub issues to track progress and ownership
- update meeting notes and wiki records regularly

## Planned Evidence for Sprint 2

The team plans to record Sprint 2 progress through:

- GitHub issue activity
- code commits and version control history
- updated wiki pages
- meeting records
- basic testing notes
- a working demo of core functionality
