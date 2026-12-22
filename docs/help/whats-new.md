---
description: What's new in WhiteBox XAI since August 2026 — signed evidence packs, SIEM export, API key scopes, the sign-in policy and Security page, Responsible AI release controls, unregistered AI discovery, Microsoft Foundry, the Enhanced Dashboard, Governance Events pricing, Report Studio, evaluations and prompt versions, SDK 1.4.0, MCP server 0.3.0, agent skills, authenticator-code voting, automatic alert rules, Policy-as-Code and more.
---

# What's new

Changes since the previous documentation update (27 August 2026), newest areas first.

## December 2026

### Fairness, classification and verdicts

- Fairness audits say [whether a gap is more than chance](../user-guide/features.md#is-the-gap-more-than-chance),
  and compute predictive parity against a threshold
- The EU AI Act tier is [decided by category](../account/ai-regulations.md#how-the-risk-tier-is-decided), with
  the provision cited and no score. The NIST AI RMF assessment gives counts, not scores
- Dossiers have up to six [verdicts](../user-guide/model-register.md#governance-verdict), adding performance and
  feature attribution, each linked to its evidence
- Register LLM applications, RAG pipelines, agents and vendor models from the dashboard

### Alerts, gateways and explanations

- A fired alert rule now [tells the channels chosen on it](../user-guide/needs-attention.md#who-a-fired-rule-tells),
  and escalation policies run on their own. Rules that wrote an address into the rule notify nobody until you
  choose a channel
- Rules can watch `trust_score` and `trust_score_drop`
- [AWS Bedrock](../integrations/gateways.md#aws-bedrock) is an LLM gateway connection, with Guardrails results
- [Upload a model file](../user-guide/assurance.md#give-explanations-the-model-file) for explanations, or
  [record attributions you computed](../user-guide/assurance.md#no-model-file-record-your-own-attributions)
- In the next SDK release: [background sending](../sdk/index.md#send-in-the-background) for `ModelMonitor`

### Evidence integrity and audit

- Evidence packs are [signed and timestamped](../user-guide/compliance-evidence.md#signatures-and-timestamps),
  and can be [verified offline](../learn/verify-evidence-offline.md)
- The audit trail has a signed chain head, and its hashes now cover every field of an event
- [Stream the audit trail to your SIEM](../integrations/siem.md)

### Security and access

- **API keys have scopes**: Ingest (default), Read only or Full. Keys created earlier are now Ingest. See
  [what a key can do](../account/api-keys.md#what-a-key-can-do)
- **Every change needs the analyst role or above**, with a few exceptions for your own account and review
  boards. You can no longer approve your own evidence or policy unless nobody else can
- [Sign-in policy](../account/sign-in-policy.md): require two-factor authentication and end idle sessions
- A [Security page](../user-guide/security.md), with AI content safety, redaction and audit integrity
- [AI drafting](../user-guide/governance.md#ai-drafting) runs on Azure OpenAI or Microsoft Foundry, yours
  or ours
- Each review vote shows [which version](../user-guide/governance.md#which-version-a-vote-was-cast-on) of
  the request it was cast on
- Free plan [allowance warnings](../get-started/governance-events.md#when-you-reach-the-limit)

### Responsible AI release controls

- An **impact assessment** per system and a **release gate** set to block, warn or off. See
  [Release readiness](../user-guide/release-readiness.md)
- **Partial** evidence, remediation plans with an owner and due date, and a five-column Statement of
  Applicability. See [Controls](../user-guide/compliance-evidence.md#partial-evidence)
- An [AI security policy studio](../user-guide/compliance-evidence.md#ai-security-policy-studio), and new
  [security rules](../integrations/policy-as-code.md#security-rules) in `whitebox.yaml`
- A [standing RACI playbook](../user-guide/governance.md#standing-raci-playbook) and
  [concern intake](../user-guide/governance.md#concerns)
- A [Stakeholder Transparency Note](../user-guide/reports.md#stakeholder-transparency-note), the
  thirteenth report type
- A [fairness floor](../user-guide/assurance.md#fairness-floor) and
  [starter test sets](../user-guide/evaluations.md#starter-test-sets)

### Unregistered AI systems

**Unregistered AI** lists AI resources in the Azure subscriptions you connect, and LLM gateway traffic that
no AI system owns. You link each one to an AI system record or exempt it with an audited reason. Connecting
Azure subscriptions and running discovery on demand are on Business Cloud. See
[Unregistered AI systems](../user-guide/unregistered-ai.md).

### Microsoft Foundry

**Settings → LLM gateway** has a **Microsoft Foundry** tab. Calls from Foundry models and agents come in
through OpenTelemetry tracing, forwarded Azure Monitor logs, or a Python SDK wrapper, and are filed by
Foundry project and agent. Azure AI Content Safety results are shown as Microsoft returned them. See
[Microsoft Foundry](../integrations/microsoft-foundry.md).

## November 2026

### SDK and MCP server updates

- **SDK 1.3.0 integration helpers work.** `register_from_model()` and `register_application()` for
  scikit-learn, XGBoost, LightGBM, PyTorch, Keras, Hugging Face and LangChain send a valid model type,
  version, features and baseline metrics, and the LangGraph and multi-agent helpers record workflows. The
  client reads `WHITEBOX_API_KEY` and `WHITEBOX_BASE_URL` when you don't pass them. See
  [Python SDK](../sdk/index.md#framework-integrations)
- **Offline mode** queues in `./WHITEBOX_offline` by default and also queues LLM call logs. See
  [Offline Mode](../sdk/offline-mode.md)
- **MCP server 0.3.2** accepts an API key in an `X-WhiteBox-API-Key` header as well as
  `Authorization: Bearer`. See [MCP Server](../integrations/mcp.md#hosted-endpoint-authentication)
- **SDK 1.4.0** adds `ExportFormat` with `client.reports.download()`, and
  `client.llm_xai.rag_attribution()` with `get_unified_explanation()`. See [Python SDK 1.4.0](#python-sdk-140)

### Single sign-on with Microsoft Entra ID

People can sign in with their work accounts, and administrators can require it. See
[Single Sign-On](../account/single-sign-on.md).

- **Settings → Single sign-on** on Business Cloud and above, with **Connect Microsoft Entra ID**
- **Require SSO** refuses password, social and email-link sign-in for everyone except the break-glass
  administrators you choose; API keys are unaffected
- Accounts created on first sign-in, and roles that follow the Microsoft app role at each sign-in

### ServiceNow AI Control Tower evidence

**Sync from ServiceNow AICT** pulls change approvals, vendor risk assessments, AI governance records and
incidents into **Compliance & Evidence** as SHA-256-hashed, pending evidence that an administrator approves.
Records can also be pushed to the API. See
[ServiceNow AI Control Tower](../user-guide/compliance-evidence.md#servicenow-ai-control-tower).

### Reports, evidence packs and the Overview

- **Reports** share one auditor layout: a document-control table, a findings summary, "What this section
  shows an auditor" notes and, in HTML and PDF, a contents list. See
  [How every report is laid out](../user-guide/reports.md#how-every-report-is-laid-out)
- **Evidence packs** have a **Reporting period** (30 days, 90 days or 12 months) and a **What's in this
  pack** preview before you generate
- **Present** on the Overview is now five slides, adding **Trends & trajectory**, with **Home**, **End**,
  **1** to **5** and a **Fullscreen** button
- **Value & impact** shows combined AI spend and returns computed only from the assumptions you set, and
  says so where nothing is set. See [Overview](../user-guide/overview.md#value--impact)

### LLM & RAG attribution and explainability

**Observability → LLM & RAG** has a panel for RAG claim grounding, token attribution and prompt
robustness, and the API has `POST /api/v1/llm-xai/rag-attribution`. See
[Attribution & explainability](../user-guide/observability.md#attribution--explainability).

### How long data is kept

Raw telemetry is kept 90 days on Free, and 365 days by default on Business Cloud, adjustable from 1 to
7 years. Audit-trail events, evidence packs, drift reports and bias audits are not purged. See
[Plans & Limits](../get-started/plans.md#how-long-data-is-kept).

### OpenTelemetry, Portkey, Kong and Azure API Management gateways

**Settings → LLM gateway** now has tabs for four more sources besides LiteLLM, each a separate connection
with its own token, rules and health. See [LLM gateways](../integrations/gateways.md).

- **OpenTelemetry (OTLP)**: traces from a Collector or straight from an SDK, over HTTP as JSON or Protobuf.
  Only GenAI spans are kept, and the others cost nothing
- **Portkey**: Portkey's OpenTelemetry log export, with Portkey metadata and workspaces used to file calls
- **Kong AI Gateway**: the `http-log` plugin alongside `ai-proxy`, with calls filed by Kong consumer
- **Azure API Management**: an outbound policy that records model, tokens and timing per call, with calls
  filed by APIM product and subscription
- The **Integrations** card, now titled **LLM gateways**, counts calls recorded across every gateway and
  shows whichever needs attention most, by name
- The token banner says where each gateway takes the token, and each tab says what its gateway sends

### LiteLLM gateway

Connect a LiteLLM gateway once and every call through it is recorded in WhiteBox XAI and filed under the AI
system it belongs to, with no change to your teams' code. See [LiteLLM gateway](../integrations/litellm.md).

- **Settings → LLM gateway** to connect, with a token shown once and a configuration block to paste into LiteLLM
- A verdict in words on whether it is working, including when **calls are being lost** because a batch was
  refused and LiteLLM will not resend it
- **Redact personal data**, **Metadata only** or **Store everything as sent**, with the limits of pattern
  redaction stated beside the choice
- **Unregistered traffic**: every team, key, model and tag label seen in the last 30 days that no rule claims,
  each assignable to an AI system; assigning also files the last 30 days of matching calls. **Add rule**
  writes a rule for a label that hasn't appeared yet.
- A card on **Settings → Integrations** with the same verdict

## October 2026

### Enhanced Dashboard

A redesigned dashboard is now the default for every account, organized around the questions a risk team
gets asked. See [The Enhanced Dashboard](../user-guide/index.md).

- **Overview** with posture tiles, framework readiness as "N of M controls evidenced", trends, value and
  impact, a five-step **readiness setup** wizard, and **presentation mode** for board meetings
- **Needs Attention**: alerts, risks, reviews and deadlines in one queue, worst first
- **Model Register** with a **dossier** per system: verdicts you can mark reviewed, signals, model card,
  control coverage, trust score history and audit trail
- **Assurance**: explainability (now including **DiCE counterfactuals**), fairness and drift, each with a
  plain-language verdict
- **Observability**: performance, **LLM & RAG audit trails**, agents and evaluations
- **Compliance & Evidence**: framework detail for all five frameworks, control applicability decisions,
  evidence filing and approval, **Collect system evidence**, evidence packs, a compliance calendar and an
  audit trail with an integrity check
- **Reviews & Decisions**: requests, boards, the decision archive and RACI in one place
- **Lenses** ("View as"), a **⌘K** command palette, keyboard shortcuts and saved views
- A **Support** page with an in-app request form

The Classic layout remains available for now from the avatar menu.

### Compliance

- Control catalogs for **ISO/IEC 42001** (63 controls), the **EU AI Act** (28, following the Digital AI
  Omnibus amendments), **GDPR** (25), **CCPA** (22) and **NIST AI RMF** (19 categories). See
  [Compliance frameworks](../account/ai-regulations.md).
- **ISO/IEC 42001 registers**: record AIMS policies with an approval step, and measurable AI objectives,
  from the dashboard.
- **NIST AI RMF** detail by core function, with open risks per function.
- **Access reviews** in **Settings → Security posture**: keep or revoke each account, with notes, recorded
  as attestations.
- **Model card refresh** from the dossier, pulling the latest metrics, drift and bias results.
- New risk register categories: **hallucination** and **privacy**. Changing severity thresholds now
  re-rates every risk.

### Reports

The **Report Studio** replaces the old report engine: 12 report types in PDF, Word or HTML, templates with
writing style and glossary, multiple **brand profiles**, **Preparer / Reviewer / Approver sign-off**,
**Verify a file**, auditor share links with presets and watermarks, and schedules that send a secure link.
See [Reports](../user-guide/reports.md).

### Governance

- Votes and finalizations need a current **authenticator code**, and are refused if the request changed
  since the voter opened it. Organization API keys can't vote.
- Review requests take **attachments** and typed discussion comments.

### Evaluations and prompts

- **Golden datasets**, deterministic scoring (exact match, required phrases, rule-based checks), and a
  **regression check** between prompt versions. No LLM-as-a-judge.
- **Governed prompt versions** with a design → verify → deploy → retired lifecycle, rollback, and links
  from each LLM call to the version that produced it.

See [Evaluations & Prompt Versions](../user-guide/evaluations.md).

### Alerts

Alert rules are now **evaluated automatically** when metrics are logged, drift reports are created and
bias audits complete. See [Needs Attention](../user-guide/needs-attention.md#when-rules-are-evaluated).

### Policy-as-Code & GitOps

Sync a `whitebox.yaml` policy from your repository and evaluate a model against it to warn or block a
deployment from CI. The [WhiteBox XAI Governance Action](https://github.com/AgentaFlow/whitebox-governance-action)
(`uses: AgentaFlow/whitebox-governance-action@v1`) runs both steps in GitHub Actions. Sync now refuses
an action other than `warn` or `block`, and the old `agent_ticket` / `human_review` defaults are
evaluated as `warn`. See [Policy-as-Code & GitOps](../integrations/policy-as-code.md).

### Pricing

Plans are now sized in **Governed AI Systems** and **Governance Events** instead of API calls. Free
includes 1 system and 2,500 events a month; Business Cloud up to 10 systems and 100,000 events, with
overage at $5 per 10,000. Dashboard use, reads, configuration and reports are free. See
[Plans & Limits](../get-started/plans.md) and [Governance Events](../get-started/governance-events.md).

### Python SDK 1.4.0

- `ExportFormat` and `client.reports.download()` / `adownload()` save a generated report as PDF, HTML
  or DOCX. They refuse a link on any host other than your `base_url`, so the API key is never sent elsewhere
- `client.llm_xai.rag_attribution()` and `get_unified_explanation()`
- `client.reports.generate()` sends `format` and `model_id` the way the API expects; before this it
  was refused with a 422. It also takes `brand_profile_id`, `template_id` and `settings`
- `ModelMonitor.detect_drift()` runs on the model's recently logged predictions: pass `window_size` and
  `feature_names`, not data. `log_prediction(auto_explain=True)` now generates the explanation
- **Python 3.10 or later** is required; 3.9 is no longer supported

### Python SDK 1.3.0

- `governance_run()` to group a run's records into shared Governance Events
- `client.prompts`, `client.compliance` and `client.reports`
- Model version comparison (`compare_versions`, `version_changelog`, `list_git_versions`)
- DiCE counterfactual parameters on explanations
- `client.governance.get_review_request` and `submit_decision`
- Clearer rate-limit handling: long `Retry-After` waits are raised rather than slept through

See [Python SDK](../sdk/index.md) and [LLM monitoring](../sdk/llm-monitoring.md).

### MCP server 0.3.0

- **197 tools** across 18 domains, including prompts, compliance, model diff and alert triage
- **MCP Apps** interactive cards for explanations, alert triage, governance dossiers, ISO/IEC 42001 status
  and model version diffs
- API-key-only local authentication, and a hosted endpoint at `https://api.whiteboxxai.com/mcp/`
- Governance voting from the dossier card, with a person's own session and authenticator code

See [MCP Server](../integrations/mcp.md).

### For AI agents

Seven public [agent skills](../agent-resources/skill-libraries.md), a compliance-assistant prompt, and a
[`llms.txt`](https://docs.whiteboxxai.com/llms.txt) index of these docs.
