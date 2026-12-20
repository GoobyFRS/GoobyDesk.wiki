## Welcome to the GoobyDesk Documentation Wiki on GitHub.

The Ultimate Simple, Lightweight, Databaseless Service Desk for Home Labbers, Families, and small Managed IT Services Providers (MSP).

```txt
default username: admin0
default password: OpenSauce2026!
```

> **Change this password before exposing GoobyDesk to a network.** It is public, and GoobyDesk does not force a change. Sign in, click your name in the footer, and set a new one.

### KNOWN LIMITATIONS, CAVEATS, AND DECISIONS

- Only store active user api keys. This keeps checks simple and the file small.
- Admins and Managers both bypass most role checks. Managers cannot assign the Admin role, open another user's profile, or add HR notes without an HR role. See [Access Controls](Access-Controls).
- Users can revoke their own API keys. Only Admins can revoke another user's key.
- Passwords should be between 12 and 48 characters.

### DOCUMENTATION

**Setup**

- [Production Deployment Guide](Production-Deployment-Guide)
- [Development Setup](Development-Setup-Processes)
- [Webhooks](Webhook-Documentation)
- [ntfy Notifications](ntfy-Notifications)

**Using GoobyDesk**

- [Features](Features)
- [Changes Module](Changes-Module)
- [API Keys](API-Keys)
- [Access Controls](Access-Controls)
- [Screenshots](Screenshots)

**Reference**

- [Route Reference](Route-Reference)
- [ServiceID Application Profiles](ServiceID-Application-Profiles)
- [Security Review](Security-Review) (historical)
- [Ruby's Audit, Alpha](Rubys-Audit-Alpha) (historical)
