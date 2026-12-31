# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Latest GitHub Updates

### Secret scanning adds Anthropic and Baseten detectors

Secret scanning now alerts on Anthropic OAuth tokens and client secrets, Baseten API keys, LogicMonitor SCIM tokens, and Stone Pagamentos API keys. Push protection also blocks Anthropic OAuth tokens and client secrets by default when it is enabled.

- Turn on push protection to block Anthropic OAuth secrets before they reach a commit.
- Baseten keys found in public repositories are reported to Baseten so they can be revoked or rotated.

Source: GitHub Changelog, December 26, 2026

### Copilot for JetBrains adds cron-scheduled automations

GitHub Copilot for JetBrains adds a cron trigger for automations in preview, so you can schedule tasks at specific times. You can also stop an active automation run from its run details, and move an inline chat into Copilot Chat.

- Use **Continue in Chat** to keep changes you have not accepted when moving an inline conversation to Copilot Chat.
- Stop a running automation from its run details if it is no longer needed.

Source: GitHub Changelog, December 24, 2026

### Claude Opus 5.6 and Claude Sonnet 5.6 are now in GitHub Copilot

Claude Opus 5.6 and Claude Sonnet 5.6 are now available in GitHub Copilot.

Source: GitHub Changelog, December 21, 2026

### Some GitHub Copilot models are being retired

GitHub deprecated several GitHub Copilot models on December 14 and December 18, 2026. If a workflow, script, or editor setting names one of them, check which replacement is supported.

Source: GitHub Changelog, December 15 and December 18, 2026

### Awesome Copilot workflow examples

The Awesome Copilot `workflows` folder collects agentic workflow examples written as Markdown with YAML frontmatter. The frontmatter declares each workflow's trigger, so you can see when it runs before you adapt it. Good starting points include:

- **Daily Issues Report** runs on weekdays and creates an issue summarizing new, closed, and stale issues.
- **Weekly Comment Sync** runs weekly, looks for stale code comments or README snippets, and opens a draft pull request only when changes are needed.
- **Relevance Summary** runs on manual dispatch and compiles `/relevance-check` responses into one issue.
- **OSPO Stale Repository Report** runs monthly and recommends archiving inactive repositories.

Source: Awesome Copilot workflows (github/awesome-copilot, workflows folder), accessed December 29, 2026

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.
