# 2. Stakeholder Analysis

> Fictional case study. All names and roles are invented.

## Stakeholder register

| Stakeholder | Role in project | Main interest | Concerns | Engagement |
|---|---|---|---|---|
| Dana Ruiz, VP Operations | Sponsor | Fewer missed pickups, lower overtime | Disruption during rollout | Weekly steering update, approves scope changes |
| Marcus Lee, Dispatch Manager | Process owner, dispatch | Live view of every route | Losing control if the system is wrong | Requirements workshops, UAT lead for dispatch |
| Dispatchers (9) | Daily users | No more retyping | Learning curve at the busiest time of day | Workshops, early hands-on demos |
| Drivers (about 95) | Daily users | Simple app, no extra work per stop | Being tracked, slower stops | 2 lead drivers per yard in design and UAT, ride-alongs |
| Priya Shah, Customer Service Lead | Process owner, CSR | Answer status calls without transferring | Accuracy of what customers are told | Workshops, UAT for CSR view |
| Tom Becker, Billing and AR Manager | Process owner, billing | Bill every extra service, fast | Duplicate or wrong charges | Requirements and reconciliation sign-off |
| Lisa Park, IT Manager | Integration and security | Supportable, secure integration | Unplanned support load | Architecture review, NFR sign-off |
| Safety Manager | Advisor | Drivers not using tablets while driving | Distraction risk | Reviews in-cab design (BR-06) |
| CFO | Approver | Return on investment | Budget overrun | Monthly benefits report |
| Platform vendor PM | Delivery partner | Clear, stable requirements | Scope creep | Weekly delivery meeting |

## Power and interest

```mermaid
quadrantChart
    title Stakeholder power and interest
    x-axis Low interest --> High interest
    y-axis Low power --> High power
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed
    VP Operations: [0.9, 0.92]
    CFO: [0.35, 0.85]
    IT Manager: [0.6, 0.7]
    Dispatch Manager: [0.88, 0.68]
    Billing Manager: [0.8, 0.6]
    CSR Lead: [0.75, 0.45]
    Safety Manager: [0.4, 0.55]
    Dispatchers: [0.82, 0.3]
    Drivers: [0.7, 0.38]
    Vendor PM: [0.65, 0.22]
```

Drivers have low formal power but can sink the project by not adopting the app, so they are treated as "manage closely" in practice.

## RACI

R = responsible, A = accountable, C = consulted, I = informed

| Deliverable | BA | VP Ops | Dispatch Mgr | CSR Lead | Billing Mgr | IT Mgr | Vendor PM |
|---|---|---|---|---|---|---|---|
| Business case and scope | R | A | C | C | C | C | I |
| Current and future state process maps | R | I | A | C | C | I | C |
| Business requirements (BRD) | R | A | C | C | C | C | C |
| User stories and acceptance criteria | R | I | A | C | C | C | C |
| Data migration mapping | R | I | C | I | C | A | C |
| Platform configuration | C | I | C | I | I | C | R/A |
| UAT plan and sign-off | R | A | C | C | C | C | I |
| Go-live decision | C | A | C | C | C | C | C |

## Elicitation plan

| Technique | With whom | Purpose |
|---|---|---|
| Process workshops (3 x 2 hours) | Dispatch, CSR and billing leads | Map current state, agree future state |
| Ride-alongs (1 route per yard) | Drivers | See the real stop workflow, find in-cab constraints |
| Document analysis | Route sheets, the dispatch spreadsheet, a month of billing adjustments | Find data fields, volumes and error patterns |
| Interviews | IT manager, billing manager | Integration and reconciliation needs |
| Prototype walkthroughs | Lead drivers, dispatchers | Validate screens before configuration is locked |
