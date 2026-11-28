# 8. UAT Plan, Test Cases and Go-Live Readiness

> Fictional case study.

## UAT approach

- **Where:** pilot yard (North yard, 18 routes), test environment with a copy of migrated data
- **Who:** 2 lead drivers, 2 dispatchers, 2 CSRs, 1 billing specialist, the BA as UAT coordinator
- **How:** scripted test cases first, then 2 days of parallel running (paper and tablet side by side on 4 live routes)
- **Entry criteria:** data migration reconciled and signed off; all Must stories built and system tested; no open critical defects from system testing
- **Exit criteria:** 100% of Must test cases passed; no open critical or high defects; process owners sign off

## Test cases

| ID | Story | Scenario | Expected result | Result |
|---|---|---|---|---|
| TC-01 | US-01 | Add and cancel a service in the CRM | Stop added in sequence within 5 min; cancellation removes future stops | Pass |
| TC-02 | US-02 | Add a stop to a route that has started | Stop waits in the approval queue; appears on tablet within 1 min of approval | Pass |
| TC-03 | US-03 | Send a change with an unknown container type | Rejected; reason shown on the CRM record | Fail, then pass on retest (DEF-04) |
| TC-04 | US-04 | Driver opens today's route | All stops in sequence with address, container, quantity, notes | Pass |
| TC-05 | US-05 | Complete a normal stop | One tap; time and GPS stored; next stop shown | Pass |
| TC-06 | US-06 | Record each of the 6 exception types | Each type saved with the correct code | Pass |
| TC-07 | US-06 | Try to save a Blocked exception without a photo | Save blocked until a photo is taken | Pass |
| TC-08 | US-07 | Complete 10 stops and 1 exception in airplane mode, then reconnect | All 11 updates sync within 2 min, in order | Fail, then pass on retest (DEF-07) |
| TC-09 | US-08 | Tap Complete while the truck is moving at 10 mph | Action blocked with the safety message | Pass |
| TC-10 | US-09 | 3 extra bags at $4; a Not Out stop with no return fee | $12 charge sent to billing; no charge for Not Out | Pass |
| TC-11 | US-10 | Overweight charge of $180 | Held for approval with photo; not sent until approved | Pass |
| TC-12 | US-11 | Compare a day's exceptions with billing | Counts match; differences listed by stop | Pass |
| TC-13 | US-12 | Route projected 75 min late | Route highlighted; alert raised | Pass |
| TC-14 | US-12 | Move 8 stops from Route 7 to Route 9 | Stops move between tablets; move logged with reason | Pass |
| TC-15 | US-13 | CSR looks up a customer with a blocked stop | Status, time, reason and photo shown; no edit possible | Pass |

## Defect log

| ID | Found in | Severity | Description | Resolution |
|---|---|---|---|---|
| DEF-04 | TC-03 | Medium | Rejected changes showed a generic "Error 400" in the CRM instead of the reason | Vendor mapped error codes to readable reasons; retest passed |
| DEF-07 | TC-08 | High | Exception photos taken offline synced before the exception record, so 1 in 5 photos were orphaned | Sync order changed to send the record first; retest of 50 offline exceptions passed with 0 orphans |
| DEF-09 | Parallel run | Low | Stop notes longer than 200 characters were cut off on the tablet | Notes field now wraps; accepted for go-live |

## Go-live readiness checklist

| Area | Item | Owner | Status |
|---|---|---|---|
| Data | Production migration reconciled and signed off per route | Yard supervisor | Ready |
| Integration | CRM and billing integrations monitored, alerts tested | IT Manager | Ready |
| People | All North yard drivers, dispatchers and CSRs trained (100% attendance) | Training lead | Ready |
| People | Quick-reference card in every truck | BA | Ready |
| Support | Floor support in the yard for the first 5 mornings | Vendor and BA | Ready |
| Fallback | Paper route sheets printed for the first 2 weeks only | Dispatch Manager | Ready |
| Billing | Daily reconciliation reviewed by billing for the first 30 days | Billing Manager | Ready |
| Decision | Go / no-go meeting with the sponsor | VP Operations | Go |

## Benefits tracking after go-live

The objectives in the [business case](01-business-case-and-scope.md) are measured monthly from the platform and billing reports and reported to the sponsor:

| Objective | Measure | Report |
|---|---|---|
| OBJ-1 | Missed-pickup complaints per month | CRM complaint category |
| OBJ-2 | % of extra-service charges invoiced within 2 business days | Platform charge date vs billing invoice date |
| OBJ-3 | Service changes keyed twice | Dispatch spreadsheet retired; target 0 |
| OBJ-4 | % of status calls transferred to dispatch | CRM call disposition |
