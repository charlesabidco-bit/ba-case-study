# 1. Business Case and Scope

> Fictional case study. Harbor & Pine Waste Services, its people and all figures are invented to demonstrate business analysis practice.

## Background

Harbor & Pine Waste Services is a regional waste and recycling hauler with three yards, 85 daily routes and about 40,000 residential and commercial customers. Drivers work from printed route sheets. Customer service representatives (CSRs) email service changes to dispatch, and dispatchers retype them into a shared spreadsheet that feeds the next day's route sheets. Extra-service charges (extra bags, overweight containers, contamination) are written on paper by drivers and keyed into billing when the sheets come back to the office.

## Problem statement

Because route information moves on paper and by email, Harbor & Pine:

- **misses pickups it doesn't know about** until the customer calls (about 310 complaints a month)
- **bills extra services late or not at all**, averaging 9 business days from service to invoice, with an estimated 12% of charges never billed
- **cannot tell a customer where their truck is**, so CSRs call dispatch for about 60% of "was I skipped?" calls
- **spends roughly 25 dispatcher hours a week** retyping service changes

## Business objectives

| ID | Objective | Measure | Baseline | Target | By |
|---|---|---|---|---|---|
| OBJ-1 | Reduce missed pickups | Missed-pickup complaints per month | 310 | 215 (−30%) | 6 months after go-live |
| OBJ-2 | Bill extra services faster and completely | Business days from service to invoice line | 9 | 2 or fewer for 95% of charges | 3 months after go-live |
| OBJ-3 | End manual retyping of service changes | Service changes keyed twice | about 1,100 a month | 0 | At go-live |
| OBJ-4 | Let CSRs answer status calls on the first contact | Status calls transferred to dispatch | 60% | under 10% | 3 months after go-live |

## Proposed solution

Roll out a **Field Operations Platform**: a tablet app in every truck, a live dispatch board, and an integration with the existing billing system. The platform is a configured off-the-shelf product, so this project is about requirements, configuration, data migration, integration and change management, not custom software development.

## Scope

**In scope (Phase 1)**

- In-cab tablet app: digital route list, stop completion, exceptions with photos (blocked, not out, overweight, contamination)
- Dispatch board: live route progress, reassigning stops between trucks, same-day service changes
- CSR view: stop status and photos, read-only
- Integration: service changes from the CRM to the platform; completed extra services from the platform to billing
- Data migration: customers, service locations, containers and route sequences from the spreadsheet
- Training and cutover for 3 yards, 85 routes

**Out of scope (candidates for Phase 2)**

- Automated route optimization
- Customer self-service portal and text alerts
- Fleet maintenance and telematics
- Driver payroll and timekeeping

## Assumptions

- The billing system can accept invoice lines through its existing import API.
- Every truck has mobile data coverage on at least 95% of its route; the app must work offline for the rest.
- Drivers are paid for training time.

## Constraints

- Go-live cannot fall in November or December (holiday volume).
- Budget is fixed for Phase 1; changes go through the change control board.
- Rollout is one yard at a time, starting with the smallest yard as a pilot.

## Key risks

| Risk | Likelihood | Impact | Response |
|---|---|---|---|
| Drivers don't adopt the tablet and keep using paper | Medium | High | Involve 2 lead drivers per yard in design and UAT; keep paper backup for the first 2 weeks only |
| Route data in the spreadsheet is incomplete or wrong | High | High | Data profiling and cleanup sprint before migration; route-by-route sign-off by supervisors |
| Billing integration delays extra-service invoicing | Medium | High | Daily reconciliation report during hypercare; manual fallback import |
| Dead zones cause lost stop updates | Medium | Medium | Offline mode with automatic sync is a must-have requirement (NFR-02) |
