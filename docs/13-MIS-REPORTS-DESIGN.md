# 13 — MIS Reports Design

## Purpose

Management Information System (MIS) reporting gives users a concise operational view of events, registrations, sales, attendance, and platform administration. Eventra currently presents these summaries inside organizer and administrator pages. It does not include a separate scheduled report service, business-intelligence warehouse, or guaranteed CSV/PDF export workflow. A report should describe the current application view and its data limits accurately.

## Audience and report catalogue

| Report view | Audience | Questions it helps answer |
|---|---|---|
| Organizer dashboard | Organizer | Which owned events are active, pending, or completed? |
| Event registrations | Organizer | Which attendees and bookings are associated with this event? |
| Sales summary | Organizer | What ticket and payment activity is recorded for owned events? |
| Attendance view | Organizer | How many tickets have been checked in and what are their states? |
| Administrator dashboard | Administrator | What is the platform-level event and user situation? |
| Event moderation list | Administrator | Which events need review and what decisions were recorded? |
| User management | Administrator | Which accounts exist, what role and active state do they have? |
| Activity log | Administrator | What selected administrative actions were recorded? |

## Metric definitions

Reports must name the entity and state used in each number. A registration count can mean confirmed bookings or ticket quantity; these are not interchangeable when one booking contains multiple tickets. Attendance should be based on successful attendance records, not bookings. Ticket availability should subtract confirmed allocation and active reservations from the applicable capacity. Event totals should state whether they include drafts, pending-review items, rejected items, cancelled items, or only published events.

A sales total should include only payments that meet the application’s successful state rules and should identify the currency. Pending checkout, failed payment, refunded payment, and free bookings must not silently be blended into paid revenue. Since the current integration is Stripe Test Mode, any paid total is demonstration data and is not a financial statement.

## Filters and dimensions

Useful dimensions include event, organizer, event category, event status, date range, ticket category, booking status, payment status, and attendance state. Organizer reports must be scoped to events owned by the current organizer. Administrator views may aggregate across the platform but require the administrator role. Search terms and filter controls should preserve user input so a reviewer can repeat the same query.

## Data sources and freshness

The Django database is the source for Eventra’s operational views. Current data is read when a page is requested; there is no separate analytics pipeline in v1. Payment information is updated through Stripe webhook processing, which means a recently completed checkout may remain pending until the event is received and processed. Reports should display clear status labels and avoid implying real-time synchronization beyond what the application guarantees.

## Access, privacy, and audit

An attendee should not access organizer or administrator reports. An organizer should see only their own event data. Administrators can use platform-level reports. Report pages should avoid exposing more personal information than needed for the operational task. Activity logs provide a record of selected administrative actions, but they should not be treated as a complete audit ledger for every database change or external provider operation.

## Future report improvements

Potential enhancements include downloadable CSV exports, date-range comparisons, capacity utilization, cancellation and refund summaries, attendance rate, payment reconciliation reports, and event performance trends. Any new report should define its numerator, denominator, states, time zone, currency, and access policy. Exports should be permission-checked and should limit personal data. Scheduled delivery would require a background job, email configuration, retention policy, and monitoring, none of which should be implied by the current dashboard.

## Verification checklist

For each summary, compare a sample value to its source records, test empty and filtered results, check role restrictions, and document whether amounts count bookings or tickets. Review timezone boundaries around event dates and webhook delays around payment status. This prevents impressive-looking but ambiguous figures from misleading organizers or administrators.
