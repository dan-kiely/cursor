# AGENTS.md

This file is read by Cursor (and other AI coding agents) on every task in this
repo. Keep it short and always-relevant. Anything long, conditional, or
topic-specific belongs in `.cursor/rules/*.mdc` instead (see below), not here.

## Project overview

<!-- TODO: 2-4 sentences on what this project/repo is for. -->

## Where the durable context lives

This repo uses a layered setup so agents stop needing to be re-briefed:

- `AGENTS.md` (this file) — short, always-loaded orientation.
- `.cursor/rules/*.mdc` — the detailed, structured knowledge base:
  - `business-glossary.mdc` — definitions of business terms/acronyms.
  - `data-tables.mdc` — data table / schema reference (columns, meaning, keys, gotchas).
  - `calculations.mdc` — how key metrics/calculations are derived, with worked examples.
- Cursor **User Rules** (Settings → Rules, not stored in this repo) — for your
  *personal* preferences (tone, output format, editor habits). Keep
  project/domain facts out of User Rules since teammates and other agents
  can't see them.
- Cursor **Team Rules** (dashboard-managed, if you're on a team) — for
  conventions that must be identical for every person/agent across every repo.

Update these files whenever an agent gets a definition, table, or calculation
wrong — that's the signal something is missing here, not a one-off correction
to repeat every time.

## Cursor Cloud specific instructions

<!--
TODO: add any cloud-agent-only setup/testing steps here, e.g.:
- How to install dependencies / run the app in this sandbox
- Which services are unreachable from the cloud VM and how to mock them
- Required secrets (configure in Cursor Dashboard > Cloud Agents > Secrets)
-->
