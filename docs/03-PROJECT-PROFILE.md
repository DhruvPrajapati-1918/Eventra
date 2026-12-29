# 03 — Project Profile

## Project identity

| Item | Description |
|---|---|
| Project name | Eventra |
| Project type | Event discovery, booking, ticketing, and entry-management web application |
| Primary domain | Campus and community events |
| Main user groups | Attendees, organizers, and administrators |
| Application style | Server-rendered web application |
| Architecture | Modular monolith using Django |
| Deployment database | PostgreSQL |
| Payment mode | Stripe Test Mode |
| Hosting setup | Render web service configuration is provided in the repository |

## Product profile

Eventra combines the public event experience and event operations in one application. Visitors can inspect published event information. Signed-in attendees can manage bookings and tickets. Organizers can maintain their events, ticket categories, and registrations and can use QR or manual lookup to record entry. Administrators oversee platform data, including event review and account roles.

The product is designed around controlled transitions. An event can be drafted and submitted for review before it becomes public. Ticket categories have capacity and sales information. A booking may require payment or may complete without a charge, depending on ticket price. A paid checkout remains pending until a trusted payment notification confirms it. A ticket’s check-in state is distinct from its booking state. These distinctions make reporting and access decisions more meaningful than storing a single generic “complete” flag.

## Technical profile

The backend is Python and Django. Django applications group account, event, organizer, ticketing, payment, attendance, and dashboard responsibilities. Django templates render user-facing pages; static CSS and JavaScript are served with the application. The Django ORM and migrations define the relational data model. PostgreSQL is the intended hosted database. Gunicorn runs the WSGI application, and WhiteNoise is configured to serve collected static files.

Pillow supports image processing and the qrcode package supports QR generation. Stripe provides hosted checkout and signed webhook events in the test workflow. These integrations remain server-side at the points where payment status and ticket validation affect persistent state. The package list is recorded in backend/requirements.txt, and the detailed stack decisions are in TRD.md.

## Operating context

Eventra is expected to be accessed in a modern browser over HTTPS. A user needs an account for booking and role-restricted work. An organizer needs a camera-capable device and browser permission to scan tickets, though manual lookup is available as a fallback. Network access is needed for hosted application requests and Stripe Checkout. The service must have database connectivity and the necessary environment configuration to operate.

## Stakeholders and responsibilities

Attendees are customers of the event experience and need clear event facts, booking state, ticket access, and privacy around account data. Organizers are responsible for accurate event details, ticket availability, and venue check-in. Administrators are responsible for review and account oversight. The project owner or maintainer is responsible for code, deployment configuration, database migrations, secret handling, backups, and operational readiness.

## Deployment and limitations

The repository includes a Render deployment manifest and production settings. Deployment succeeds only when required environment values and database configuration are correct. A successful build confirms that the service started; it does not by itself verify account roles, payment delivery, storage durability, or every user journey. Uploaded event images need durable storage to persist reliably through rebuilds. Stripe must remain in test mode for demonstrations unless a separate live-payment launch process is designed and approved.

## Related documents

Use 04 — Tools and Technology for tool purpose, 09 — Architecture for request flow, and 13 — MIS Reports for the operational summaries visible to users.
