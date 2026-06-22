# Incident Report Generator

This project contains a Claude Code slash command (`/incident-report`) that generates structured incident postmortem reports for Delivery Hero.

## How to use

Run the slash command with an incident Slack channel name:

```
/incident-report <slack-channel-name-or-url> [jira-ticket-key] [confluence-page-id] [affected-service-or-dashboard]
```

## Confluence publishing

Reports are published to the `techfoundations` space (ID: `22675468`) under the Incident Reports parent page (ID: `22675821`) at `deliveryhero.atlassian.net`.

The ADF format uses 6 full-width tables (1800px) matching the standard DH postmortem template.

## Required MCP servers

- **Slack MCP** -- for reading incident channels, threads, and searching messages
- **Atlassian MCP** -- for Jira issue lookup and Confluence page creation/reading

## Optional MCP servers (recommended — observability evidence)

- **dp-devinfra MCP** -- read-only Grafana/Prometheus/Loki/Tempo metrics, logs, traces, alert rules, and Kubernetes/deployment status. Run `/disco:devops-setup` to register it. Used to derive detection/mitigation timestamps, the triggering deploy, and evidence links. Without it, those fields fall back to `[TBD]`.
- **Drone CI** (`drone` CLI) and **BigQuery** (`google-bigquery` skill via `gcloud` ADC) -- for the triggering build and order-loss quantification. See `README.md` → Prerequisites and the Discovery DevOps docs (`deliveryhero/disco-ai/docs/devops.md`).

## Development

@.claude/rules/tdd-rules.md
