---
description: The WhiteBox XAI Security page for administrators — two-factor coverage, API keys, roles and access reviews, AI content safety screening, personal-data redaction, share-link access code failures, and audit trail integrity verification.
---

# Security page

A security reviewer asks for evidence that access is controlled and that records haven't been altered.
**Security**, under **Evidence & Governance** in the sidebar, shows both from your own organization's
data. It is shown to administrators. The same view is at **Settings → Security posture**.

Counts cover the last 30 days.

| Card | What it shows |
| --- | --- |
| **Two-factor authentication** | The share of active users with it on, and how many administrators have it |
| **API Keys** | Active keys, and any unused for 90 days or more |
| **Role distribution** | Users per role |
| **Access review** | Stale accounts, the last formal review and when the next is due. See [Run an access review](settings.md#run-an-access-review) |
| **AI content safety** | Calls screened, flagged and blocked. A call that was not screened is not counted as safe |
| **Personal-data redaction** | LLM gateway records redacted, and records stored unredacted because the gateway keeps full content |
| **Share-link access codes** | Failed one-time codes and lockouts on [shared reports](reports.md#share-a-report-with-an-auditor) |
| **Audit trail integrity** | **Intact at last check** or **Failed verification**, with **Verify now** |
| **Unregistered AI** | AI found that no system record owns. See [Unregistered AI systems](unregistered-ai.md) |

Redaction matches known patterns, such as email addresses and card numbers. It does not find every kind of
personal data.

**Verify now** re-checks the hash chain of your [audit trail](compliance-evidence.md#audit-trail) and keeps
the time and result. Until someone runs it, the card says the chain has not been verified.

## AI content safety

Screening uses Azure AI Content Safety: Prompt Shields for jailbreak and indirect attacks, and the hate,
self-harm, sexual and violence categories. Azure detects; WhiteBox XAI records the result. What gets
screened:

- **A sample of LLM gateway traffic**, after the fact, so it never delays or blocks a call. On Business
  Cloud this is about 5% of recorded calls, up to 2,000 a month. The Free plan isn't sampled. Calls stored
  without their text can't be screened.
- **Review board drafts.** See [AI drafting](governance.md#ai-drafting).
- **Results your provider already returned**, from [Microsoft Foundry](../integrations/microsoft-foundry.md#azure-ai-content-safety)
  and AWS Bedrock, counted separately and never added together.

Evidence packs include an **AI Content Safety** section with the same figures. Where nothing is connected,
it says so instead of printing zeros.

## API

```bash
GET  /api/v1/admin/security-posture
POST /api/v1/admin/security-posture/audit-chain-verification
```

Both are administrator only.
