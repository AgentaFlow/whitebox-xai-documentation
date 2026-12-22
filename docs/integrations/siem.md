---
description: Send the WhiteBox XAI audit trail to your SIEM — a cursor-paged NDJSON stream your SIEM polls, with the fields on each line, how to check the hash chain, and starting recipes for Microsoft Sentinel and Splunk.
---

# Send the audit trail to your SIEM

Your security team wants governance events next to everything else it watches. WhiteBox XAI serves your
organization's audit trail as newline-delimited JSON (NDJSON) that your SIEM polls. Nothing is pushed, so
all you need is outbound HTTPS to your WhiteBox XAI address.

## The stream

```bash
curl -D headers.txt "https://api.whiteboxxai.com/api/v1/audit-trail/stream?after=0&limit=500" \
  -H "Authorization: Bearer $WHITEBOX_API_KEY"
```

| | |
| --- | --- |
| `after` | The `id` of the last event you already have. Start at `0` |
| `limit` | 1 to 1000; 500 if left out |
| Response | `application/x-ndjson`: one event per line, oldest first |
| `X-Next-Cursor` | Send this as `after` next time. On an empty page it is the cursor you sent |
| `X-Has-More` | `true` while another page is waiting |
| `X-Event-Count` | Lines in this response |

Administrators only, because events hold IP addresses, user agents and the detail of governance
decisions. Have an administrator create a key with the **Read only**
[scope](../account/api-keys.md#what-a-key-can-do) and keep it in your secret store.

Each line has these fields: `id`, `event_type`, `event_category`, `event_action`, `severity`, `status`,
`user_id`, `username`, `actor_type`, `api_key_id`, `organization_id`, `resource_type`, `resource_id`,
`resource_name`, `description`, `details`, `ip_address`, `user_agent`, `request_id`, `session_id`,
`compliance_tags`, `data_subject_id`, `event_hash`, `previous_event_hash` and `created_at` (UTC).

### Polling rules

- **Keep the cursor, not a timestamp.** If your poller stops between receiving a page and saving the
  cursor you will get that page again, so de-duplicate on `id`.
- **Loop while `X-Has-More` is `true`**, then wait. A minute is plenty.
- `401` means the key was revoked or expired; `403` means it was not created by an administrator.

## Checking the chain

`event_hash` is a SHA-256 over the event and the previous event's hash. Two checks work from the lines
alone: recompute each hash (the functions `check_event_hashes` and `check_links` in
[`verify_audit_chain.py`](https://www.whiteboxxai.com/samples/audit-chain/verify_audit_chain.py) do both),
and check that each `previous_event_hash` equals the `event_hash` of the last hashed event you stored.
Events written without a hash have `null` in both fields and are skipped by the link check. After events
pass their retention date, check links forward from what you already hold.

The stream is **not signed**. Someone able to rewrite the database could produce a chain that still
verifies. Use the stream for detection and correlation, and a
[signed chain head](../learn/verify-evidence-offline.md#check-the-audit-trail) for evidence.

## Microsoft Sentinel

!!! note "A starting point"
    These two recipes follow Microsoft's and Splunk's documented APIs and have not been run against a
    live workspace or instance. Try them somewhere that isn't production first.

A Logic App polls the stream and writes to a custom table, and the table doubles as the cursor.

1. Create a data collection endpoint and rule with a custom stream `Custom-WhiteBoxAudit_CL`. Declare the
   columns you want (`id` as long, `details` and `compliance_tags` as dynamic, the rest as string), with
   the transform `source | extend TimeGenerated = todatetime(created_at)`.
2. Create a Logic App with a managed identity. Give it **Monitoring Metrics Publisher** on the rule, and
   keep the WhiteBox XAI key in Key Vault.
3. Run it every 5 minutes. Read the cursor with
   `WhiteBoxAudit_CL | summarize cursor = coalesce(max(id), 0)`.
4. Until `X-Has-More` is `false`: `GET` the stream from the cursor; turn the body into an array with
   `json(concat('[', replace(trim(body('HTTP')), '\n', ','), ']'))`; `POST` it to the rule's
   `streams/Custom-WhiteBoxAudit_CL?api-version=2023-01-01` with the managed identity (audience
   `https://monitor.azure.com`); then set the cursor to `X-Next-Cursor`.

## Splunk

A small poller forwards each page to the HTTP Event Collector and keeps the cursor in a file.

```bash
#!/usr/bin/env bash
set -euo pipefail
WB="https://api.whiteboxxai.com/api/v1/audit-trail/stream"
HEC="https://<splunk>:8088/services/collector/raw?sourcetype=whitebox:audit&channel=<channel-guid>"
STATE=/var/lib/whitebox-siem/cursor
cursor=$(cat "$STATE" 2>/dev/null || echo 0)

while :; do
  page=$(mktemp); headers=$(mktemp)
  curl -sS --fail -D "$headers" -o "$page" \
    -H "Authorization: Bearer $WHITEBOX_API_KEY" "$WB?after=$cursor&limit=500"
  if [ -s "$page" ]; then
    curl -sS --fail -H "Authorization: Splunk $SPLUNK_HEC_TOKEN" --data-binary @"$page" "$HEC" >/dev/null
  fi
  next=$(awk 'tolower($1)=="x-next-cursor:"{print $2+0}' "$headers")
  more=$(awk 'tolower($1)=="x-has-more:"{print $2}' "$headers" | tr -d '\r')
  echo "$next" > "$STATE"        # only after Splunk accepted the page
  cursor=$next
  rm -f "$page" "$headers"
  [ "$more" = "true" ] || break
done
```

In `props.conf` for the `whitebox:audit` sourcetype:

```ini
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\r\n]+)
KV_MODE = json
TIME_PREFIX = "created_at":"
TIME_FORMAT = %Y-%m-%dT%H:%M:%S.%f
TZ = UTC
TRUNCATE = 0
```
