---
description: Find AI resources in the Azure subscriptions you connect, and LLM gateway traffic that no AI system owns, then link each to an AI system record or exempt it with an audited reason. What it covers, what it does not, and how each risk level is decided.
---

# Unregistered AI systems

An auditor asks which AI systems you run. Your register lists the ones somebody told you about.
**Unregistered AI** shows two places to look for the others, and records what you decided about each.

## What it covers, and what it does not

It covers:

- **AI resources in the Azure subscriptions you connect:** Azure AI Services accounts (including Azure OpenAI)
  and Azure Machine Learning workspaces.
- **LLM gateway traffic that no AI system owns:** teams, keys, models and tags sending calls through a
  [connected gateway](../integrations/gateways.md) in the last 30 days that no rule claims.

It does not cover personal SaaS accounts, other clouds, notebooks, code repositories or on-device models.
An empty list means nothing was found in the connected sources. It does not mean there is no other AI in use.

A listed Azure resource **exists**; it may not be in use. A listed resource may also already have an AI system
record that nobody has linked to it yet. Linking it is the first decision you can make.

## Plans

| | Free | Business Cloud |
|---|---|---|
| Unclaimed gateway traffic in the queue | Yes | Yes |
| Daily run | Yes | Yes |
| Connect Azure subscriptions | No | Yes |
| Run discovery on demand | No | Yes |

Discovery does not use [Governance Events](../get-started/governance-events.md).

## Connect Azure

You need to be an administrator of your organisation in WhiteBox XAI, and able to assign roles in Azure.

1. **Create a read-only service principal.** Run this in the Azure CLI, listing each subscription to scan:

    ```bash
    az ad sp create-for-rbac --name whiteboxxai-discovery \
      --role Reader --scopes /subscriptions/<subscription-id>
    ```

    The output gives the tenant ID, the application (client) ID and a client secret. **Reader** is the only role
    needed.

2. **Enter them** in **Settings → Azure discovery**. Add the secret's expiry date if you want to be warned
   14 days before it lapses.
3. Select **Test and list subscriptions**, choose the ones to scan, and select **Check and save**.

The secret is stored encrypted and is never shown again. You can replace it, or disconnect, which deletes it.
Resources already listed, and your decisions about them, are kept.

WhiteBox XAI reads resource names, locations, SKUs and network and sign-in settings through Azure Resource
Graph. It does not call the resources, read data held in them, or read their tags.

## Run discovery

A run happens daily. On Business Cloud an administrator can also select **Run discovery**. **Run history** shows
what each run read from each source. A source that failed, or a scan that stopped at 10,000 resources, marks
the run as incomplete, so a short list is not mistaken for a clean one.

## How the risk level is decided

The level comes from fixed rules, not a score or a model. The item takes the highest level of the rules it
matches, and shows each reason. A setting Azure does not report is treated as on, and the reason says so.

| Source | What was found | Level |
|---|---|---|
| Azure | OpenAI or AI Services account with public network access **and** access keys | Critical |
| Azure | OpenAI or AI Services account with either one | High |
| Azure | Another Azure AI service with public network access or access keys | Medium |
| Azure | Machine Learning workspace with public network access | Medium |
| Azure | None of the above | Low |
| Gateway | A team or API key with no AI system | High |
| Gateway | Any other unclaimed label | Medium |

Public network access counts as on even when firewall rules limit which addresses can connect. The reason says
that the rules are there.

## Decide what each one is

Open an item to see its reasons and what the source reported.

- **Bring under governance** (analyst or administrator): link it to an existing AI system, or register a new
  one. A new system counts towards your plan's system limit. For a gateway label, a rule is added so that later
  calls are filed under that system, and the last 30 days of matching calls are filed too.
- **Exempt** (administrator): record why it needs no AI system record, in at least 20 characters. Your name, the
  date and your reason are written to the audit trail.

Later runs keep your decision. A resource Azure stops returning is marked as no longer returned and kept, so the
record of what you decided does not disappear with it. If a linked AI system is deleted, the item returns to the
queue.

The [security posture](settings.md#security-posture) screen counts what is awaiting review, and shows no number until a run has
read a source.
