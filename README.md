# WhiteBox XAI Documentation

This repository contains the source for the **WhiteBox XAI user documentation site**,
published with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) at:

**➡️ [docs.whiteboxxai.com](https://docs.whiteboxxai.com)**

WhiteBox XAI is the AI observability, explainability, and governance platform by
[AgentaFlow](https://whiteboxxai.com). The documentation here helps people and AI agents monitor
models, explain predictions, detect drift, audit for bias, and produce compliance evidence.

## What's here

```
docs/                  # Documentation content (Markdown)
  index.md             # Home page
  llms.txt             # Index of every page for AI agents
  CNAME                # The custom domain, docs.whiteboxxai.com
  get-started/         # Getting Started, Plans & Limits, Governance Events
  user-guide/          # The Enhanced Dashboard, compliance, release readiness, reports, governance, security
  sdk/                 # Python SDK, LLM monitoring and REST API reference
  integrations/        # MCP server, LLM gateways, SIEM export, framework and tooling integrations
  agent-resources/     # Agent skills, prompts and client configs
  account/             # Compliance frameworks, API keys, two-factor, sign-in policy, single sign-on
  learn/               # Tutorials, workshops, verifying evidence offline
  help/                # FAQ, troubleshooting, support, what's new
  assets/              # Logo, favicons and downloadable files
  stylesheets/         # Site styling (extra.css)
mkdocs.yml             # Site configuration, navigation and redirects
requirements-docs.txt  # Pinned versions of the site toolchain
.github/workflows/     # deploy-docs.yml: build and publish
.claude/               # Voice and tone guide, and the matching Claude skill
```

The folder a page lives in sets its URL. The `nav:` block in `mkdocs.yml` sets where it appears, and the
two don't have to match: **What's New** is `help/whats-new.md` and appears under **Get Started**.

This is **public, end-user documentation**. Please do not add internal material —
architecture and infrastructure details, deployment or operations runbooks, server environment
variables, secrets, internal issue or work-item numbers, private repository links, or anything else
that shouldn't be shared publicly.

## Build locally

```bash
pip install -r requirements-docs.txt
mkdocs serve          # preview at http://127.0.0.1:8000
mkdocs build --strict # what CI runs
```

`.github/workflows/deploy-docs.yml` builds every pull request with `--strict` and publishes `main` to
GitHub Pages. The `validation` block in `mkdocs.yml` makes the strict build fail on broken internal
links and anchors, and on any page that is missing from `nav:`. Write links as relative paths to `.md`
files (for example `../sdk/index.md#explanations`).

## Adding a page

1. Create the Markdown file under the folder that should be in its URL.
2. Give it a `description:` in the front matter.
3. Add it to `nav:` in `mkdocs.yml`.
4. Add its line to `docs/llms.txt`.
5. If it covers a new feature, add an entry to `docs/help/whats-new.md`.

## Rules for changes

- **Published URLs don't move.** The WhiteBox XAI app links directly to pages on this site. Don't rename
  or delete a page without adding its old path to `redirect_maps` in `mkdocs.yml`. Reorganize through
  the `nav:` block instead; nav labels and order don't change URLs.
- **Every page has a `description:`** in its front matter. It's used for search previews and for
  `docs/llms.txt`.
- **Keep `docs/llms.txt` in step with the nav.** When you add, remove or retitle a page, update its
  line in `llms.txt`.
- **Verify against the product.** Describe what ships, with exact UI labels, SDK signatures and API
  paths. If something can't be computed, say so; never present a planned feature as available. Where an
  SDK method isn't in a published release yet, say that it is in the next SDK release.
- **Name each feature by its product name** somewhere on the page that covers it. An automated check
  opens a "docs sync report" issue when it can't find a shipped feature's name anywhere on this site.
- **Follow the voice and tone guide**, [`.claude/Voice_And_Tone_Guide.md`](.claude/Voice_And_Tone_Guide.md):
  show how a number is computed rather than asserting what the product does.
