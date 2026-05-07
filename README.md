# n8n AI Intake Workflow

Sanitized n8n workflow export for webhook intake, AI classification, CRM routing, and Slack escalation.

```mermaid
flowchart LR
  A[Webhook] --> B[Normalize]
  B --> C[AI classify]
  C --> D{Route}
  D -->|qualified| E[CRM]
  D -->|review| F[Slack]
```

## What this demonstrates

- n8n webhook intake pattern
- Payload normalization before AI calls
- AI classification with strict JSON output
- Defensive fallback to human review
- CRM upsert route for qualified intakes
- Slack escalation route for ambiguous cases

## Files

- `workflow.json` - importable n8n workflow export
- `docs/architecture.md` - node-by-node architecture notes
- `examples/` - sample webhook payloads
- `.env.example` - environment variable names only

## Import instructions

1. Open n8n.
2. Import `workflow.json`.
3. Configure environment variables from `.env.example` in your n8n environment.
4. Activate the webhook when ready.

## Stack

- n8n
- Anthropic Claude API via HTTP Request node
- Generic CRM HTTP API
- Slack incoming webhook

## Security notes

No secrets are stored in this repo. All credentials are referenced through environment variables.

---

Built by Iggy Zulaica (MZ Business Integrations)
