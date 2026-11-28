# 5. User Stories and Acceptance Criteria

> Fictional case study. Stories are grouped by epic. Acceptance criteria use Given / When / Then so they can be turned straight into UAT test cases.

## Epic E1: Service changes without retyping

### US-01 Sync service changes from the CRM
**As a** dispatcher, **I want** service changes logged by customer service to appear on routes automatically, **so that** I no longer retype them.

Priority: Must | Traces to: FR-01, FR-02 | Tested by: TC-01

- **Given** a CSR adds a new weekly service in the CRM for a location on Route 12
  **When** 5 minutes have passed
  **Then** the stop appears on Route 12 for its next service day in the correct sequence position.
- **Given** a CSR cancels a service in the CRM
  **When** the change syncs
  **Then** the stop is removed from all future routes and the cancellation is logged.

### US-02 Approve same-day changes
**As a** dispatcher, **I want** changes that arrive after a route has started to wait for my approval, **so that** drivers aren't sent back across town without me knowing.

Priority: Must | Traces to: FR-03 | Tested by: TC-02

- **Given** Route 12 has started
  **When** a new stop for Route 12 arrives from the CRM
  **Then** the stop is shown in the dispatcher's approval queue and is not on the driver's tablet.
- **Given** a stop is in the approval queue
  **When** the dispatcher approves it and picks a route
  **Then** it appears on that route's tablet within 1 minute.

### US-03 Reject bad data at the source
**As a** CSR, **I want** to be told when a change can't be accepted, **so that** I can fix it while the customer is still on the phone or the same day.

Priority: Should | Traces to: FR-04 | Tested by: TC-03

- **Given** a change has a container type that doesn't exist in the platform
  **When** it is sent from the CRM
  **Then** it is rejected and the CRM record shows the reason "Unknown container type".

## Epic E2: Running the route on the tablet

### US-04 See my route
**As a** driver, **I want** my stops in order with the address, container and notes, **so that** I can run my route without a paper sheet.

Priority: Must | Traces to: FR-05, NFR-01 | Tested by: TC-04

- **Given** I sign in on the tablet at the start of my shift
  **When** I open today's route
  **Then** I see every stop in sequence with address, container size, quantity and service notes.

### US-05 Complete a stop
**As a** driver, **I want** to complete a stop with one tap, **so that** the app doesn't slow me down.

Priority: Must | Traces to: FR-06, NFR-01 | Tested by: TC-05

- **Given** I am stopped at the next stop
  **When** I tap Complete
  **Then** the stop is marked complete with the time and GPS location, and the next stop is shown.

### US-06 Record a problem with proof
**As a** driver, **I want** to record a blocked or overweight container with a photo, **so that** the customer can't dispute it and I'm not blamed for a missed pickup.

Priority: Must | Traces to: FR-07, FR-08, BRULE-04 | Tested by: TC-06, TC-07

- **Given** a container is blocked by a parked car
  **When** I choose the Blocked exception
  **Then** the app opens the camera and does not let me save until a photo is taken.
- **Given** I have taken the photo
  **When** I save the exception
  **Then** it is stored with the time, GPS location and my driver ID.

### US-07 Work without signal
**As a** driver, **I want** the app to keep working in dead zones, **so that** I never lose a completed stop.

Priority: Must | Traces to: NFR-02 | Tested by: TC-08

- **Given** the tablet has no signal
  **When** I complete 10 stops and record 1 exception
  **Then** all 11 updates are saved on the tablet
  **And** they sync within 2 minutes of the signal returning, in the order they happened.

### US-08 No typing while driving
**As the** safety manager, **I want** data entry locked while the truck moves, **so that** drivers are not distracted.

Priority: Must | Traces to: FR-19 | Tested by: TC-09

- **Given** the truck is moving faster than 5 mph
  **When** the driver tries to tap Complete or open an exception
  **Then** the action is blocked and the screen shows "Stop the vehicle to continue".

## Epic E3: Billing extra services

### US-09 Turn exceptions into charges
**As a** billing specialist, **I want** chargeable exceptions to become charges at the customer's contracted rate, **so that** nothing is keyed by hand.

Priority: Must | Traces to: FR-09, FR-10, FR-11, BRULE-02 | Tested by: TC-10

- **Given** a driver records 3 extra bags for a customer whose rate is $4 per bag
  **When** the next billing sync runs
  **Then** a $12 charge for that customer and service date is sent to billing.
- **Given** a driver records a Not Out exception for a customer with no return-trip fee
  **When** the billing sync runs
  **Then** no charge is created.

### US-10 Approve large charges
**As a** billing manager, **I want** high-value or repeat contamination charges held for review, **so that** we don't send a surprise invoice by mistake.

Priority: Should | Traces to: FR-12, BRULE-03 | Tested by: TC-11

- **Given** an overweight charge of $180
  **When** it is created
  **Then** it waits in the approval queue with the photo and is not sent until approved.

### US-11 Reconcile every day
**As a** billing manager, **I want** a daily report comparing chargeable exceptions to charges received in billing, **so that** I can prove nothing was lost.

Priority: Must | Traces to: FR-20 | Tested by: TC-12

- **Given** yesterday had 240 chargeable exceptions
  **When** I open the reconciliation report
  **Then** it shows 240 exceptions, the number received by billing, and lists any difference by stop.

## Epic E4: Visibility for dispatch and customer service

### US-12 Watch routes live
**As a** dispatcher, **I want** to see every route's progress and be alerted when one is running late, **so that** I can move stops before they are missed.

Priority: Must | Traces to: FR-13, FR-14, FR-15, FR-16 | Tested by: TC-13, TC-14

- **Given** Route 7 is projected to finish 75 minutes late
  **When** the board refreshes
  **Then** Route 7 is highlighted and an alert appears.
- **Given** I select 8 stops on Route 7
  **When** I move them to Route 9 with the reason "Route 7 behind"
  **Then** they disappear from Route 7's tablet, appear on Route 9's tablet, and the move is logged.

### US-13 Answer "was I skipped?"
**As a** CSR, **I want** to look up a customer and see today's stop status and photo, **so that** I can answer on the first call.

Priority: Must | Traces to: FR-17, FR-18 | Tested by: TC-15

- **Given** a customer calls about a missed pickup
  **When** I search their account
  **Then** I see the stop status, the completion or exception time, the exception reason and photo
  **And** I cannot change any of it.

## Backlog summary

| Epic | Stories | Must | Should |
|---|---|---|---|
| E1 Service changes | 3 | 2 | 1 |
| E2 Running the route | 5 | 5 | 0 |
| E3 Billing extra services | 3 | 2 | 1 |
| E4 Visibility | 2 | 2 | 0 |
| **Total** | **13** | **11** | **2** |
