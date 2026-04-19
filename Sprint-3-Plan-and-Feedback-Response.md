# Sprint 3 Plan and Feedback Response

**Date:** 2026-04-14

## Purpose

This document records the team's response to the latest project feedback and translates that feedback into Sprint 3 development priorities.

## Key Feedback Interpreted for Sprint 3

### 1. Interface language should be consistent

The software interface should use one language consistently. The team agreed that the current project should use **English only** across the user interface, labels, feedback messages, booking flow, issue handling, and management functions.

### 2. Business model should be made clearer

The feedback suggests that the project should present a clearer business model. The team identified two possible business directions:

- **Sharing scooters**
- **Walk-in and rent**

For Sprint 3, the team decided to focus mainly on the **sharing scooters** model because it fits the current system structure better. This model supports:

- live fleet visibility
- scooter location display
- battery-aware operations
- app-based booking and return
- manager-side deployment and charging decisions

The **walk-in and rent** model is still useful as a possible extension, but it is not the main implementation focus for Sprint 3.

### 3. GPS and battery monitoring should become more realistic

The feedback highlights that scooters in a sharing model should support:

- real-time GPS tracking
- ride distance tracking
- battery status monitoring
- communication of those values back to the management side

The team agreed that Sprint 3 should improve the simulation of these ideas by:

- showing scooters on a map
- making scooter location data more central to the product
- displaying battery status clearly
- preparing the data model so that future work could support distance and live state updates

### 4. Registration flow should reflect a business context

The feedback highlights different registration expectations in different contexts:

- **China context:** real-name registration
- **UK context:** card binding

The team agreed that the current prototype should stay within a **UK context**. Therefore, later account-related work should move toward:

- account identity
- payment method or card details placeholder
- policy and charging-related communication

Sprint 3 will not build a real payment system, but it should prepare the interface and process assumptions more clearly.

### 5. Return flow should be more realistic

The feedback highlights that returning a scooter should involve:

- allowed return location checks
- battery state awareness
- condition checks
- possible damage reporting

The team agreed that the current "end booking" flow is too simple for the final direction. Sprint 3 should improve it by planning for:

- designated return area logic
- booking end checks
- issue or damage reporting during return
- clearer manager visibility of returned scooters

### 6. Manager responsibilities should be richer

The feedback suggests that the backend and management side should consider:

- automatic charging-related logic
- deployment and collection planning
- staff management for deployment or collection
- fault vehicle management

The team agreed that Sprint 3 should expand the manager side by improving:

- fleet map visibility
- booking and issue management
- battery-aware scooter overview
- operational decision support

### 7. Product page should be more commercial

The feedback recommends that the booking page should include:

- scooter image
- performance description
- larger or expanded image display
- model switching with pricing updates

The team agreed that Sprint 3 should improve the scooter product presentation. This should include:

- scooter model information
- richer scooter descriptions
- image support where possible
- clearer pricing updates when scooter type changes

### 8. Safety and legal responsibility should be acknowledged

The feedback reminds the team that safety responsibilities should be considered, such as:

- insurance
- disclaimer statements
- user responsibility during use

The team agreed that Sprint 3 should introduce at least a simple product-level policy statement or disclaimer area to reflect this requirement.

## Sprint 3 Development Priorities

Based on the feedback, Sprint 3 should focus on the following priorities:

1. unify the whole user interface in English
2. strengthen the sharing-scooter business model
3. improve real map-based scooter visibility
4. expand scooter battery and location presentation
5. improve booking end and return logic
6. enrich manager fleet and issue management
7. improve scooter product presentation
8. prepare policy and safety disclaimer content

## Suggested Sprint 3 Deliverables

- consistent English interface text
- map-based fleet interface
- improved scooter details and product view
- stronger booking completion and return logic
- richer manager operations interface
- clearer business model description in documentation
- safety and responsibility statement in the interface or documentation

## Out of Scope for Sprint 3

The following ideas are recognised as valuable but may be deferred to Sprint 4 or later if needed:

- real credit card processing
- real GPS hardware integration
- real communication module integration
- full staff scheduling for deployment teams
- 3D scooter rotation
- complete insurance workflow
