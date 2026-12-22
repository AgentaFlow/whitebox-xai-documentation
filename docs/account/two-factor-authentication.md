---
description: Set up two-factor authentication (TOTP) for WhiteBox XAI, use and regenerate backup codes, recover access, and understand why governance votes need an authenticator code while API keys don't.
---

# Two-Factor Authentication (2FA)

Two-factor authentication adds a second layer of security to your WhiteBox XAI account. In
addition to your password, you'll enter a short code from an authenticator app when you log
in — so your account stays protected even if your password is ever compromised.

WhiteBox XAI uses **TOTP** (time-based one-time passwords), the same standard supported by
apps like Google Authenticator, Authy, Microsoft Authenticator, and 1Password.

!!! tip "Recommended for every account"
    Administrators can require it for the whole organization with the
    [sign-in policy](sign-in-policy.md).

Until you turn it on, a banner on the dashboard offers **Set up now** or **Not now**. **Not now** hides it
for 14 days in that browser. An administrator can put it off only twice.

## Enable 2FA

1. Log in and go to **Settings → Profile & security**.
2. Click **Enable Two-Factor Authentication**.
3. **Scan the QR code** with your authenticator app. (Prefer not to scan? Enter the setup
   key shown beneath the code manually.)
4. Enter the current **6-digit code** from your app and click **Verify and Enable**.
5. **Save your backup codes** — download or print them and store them somewhere safe (a
   password manager is ideal). Each code can be used once.

Your account is now protected with 2FA.

## Log in with 2FA

1. Enter your email and password as usual.
2. When prompted, open your authenticator app and enter the current 6-digit code.
3. Click **Verify**.

Codes rotate every 30 seconds, so always enter the one currently shown.

You're also asked for a code after signing in with **Google**, **GitHub** or **Microsoft**, after an
email verification link, and on the screen where you authorize another application. Sessions through your
organization's [single sign-on](single-sign-on.md) rely on your identity provider instead.

## Use a backup code

If you don't have your authenticator app handy — for example, you've replaced your phone —
you can log in with a backup code:

1. Enter your email and password.
2. On the 2FA prompt, choose **Use a backup code**.
3. Enter one of your saved backup codes.
4. Once logged in, go to **Settings → Profile & security** and set up your authenticator again.

You can regenerate a fresh set of backup codes at any time from **Settings → Profile & security**;
generating new codes invalidates the old set.

## Disable 2FA

Go to **Settings → Profile & security → Disable two-factor authentication** and confirm with your
password. We only recommend this if you're switching to a new device — re-enable 2FA as
soon as you can.

## API keys and 2FA

2FA protects interactive logins to the dashboard. It does **not** affect
[API keys](api-keys.md), so your [SDK](../sdk/index.md) and API integrations keep working
without any changes.

The flip side is that an API key is a standalone credential — 2FA won't protect it. Keep keys
secret, and revoke any key you suspect has been exposed; revocation is immediate.

The [MCP server](../integrations/mcp.md) authenticates with an API key, so it works with 2FA on.

## Lost access to your account?

If you've lost both your authenticator app and your backup codes, contact
**[support@whiteboxxai.com](mailto:support@whiteboxxai.com)**. Account recovery requires
identity verification and may take 24–48 hours, so keep your backup codes safe.

## Governance votes need a code

Voting on, or finalizing, a governance review request requires two-factor authentication to be on and
a current authenticator code (or a backup code) for each vote. This is separate from sign-in: it proves
that the vote was cast by you, at that moment. API keys can't vote. See
[Reviews & Decisions](../user-guide/governance.md#vote-with-an-authenticator-code).
