# BILL-215: Invoice payment reminders

## Requirements

- Add reminder scheduling for invoices that are still `pending` before their `due_at` date.
- Support a configurable reminder offset in days.
- Reminders must not be scheduled for invoices that are `paid`, `void`, or `overdue`.
- Reminder scheduling must be idempotent for repeated invoice updates.
- Existing invoice creation, scheduling, and state transition behavior must not regress.

## Acceptance Criteria

- Creating a pending invoice with a future `due_at` schedules one reminder before the due date.
- Updating a pending invoice's `due_at` reschedules the reminder to the new reminder time.
- Marking an invoice as `paid` cancels any pending reminder.
- Scheduler does not emit duplicate reminders for the same invoice and due date.
- Tests cover creation, due date updates, paid cancellation, and duplicate scheduler runs.

## Non-goals

- Do not add email, SMS, or push notification delivery.
- Do not add recurring reminder sequences.
- Do not add customer preference management.

## Notes

Keep reminder emission separate from notification delivery. The feature should produce a durable
`invoice.reminder_due` event that downstream integrations can consume later.
