---
description: Create, use and revoke WhiteBox XAI API keys (wbx_live_...) for the SDK, REST API, CI/CD and the MCP server — the Ingest, Read only and Full scopes, what each one can do, how it differs from a login token, and how it interacts with two-factor authentication.
---

# API Keys

API keys are the credential your code uses to talk to WhiteBox XAI. They're individually revocable, and don't expire on a fixed schedule — which makes them the right
choice for the [SDK](../sdk/index.md), CI/CD pipelines, the [MCP
server](../integrations/mcp.md), and anything else running unattended.

Keys look like this:

```text
wbx_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## Create a key

### In the dashboard

Go to **Settings → API keys** (administrators only), create a key, give it a name, choose **What it can
do** ([its scope](#what-a-key-can-do)) and an expiry, and copy it. Non-administrators see who their
administrators are instead.

The list shows each key's prefix, **Scope**, expiry and when it was **last used**, with **Revoke**.

### Via the API

Key creation and revocation need an administrator **signed in as a person**, with a login token. An API
key can't issue or revoke keys, so a leaked key can't create its own replacement.

```bash
curl -X POST https://api.whiteboxxai.com/api/v1/api-keys \
  -H "Authorization: Bearer $WHITEBOX_LOGIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "CI pipeline — nightly drift job",
    "scope": "ingest",
    "expires_in_days": 365
  }'
```

| Field | Notes |
| --- | --- |
| `name` | Required, max 255 characters. Make it descriptive — it's how you'll identify the key later. |
| `scope` | `ingest` (default), `read` or `full`. See [What a key can do](#what-a-key-can-do). |
| `expires_in_days` | Optional, 1–3650. Omit for a key that never expires. |

The `201` response is the **only** time you see the key material:

```json
{
  "id": "a1b2c3d4-...",
  "name": "CI pipeline — nightly drift job",
  "key_prefix": "wbx_live_a1b2c3d4...",
  "scope": "ingest",
  "expires_at": "2027-07-29T00:00:00Z",
  "last_used_at": null,
  "revoked_at": null,
  "created_at": "2026-07-29T00:00:00Z",
  "raw_key": "wbx_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

!!! warning "`raw_key` is shown exactly once"
    Store it immediately in your secrets manager. WhiteBox XAI keeps only a hash and the
    prefix — the full key cannot be retrieved again. If you lose it, revoke the key and
    issue a new one.

## Use a key

Send it as a bearer token:

```bash
curl https://api.whiteboxxai.com/api/v1/models \
  -H "Authorization: Bearer wbx_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

With the Python SDK:

```python
from whiteboxxai import WhiteBoxXAI

client = WhiteBoxXAI(api_key="wbx_live_...")
```

Or, preferably, from the environment:

```bash
export WHITEBOX_API_KEY="wbx_live_..."
```

```python
import os

client = WhiteBoxXAI(api_key=os.environ["WHITEBOX_API_KEY"])
```

## List keys

```bash
GET /api/v1/api-keys
```

Returns every key in your organization with its metadata — never the key material, only the
`key_prefix` for identification. `last_used_at` tells you whether a key is still in service,
which is what you want before revoking one.

## Revoke a key

```bash
DELETE /api/v1/api-keys/{key_id}
```

Returns `204`. Revocation is immediate — any process still using that key starts getting
`401` on its next request. Revoke a key as soon as you suspect exposure; unlike a password,
there's nothing else to rotate.

## What a key can do

Every key has one **scope**. Reading (`GET`) is open to all three; the scope decides what a key can
change.

| Scope | Can | Use it for |
| --- | --- | --- |
| **Ingest** (`ingest`, default) | Log predictions, LLM calls and RAG retrievals; run safety scans, explanations, evaluations, drift checks and fairness audits; record metrics; register models; start a multi-agent workflow; and read | The SDK and CI jobs that send data |
| **Read only** (`read`) | Read, including queries sent as `POST`; change nothing | A SIEM feed, a report or a dashboard |
| **Full** (`full`) | What the administrator who created it can do through the API, except the actions below that need a person | A program that must change settings, create or delete records, or write governance data |

Choose the narrowest scope that works. Things that need **Full** and often surprise people:

- Adding agents, tasks and executions to a [multi-agent workflow](../sdk/multi-agent-monitoring.md), and
  completing it
- Creating alert rules, golden datasets and prompt versions
- Generating reports
- Syncing and evaluating [Policy-as-Code](../integrations/policy-as-code.md), including from the GitHub Action

!!! warning "Keys created before scopes were enforced are now Ingest"
    An older key can still log and read. If it did more than that, create a **Full** key and replace it.

No key, whatever its scope, can:

- **Approve evidence or an AI policy, sign off, vote on or finalize a review request, or issue or revoke
  keys.** These need a person's own session. See [Reviews & Decisions](../user-guide/governance.md).
- **Act in another organization.** A request for another organization's record returns `404`.

A key is also limited by its creator's role: if that person is demoted, the key is too, and if they are
deactivated, their keys stop working.

A refused request returns `403` and names the scope, for example: *This API key has the 'ingest' scope,
which cannot POST /alerts/rules. Create a key with the 'full' scope for this.*

Requests made with a key are the ones metered as [Governance Events](../get-started/governance-events.md);
using the dashboard is not.

## API keys vs. login tokens

The `Authorization: Bearer` header accepts either an API key or a login JWT from
`POST /api/v1/auth/login`. They are not equivalent:

| | API key | Login JWT |
| --- | --- | --- |
| Lifetime | Until you revoke it (or its optional expiry) | ~30 minutes |
| Permissions | Its scope, within its creator's role and organization | Those of the signed-in person |
| Revocable individually | Yes | No — you'd rotate the account's credentials |
| Good for | SDK, CI/CD, pipelines, MCP server, webhooks | Quick interactive scripts, the dashboard |

Use a JWT for a throwaway script if it's convenient. Use an API key for anything that runs
without a person watching it — a 30-minute token in a nightly job is a job that fails at
minute 31.

## Keys and two-factor authentication

[Two-factor authentication](two-factor-authentication.md) protects interactive dashboard
logins. It does **not** affect API keys — a key authenticates on its own, with no 2FA
challenge. Enabling 2FA won't break your existing integrations, and no code changes are
needed.

The practical consequence: an API key is a standalone credential, so treat it with the same
care as a password. Keep keys out of source control, out of notebooks you share, and out of
log output.

## Good practice

- **One key per consumer.** A separate key for each pipeline, environment, and service means
  you can revoke one without taking down everything else.
- **Pick the narrowest scope.** A logging job needs Ingest, not Full.
- **Name keys after where they run.** "CI pipeline — nightly drift job" beats "key 3" when
  you're deciding six months later whether it's safe to revoke.
- **Set an expiry for temporary access.** Contractors, spikes, and one-off migrations should
  get a key with `expires_in_days`.
- **Check `last_used_at` before revoking.** And revoke anything that hasn't been used in a
  while — an unused key is pure risk.
- **Store keys in a secrets manager**, not in `.env` files that get committed. See
  [Secure configuration](../sdk/index.md#secure-configuration).

## Troubleshooting

**`401 Unauthorized: Invalid API key`**

Check that the key hasn't been revoked or expired (`GET /api/v1/api-keys` shows
`revoked_at` and `expires_at`), that you copied the whole key, and that your environment
variable is actually set in the process making the request.

**`403 Forbidden` on a request that should work**

Read the message. If it names a scope, create a key with the scope the request needs. Otherwise check
whether the person who created the key still has the role it needs, and whether the request is one that
keys can't make by design, such as voting on a governance review. If you've
reached your plan's [Governed AI Systems](../get-started/governance-events.md#what-is-one-governed-ai-system)
limit, registering a model under a new name also returns `403`.

**`403` when creating a key**

Key creation is admin-only. Ask an organization admin to issue it.

## Related

- [Two-Factor Authentication](two-factor-authentication.md)
- [MCP Server](../integrations/mcp.md) — uses an API key via `WHITEBOXXAI_MCP_API_KEY`.
- [SDK Authentication](../sdk/api-reference.md#authentication)
