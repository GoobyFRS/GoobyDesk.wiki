GoobyDesk creates tickets from **incoming** monitoring webhooks and sends **outgoing** ticket notifications to chat services.

# Incoming Webhooks

Each sender needs its own secret in `.env`. A webhook whose secret is missing or
blank rejects every request with `401`, so upgrade steps must include setting the
secrets below.

| Sender | Endpoint | Environment variable |
| --- | --- | --- |
| Tailscale | `/api/tailscale` | `TAILSCALE_WEBHOOK_KEY` |
| Uptime Kuma | `/api/uptime-kuma` | `UPTIME_KUMA_WEBHOOK_KEY` |
| LibreNMS | `/api/librenms` | `LIBRENMS_WEBHOOK_KEY` |

Generate a separate random secret for Uptime Kuma and LibreNMS:

```shell
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Restart GoobyDesk after editing `.env`. Always use an `https://` URL, because
Uptime Kuma and LibreNMS send the secret in a request header.

## Tailscale

Use the secret Tailscale shows when you create the webhook. Tailscale signs each
request with it.

## Uptime Kuma

1. Add a notification of type **Webhook**.
2. Set **Post URL** to `https://your-goobydesk-host/api/uptime-kuma`.
3. Set **Request Body** to **application/json**.
4. Enable **Additional Headers** and enter:

   ```json
   {"Authorization": "Bearer YOUR_UPTIME_KUMA_WEBHOOK_KEY"}
   ```

5. Select **Test**. GoobyDesk accepts the test but creates no ticket. Only DOWN and
   PENDING alerts create tickets.

## LibreNMS

1. Add an alert transport of type **API** with method **POST**.
2. Set **API URL** to `https://your-goobydesk-host/api/librenms`.
3. Set **API Headers**, one per line:

   ```text
   Authorization=Bearer YOUR_LIBRENMS_WEBHOOK_KEY
   Content-Type=application/json
   ```

4. Set **API Body**:

   ```json
   {"hostname": "{{ $hostname }}", "title": "{{ $title }}", "severity": "{{ $severity }}", "state": {{ $state }}}
   ```

Only new alerts (`state` is the number `1`) create tickets. Do not add `$msg` to the
body: its line breaks make the JSON invalid.

## Ticket Mapping

| Sender | Creates a ticket for | Type | Impact and urgency |
| --- | --- | --- | --- |
| Tailscale | Any signed, non-empty event | Change | Medium |
| Uptime Kuma | DOWN, PENDING | Incident | High for DOWN, Medium for PENDING |
| LibreNMS | New alerts (`state` is `1`) | Incident | High for `critical`, otherwise Medium |

The full payload is saved in the ticket, so keep secrets out of webhook bodies.

# Outgoing Notifications

GoobyDesk sends a notification when a ticket is created from the public form or an incoming webhook, and when a ticket's status changes. Media requests do not send one.

Set these in `prod_data/configuration.yml`, then restart GoobyDesk:

```yaml
webhooks:
  discord:
    enabled: true
    webhook_url: "https://discord.com/api/webhooks/..."
  slack:
    enabled: false
    webhook_url: ""
  teams365:
    enabled: false
    webhook_url: ""
```

Use the incoming webhook URL from Discord, Slack, or Microsoft Teams, and keep it private. For ntfy, see [ntfy Notifications](ntfy-Notifications).

A failed notification is logged and never blocks the ticket or the other services. Each request times out after 5 seconds.
