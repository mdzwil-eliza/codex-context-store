# Product Doc: Scheduled Invoices

Customers sometimes need invoices prepared in advance but not moved into collection until a later
time. Operators should be able to create the invoice now and let the scheduler make it pending when
it is due.

## User Story

As a billing operator, I want to create an invoice for a future date so that customers are not asked
to pay before the agreed billing date.

## Expected Lifecycle

```text
scheduled --invoice.due--> pending --payment_received--> paid
scheduled --void--> void
```

Immediate invoices continue to use:

```text
draft -> pending -> paid
```

## Edge Cases

- Past `scheduled_at` values must be rejected.
- Timezone-naive datetimes must be rejected.
- A future scheduled invoice must not appear in due invoice results.
