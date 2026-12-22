---
description: WhiteBox XAI Reports — 13 audit-ready report types (board pack, ISO/IEC 42001 SoA, EU AI Act Annex IV, GDPR DPIA, CCPA ADMT, NIST AI RMF, model card, fairness, drift, evidence pack, traceability matrix, stakeholder transparency note), branded templates, sign-off, secure external share links for auditors, and schedules.
---

# Reports

You have a deadline: an EU AI Act milestone, an ISO/IEC 42001 audit, a customer's vendor
questionnaire, a board meeting. You need a document you can hand over *without* translating it
yourself first. The **Report Studio** produces it from the evidence WhiteBox XAI already holds, in
PDF, Word or HTML, with your branding, sign-off and a verified way to share it.

It's under **Compliance & Evidence → Reports**, with three sub-tabs: **Report types**, **History**
and **Schedules**.

## Why you can trust what's in a report

- **Every number traces to a computation.** Explanations are live SHAP, LIME or DiCE output, and
  fairness and drift sections come from recorded audits and reports you can open by id.
- **Nothing is templated filler.** A report type that lacks the data it needs says **Needs data**,
  with the reason, rather than generating a document with placeholder text.
- **Governance records are enforced, not asserted.** Approvals, votes, control decisions and
  justifications in a report are the ones recorded in the platform, with who and when.
- **Every issued file can be checked later.** **Verify a file** confirms that a document someone
  hands back is byte-for-byte the one WhiteBox XAI generated.

For how SHAP, LIME and fairness metrics are computed, see [Assurance](assurance.md) and the
[Feature reference](features.md).

## How every report is laid out

An auditor opens a report with one question: what am I looking at, and how much should I trust it?
Every report type shares a layout built to answer that.

- **A document-control table** at the front: the report, the organization, the scope, the reporting
  period (when one applies), when it was generated, the frameworks it references, and a **How to
  read this report** note.
- **A findings summary**: how many findings sit at each rating (**Critical**, **High**, **Medium**
  and **Low**), how many areas have no issues, and how many have **data gaps**. Narrative findings
  carry a worded rating, so the severity doesn't rely on colour alone.
- **What this section shows an auditor**: a short note at the top of each evidence section, with the
  requirements it is relevant to, taken from the same control catalogs as your
  [Controls](compliance-evidence.md#controls).
- **A numbered contents list** with links (and page numbers in PDF) in the HTML and PDF formats, once
  a report has three or more sections. Word (DOCX) reports don't have one.

Charts appear only where the data exists. Depending on the report, they cover trust score by model,
open risks by severity, fairness metric values, drift per check and performance against the baseline.
If there isn't enough data to draw one, the report leaves the chart out and says the data is missing;
it never draws one from placeholder values.

Two reports go further on provenance. The **Auditor Traceability Matrix** includes an evidence
manifest: each artifact, its SHA-256 hash and where it came from. The **Evidence Pack** states how
its audit events were collected (hash-chained) and pins the exported file's hash, so a file handed
back later can be checked with **Verify a file**.

## Report types

| Report type | Scope | What it contains |
| --- | --- | --- |
| **Quarterly Board Pack** | Whole organization | Trust, risk and compliance posture across every monitored model, in plain governance language, including a **High-Risk AI Systems** section |
| **ISO/IEC 42001 Statement of Applicability** | ISO/IEC 42001 | Every control, your in/out-of-scope decision and justification, and a traceability matrix to the evidence for each in-scope control |
| **EU AI Act Annex IV Technical Documentation** | One AI system | The Annex IV technical documentation for a high-risk system: intended purpose, design, data governance and risk management measures |
| **EU AI Act Conformity Checklist** | EU AI Act | Your applicability decisions against the Act's conformity requirements, with justifications for anything out of scope |
| **GDPR Art. 35 DPIA / Art. 22 Automated-Decision Record** | GDPR | Article 30 processing records and Article 22 automated-decision rights requests, in one accountability record |
| **CCPA ADMT Risk Assessment** | CCPA | A risk assessment for automated decision-making technology under CCPA/CPRA |
| **NIST AI RMF Profile** | NIST AI RMF | Your applicability decisions mapped to the framework's functions and categories |
| **Model Card** | One AI system | Intended use, training data, performance and fairness evaluation results |
| **Fairness Audit** | One AI system | The most recent bias audit: fairness scores, per-group comparisons and flagged severity |
| **Drift Report** | One AI system | The most recent drift analysis, with the baseline and comparison periods it was measured against |
| **Evidence Pack** | Whole organization or one system | Trust, risk and compliance evidence bundled for an auditor |
| **Auditor Traceability Matrix** | Whole organization | Every in-scope control across every adopted framework, mapped to the evidence an auditor would check |
| **Stakeholder Transparency Note** | One AI system | A plain-language note for the people a system affects and the people who deploy it |

### Stakeholder Transparency Note

The note is written only from what you have recorded: the model card, the latest
[impact assessment](release-readiness.md#impact-assessment) and the latest bias audit, including its
fairness floor and your own justification. Its sections are **Capabilities and Intended Uses**, **Uses
Requiring Extra Care, and Unsupported Uses**, **Human Oversight and Automation Bias**, **Accuracy and
Fairness Disclosures**, **AI Interaction and Synthetic Content** and **What This Note Is Based On**.

Anything you haven't recorded reads **Not recorded**. The EU AI Act Article 50 lines, on telling people
they are dealing with an AI system and marking AI-generated content, repeat what your organization says it
does; WhiteBox XAI records it and does not check it.

Generating the note also files its hash as pending `transparency_note` evidence under EU AI Act Article 50,
for an analyst or administrator to approve.

### Status

Each report type card shows whether it can be generated now:

- **Ready**
- **Needs data**, with the reason, such as *"No bias audit has been run yet for credit_scoring"*,
  *"No ISO/IEC 42001 applicability decisions are recorded yet"*, or *"credit_scoring is classified
  limited risk; Annex IV technical documentation applies to high-risk systems"*
- **Not available yet**

### Generate a report

1. Choose a report type, and the AI system if its scope is one system.
2. Choose a format: **PDF**, **Word (DOCX)** or **HTML**.
3. Click **Generate**. The report is saved to **History**.

**Customize…** opens the template editor, and **Saved templates** lists your versions of that
report type, with **Edit** and **Generate**.

## Templates and writing style

The template editor has a live **Preview**. A template sets:

- **Template name**, **Format**, **Brand profile** (or **Organization default**) and **AI system**
- **Writing style**:
    - **Audience**: Compliance officer, Data scientist, Board and executives, Auditor or
      Administrator
    - **Tone**: Formal or Plain
    - **Level of detail**: Concise, Standard or Detailed
    - **Spelling**: US or UK
- **Glossary**: replace a platform term with your organization's term (**Platform says** → **Say
  instead**)
- **Sections**: include, remove and reorder sections, and **Add introduction** with placeholders
- **Default template**: use this template whenever the report type is generated

**Save template** keeps it, and **Generate** produces a report from it.

## Brand profiles

Reports carry your organization's branding from a **brand profile**. You can keep several, with one
set as the **Default**. Administrators edit them in **Settings → Brand profiles**; everyone else can
view them. A profile sets:

- **Colours**, with a contrast check
- **Font**: Inter, Arial, Helvetica, Georgia or Times New Roman
- **Cover layout**: Classic, Modern or Minimal
- **Header and footer text**, **Confidentiality marking** and **Disclaimer**
- **Watermark**: None, DRAFT or CONFIDENTIAL
- **Page size**: A4 or US Letter
- **Logo**

Margin text and the watermark repeat on every page of a PDF.

## History, sign-off and verification

**Report history** lists every generated report, with **Download**.

### Sign-off

A report can be signed off in three roles: **Preparer**, **Reviewer** and **Approver**. Use
**Sign as …** on a report. Each person can hold only **one** role on a given file, so the person who
prepared a report can't also approve it. Sign-offs are recorded against that exact file.

### Verify a file

**Verify a file** checks a document you've been handed against the reports WhiteBox XAI generated. If
the file was altered after it was issued, it won't match. It also says whether the file was signed:

| Result | Meaning |
| --- | --- |
| **Digitally signed** | A signature is on file for exactly this content. **Download signature (.sig.json)** saves it, with the signing time and where the public keys are |
| **No signature file** | A PDF with an embedded signature only |
| **No digital signature** | Nothing was signed |

The screen reports that a signature exists; it does not check that it is valid. Check validity
[offline](../learn/verify-evidence-offline.md), which doesn't rely on us. From the API,
`POST /api/v1/export/exports/verify` takes the file (up to 50 MB) with a session, an API key or a share
link's token, and `GET /api/v1/export/exports/{export_id}/signature` returns the signature file.

## Share a report with an auditor

Sharing a report with someone outside your organization, such as an external auditor or a
customer's security team, doesn't mean emailing a PDF or creating them an account. Secure external
share links send one completed report to one email address, with an expiry date and a verification
step.

1. In **History**, choose **Share with an auditor** on a report.
2. Pick a preset:

    | Preset | Link expires after | Watermark |
    | --- | --- | --- |
    | **Share with auditor** | 30 days | CONFIDENTIAL |
    | **Quick preview** | 2 days | DRAFT |

3. Enter the recipient's email address and **Send share link**.

The recipient opens a page titled **Evidence report shared with you**, chooses **Email me a
verification code**, enters the 6-digit code sent to that same address, and then **Download
report**. The share list shows each share's state (**Waiting for them to verify**, **Opened** with
a view count, **Revoked** or **Expired**), and **Revoke** stops a share immediately.

The two presets cover the dashboard. From the API you can instead set `expires_in_days` (1 to 90,
7 if you leave it out) and a watermark on `POST /api/v1/export/exports/{export_id}/share`.

!!! note "Only HTML files are watermarked"
    A shared PDF, Word or CSV file is delivered as generated, with no DRAFT or CONFIDENTIAL stamp.

How the link is protected:

- The link is a **locator, not a credential**. Opening it reveals nothing until the recipient proves
  they control the email address.
- The code is valid for **10 minutes**, and **5** wrong entries lock it.
- The download token issued after verification is scoped to that one report and expires after
  **15 minutes**.
- Revoking a share blocks any further code request or verification immediately.
- Every step (created, code requested, verified, denied, viewed, revoked) is written to the
  [audit trail](compliance-evidence.md#audit-trail).

## Schedules

**Schedules → New schedule** runs a template automatically:

- **Name**, **Template to run** and **Active**
- **How often**: **Every day**, **Every week**, **Every 30 days**, **Every 90 days**, or **Custom**
  (a cron expression, in UTC)
- **Tell these addresses when it finishes**: who is notified when a run completes
- **Also e-mail the report as a secure link** → **Send the report to**: recipients who get the report
  itself, through the same verified share link as above, never as an attachment

A schedule whose delivery settings are incomplete is refused when you save it, rather than failing at its
first run. If no address is set for notices about a run, they go to the person who created the schedule.

Each schedule shows **Next run**, **Last run**, **Runs** and **Failures**. Failed runs are retried,
and each schedule runs once per period.

## From code

Generate a report type through the SDK:

```python
types = client.reports.list()        # ids, names, scope and availability
result = client.reports.generate(report_type_id="fairness_audit", model_id=model_id, format="pdf")
html = client.reports.preview(report_type_id="fairness_audit", model_id=model_id)
```

Report type ids: `quarterly_board_pack`, `iso42001_statement_of_applicability`,
`eu_ai_act_annex_iv_technical_documentation`, `eu_ai_act_conformity_checklist`,
`gdpr_dpia_automated_decision_record`, `ccpa_admt_risk_assessment`, `nist_ai_rmf_profile`,
`model_card`, `fairness_audit`, `drift_report`, `evidence_pack`, `auditor_traceability_matrix`,
`stakeholder_transparency_note`.
Take ids from `client.reports.list()` rather than hard-coding them.

A generated report is an **export** with an id. To save the file from Python:

```python
from whiteboxxai import ExportFormat

result = client.reports.generate(
    report_type_id="model_card", model_id=model_id, format=ExportFormat.PDF  # PDF, HTML or DOCX
)
client.reports.download(result, path="model_card.pdf")     # writes the file and returns its bytes
# async: await client.reports.agenerate(...); await client.reports.adownload(result, path=...)
```

!!! note "Requires SDK 1.4.0 or later"
    `ExportFormat`, `client.reports.download()` and `adownload()` were added in 1.4.0. On an older
    version, pass `format="pdf"` to `generate` and download with the endpoint below.

Download, share and sign it through the export endpoints:

```bash
# Download
curl -L -o report.pdf https://api.whiteboxxai.com/api/v1/export/exports/{export_id}/download \
  -H "Authorization: Bearer $WHITEBOX_API_KEY"

# Share with an auditor (presets: share_with_auditor, quick_preview)
curl -X POST https://api.whiteboxxai.com/api/v1/export/exports/{export_id}/share \
  -H "Authorization: Bearer $WHITEBOX_API_KEY" -H "Content-Type: application/json" \
  -d '{"recipient_email": "auditor@example.com", "preset": "share_with_auditor"}'

# Record a sign-off: "prepared", "reviewed" or "approved"
curl -X POST https://api.whiteboxxai.com/api/v1/export/exports/{export_id}/signoffs \
  -H "Authorization: Bearer $WHITEBOX_API_KEY" -H "Content-Type: application/json" \
  -d '{"role": "reviewed"}'
```

Data exports in other formats (CSV, Excel, JSON, Markdown) for model performance, drift, bias,
explainability, LLM monitoring, the risk register and the trust score are available from
`POST /api/v1/export/exports`, with schedules under `/api/v1/export/scheduled-reports`. See the
[API Reference](../sdk/api-reference.md#reports-and-exports).

Generating reports, sharing and scheduling don't count as
[Governance Events](../get-started/governance-events.md).

## FAQ

**Is a report a snapshot or live?** A snapshot. A generated report records the evidence as it was
when generated, so it stays stable for an audit. Generate again, or schedule it, to reflect newer
data.

**What if part of a report has no data?** It says so. An empty, labelled section is more
defensible under audit than a filled-in one.

**Can an AI assistant generate reports?** Yes, through the Python SDK. The
[MCP server](../integrations/mcp.md) has no report-generation tools.
The [compliance-assistant prompt](../agent-resources/prompts.md) tells it to give you the download
link and date rather than paraphrase a report it hasn't read.
