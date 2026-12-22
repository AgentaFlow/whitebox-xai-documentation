---
description: WhiteBox XAI organization sign-in policy — require two-factor authentication for every member and end idle sessions, who is exempt, what members see, the API, and what is recorded in the audit trail.
---

# Sign-in policy

Security questionnaires ask whether you require two-factor authentication and whether idle sessions
end. Under **Settings → Sign-in policy**, administrators set both for the whole organization. Other
members can read the policy but not change it.

| Setting | Choices |
| --- | --- |
| **Require two-factor authentication** | On or off |
| **End a session after** | No idle timeout, 15 minutes, 30 minutes, 1 hour, 4 hours or 8 hours of no activity |

Both are off until you set them. Before you save, the pane tells you how many active members haven't
turned on two-factor authentication.

## What members see

**Two-factor required.** A member without it can do nothing else until they turn it on. They are taken
to **Profile & security**, and API requests from their session return `403`: *Your organization
requires two-factor authentication. Turn it on under Profile & security to continue.* If you haven't
turned it on yourself, this includes you.

**Idle timeout.** A session left idle longer than the timeout ends, with *Your session timed out
because it was idle. Please sign in again.* Active sessions are renewed, up to a limit of **12 hours**
from sign-in.

## Who is exempt

- **API keys.** They have no session. Control them with [scopes](api-keys.md#what-a-key-can-do), expiry
  and revocation.
- **Single sign-on sessions.** People who sign in through your [Microsoft Entra ID](single-sign-on.md)
  connection follow your identity provider's rules.

## API

```bash
GET /api/v1/policy/security     # any member; includes how many members lack two-factor
PUT /api/v1/policy/security     # an administrator signed in as a person
```

```json
{ "require_2fa": true, "idle_timeout_minutes": 60 }
```

`PUT` replaces the whole policy, so a field you leave out is switched off. `idle_timeout_minutes`
accepts 5 to 480. An API key can't change the policy.

Each change is recorded in the audit trail as `security_policy.updated`. Loosening a rule is recorded as a
warning.
