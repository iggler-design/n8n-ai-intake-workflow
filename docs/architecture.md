# Architecture

```mermaid
flowchart TD
  A[Webhook Intake] --> B[Normalize Payload]
  B --> C[AI Classifier]
  C --> D[Parse JSON]
  D --> E{Qualified?}
  E -- sales/support --> F[CRM Upsert]
  E -- needs_human/spam --> G[Slack Escalation]
  F --> H[Respond to Webhook]
  G --> H
```

## Routing rules

- `sales` and `support` are routed to the CRM.
- `needs_human` is escalated to Slack.
- Invalid classifier JSON defaults to `needs_human` for safety.
