This page serves as a reference for file content, but may be removed in the future due to not really having a good purpose.

## employee.json values

```json
[
    {
        "tech_username": "demouser",
        "tech_authcode": "NoPassword123",
        "tech_type": "Technician"
    },
    {
        "tech_username": "otheruser",
        "tech_authcode": "demoPassword2020",
        "tech_type": "DISABLED"
    }
]
```

## tickets.json values

```json
[
    {
        "ticket_number": "TKT-2025-0001",
        "requestor_name": "Mom",
        "requestor_email": "mom@example.com",
        "ticket_subject": "First Ticket",
        "ticket_message": "Can you help me with my computer issue?",
        "request_type": "Request",
        "ticket_status": "Open",
        "submission_date": "2025-01-02 10:00:30",
        "ticket_notes": []
    }
]
```

## core_configuration.yml

```yml
# ==========================================
# GoobyDesk Core Configuration
# ==========================================
# Core Files
tickets_file: "./tickets.json"
employee_file: "./employee.json"

# Logging
logging:
  level: "INFO"    # Valid: DEBUG, INFO, WARNING, ERROR, CRITICAL
  file: "var/log/goobydesk.log"

# Email System
email:
  enabled: false    # true / false - false by default.
  account: ""    # Username/Email Address - Password should be stored in .env
  imap_server: ""
  imap_port: 993
  smtp_server: ""
  smtp_port: 587

# Discord Support
discord:
  enabled: false    # true / false - false by default.
  webhook_url: ""

# Slack Support
slack:
  enabled: false        # true / false - false by default.
  webhook_url: ""
```