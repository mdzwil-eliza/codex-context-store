# External API Contract: Invoices

This contract is owned by the billing platform team and exposed through MCP in the demo.

## Create Invoice Request

```json
{
  "customer_id": "cus_123",
  "amount_cents": 1299,
  "description": "Monthly plan",
  "scheduled_at": "2026-05-12T10:00:00+00:00"
}
```

`scheduled_at` is optional.

## Create Invoice Response

```json
{
  "id": "inv_abc123",
  "customer_id": "cus_123",
  "amount_cents": 1299,
  "description": "Monthly plan",
  "state": "scheduled",
  "scheduled_at": "2026-05-12T10:00:00+00:00",
  "created_at": "2026-05-11T14:00:00+00:00",
  "events": ["invoice.created", "invoice.scheduled"]
}
```

## Contract Rules

- `scheduled_at` must be omitted or timezone-aware.
- Scheduled invoices return state `scheduled`.
- Immediate invoices continue returning state `draft`.
- Public response examples in the repo docs must match this contract after implementation.
