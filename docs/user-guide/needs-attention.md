---
description: The WhiteBox XAI Needs Attention queue — alerts, risks, reviews and deadlines ranked worst first, with filters, saved views and row actions; plus All Alerts, Alert Rules, which notification channels a fired rule tells, and escalation policies.
---

# Needs Attention

**Needs Attention** gathers everything that needs a person into one queue, worst first. It has three
tabs: **Needs Attention**, **All Alerts** and **Alert Rules**. Press `g` then `a` to get here, or
click the bell in the header.

## The queue

The queue combines four sources:

| Source | Examples |
| --- | --- |
| **Alerts** | Active alerts on a model's performance, drift or safety |
| **Risks** | Open entries in the [AI Risk Register](risk-register.md) |
| **Reviews** | Review requests waiting for a decision |
| **Deadlines** | Audit dates, regulatory dates and review or risk-treatment due dates from the compliance calendar |

### Filter it

- **Source** and **Severity**, each with a count
- **Deadlines due within**: 7 to 90 days

Save a filter combination you use often with **Saved views**. See
[saved views](index.md#saved-views).

### Act on a row

Depending on what the row is: **Acknowledge**, **Assign to me**, **Open review**, **Open risk**,
**Open dossier** or **Open compliance**. Acknowledging and resolving alerts are recorded in the
audit trail under your name.

## All Alerts

Every alert for your organization, with **Total Alerts**, **Active**, **Acknowledged** and
**Resolved** counts, a search box, and status and severity filters. **Acknowledge** and
**Resolve** are on each alert.

## Alert Rules

Alert rules describe the conditions you want to be warned about: a metric, an operator (`gt`, `gte`,
`lt`, `lte`, `eq`, `ne`) and a threshold, with a severity. The tab lists each rule's **Name**,
**Type**, **Severity**, **Status**, **Conditions**, **Notifies**, **Times Triggered** and **Created** date, with
buttons to disable or enable, edit and delete it. **Notifies** reads *N channel(s)* or **Dashboard only**.
**Create Alert Rule** opens the rule form, where **Minutes between alerts** sets how soon the same rule can
fire again.

### When rules are evaluated

Active rules for a model are evaluated automatically whenever new evidence arrives for it:

| Event | Values a rule can match |
| --- | --- |
| Performance metrics are logged (`client.metrics.create` / `create_batch`) | Each metric by its name, for example `accuracy` |
| A drift report is created | `drift_score`, `drifted_features_count`, and the report's numeric metrics as `drift_<name>` |
| A bias audit completes | `overall_fairness_score`, `bias_detected` (1 or 0), `disparate_impact_ratio`, `demographic_parity_diff` |
| A [Trust Score](trust-score.md) snapshot is taken (daily) | `trust_score`, and `trust_score_drop` (points lost since the previous snapshot) |

A rule whose conditions are met opens an alert, unless the rule is within its throttle
window. New alerts appear in this queue and under **All Alerts**, are counted on the rule's **Times
Triggered**, and are available through the API and MCP server. The rule's
[notification channels](#who-a-fired-rule-tells) are then told.

A model with no Trust Score yet, or no earlier snapshot to compare with, can't trip a rule on that metric.

A rule's `metric_name` must match the name the value arrives under. Test a rule before relying on it
with `client.alerts.evaluate_rule(rule_id, metric_values={...})` or the
`whitebox_alerts_evaluate_rule` MCP tool, which checks it without opening an alert.

Choose thresholds yourself. WhiteBox XAI doesn't present a default threshold as a regulatory
requirement.

## Notifications

Delivery channels (Slack, email, webhook, SMS and PagerDuty) are set up by an administrator in
**Settings → Integrations**, where each channel has **Send test**. See [Settings](settings.md).

### Who a fired rule tells

A rule tells the channels you choose on it, under **Notification Channels** in the rule form. With none
chosen, it raises alerts on the dashboard only and tells nobody.

Through the API or SDK, each entry names one of your organization's channels by its id, from
`GET /api/v1/notifications/channels`:

```json
"notification_channels": [
  { "type": "slack", "enabled": true, "config": { "channel_id": 3 } }
]
```

An entry with an address or webhook URL written into it, or the id of a channel that isn't yours, is refused
with `422`.

Each channel is tried once for each alert, and every attempt is recorded:
`GET /api/v1/notifications/deliveries?alert_id={id}` shows whether it went out and, if not, why. The subject
starts with the severity, and the message links to **Needs Attention**.

A **webhook** channel receives this body, unless the channel has its own payload template:

```json
{
  "alert": {
    "subject": "[HIGH] Alert: Low accuracy",
    "message": "...",
    "severity": "HIGH",
    "timestamp": "2026-12-07T12:00:00",
    "metadata": { "rule_id": "...", "model_id": "..." }
  }
}
```

There is no Microsoft Teams or n8n channel type; point a webhook channel at the URL those tools give you.

### Escalation

An escalation policy tells more channels when nobody acts on an alert. Policies are managed through the API
(`/api/v1/alert-management/escalation-policies`) or the SDK:

```json
{
  "organization_id": "your-organization-id",
  "name": "Unacknowledged high alerts",
  "applies_to_severities": ["high", "critical"],
  "escalation_rules": [
    { "level": 1, "delay_minutes": 30, "notify_channels": ["slack"] },
    { "level": 2, "delay_minutes": 60, "notify_channels": ["pagerduty"] }
  ]
}
```

- `notify_channels` takes channel ids, channel names, or a channel type, which means every enabled channel of
  that type. Only channels are contacted; `notify_user_ids` doesn't reach anyone.
- Level 1's delay counts from the alert; each later level's delay counts from the level before. Number levels
  1, 2, 3 without gaps.
- Acknowledging or resolving the alert stops the escalation.
- A policy can also be limited with `applies_to_types` and `applies_to_model_ids`.

Due escalations are checked every two minutes. A snoozed alert comes back within five minutes of the snooze
ending.
