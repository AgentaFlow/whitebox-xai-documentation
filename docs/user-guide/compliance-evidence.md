---
description: WhiteBox XAI Compliance & Evidence — framework readiness for ISO/IEC 42001, the EU AI Act, GDPR, CCPA and NIST AI RMF, control applicability decisions, evidence filing and approval, automatic system evidence collection, evidence packs, the compliance calendar and the tamper-evident audit trail.
---

# Compliance & Evidence

**Compliance & Evidence** shows *what an auditor would be handed today, and exactly which controls
would still be missing an artifact*. It works across the five frameworks WhiteBox XAI covers: ISO/IEC
42001, the EU AI Act, GDPR, CCPA and NIST AI RMF.

WhiteBox XAI **records evidence; it does not certify compliance.** It shows which controls you've
decided apply, which have approved evidence, and where the gaps are. Whether that evidence satisfies
a regulator or auditor is your organization's call.

Press `g` then `e` to get here. The tabs are **Frameworks**, **Controls**, **Evidence packs**,
**Reports**, **Calendar** and **Audit trail**.

## Frameworks

One card per framework. Each card shows:

- **N of M controls with approved evidence**: always a count, never a percentage
- **Not adopted**, **Assessment not started** or **Start assessment** when there's nothing to count
  yet
- the next **audit date**
- up to three **open gaps**, each with an action to close it, such as **File evidence**, **Run a
  fairness audit**, **Generate a model card**, **Update the risk register**, **Review monitoring**,
  **Review open alerts**, **Review consent records** or **Upload the policy document**

Adopting a framework and setting its audit date are part of the
[readiness setup](overview.md#readiness-setup-wizard).

### Framework detail

**Open the framework** opens a detail panel with framework-specific records:

| Framework | Detail panel |
| --- | --- |
| **ISO/IEC 42001** | Controls by clause (4–10), open gaps, assessments recorded, **Record an assessment**, **Download the certification package** (JSON). **AIMS Policies & Guidelines**, with an **Approve** step for policies pending approval, and **AI Objectives**. |
| **EU AI Act** | Assessments against the EU AI Act, **risk classification** per system, and conformity assessments |
| **GDPR** | Data subject requests (newest first) and the breach register |
| **CCPA** | Consumer requests |
| **NIST AI RMF** | Categories by core function (**GOVERN**, **MAP**, **MEASURE**, **MANAGE**) with open risks per function, open gaps and assessments recorded |

#### ISO/IEC 42001 policies and objectives

The ISO/IEC 42001 panel has registers for **AIMS Policies & Guidelines** (Clause 5) and **AI
Objectives** (Clause 6.2):

1. **Record AIMS Policy**: give the policy a title (for example *Organizational AI Acceptable Use
   Policy*), a **Version** and its **Content**: the policy statements, scope and operational
   requirements. A new policy is **Pending Approval**.
2. **Approve**: an analyst or administrator who didn't write it approves a pending policy, and it shows
   as **Approved**. The approval is recorded in the audit trail with the approver's name. See
   [separation of duties](#separation-of-duties).
3. **Add AI Objective**: an **Objective Title** (for example *Maintain demographic disparity under
   5%*), a **Description & Criteria** with measurable targets, verification cadence and responsible
   roles, and a **Target Date**.

Approved policies and recorded objectives are evidence for the ISO/IEC 42001 leadership and planning
clauses.

#### AI security policy studio

**Write AI security policy**, in the same **AIMS Policies & Guidelines** register, builds a policy in six
sections: **1. Purpose**, **2. Scope**, **3. Policy statements**, **4. Roles and responsibilities**,
**5. Enforcement** and **6. Related standards**. Policy statements cover four areas:

- Service and application endpoint authorization
- Behavior monitoring cadence and thresholds
- AI security incident escalation criteria
- Inference request and response data protection

A checker reads the policy as you write it. It applies fixed rules, with no model involved: each
statement uses *shall* or *must*, names a role defined in section 4, and ends with a citation in
parentheses. Citations can be ISO/IEC 42001 control references, EU AI Act Article 15 (accuracy,
robustness or cybersecurity) or OWASP LLM Top 10 2025 categories. It checks wording and citations; it
does not judge whether the policy is right for your organization.

Section 6 also takes the gaps you already know about, each with a proposed resolution.

| Gate | Who | What it needs |
| --- | --- | --- |
| **Gate 1: the document is ready to review** | The checker | No errors |
| **Gate 2: a second person has reviewed it** | An analyst or administrator who didn't write it | A peer review, with any open items |
| **Gate 3: an administrator approves it** | An administrator who didn't write or peer review it | Gates 1 and 2 |

An organization with two or fewer active users can skip peer review, and the skip is recorded. Editing a
policy clears the review and approval, so the gates start again.

Approval files the policy as evidence under ISO/IEC 42001 clause 5.2 and opens one
[risk](risk-register.md) for each declared gap, rated at a placeholder 3 × 3 for its owner to score.

```bash
POST /api/v1/compliance/iso42001/aims/policies/lint                 # check without saving
POST /api/v1/compliance/iso42001/aims/policies                      # create, with structured_sections
POST /api/v1/compliance/iso42001/aims/policies/{id}/peer-review     # {"open_items": [], "notes": "..."}
PUT  /api/v1/compliance/iso42001/aims/policies/{id}/approve         # {"approval_notes": "..."}
```

The audit trail records `iso42001_policy_created`, `iso42001_policy_peer_reviewed` and
`iso42001_policy_approved`.

## Controls

The **Controls** tab lists every control for a framework, with **All**, **Gaps**, **Partial**,
**Undecided** and **Excluded** filters and a search box (**Search refs or titles**).

| Column | Meaning |
| --- | --- |
| **Control** | The control's reference and title |
| **Applies?** | Your applicability decision |
| **Status** | **Evidenced**, **Partial**, **Gap** or **Excluded** |
| **Evidence** | Evidence filed against the control |
| **Justification** | Why a control was excluded |

### Decide applicability (administrators)

**Decide** (or **Change decision**) records whether a control applies to you. Excluding a control
requires a written justification, which appears in the Statement of Applicability and other
reports. Mandatory controls are marked **Always applies** and can't be excluded. Administrators can
also **Add a custom control** for an internal requirement, and **Deactivate** one later.

### File evidence

**File evidence** uploads an artifact against a control. Artifact types include bias audit report,
impact assessment, model card, risk assessment, data lineage documentation, audit report, policy
document, training record, vendor assessment, monitoring report, incident report and consent
record.

New evidence is **pending** until an analyst or administrator approves it. Only approved evidence counts
towards a framework's "N of M".

### Separation of duties

Whoever uploaded a piece of evidence, or wrote an AI policy, can't approve it, so *approved* means a
second person's judgement. Approval also needs a person's own session; an API key can't approve.

The one exception is an organization with no other active analyst or administrator: you can then approve
your own, and the audit trail records the approval as `waived_sole_approver`. This can't be switched on
with a setting.

### Partial evidence

When you file or approve evidence you say whether it satisfies the control, or **Partially satisfies it:
work is shown, but a gap remains**. A control with only partial evidence is **Partial**.

Partial is never counted as **Evidenced**: it has its own tile, and a report lists it separately. The
**Progress toward full evidence** bar counts a partial control as half, which is a measure of progress,
not of coverage.

### Plan remediation

On a **Gap** or **Partial** control, **Plan remediation** records **What is missing**, the **Remediation
plan**, an **Owner** and a **Due date**. The plan is saved as an entry in the
[AI Risk Register](risk-register.md), so its due date also appears on the compliance calendar.

```bash
PUT /api/v1/compliance/frameworks/{framework}/controls/{control_ref}/remediation
```

The body takes `gap_description`, `remediation_plan`, `owner_id` and `due_date`, with optional
`likelihood` and `impact` from 1 to 5 (3 if left out).

### Statement of Applicability

The **ISO/IEC 42001 Statement of Applicability** report has five columns:

| Column | Contents |
| --- | --- |
| **Control** | Reference and title |
| **Applicable & scoping notes** | Your decision and its justification |
| **Status** | Evidenced, Partial, Gap or Not applicable |
| **Approved evidence** | How many approved items satisfy the control, and how many satisfy it partly |
| **Gap & remediation** | The plan, owner and due date, or *No remediation plan recorded* |

The NIST AI RMF Profile and the EU AI Act Conformity Checklist use the same table.

### Evidence by artifact

One artifact often satisfies controls in several frameworks: a bias audit report maps to controls
in all five. **Evidence by artifact** shows that crosswalk, so you file
once and see every control it supports.

### Collect system evidence

**Collect system evidence** gathers evidence WhiteBox XAI already holds and files it for review:
bias audits, drift reports, model cards, access reviews and CI/CD lineage. Collected items are filed
as **pending**, so a person still decides what counts.

### ServiceNow AI Control Tower

If your change approvals, vendor risk assessments and AI governance records live in ServiceNow AI
Control Tower, you shouldn't have to retype them as evidence. WhiteBox XAI pulls them in as the
technical evidence behind them.

An administrator turns on the **ServiceNow AI Control Tower** integration first (it appears as a
status card under [Settings → Integrations](settings.md#integrations)). Then **Sync from
ServiceNow AICT**, in **Evidence by artifact**, reads records from your instance. It reads the
`change_request` table by default, up to 50 records at a time (500 at most), and can take a
ServiceNow query to narrow them. The tables it accepts are:

- `sn_ai_governance_asset_governance_details`, `cmdb_ci_appl_ai_application`, `cmdb_ci_function_ai`
  and `alm_ai_dataset_digital_asset`
- `sn_vdr_risk_asmt_assessment` (vendor risk assessments)
- `change_request` (change approvals) and `incident`
- `sn_compliance_policy_exception` and `sn_risk_risk`

What happens to each record:

1. It is stored as an exact JSON snapshot with a **SHA-256 hash**. A record that hasn't changed since
   the last sync is skipped, so syncing twice doesn't file it twice (*"N new evidence artifacts
   created, M unchanged records skipped"*).
2. It is filed as **pending**. Like every other evidence item, it doesn't count towards a
   framework until an analyst or administrator approves it, because a ServiceNow ticket existing isn't the
   same as the control being met.

Records can also be pushed to WhiteBox XAI instead of pulled. Send them to
`POST /api/v1/integrations/servicenow/evidence`, or point a ServiceNow business rule at
`POST /api/v1/integrations/servicenow/webhook`, which does the same thing. Both use your normal
[API key](../account/api-keys.md) or session. See the
[REST API Reference](../sdk/api-reference.md#servicenow-ai-control-tower).

## Evidence packs

**Compose a pack** for **one AI system** or **the whole organization**, as PDF or HTML, and click
**Generate evidence pack**. The pack is saved to [Reports](reports.md) → **History**, where it can
be signed off and shared with an auditor.

Choose the **Reporting period**: **Last 30 days**, **Last 90 days** or **Last 12 months**. The
trust score and the risk register show their state when the pack is generated; the other sections
cover the period you chose.

**What's in this pack** previews the contents before you generate, and changes with your choice:

- **Always included:** a cover with the scope, the period and how many findings sit at each rating;
  for each section, what it shows an auditor and which requirements it is relevant to; and charts
  where there is enough data to draw one, with missing data named as missing.
- **Organization-wide:** every finding with its rating, the trust score across all AI systems, open
  high and critical risks from the register, and the audit trail for the period.
- **Added when you pick one AI system:** performance against the baseline, data and concept drift,
  bias and fairness audits, and explainability coverage.
- **AI Content Safety:** calls screened, flagged and blocked, results your provider returned, and review
  drafts screened, with a table of records. Where nothing is connected the section says why. See
  [AI content safety](security.md#ai-content-safety).

### Signatures and timestamps

A hash only shows a file matches our record of it. Packs generated on this tab are also **signed**, so an
auditor can check one without trusting us:

- A detached **ES256** signature over the file's SHA-256, made by a key held in Azure Key Vault. A Business
  Cloud tenant signs with its own key.
- An **RFC 3161 timestamp** on the signature from Microsoft's timestamp authority, showing it existed by
  then.
- PDF packs also carry an **embedded signature** that a PDF viewer shows. Its certificate is self-signed,
  so the viewer reports the signer as unknown.

Download the `.sig.json` from [Verify a file](reports.md#verify-a-file) or the share page, keep it beside
the pack, and [verify offline](../learn/verify-evidence-offline.md). If the signing service can't be
reached, the pack is still produced, unsigned, and says nothing it can't back up.

!!! note "The Evidence Pack report type is not signed"
    **Evidence Pack** under Reports → Report types (`report_type_id="evidence_pack"`) is a report, with
    sign-off and a verifiable hash but no signature. Generate on the **Evidence packs** tab when you need
    one.

## Reports

The **Reports** tab is the Report Studio: 13 report types, templates, branding, history with
sign-off, auditor share links and schedules. See [Reports](reports.md).

## Calendar

A month view with **Today** and previous/next navigation, plus an **Agenda**: **Overdue**, **Next
90 days**, **Later**, **Regulatory dates already past** and **Completed**.

| Item | Comes from |
| --- | --- |
| **Audit** | Audit dates you set for each framework |
| **Questionnaire**, **Internal** | Milestones an administrator adds |
| **Regulatory date** | Regulatory milestones, each with its citation and the date it was last checked |
| **Review due** | Scheduled governance reviews |
| **Risk treatment due** | Treatment due dates from the [AI Risk Register](risk-register.md) |

Administrators can add, edit, complete, reopen and delete milestones. Deadlines within your chosen
window also appear in [Needs Attention](needs-attention.md).

## Audit trail

Every recorded action, by whom and when, for a period from **24 hours** to **90 days**:

- **Integrity check**: *N of M events verified*. Each event's hash covers its fields and the previous
  event's hash, so a changed event, or a break in the chain, shows as a mismatch. The check can't show
  that nothing was removed from the end; the signed chain head covers that. Events written before the
  hash was extended to every field still verify under the original scheme, and an event that uses the old
  scheme where it shouldn't is flagged as **Downgraded hash scheme**.
- **Signed chain head**: a signature over the newest event, made by a key held in Azure Key Vault, with
  an independent timestamp where one was obtained. It is signed daily, with every export, and when an
  administrator asks (`POST /api/v1/audit-trail/chain-heads`). **Download the signed head** and check it
  [offline](../learn/verify-evidence-offline.md#check-the-audit-trail).
- **Compliance report**: download the period's audit trail as **PDF** or **CSV**
- To feed a SIEM, [stream the audit trail](../integrations/siem.md)
- Panels: **Events in this period**; events **by category**, **severity** and **outcome**; **Most
  active**; **Events over time**; and the **Events list** with filters, search and paging
- **Retention**: how long audit events are kept

## From code

```python
client.compliance.list_frameworks()
client.compliance.get_framework_controls("eu_ai_act")       # a key from list_frameworks()
client.compliance.iso42001_score()
client.compliance.iso42001_gaps(severity_filter="high")
```

Unassessed controls come back marked as not assessed. Report them that way, never as a likely
pass. See [Compliance frameworks](../account/ai-regulations.md) for what WhiteBox XAI records for each
framework.
