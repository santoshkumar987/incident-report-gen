# Sample Incident Report Output

> This is an example of what the `/incident-report` command generates. The actual Confluence page uses ADF (Atlassian Document Format) with full-width tables for professional formatting.

---

## Header Table (3 columns)

| Metadata | Timestamps | Durations |
|----------|-----------|-----------|
| **Postmortem status:** Draft | **Occurrence Time:** 2026-04-14 ~08:00 UTC | **Time To Detect:** ~1 day 1 hour |
| **Incident severity:** SEV3 | **Detection Time:** 2026-04-15 09:17 UTC | **Time To Acknowledge:** 13 minutes |
| **Incident Channel:** [#incident-channel](https://slack.com/archives/EXAMPLE) | **Acknowledge Time:** 2026-04-15 09:30 UTC | **Time To Graduate:** 2 days 0 hours 9 minutes |
| **Organization:** Data Engineering | **Graduation Time:** 2026-04-17 09:39 UTC | **Time To Mitigate:** 3 hours 18 minutes |
| **Squad:** Data Engineering | **Mitigation Time:** 2026-04-17 12:57 UTC | **Time To Verify:** 33 minutes |
| **Authors:** Engineer A, Engineer B | **Verification Time:** 2026-04-17 13:30 UTC | **Time To Close:** 12 minutes |
| | **Closure Time:** 2026-04-17 13:43 UTC | |

---

## Executive Summary | Impact (2 columns)

### Executive Summary

On [date], [system/pipeline] began failing due to [root cause]. The issue was detected on [date] when [who] reported [symptom]. The team confirmed the root cause on [date], applied [mitigation], and resolved the issue by [date].

Total duration of impact was approximately [N] days. Monitoring failed to catch [specific gap], highlighting [lesson].

### Impact

**Impact Summary**
[TBD -- needs investigation] or quantified order/revenue loss with calculation methodology.

**Customers**
[N] users affected across [region/product]. [Feature] returned degraded results for ~[N] days.

**Vendors**
Vendors may have experienced reduced visibility due to [issue].

**Internal**
[Team] spent ~[N] days investigating. The incident exposed gaps in [area].

---

## Root Cause Analysis (full width)

[Context paragraph explaining the system and what went wrong.]

**Five Whys**

1. **Why did [symptom] occur?**
   - Because [component] was [state] -- last successfully [action] on [date].

2. **Why was [component] in that state?**
   - Because the [pipeline/process] failed on [dates].

3. **Why did [pipeline/process] fail?**
   - Because [infrastructure/code issue].

4. **Why wasn't this caught by monitoring?**
   - Because [monitoring gap explanation].

5. **Why was [system] configured this way?**
   - **Root Cause:** [Fundamental issue -- cost optimization, missing tier classification, etc.]

**Trigger**
[The specific change or event that triggered the incident.]

**Detection and Acknowledgement**
[How and when the issue was detected, acknowledged, and escalated.]

**Resolution**
- **Immediate:** [Quick fix applied]
- **Short-term:** [Structural fix]
- **Remaining gaps:** [Expected behavior explanation if applicable]

---

## Lessons Learned | Action Items (2 columns)

### Lessons Learned

**What went well**
- Collaborative incident response across the team
- Quick root cause identification once investigation began
- [Workaround] as a successful mitigation
- Proactive escalation to formally declare the incident

**What didn't go well**
- Silent monitoring failure: [specific gap]
- Delayed incident declaration: [N] days between detection and formal declaration
- [Classification/tiering] too relaxed for customer-facing impact
- Monitoring showed healthy status despite consecutive failures

**Where we got lucky**
- Issue limited to [scope], didn't cascade
- [Team/user] proactively reported the issue (human detection)
- Stale data still provided partial functionality

### Action Items

**Immediate Action Items**
- [Fix 1] -- **Done** (Owner)
- [Fix 2] -- **Done** (Owner)

**Mid- and longterm Action Items**

*To reduce likelihood*
- [Action] [TBD -- Jira ticket to be created]
- [Action] [TBD -- Jira ticket to be created]

*To reduce impact*
- [Action] [TBD -- Jira ticket to be created]

*To reduce recovery time*
- [Action] [TBD -- Jira ticket to be created]
- [Action] [TBD -- Jira ticket to be created]

---

## Incident Timeline

| Timestamp | Event | Evidence |
|-----------|-------|----------|
| 2026-04-13 | Last successful artifact generated | [Slack](https://slack.com/example) |
| 2026-04-14 ~08:00 UTC | Pipeline begins failing | [Doc](https://docs.google.com/example) |
| 2026-04-15 09:17 UTC | Engineer reports issue | [Slack](https://slack.com/example) |
| 2026-04-15 09:30 UTC | Issue acknowledged | [Slack](https://slack.com/example) |
| 2026-04-16 08:02 UTC | Root cause identified | [Slack](https://slack.com/example) |
| 2026-04-16 13:31 UTC | Escalation -- incident recommended | [Slack](https://slack.com/example) |
| 2026-04-17 09:39 UTC | **Incident formally declared** | [Slack](https://slack.com/example) |
| 2026-04-17 12:57 UTC | Resolution posted | [Slack](https://slack.com/example) |
| 2026-04-17 13:43 UTC | **Incident Resolved** | [Slack](https://slack.com/example) |

---

## Appendix

- [Relevant Doc 1](https://example.com)
- [OpsGenie Incident](https://opsgenie.com/example)
- [StatusPage](https://statuspage.com/example)
- SQL query for investigation: [Slack message](https://slack.com/example)

### Executed Playbooks

No formal playbooks were executed. / Link to playbooks used.
