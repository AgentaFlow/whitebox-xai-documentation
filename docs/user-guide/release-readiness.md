---
description: Responsible AI release controls in WhiteBox XAI — the AI system impact assessment, the release gate that checks it before a system moves to deploy (block, warn or off), the criteria it checks, the administrator override, and what is written to the audit trail.
---

# Release readiness

An auditor asks who a system affects, what happens when it is wrong, and who agreed it could go live.
WhiteBox XAI records those answers before the release and checks them when a system is moved to **deploy**.

## Responsible AI release controls

| Control | What it records | Where |
| --- | --- | --- |
| [Impact assessment](#impact-assessment) | Who the system affects, how it fails and how it is overridden | This page |
| [Release gate](#release-gate) | Whether a move to deploy is blocked, warned or unchecked | This page |
| [Controls matrix](compliance-evidence.md#partial-evidence) | Partial evidence, remediation plans and the Statement of Applicability | Compliance & Evidence |
| [AI security policy studio](compliance-evidence.md#ai-security-policy-studio) | A six-section policy with wording checks, peer review and approval | Compliance & Evidence |
| [Standing RACI playbook](governance.md#standing-raci-playbook) | One accountable person for each kind of decision | Reviews & Decisions |
| [Concern intake](governance.md#concerns) | Concerns about a system, tracked to an owner and a due date | Reviews & Decisions |
| [Fairness floor](assurance.md#fairness-floor) | The lowest accuracy any group may have | Assurance |
| [Starter test sets](evaluations.md#starter-test-sets) | Ready-made test prompts with the behaviour you expect | Evaluations |
| [Stakeholder Transparency Note](reports.md#stakeholder-transparency-note) | A plain-language note about one system | Reports |

## Impact assessment

Open a system in the [Model Register](model-register.md), go to **Release readiness** and choose
**Record impact assessment**.

| Part | What you record |
| --- | --- |
| Prohibited use | Whether you found a practice the EU AI Act prohibits (Article 5), with notes |
| Sensitive uses | Any of: decisions with a legal or financial effect on a person; risk of physical or psychological injury; threat to human rights; biometric identification; critical infrastructure; employment or education; access to essential services; law enforcement or migration |
| People | Who makes decisions with the system, who the decisions affect, how a person can override it, and safeguards against over-reliance |
| Fitness | What it is fit for, where it stops generalising, and accessibility |
| Failure | Failure modes with their fallbacks, how fast it can be rolled back or switched off, and who is told |
| Disclosure | What people are told about interacting with AI, and how AI-generated content is marked (Article 50) |
| Level | The overall impact level: low, medium, high or very high |

A ticked sensitive use is your judgement. WhiteBox XAI doesn't classify the system from it.

An assessment is **complete** when these nine are filled in: who makes decisions, who they affect, how a
person can override it, safeguards against over-reliance, what it is fit for, where it stops
generalising, at least one failure mode and its fallback, how fast it can be rolled back, and who is
told when it fails. The disclosure fields are optional, because whether a notice is required is for your
organization to decide.

Each save is a new version, filed as hashed evidence under ISO/IEC 42001 clause 8.2. An incomplete one
is filed as pending approval.

An assessment goes **out of date** after **365 days**, or when the model's version is no longer the one
that was assessed.

```bash
POST /api/v1/compliance/iso42001/lifecycle/impact-assessment/{model_id}
GET  /api/v1/compliance/iso42001/lifecycle/impact-assessment/{model_id}
```

`GET` returns `404` when no assessment is on file.

## Release gate

**Release readiness** lists what is checked before a move to deploy, with what was found for each.

| Check | Met when | Applies |
| --- | --- | --- |
| **A current, complete impact assessment** | The latest assessment is complete and not out of date | Always |
| **No prohibited use flagged** | An assessment is on file and flags no Article 5 practice | Always |
| **An approved review for a sensitive or high-risk use** | A [review request](governance.md) for the system is approved | When a sensitive use is ticked or the system is classified high-risk |
| **whitebox.yaml policy does not block** | No [policy rule](../integrations/policy-as-code.md) with action `block` is violated | When a policy has been synced |
| **Every group meets the fairness floor** | The latest bias audit's [floor](assurance.md#fairness-floor) passed | When that audit set a floor |

A check that doesn't apply is shown as not applying. It isn't counted as met by evidence.

### Block, warn or off

An administrator chooses under **Settings → Release gate**:

| Mode | What happens on **Move to deploy** |
| --- | --- |
| **Block** | The system cannot move until every check is met |
| **Warn** (default) | The system can move; what was unmet is shown and recorded |
| **Off** | Nothing is checked, and the move is recorded as made with the gate off |

In block mode, **Let an administrator override a blocked move** is off unless you turn it on. With it on,
an administrator can choose **Override and move to deploy** and must answer **Why is it right to release
now?** in at least 20 characters.

You can also set the gate in `whitebox.yaml`; see
[Release gate in the policy file](../integrations/policy-as-code.md#release-gate-in-the-policy-file).

```bash
GET /api/v1/policy/release-gate     # any signed-in user
PUT /api/v1/policy/release-gate     # administrators: {"mode": "block", "allow_admin_override": true}
```

The move itself is `PUT /api/v1/compliance/iso42001/lifecycle/stage/{model_id}/advance`. In block mode
an unmet check returns `409`, with the checks under `detail.release_gate`.

### What the audit trail keeps

| Event | Recorded when |
| --- | --- |
| `iso42001_impact_assessment_created` | An assessment is saved, with its SHA-256 |
| `release_gate_configured` | The setting changes; loosening it is recorded as a warning |
| `iso42001_lifecycle_stage_advanced` | A system moves stage, with the gate's mode, unmet checks and whether it was overridden |
| `iso42001_release_gate_overridden` | An administrator overrides the gate |

An override also opens a risk, **Release gate overridden**, in the
[AI Risk Register](risk-register.md).
