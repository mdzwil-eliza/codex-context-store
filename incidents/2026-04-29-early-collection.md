# Incident Report: Early Collection Attempt

## Summary

A draft implementation of scheduled invoices briefly marked future invoices as `pending` at create
time. That would have allowed downstream collection jobs to request payment before the customer's
agreed billing date.

## Follow-up

- Scheduled invoices must start in `scheduled`.
- Only the scheduler should move a scheduled invoice to `pending`.
- Tests must prove future scheduled invoices are not due yet.
