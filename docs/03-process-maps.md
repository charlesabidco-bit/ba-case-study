# 3. Current and Future State Process Maps

> Fictional case study.

The process mapped here is **service change to completed pickup to invoice**: what happens from the moment a customer asks for something until it is billed.

## Current state (as is)

```mermaid
flowchart TD
    subgraph Customer
        A(["Customer calls or emails a request"])
        Z(["Customer calls: was I skipped?"])
    end
    subgraph CSR["Customer service"]
        B["Log request in CRM"]
        C["Email service change to dispatch"]
        Y["Call dispatch to ask about the stop"]
    end
    subgraph Dispatch
        D["Retype change into route spreadsheet"]
        E["Print next-day route sheets"]
        X["Phone or radio the driver"]
    end
    subgraph Driver
        F["Run route from paper sheet"]
        G{"Problem at stop?"}
        H["Write note on sheet: blocked, overweight, extra bags"]
        I["Return sheets to office at end of day"]
    end
    subgraph Billing
        J["Sort returned sheets"]
        K["Key extra charges into billing"]
        L(["Invoice sent"])
    end

    A --> B --> C --> D --> E --> F --> G
    G -- No --> I
    G -- Yes --> H --> I
    I --> J --> K --> L
    Z --> Y --> X --> Y

    classDef pain fill:#fde2e1,stroke:#c0392b,color:#000;
    class C,D,H,J,K,Y,X pain
```

### Pain points (shaded red above)

| # | Step | Pain point | Effect |
|---|---|---|---|
| P1 | Email change to dispatch | Changes sent after 2 pm miss the next day's sheets | Missed or wrong pickups |
| P2 | Retype into spreadsheet | About 1,100 changes a month keyed twice; typos in addresses and container sizes | Errors, 25 dispatcher hours a week |
| P3 | Write note on sheet | No photo or time stamp, so charges are disputed | Credits issued, lost revenue |
| P4 | Sort and key sheets | Sheets arrive late or get lost; average 9 business days to invoice | Late cash, an estimated 12% of charges never billed |
| P5 | Status calls | CSR has no visibility, calls dispatch, dispatch radios the driver | Long calls, 60% of status calls transferred |

## Future state (to be)

```mermaid
flowchart TD
    subgraph Customer
        A(["Customer calls or emails a request"])
        Z(["Customer calls: was I skipped?"])
    end
    subgraph CSR["Customer service"]
        B["Log request in CRM"]
        Y["Check live stop status and photo"]
    end
    subgraph Platform["Field Operations Platform"]
        C["Change synced from CRM automatically"]
        D["Stop added to route; same-day changes flagged to dispatch"]
        P["Exception and charge recorded with photo, time and GPS"]
    end
    subgraph Dispatch
        E["Monitor live route board"]
        X["Reassign stops if a truck falls behind"]
    end
    subgraph Driver
        F["Run route from tablet"]
        G{"Problem at stop?"}
        H["Tap exception and take photo"]
        I["Tap complete"]
    end
    subgraph Billing
        K["Review charges flagged for approval"]
        L(["Invoice line created automatically"])
    end

    A --> B --> C --> D --> F --> G
    G -- No --> I
    G -- Yes --> H --> P
    P --> K --> L
    D --> E --> X --> F
    Z --> Y

    classDef new fill:#e1f5e8,stroke:#1e8449,color:#000;
    class C,D,P,Y,H,L new
```

## Gap analysis

| Area | Current | Future | Gap to close | Requirement |
|---|---|---|---|---|
| Service changes | Emailed, retyped | Synced from CRM | CRM to platform integration | FR-01, FR-02 |
| Route list | Paper, printed nightly | Tablet, updated live | In-cab app, offline mode | FR-05, NFR-02 |
| Exceptions | Handwritten note | Coded exception with photo, time, GPS | Exception codes, photo capture | FR-07, FR-08 |
| Extra charges | Keyed from paper | Created automatically, approval for high values | Platform to billing integration, approval rule | FR-10 to FR-12, BRULE-03 |
| Route progress | Unknown until end of day | Live board | Dispatch board, alerts | FR-13 to FR-15 |
| Status calls | Transferred to dispatch | Answered by CSR | Read-only CSR view | FR-17, FR-18 |
| Route data | Spreadsheet, inconsistent | Clean master data in the platform | Cleanup and migration | [Data migration mapping](06-data-migration-mapping.md) |
