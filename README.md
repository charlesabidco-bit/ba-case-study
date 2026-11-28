# Business Analysis Case Study: Field Operations Platform Rollout

A complete set of business analysis deliverables for a fictional regional waste and recycling hauler replacing paper route sheets with an in-cab tablet app, a live dispatch board and a billing integration.

It follows a project from the business case through requirements, data migration and user acceptance testing to go-live, the way a business analyst or implementation consultant would document it.

> **Fictional case.** Harbor & Pine Waste Services, its people and all figures are invented. No real company, customer or system data is used.

## The problem in one paragraph

Harbor & Pine runs 85 routes from printed sheets. Service changes are emailed to dispatch and retyped, so changes get missed. Drivers write extra charges on paper, so billing takes 9 business days and about 12% of charges are never billed. Customer service can't see where a truck is, so most "was I skipped?" calls get transferred. The project's job is to fix all four with a configured off-the-shelf platform.

## Deliverables

| # | Document | What it shows |
|---|---|---|
| 1 | [Business case and scope](docs/01-business-case-and-scope.md) | Problem statement, measurable objectives with baselines and targets, in and out of scope, assumptions, constraints, risks |
| 2 | [Stakeholder analysis](docs/02-stakeholder-analysis.md) | Stakeholder register, power and interest grid, RACI, elicitation plan |
| 3 | [Process maps](docs/03-process-maps.md) | Current and future state swimlane diagrams, pain points, gap analysis |
| 4 | [Business requirements (BRD)](docs/04-business-requirements.md) | 6 business, 21 functional and 8 non-functional requirements, business rules, data requirements, MoSCoW priorities |
| 5 | [User stories](docs/05-user-stories.md) | 13 stories in 4 epics with Given / When / Then acceptance criteria |
| 6 | [Data migration mapping](docs/06-data-migration-mapping.md) | Profiling results, field-by-field source to target mapping, reconciliation rules |
| 7 | [Traceability matrix](docs/07-traceability-matrix.md) | Objective to requirement to story to test case, with coverage gaps called out |
| 8 | [UAT plan and go-live](docs/08-uat-plan-and-go-live.md) | Entry and exit criteria, 15 test cases, defect log, go-live checklist, benefits tracking |

## A look inside

The future-state process (from [process maps](docs/03-process-maps.md)): changes flow from the CRM to the driver's tablet, and exceptions flow from the tablet to billing, with no retyping in between.

```mermaid
flowchart LR
    A["CSR logs change in CRM"] --> B["Platform adds stop to route"]
    B --> C["Driver runs route on tablet"]
    C --> D{"Problem at stop?"}
    D -- No --> E["Tap complete"]
    D -- Yes --> F["Exception with photo, time and GPS"]
    F --> G["Charge at contracted rate"]
    G --> H["Invoice line in billing"]
    B --> I["Dispatch watches live board"]
    E --> J["CSR sees live status"]
    F --> J
```

Every requirement traces from a business objective to a test case, for example:

| Objective | Requirement | Story | Test |
|---|---|---|---|
| OBJ-2 Bill extra services within 2 days | FR-08 Photo, time and GPS required on exceptions | US-06 Record a problem with proof | TC-07 |

## Business analysis practice shown

Organized by the BABOK Guide knowledge areas:

- **Business analysis planning and monitoring:** stakeholder register, RACI, elicitation plan
- **Elicitation and collaboration:** workshops, ride-alongs, document analysis, prototype walkthroughs
- **Requirements life cycle management:** traceability matrix, MoSCoW prioritization, change control
- **Strategy analysis:** problem statement, current and future state, gap analysis, risks
- **Requirements analysis and design definition:** process models, BRD, business rules, data requirements, user stories with acceptance criteria
- **Solution evaluation:** UAT, defect management, go-live readiness, benefits tracking

All diagrams are written in Mermaid, so they render on GitHub and can be edited as text.

---

Part of my analytics portfolio. See also my [Power BI portfolio](https://charlesabidco-bit.github.io/Bi-portfolio/).
