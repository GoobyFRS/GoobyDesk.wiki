## Tickets

- The public form accepts a requestor name and email, subject, description, impact, urgency, and request type.
- Technicians can view tickets, assign them to themselves, add notes, and set status to Open, In-Progress, or Closed. Closing records the actor and time.
- The technician dashboard shows non-closed tickets assigned to the current technician. Separate Support, Escalation, and Billing queues show non-closed tickets in those queues.
- The public media request form also creates tickets. Monitoring webhooks can create tickets; see [Webhooks](Webhook-Documentation).

## Other modules

- **Changes:** submit, review, approve, schedule, implement, and close change requests, and export CSV. See [Changes Module](Changes-Module).
- **CRM:** create and edit customer records, add notes, and export CSV.
- **HR:** manage employee profiles, notes, and login provisioning. Login usernames are 3-32 letters, digits, `_`, or `-`. The generated password is shown once. See [Access controls](Access-Controls).
- **Service IDs:** create, edit, delete, and CSV-import service records.
- **APPIDs:** dashboard only. Create, edit, import, and export are not implemented yet.
- **Reports:** ticket status, submission-age, resolution-time, source and queue summaries; change summaries; and ticket CSV export. Age buckets overlap: for example, tickets in the last seven days also count in the last 14 days.

## Authentication and integrations

- Employee authentication uses session cookies and role-based route checks. See [Access controls](Access-Controls).
- Cloudflare Turnstile is optional for the public ticket form, login, and media request form. Set the site key, secret key, and hostnames together, or leave all three blank to disable it. A partial configuration rejects every submission, including logins.
- When email is enabled, GoobyDesk sends a confirmation for public ticket submissions and adds email replies to the ticket's notes.
- Ticket notifications go to Discord, Slack, Microsoft Teams, and ntfy. Tailscale, Uptime Kuma, and LibreNMS can create tickets. See [Webhooks](Webhook-Documentation).
- Users can create [API keys](API-Keys) for read-only access to tickets and changes.
