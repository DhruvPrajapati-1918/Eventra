# 04 — Tools and Technology

## Technology overview

| Layer | Technology | Project use |
|---|---|---|
| Runtime | Python | Runs the backend application |
| Web framework | Django 5.2 | Routing, authentication, forms, templates, ORM, and middleware |
| Database access | Django ORM and migrations | Querying and evolving relational data |
| Database | PostgreSQL | Hosted relational persistence |
| Presentation | Django templates, HTML, CSS, JavaScript | Rendered pages and browser interactions |
| Web server | Gunicorn | WSGI process serving the Django application |
| Static files | WhiteNoise | Serves collected static assets in the configured deployment |
| Image handling | Pillow | Supports uploaded image validation and processing |
| QR generation | qrcode | Creates QR representations for digital tickets |
| Payments | Stripe Checkout and webhooks | Test-mode payment flow and provider event confirmation |
| Source control | Git and GitHub | Version history and repository collaboration |
| Hosting configuration | Render | Web service build and start configuration |

## Why this stack fits

Django supplies a mature, integrated set of features for the project’s account and data workflows. The ORM provides a common interface for related records, and migrations make schema changes explicit. Django’s request and form handling are suited to a server-rendered product where role checks and data validation belong on the backend. The modular app structure lets accounts, events, ticketing, payment, attendance, and administration remain separated by responsibility without operating multiple network services.

PostgreSQL supports relational constraints and transactions required by ticket inventory, bookings, and attendance. Stripe Checkout reduces the amount of card-handling code in Eventra. Stripe’s signed webhooks provide an authoritative route for payment state changes. QR codes provide a convenient ticket reference, while the server validates the underlying ticket instead of trusting visible QR content.

## Development tools and repository layout

Dependencies are listed in backend/requirements.txt. The Django project is under backend/src, with its management entry point at backend/manage.py. The browser-facing Django templates and static assets are kept under frontend/web/src/pages/templates and related static folders. The docs directory holds requirements, architecture, data design, screen references, and operating notes. Git tracks source and documentation; secret values remain outside version control.

## Configuration and secret handling

Runtime configuration is provided through environment variables and local .env files that are excluded from public source control. Database credentials, Django secret key, Stripe secret key, webhook signing secret, and deployment-specific host settings must not be pasted into Markdown or committed. .env.example files should contain variable names and safe placeholder values only. A hosted deployment must set values in its hosting provider’s environment interface and redeploy when a required setting changes.

## Operational considerations

A dependency version listed in source control and a version selected by the hosting platform can differ. The runtime version should be pinned or explicitly documented for repeatable builds. Static collection is part of the Render build. Database migrations are also configured as a deployment step, so migration behavior should be reviewed before a release that alters data or schema. A successful deployment message confirms process startup, but a smoke check should separately verify important routes and roles.

## Deliberate omissions

The current web interface does not require a separate JavaScript bundler or frontend runtime. There is no installed ML runtime for a live recommendation feature. There is no durable object-storage integration in the current deployment manifest. These are not silently assumed capabilities; each would require a separate design, configuration, and operational review.

## References

See TRD.md for detailed version and deployment requirements, RULES.md for security constraints, and STRIPE_TEST_MODE.md for payment setup.
