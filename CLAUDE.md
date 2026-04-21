# Incident Report Generator

This project contains a Claude Code slash command (`/incident-report`) that generates structured incident postmortem reports for Delivery Hero.

## How to use

Run the slash command with an incident Slack channel name:

```
/incident-report <slack-channel-name-or-url> [jira-ticket-key] [confluence-page-id]
```

## Confluence publishing

Reports are published to the `techfoundations` space (ID: `22675468`) under the Incident Reports parent page (ID: `22675821`) at `deliveryhero.atlassian.net`.

The ADF format uses 6 full-width tables (1800px) matching the standard DH postmortem template.

## Required MCP servers

- **Slack MCP** -- for reading incident channels, threads, and searching messages
- **Atlassian MCP** -- for Jira issue lookup and Confluence page creation/reading

## Development

@.claude/rules/tdd-rules.md
