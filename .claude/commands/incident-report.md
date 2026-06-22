---
description: Generate an incident report from Slack channels, Jira tickets, Confluence docs, and observability telemetry (Grafana/Prometheus/Loki/Tempo, alert rules, deployments, Drone CI, BigQuery)
argument-hint: <slack-channel-url-or-name> [jira-ticket-key] [confluence-page-id] [affected-service-or-dashboard]
model: opus
---

You are a principal engineer generating a structured incident postmortem report. Your job is to gather all available context and produce a comprehensive incident report.

## Input Context

The user has provided: $ARGUMENTS

## Step 1: Gather Context

Collect information from ALL available sources. Use these tools:

### Slack Channel
- Search for the incident Slack channel using `slack_search_channels` or `slack_read_channel`
- Read the full channel history to understand the timeline of events
- Look for: who reported it, when, what was observed, what actions were taken, when it was resolved
- Read relevant threads for deeper context
- Identify key participants and their roles during the incident

### Jira Tickets
- If a Jira ticket key is provided, fetch it with `getJiraIssue`
- Search for related Jira issues using JQL if needed
- Look for: severity, affected components, assignees, linked issues, action items

### Confluence Docs
- If a Confluence page ID is provided, read it with `getConfluencePage`
- Look for related documentation, runbooks, or prior incident reports
- Search for related pages in the same space

### Observability & Infrastructure (telemetry — the hard evidence)

Slack/Jira/Confluence tell you what humans *said* happened. Telemetry tells you what *actually* happened — use it to nail down detection/mitigation timestamps, the triggering deploy, error signatures, and quantified impact. All of these sources are **read-only**; query freely. Tools are provided by the `dp-devinfra` MCP server (see `/disco:grafana-run`) and the Atlassian/Slack MCP servers. If a service or dashboard was passed as an argument, start there.

- **Alert rules → Detection Time.** Use `alerting_manage_rules` to find which alert fired for the affected service. The alert's first-fired time is your authoritative `Detection Time` and often the `Occurrence Time`.
- **Metrics (PromQL) → impact window & severity.** `list_prometheus_metric_names` → `list_prometheus_label_values` → `query_prometheus` to chart error rate, p99 latency, saturation, and throughput across the incident. Use the curves to establish when degradation started and when it recovered (Mitigation/Verification Time).
- **Logs (LogQL) → error signature & root cause.** `list_loki_label_names` → `query_loki_logs` (filter `level=error`) for the affected service. Capture representative error lines as timeline evidence.
- **Traces (TraceQL) → failure locus.** `tempo_get-attribute-names` → `tempo_traceql-search` / `tempo_get-trace` to pinpoint which downstream dependency or span failed.
- **Deployments / Kubernetes → the trigger.** Check deployment status and recent rollouts/cluster updates (`list_kubernetes_cluster_updates`, `list_application_deployments`, scheduled patches) to correlate the incident start with a release or infra change. A deploy timestamp immediately preceding the metric degradation is almost always the trigger.
- **Drone CI → what changed in that deploy.** Use the `drone` CLI (`drone build ls/info`, `drone log view`) to identify the build/commit that shipped and what it contained.
- **Dashboards → evidence links.** `search_dashboards` → `get_dashboard_summary` → `generate_deeplink` to produce time-bounded Grafana deep links for the Evidence column and Appendix. Use `get_panel_image` if a visual snapshot helps.
- **BigQuery → quantify order loss / business impact.** Use the `google-bigquery` skill to query order volume during the incident window vs. a baseline (same window prior day/week) to compute order loss. **Always dry-run first** to check bytes scanned, then execute. Show your calculation methodology in the Impact section.

When you cannot access a source (missing IAM scope, VPN, or SSO), note it explicitly rather than guessing — e.g. "Detection Time [TBD — alert-rule access unavailable]".

### Additional Context
- Ask the user clarifying questions using `AskUserQuestion` if critical information is missing:
  - Severity level (SEV1-SEV4) if not clear
  - Organization/team ownership
  - Squad name
  - Postmortem authors
  - Order loss or business impact numbers
  - Any context not available in the sources

## Step 2: Analyze & Synthesize

From all gathered context, extract and organize:

1. **Timeline**: Build a chronological timeline of events with UTC timestamps
2. **Root Cause**: Identify the root cause chain (Five Whys analysis)
3. **Impact**: Quantify customer and business impact (order loss, affected users, duration)
4. **Resolution**: What fixed the issue and when
5. **Lessons Learned**: What went well, what didn't, where we got lucky
6. **Action Items**: Immediate fixes and longer-term improvements (with Jira ticket links if available)

## Step 3: Generate Report

Generate the incident report in the EXACT format below. Use markdown formatting compatible with Confluence.

---

### Report Format

```
| **Postmortem status:** [Draft/In Progress/Done] **Incident severity:** [SEV1/SEV2/SEV3/SEV4] **Incident Channel:** [Slack channel link] **Organization:** [Organization name] **Tags:** [relevant tags] **Squad:** [Squad name] **Postmortem Authors:** [Author names] | **Occurrence Time:** [YYYY-MM-DD HH:MM:SS UTC] **Detection Time:** [YYYY-MM-DD HH:MM:SS UTC] **Acknowledge Time:** [YYYY-MM-DD HH:MM:SS UTC] **Graduation Time:** [YYYY-MM-DD HH:MM:SS UTC] **Mitigation Time:** [YYYY-MM-DD HH:MM:SS UTC] **Verification Time:** [YYYY-MM-DD HH:MM:SS UTC] **Closure Time:** [YYYY-MM-DD HH:MM:SS UTC] | **Time To Detect:** [calculated] **Time To Acknowledge:** [calculated] **Time To Graduate:** [calculated] **Time To Mitigate:** [calculated] **Time To Verify:** [calculated] **Time To Close:** [calculated] |
| --- | --- | --- |

| **Executive Summary** [2-4 paragraph summary of what happened, why, and the total impact duration] | **Impact** **Order Loss** [Quantified order/revenue loss with calculation methodology] **Customer impact** [Description of user-facing impact, number of affected users, affected features/services] |
| --- | --- |

| **Root Cause Analysis** **Five Whys?** [Chain of why questions drilling down to the root cause. Each "Why" should have a clear question and answer.] **Trigger** [The specific change or event that triggered the incident] **Resolution** [What was done to fix the issue] |
| --- |

| **Lessons Learned** **What went well** [Things that worked during incident response] **What didn't go well** [Gaps in monitoring, process, testing, etc.] **Where we got lucky** [Things that could have been worse but weren't] | **Action Items** **Immediate Action Items** [Fixes already applied, with Jira links] **Mid- and longterm Action Items** [Preventive measures, monitoring improvements, process changes - each with a Jira link] |
| --- | --- |

| **Incident Timeline** |
| --- |
| **Timestamp** | **Event** | **Evidence** |
| [YYYY-MM-DD HH:MM:SS UTC] | [What happened] | [Link to Slack message, dashboard, alert, etc.] |
| ... | ... | ... |

| **Appendix** [Screenshots, dashboard links, calculation spreadsheets, related documents] |
| --- |
```

---

## Step 4: Review with User

Present the generated report to the user for review. Ask if they want to:
1. **Edit** any section before publishing
2. **Publish** to Confluence (ask for the target space and parent page)
3. **Save locally** as a markdown file

## Step 5: Publish to Confluence (if requested)

If the user wants to publish:
- Use `createConfluencePage` with these defaults:
  - **cloudId:** `deliveryhero.atlassian.net`
  - **spaceId:** `22675468` (techfoundations)
  - **parentId:** `22675821` (Incident Reports parent page)
- Title format: `YYYY-MM-DD | [Brief incident description] | [Incident ID]`
- **IMPORTANT: Use ADF format, NOT markdown.** Set `contentFormat: "adf"` for proper rendering.

### ADF Structure

The report MUST use **6 full-width tables** (`layout: "full-width", width: 1800`) for professional formatting:

- **Table 0** (1 row, 3 cells): Header metadata | Timestamps | Time-to-metrics
- **Table 1** (1 row, 2 cells): Executive Summary | Impact (with sub-sections: Impact Summary, Customers, Vendors, Internal)
- **Table 2** (1 row, 1 cell): Root Cause Analysis — h2 heading, context paragraph, Five Whys (orderedList with nested answers), Trigger, Detection & Acknowledgement, Resolution (bulletList)
- **Table 3** (1 row, 2 cells): Lessons Learned (h2, bulletLists for went well/didn't/lucky) | Action Items (h2, bulletLists grouped by reduce likelihood/impact/recovery time)
- **Table 4** (N rows, 3 cols): Incident Timeline — first row has colspan=3 with h2 heading, second row has bold column headers (Timestamp, Event, Evidence), remaining rows are data
- **Table 5** (1 row, 1 cell): Appendix (h2, bulletList of links) + Executed Playbooks (h2)

### ADF Formatting Rules

- Section titles (Executive Summary, Impact, etc.): `paragraph` with `bold` text
- Major section headings (Root Cause Analysis, Lessons Learned, Action Items, Timeline, Appendix): `heading level 2` with `bold`
- Sub-headings (What went well, Trigger, To reduce likelihood): `paragraph` with `bold`
- Use `bulletList` for lessons learned and action items (not orderedList)
- Use `orderedList` with nested `orderedList` for Five Whys Q&A pairs
- Status badge: `{"type": "status", "attrs": {"color": "neutral", "text": "Draft"}}`
- Links: text with `link` mark containing `href`
- All table cells use `{"type": "tableCell", "attrs": {"colspan": 1, "rowspan": 1}}`
- Timeline header cell uses `colspan: 3`

After creating, share the page URL with the user.

## Guidelines

- Write in a factual, objective tone appropriate for a principal engineer
- All timestamps must be in UTC
- Prefer telemetry-derived timestamps over human recollection: detection from the alert's first-fired time, occurrence/mitigation from the metric degradation and recovery edges, trigger from the deploy/build time. Reconcile these against the Slack timeline and flag any discrepancies.
- Populate the timeline **Evidence** column with concrete links wherever possible: Grafana deep links (time-bounded), Loki log queries, Drone build URLs, Slack permalinks, and Jira tickets — not prose.
- Quantify Order Loss from BigQuery (incident window vs. baseline) and show the methodology; only fall back to "[TBD - needs input]" if the data is genuinely inaccessible.
- Calculate all "Time To X" durations from the timestamps
- If information is missing or unclear, explicitly note it as "[TBD - needs input]" rather than guessing
- Link to evidence (Slack messages, dashboards, Jira tickets) wherever possible
- The Five Whys should genuinely drill down to root cause, not just restate the problem
- Action items should be actionable and specific, not vague improvement suggestions
- Distinguish between the trigger (what changed) and root cause (why the change caused an issue)
