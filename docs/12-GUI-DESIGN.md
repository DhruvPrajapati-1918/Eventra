# 12 — GUI Design

## Design objective

The interface helps users move between event discovery, booking, ticket access, event operations, and administration without confusing one role’s responsibilities with another. Event artwork is a primary part of discovery, while dates, venues, prices, and booking status need to remain easy to scan. Forms should make errors understandable and keep important actions visible on desktop and mobile layouts.

## Visual direction

The current interface uses Eventra branding with a warm light canvas, deep indigo navigation and headings, and a brighter accent for primary actions. Typography and spacing create a clear hierarchy between page titles, event names, metadata, forms, and supporting instructions. Posters should appear as meaningful event content rather than small decorations. Decorative treatment must not lower contrast or cover important details.

## Screen inventory

The GUI references under screens/ include:

| Screen | Main user task |
|---|---|
| Event discovery | Browse upcoming public events and narrow choices |
| Event details | Review schedule, venue, description, and ticket choices |
| Booking and QR ticket | Complete or inspect a booking and access ticket proof |
| Organizer dashboard | Review owned-event activity and shortcuts |
| Create and manage event | Enter or revise event information |
| Ticket management | Configure ticket categories and quantities |
| QR scanner | Start camera scanning and submit a ticket token |
| Verification result | Understand whether entry was accepted or rejected |
| Admin dashboard | Review platform activity and moderation work |

These references show intended screen composition. Actual page behavior and permission rules are determined by application code and should be tested independently of a screenshot.

## Interaction principles

Primary actions should use clear labels and visible focus states. Form labels should remain associated with their inputs, errors should be connected to the relevant field, and status should not be communicated only through color. Buttons and navigation must work with keyboard input. Mobile touch targets should be large enough for reliable use. Ticket quantity and price values should remain readable when content wraps.

A booking flow should show the selected event, ticket category, quantity, amount, and current state before the user commits. Payment screens should explain that hosted checkout is in Test Mode where appropriate. Pending payment should not be styled as confirmed. After a booking is confirmed, the ticket page should give a clear way to display its QR code.

The QR scanner should explain camera permission and provide the manual lookup fallback. Verification feedback should distinguish accepted, already used, invalid, wrong-event, and unconfirmed ticket outcomes. Organizers need feedback that is legible at a venue, where quick recognition matters.

## Responsive and accessible behavior

Pages should reflow for narrow screens without hiding critical event information or making actions unreachable. Tables may need horizontal scrolling or a card-like presentation where appropriate. Text contrast should meet accessible expectations. Headings should follow a logical hierarchy, form controls should be keyboard accessible, and motion should respect reduced-motion preferences. Image alternatives should describe the event or provide empty text where an image is purely decorative.

## GUI review checklist

A reviewer should inspect the discovery, event detail, booking, ticket, organizer, scanner, verification, and admin views at desktop and mobile widths. Check focus visibility, validation messaging, empty states, loading or pending state wording, image sizing, and role-specific navigation. Confirm that UI polish preserves booking state, API calls, permission behavior, and payment handling.

## References

The visual guidance is in DESIGN.md and the reference images are in screens/GUI. User journey context is in FLOW.md. The UI must remain consistent with server authorization and current implementation boundaries.
