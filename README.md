# Epicor Open Purchase Order Tracker

A proposed Epicor Business Activity Query (BAQ) for buyers who need to follow up on overdue deliveries. Each result represents one purchase order release, so separate deliveries on the same order line can have different due dates.

## Buyer workflow

Enter an as-of date. Review open releases due before that date with a positive remaining quantity. Start with the oldest due date, then check the release in Epicor Purchase Order Tracker before contacting the supplier.

## BAQ design

Start with PORel. Join PODetail by Company, PONum and POLine. Join POHeader by Company and PONum. Use the supplier number on POHeader to join Vendor within the same company. Display supplier, PO, line, release, part, due date, quantity still due and unit of measure. Keep only open headers, lines and releases. Compare ordered and received quantities in the same unit. Verify field names, units and release status rules in the target environment.

## Sample acceptance test

Use 2026-12-03 as the as-of date. All quantities below are in pieces. The orders are fictional.

| PO / line / release | Due date | Release | Ordered | Received | Expected result |
|---|---|---|---:|---:|---|
| 1001 / 1 / 1 | Dec 1 | Open | 100 | 60 | Show 40 outstanding |
| 1001 / 1 / 2 | Dec 7 | Open | 25 | 0 | Exclude future release |
| 1002 / 1 / 1 | Nov 30 | Open | 20 | 20 | Exclude fully received release |
| 1003 / 1 / 1 | Nov 29 | Closed | 10 | 0 | Exclude closed release |
| 1004 / 1 / 1 | Dec 3 | Open | 12 | 0 | Exclude release due today |

## Validation in Epicor

In a test company, compare each result with the corresponding release in Purchase Order Tracker. Include a line split across two releases and a release received in multiple shipments. Confirm that a closed header or line suppresses its releases and that the query respects company access.

This portfolio example contains a design and test cases. Validation in a live Epicor environment is pending.
