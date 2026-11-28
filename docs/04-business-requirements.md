# 4. Business Requirements Document (BRD)

> Fictional case study. Version 1.0, approved by the sponsor after review by all process owners.

Priority uses MoSCoW: **M** must have, **S** should have, **C** could have, **W** won't have in Phase 1.

## 4.1 Business requirements

| ID | Requirement | Objective |
|---|---|---|
| BR-01 | Service changes must reach the driver's route without being retyped. | OBJ-1, OBJ-3 |
| BR-02 | Drivers must record the outcome of every stop at the stop. | OBJ-1 |
| BR-03 | Extra services must be captured with evidence and billed within 2 business days. | OBJ-2 |
| BR-04 | Dispatch must see route progress during the day and act before a stop is missed. | OBJ-1 |
| BR-05 | CSRs must see the status of any stop without contacting dispatch. | OBJ-4 |
| BR-06 | The in-cab app must not require driver interaction while the truck is moving. | Safety |

## 4.2 Functional requirements

| ID | Requirement | BR | Priority |
|---|---|---|---|
| FR-01 | The system shall receive new, changed and cancelled services from the CRM within 5 minutes. | BR-01 | M |
| FR-02 | The system shall add a change received before the route starts to that day's route in its correct sequence position. | BR-01 | M |
| FR-03 | The system shall flag same-day changes received after a route has started for dispatcher approval. | BR-01 | M |
| FR-04 | The system shall reject a CRM change with an invalid address or container type and send it back to the CRM with a reason. | BR-01 | S |
| FR-05 | The tablet app shall show the driver's stops in sequence with address, container size, quantity and service notes. | BR-02 | M |
| FR-06 | The driver shall be able to mark a stop complete with one tap. | BR-02 | M |
| FR-07 | The driver shall be able to record an exception from a fixed list: blocked, not out, overweight, extra bags, contamination, damaged container. | BR-02, BR-03 | M |
| FR-08 | The app shall require a photo for blocked, overweight, contamination and damaged container exceptions, and store it with time and GPS location. | BR-03 | M |
| FR-09 | The driver shall be able to enter the quantity for extra bags and the estimated weight for overweight exceptions. | BR-03 | M |
| FR-10 | The system shall create a billing charge for each chargeable exception using the customer's contracted rate. | BR-03 | M |
| FR-11 | The system shall send approved charges to the billing system at least once each business day. | BR-03 | M |
| FR-12 | The system shall route charges above the approval threshold to a billing approver before sending. | BR-03 | S |
| FR-13 | The dispatch board shall show each route's percentage complete and expected finish time, refreshed at least every 2 minutes. | BR-04 | M |
| FR-14 | The system shall alert dispatch when a route is projected to finish more than 60 minutes late. | BR-04 | S |
| FR-15 | A dispatcher shall be able to move one or more stops from one route to another during the day. | BR-04 | M |
| FR-16 | The system shall record every stop reassignment with user, time and reason. | BR-04 | S |
| FR-17 | CSRs shall be able to search a customer and see today's stop status, completion time, exception and photo. | BR-05 | M |
| FR-18 | The CSR view shall be read-only. | BR-05 | M |
| FR-19 | The app shall lock data entry when the truck's speed is above 5 mph. | BR-06 | M |
| FR-20 | The system shall produce a daily reconciliation report comparing chargeable exceptions to charges received by billing. | BR-03 | M |
| FR-21 | The system shall let a customer receive a text when their pickup is complete. | BR-05 | W |

## 4.3 Non-functional requirements

| ID | Category | Requirement | Priority |
|---|---|---|---|
| NFR-01 | Usability | A trained driver shall complete a normal stop in 2 taps or fewer. | M |
| NFR-02 | Availability | The app shall work offline and sync automatically within 2 minutes of regaining a signal, with no data loss. | M |
| NFR-03 | Performance | Dispatch board views shall load in under 3 seconds for all 85 routes. | M |
| NFR-04 | Security | Users shall sign in with company single sign-on; access is role-based (driver, dispatcher, CSR, billing, admin). | M |
| NFR-05 | Data retention | Stop photos shall be kept for at least 24 months for dispute resolution. | M |
| NFR-06 | Audit | Changes to charges shall be logged with user, time, old value and new value. | M |
| NFR-07 | Reliability | Integration failures shall be retried automatically and raise an alert to IT after 3 failed attempts. | M |
| NFR-08 | Accessibility | Tablet screens shall be readable in direct sunlight and usable with work gloves (minimum 12 mm touch targets). | S |

## 4.4 Business rules

| ID | Rule |
|---|---|
| BRULE-01 | A stop not marked complete or excepted by the end of its route counts as missed. |
| BRULE-02 | "Not out" and "blocked" stops are not chargeable unless the customer's contract has a return-trip fee. |
| BRULE-03 | Any single charge above $150, or contamination charges for a customer's 3rd time in 90 days, needs billing approval. |
| BRULE-04 | An exception without a required photo cannot be saved. |
| BRULE-05 | A charge can only be voided by billing, with a reason code. |

## 4.5 Data requirements

| Entity | Key fields | Owner | Source at go-live |
|---|---|---|---|
| Customer | Account number, name, billing contact | Billing | CRM |
| Service location | Location ID, address, GPS point, access notes | Customer service | Spreadsheet, then CRM |
| Container | Container ID, type, size, quantity | Operations | Spreadsheet |
| Service | Location, container, frequency, day of week, route, sequence | Dispatch | Spreadsheet |
| Rate | Customer, charge type, price | Billing | Billing system |
| Stop event | Route, stop, status, exception code, time, GPS, photo | Platform | Created by the app |

Field-level mapping is in the [data migration mapping](06-data-migration-mapping.md).
