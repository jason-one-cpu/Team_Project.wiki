## Purpose

These notes are intended to support the final Gradescope team reflection section.

The reflection should focus on:

- communication
- conflict
- decision making
- time management
- technical challenges

## Communication

The team communication improved across the sprints.

During Sprint 1, communication focused on initial organisation, Belbin roles, and setting up the GitHub environment. In later sprints, communication became more implementation-focused, especially when frontend and backend changes had to be aligned.

Useful reflection points:

- regular meetings helped divide the work more clearly
- the team used sprint planning and task allocation notes to reduce confusion
- GitHub issues and wiki pages helped keep implementation and documentation connected
- frontend and backend coordination was especially important for booking, route display, and manager tools

## Conflict

The project did not require major personal conflict resolution, but there were technical disagreements and design trade-offs.

Useful reflection points:

- some discussion was needed about whether the project should stay simple or become more realistic
- the team had to choose between fast implementation and more complete business features
- disagreements were handled by comparing features against the brief and marking scheme rather than treating them as personal disagreements

## Decision Making

Several important decisions shaped the project:

- use a store-based scooter-sharing model rather than only individual scooter browsing
- use Python standard library plus SQLite instead of Flask or heavier frameworks
- separate customer and manager portals
- use simulated GPS, payment, and email rather than external integrations
- prioritise high-value backlog items before final polish

Useful reflection points:

- decisions were often guided by coursework requirements and demo practicality
- technical decisions balanced realism with implementation time
- using the marking criteria in Sprint 4 helped focus on missing but high-value features

## Time Management

Time management became more important in Sprint 3 and Sprint 4.

Useful reflection points:

- Sprint 1 mainly prepared the team and repository
- Sprint 2 established the first working architecture
- Sprint 3 expanded functionality heavily
- Sprint 4 focused on completion, process evidence, and final polish
- using sprint planning and task allocation helped reduce duplicated work
- backend testing helped save time by catching regression earlier

## Technical Challenges

Key technical challenges included:

- connecting frontend and backend without using Flask
- building route simulation and storing GPS history in SQLite
- handling manager CRUD features without breaking active bookings
- adding real map support with fallback behaviour
- aligning frontend password hashing and backend verification
- adding payment, saved-card logic, and statistics without overcomplicating the system

Useful reflection points:

- simple architecture choices reduced some complexity
- testing became more important as the system gained more manager features
- some UI interactions needed to be simplified to stay stable and demo-friendly

## Final Reflection Direction

A strong final reflection could emphasise that:

- the team became more coordinated as the project progressed
- role balance helped the team divide technical, organisational, and documentation work
- technical decisions were constrained by coursework scope and time
- the final sprints required balancing code quality, feature completeness, and demonstration readiness
