## Tickets

- The public form accepts a requestor name and email, subject, description, impact, urgency, and request type.
- Technicians can view tickets, assign them to themselves, add notes, and set status to Open, In-Progress, or Closed. Closing records the actor and time.
- The technician dashboard shows non-closed tickets assigned to the current technician. Separate Support, Escalation, and Billing queues show non-closed tickets in those queues.
- The public media request form also creates tickets. Monitoring webhooks can create tickets; see [Webhooks](Webhook-Documentation).

## Other modules

- **Changes:** submit and view change requests, including plans, dates, and risk, and export CSV.
- **CRM:** create and edit customer records, add notes, and export CSV.
- **HR:** manage employee profiles, notes, and login provisioning. See [Employee login provisioning](New-Platform-User-Technical-Guide).
- **Service IDs and APPIDs:** separate registries for service records and application IDs, with profile and management routes.
- **Reports:** ticket status, submission-age, resolution-time, source and queue summaries; change summaries; and ticket CSV export. Age buckets overlap: for example, tickets in the last seven days also count in the last 14 days.

## Authentication and integrations

- Employee authentication uses session cookies and role-based route checks. See [Access controls](Access-Controls).
- Cloudflare Turnstile is optional for the public ticket form, login, and media request form. If either key is missing, verification is disabled; it is not a standalone rate limiter.
- When configured, email confirmation is attempted for public ticket submissions. The application starts an IMAP reply-monitoring thread when email is enabled, but that thread calls code requiring a Flask application context without establishing one. Do not rely on reply ingestion in this revision.
- Discord and Slack ticket notifications and inbound Tailscale, Uptime Kuma, and LibreNMS endpoints are implemented, subject to the configuration and limitations in [Webhooks](Webhook-Documentation).
