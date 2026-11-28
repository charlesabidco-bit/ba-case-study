# 6. Data Migration Mapping

> Fictional case study. Source fields come from the dispatch spreadsheet ("Route Master") that Harbor & Pine uses today.

## Approach

1. **Profile** the spreadsheet: counts, blanks, duplicates, invalid values.
2. **Clean** with route supervisors: fix or confirm every flagged row.
3. **Map and transform** into the platform's import templates (below).
4. **Load to test**, then reconcile counts and spot-check 5% of stops per route.
5. **Route sign-off** by each yard supervisor before the production load.

## Profiling results (illustrative)

| Check | Rows flagged | Resolution |
|---|---|---|
| Same address entered more than once with different spellings | 640 | Merge into one service location; keep the CRM account number as the key |
| Missing container size | 212 | Supervisors confirm from the last 2 route sheets |
| Container type not in the standard list (for example "96 gal", "96G", "96-gallon") | 1,480 | Map to the standard code `RC96` |
| Route sequence gaps or duplicates | 95 routes affected | Resequence in steps of 10 so stops can be inserted later |
| Address won't geocode | 310 | CSRs confirm with customers; GPS point placed manually |

## Field mapping

| Target entity | Target field | Source column | Transformation | Required |
|---|---|---|---|---|
| Service location | location_id | (generated) | `LOC-` + CRM account number + 3-digit suffix | Yes |
| Service location | account_number | Acct # | Trim; must exist in CRM | Yes |
| Service location | street_address | Address | Standardize to postal format (St, Ave), uppercase | Yes |
| Service location | city, state, zip | City, ST, Zip | Zip as 5-character text | Yes |
| Service location | latitude, longitude | (none) | Geocoded from the standardized address | Yes |
| Service location | access_notes | Notes | Keep text after "ACCESS:"; move the rest to service notes | No |
| Container | container_type | Can Type | Lookup table: "96 gal", "96G", "96-gallon" to `RC96`; "2yd", "2 YD" to `FL02` | Yes |
| Container | quantity | Qty | Integer, default 1 if blank and the type is residential | Yes |
| Service | frequency | Freq | "W" to `WEEKLY`, "EOW" to `BIWEEKLY`, "2X" to `TWICE_WEEKLY` | Yes |
| Service | service_day | Day | "Mon" to `MONDAY` and so on; twice-weekly services split into 2 rows | Yes |
| Service | route_id | Route | Yard prefix + route number, for example `N-12` | Yes |
| Service | sequence | Seq | Resequenced in steps of 10 within each route and day | Yes |
| Service | service_notes | Notes | Remaining text after access notes are removed | No |
| Rate | extra_bag_rate, overweight_rate | (billing system) | Pulled from billing, not from the spreadsheet | Yes |

## Reconciliation checks before sign-off

| Check | Pass rule |
|---|---|
| Active services | Platform count = spreadsheet count after merges, difference explained line by line |
| Stops per route and day | Within ±1% of the last 4 weeks of route sheets |
| Every service location has a GPS point | 100% |
| Every container type is a standard code | 100% |
| Spot check | 5% of stops per route compared with the paper sheet by the route's driver, 0 critical errors |
