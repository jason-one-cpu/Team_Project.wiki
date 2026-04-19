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
