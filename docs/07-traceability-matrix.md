# 7. Requirements Traceability Matrix

> Fictional case study.

Each row traces a requirement back to the business objective it serves and forward to the user story and the UAT test case that proves it. Any requirement without a test, or any test without a requirement, shows up as a gap here.

| Objective | Business req. | Functional / non-functional req. | User story | Test case | Status |
|---|---|---|---|---|---|
| OBJ-1, OBJ-3 | BR-01 | FR-01 Receive CRM changes within 5 min | US-01 | TC-01 | Passed |
| OBJ-1, OBJ-3 | BR-01 | FR-02 Add change to route in sequence | US-01 | TC-01 | Passed |
| OBJ-1 | BR-01 | FR-03 Same-day changes need approval | US-02 | TC-02 | Passed |
| OBJ-3 | BR-01 | FR-04 Reject invalid changes back to CRM | US-03 | TC-03 | Passed after fix (DEF-04) |
| OBJ-1 | BR-02 | FR-05 Route list on tablet | US-04 | TC-04 | Passed |
| OBJ-1 | BR-02 | FR-06 One-tap completion | US-05 | TC-05 | Passed |
| OBJ-1 | BR-02 | NFR-01 Normal stop in 2 taps or fewer | US-04, US-05 | TC-05 | Passed |
| OBJ-1, OBJ-2 | BR-02, BR-03 | FR-07 Fixed exception list | US-06 | TC-06 | Passed |
| OBJ-2 | BR-03 | FR-08 Photo, time and GPS required | US-06 | TC-07 | Passed |
| OBJ-1 | BR-02 | NFR-02 Offline mode and sync | US-07 | TC-08 | Passed after fix (DEF-07) |
| Safety | BR-06 | FR-19 Lock entry above 5 mph | US-08 | TC-09 | Passed |
| OBJ-2 | BR-03 | FR-09 Quantity and weight entry | US-09 | TC-10 | Passed |
| OBJ-2 | BR-03 | FR-10 Charge at contracted rate | US-09 | TC-10 | Passed |
| OBJ-2 | BR-03 | FR-11 Daily sync to billing | US-09 | TC-10 | Passed |
| OBJ-2 | BR-03 | FR-12 Approval above threshold | US-10 | TC-11 | Passed |
| OBJ-2 | BR-03 | FR-20 Daily reconciliation report | US-11 | TC-12 | Passed |
| OBJ-1 | BR-04 | FR-13 Live route board | US-12 | TC-13 | Passed |
| OBJ-1 | BR-04 | FR-14 Late-route alert | US-12 | TC-13 | Passed |
| OBJ-1 | BR-04 | FR-15 Move stops between routes | US-12 | TC-14 | Passed |
| OBJ-1 | BR-04 | FR-16 Log reassignments | US-12 | TC-14 | Passed |
| OBJ-4 | BR-05 | FR-17 CSR stop lookup with photo | US-13 | TC-15 | Passed |
| OBJ-4 | BR-05 | FR-18 CSR view is read-only | US-13 | TC-15 | Passed |
| OBJ-4 | BR-05 | FR-21 Customer text alert | none | none | Deferred to Phase 2 (Won't have) |

## Coverage

- 22 of 23 functional and listed non-functional requirements are covered by at least one test case. FR-21 is out of Phase 1 by agreement with the sponsor.
- NFR-03 to NFR-08 are verified in the IT acceptance checklist (performance, security, retention, audit, integration retries, gloves and sunlight) rather than by business UAT.
