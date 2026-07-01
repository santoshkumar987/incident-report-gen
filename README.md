# Incident Report Generator

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) slash command that automatically generates structured incident postmortem reports by gathering context from **Slack**, **Jira**, **Confluence**, and live **observability telemetry** (Grafana/Prometheus/Loki/Tempo metrics, logs, traces, alert rules, deployment status, Drone CI, and BigQuery), then publishes them directly to Confluence in the standard Delivery Hero template format.

## What It Does

Instead of manually piecing together an incident report from scattered Slack threads, Jira tickets, and meeting notes, run a single command:

```
/incident-report incident-2026-04-17-data-glovo-missing-ranking-scores-in-shopr-ranking
```

The tool will:

1. **Search Slack** for the incident channel and read the full conversation history, threads, and related channels
2. **Search Jira** for related tickets, action items, and linked issues
3. **Search Confluence** for related documentation, runbooks, and prior incidents
4. **Query observability telemetry** (read-only) to reconstruct the hard timeline — alert rules for detection time, Prometheus metrics for the impact window, Loki logs for error signatures, Tempo traces for the failure locus, deployment/Drone CI history for the trigger, and BigQuery for quantified order loss
5. **Ask you** clarifying questions (severity, ownership, impact numbers)
6. **Generate** a complete postmortem report with timeline, root cause analysis (Five Whys), impact assessment, lessons learned, and action items
7. **Publish** to Confluence in the exact DH template format with proper ADF formatting (full-width tables, status badges, linked evidence)

## Report Structure

The generated report follows the standard Delivery Hero incident postmortem template:

| Section | Content |
|---------|---------|
| **Header** | Postmortem status, severity, channel, organization, squad, authors, timestamps, time-to-detect/mitigate/resolve metrics |
| **Executive Summary** | 2-3 paragraph overview of what happened, why, and total impact duration |
| **Impact** | Order loss, customer/vendor/internal impact with numbers |
| **Root Cause Analysis** | Five Whys drill-down, trigger, detection & acknowledgement, resolution steps |
| **Lessons Learned** | What went well, what didn't go well, where we got lucky |
| **Action Items** | Immediate (done), mid/long-term grouped by: reduce likelihood, reduce impact, reduce recovery time |
| **Incident Timeline** | Chronological table with UTC timestamps, events, and evidence links |
| **Appendix** | Supporting docs, dashboards, executed playbooks |

See [`examples/sample-report.md`](examples/sample-report.md) for a full example.

## Prerequisites

Two things: Claude Code, and the data sources (one setup command covers them all).

### 1. Claude Code

Install Claude Code CLI:

```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Data sources (one command)

All the integrations this tool reads from — **Slack**, **Atlassian** (Jira + Confluence), and the **observability stack** — are set up by a single Discovery DevOps skill. Run it once:

```
/disco:devops-setup
```

It registers the Slack and Atlassian MCP servers (OAuth — no API tokens), wires up the `dp-devinfra` MCP server, and health-checks every source, printing exact fix steps for anything that needs attention. See the Discovery [DevOps skills docs](https://github.com/deliveryhero/disco-ai/blob/main/docs/devops.md) for details.

| Source | Required? | Used for | One-time setup beyond `/disco:devops-setup` |
|--------|-----------|----------|----------|
| Slack | ✅ Required | Incident channel history, threads | OAuth on first use |
| Atlassian (Jira + Confluence) | ✅ Required | Related tickets, prior incidents, publishing the report | OAuth on first use; grant `deliveryhero.atlassian.net` |
| Grafana / Prometheus / Loki / Tempo | ⭐ Recommended | Metrics, logs, traces, alert rules | Request the `grafana-cloud-proxy.datasources.read` IAM scope at [dhh-iam](https://portal.deliveryhero.io/de/p/dhh-iam) |
| Kubernetes / deployments | ⭐ Recommended | Correlating the triggering release | included in `dp-devinfra` |
| Drone CI | ⭐ Recommended | What shipped in the triggering build | `brew install drone-cli` + `DRONE_TOKEN` (behind VPN) |
| BigQuery | ⭐ Recommended | Quantifying order loss | `gcloud auth application-default login` |

> The observability sources are **optional but strongly recommended** — without them the report falls back to human-narrated timelines and leaves detection time, order loss, and evidence links as `[TBD]`. **All telemetry queries are read-only.**

<details>
<summary>Manual MCP setup (if you're not using the Discovery DevOps skills)</summary>

- **Slack** — enable the **Slack by Salesforce** plugin via `/plugins` (appears as `slack-by-salesforce@knowledge-work-plugins`), then sign in via OAuth.
- **Atlassian** — add to `~/.claude.json` and restart, then authenticate via OAuth on first use:

    ```json
    {
      "mcpServers": {
        "atlassian": { "type": "sse", "url": "https://mcp.atlassian.com/v1/sse" }
      }
    }
    ```

</details>

## Installation

1. **Clone this repo** into your project or a shared location:

    ```bash
    git clone https://github.com/deliveryhero/incident-report-gen.git
    cd incident-report-gen
    ```

2. **Copy the command** to your Claude Code commands directory:

    ```bash
    # For project-level (recommended for team sharing):
    cp .claude/commands/incident-report.md /path/to/your/project/.claude/commands/

    # Or for global use:
    cp .claude/commands/incident-report.md ~/.claude/commands/
    ```

3. **Verify** the command is available:

    ```bash
    cd /path/to/your/project
    claude
    # Type: /incident-report --help
    ```

Alternatively, you can use this repo directly as your working directory when generating reports.

## Usage

```
/incident-report <slack-channel-name-or-url> [jira-ticket-key] [confluence-page-id] [affected-service-or-dashboard]
```

All arguments after the Slack channel are optional **inputs for extra context** — they are existing items you already have, not anything the tool creates or the postmortem page it will publish to:

| Argument | What it is | Why you'd pass it |
|----------|-----------|--------------------|
| `slack-channel-name-or-url` | The incident's Slack channel (e.g. `incident-2026-04-17-...`) | Required. Primary source of the timeline. |
| `jira-ticket-key` | An **existing, already-created** Jira ticket related to the incident (e.g. a bug ticket like `DISC-1234`) | Optional. Pulled in for severity, affected components, and linked action items. |
| `confluence-page-id` | An **existing** Confluence page — a runbook or a prior/related incident report — used as background reading | Optional. **Not** the destination page for the new postmortem: the tool always publishes to a fixed space/parent page (see [Confluence Configuration](#confluence-configuration) below). |
| `affected-service-or-dashboard` | The service name or Grafana dashboard to start the observability queries from | Optional. Speeds up telemetry lookup (metrics, logs, traces). |

### Basic Usage

Run the command with just the Slack incident channel name:

```
/incident-report incident-2026-04-17-data-glovo-missing-ranking-scores-in-shopr-ranking
```

### With a related Jira ticket

```
/incident-report incident-2026-04-17-data-glovo-missing-ranking-scores-in-shopr-ranking DISC-1234
```

### With a related Jira ticket and a related Confluence page (e.g. a runbook)

```
/incident-report incident-2026-04-17-data-glovo-missing-ranking-scores-in-shopr-ranking DISC-1234 429490374
```

### Workflow

1. Run the command with the incident channel name
2. Claude gathers all context from Slack, Jira, and Confluence
3. You'll be asked clarifying questions (severity, squad, authors, impact)
4. A full report is generated and presented for review
5. Choose to **Edit**, **Publish to Confluence**, or **Save locally**
6. If publishing, the report is created in Confluence with proper formatting

## Confluence Configuration

The tool publishes to Confluence using these defaults (configured in the command file):

| Setting | Value |
|---------|-------|
| **Cloud ID** | `deliveryhero.atlassian.net` |
| **Space** | `techfoundations` (ID: `22675468`) |
| **Parent Page** | Incident Reports (ID: `22675821`) |
| **Title Format** | `YYYY-MM-DD \| [Brief description] \| [Incident ID]` |
| **Format** | ADF (Atlassian Document Format) with full-width tables |

To change these defaults, edit `.claude/commands/incident-report.md` and update the values in Step 5.

## Customization

### Changing the Template

The report template is defined in `.claude/commands/incident-report.md` under "Step 3: Generate Report". The ADF structure in "Step 5: Publish to Confluence" controls the Confluence formatting:

- **6 full-width tables** (1800px) for professional layout
- **Table 0**: Header metadata (3 cells)
- **Table 1**: Executive Summary | Impact (2 cells)
- **Table 2**: Root Cause Analysis (full width)
- **Table 3**: Lessons Learned | Action Items (2 cells)
- **Table 4**: Incident Timeline (merged header + data rows)
- **Table 5**: Appendix + Executed Playbooks

### Adding Custom Sections

Edit the command file to add new sections to the report template. Follow the existing ADF patterns for consistent formatting.

### Different Confluence Space

Update the `cloudId`, `spaceId`, and `parentId` values in Step 5 of the command file.

## Project Structure

```
incident-report-gen/
  .claude/
    commands/
      incident-report.md    # The slash command definition
    rules/
      tdd-rules.md          # TDD development guidelines
  examples/
    sample-report.md        # Example generated report
  CLAUDE.md                 # Project instructions for Claude Code
  README.md                 # This file
  .gitignore
```

## How It Works

Under the hood, the slash command:

1. **Searches Slack** using `slack_search_channels` to find the incident channel, then reads the full history with `slack_read_channel` and dives into threads with `slack_read_thread`
2. **Queries Jira** using `searchJiraIssuesUsingJql` and `getJiraIssue` for related tickets
3. **Searches Confluence** using `search` for related pages and prior incidents
4. **Pulls telemetry** from the `dp-devinfra` MCP server — `alerting_manage_rules` for detection time, `query_prometheus` for the impact window, `query_loki_logs` for error signatures, `tempo_traceql-search` for the failure locus, deployment/`list_kubernetes_cluster_updates` and Drone CI for the trigger, and the `google-bigquery` skill (dry-run first) for order loss
5. **Synthesizes** all gathered context into a structured report following the Five Whys methodology, preferring telemetry-derived timestamps and attaching evidence links (Grafana deep links, log queries, build URLs) to each timeline entry
6. **Publishes** using `createConfluencePage` with ADF format for pixel-perfect rendering matching the DH template

The ADF (Atlassian Document Format) output uses full-width tables with specific cell layouts, bold headings, status badges, and inline links to produce a report that looks identical to manually authored postmortems.

## License

Internal use only - Delivery Hero.
