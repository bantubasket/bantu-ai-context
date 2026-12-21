# Bantu Basket — Context Files

This repo tracks only the AI-agent context for the Bantu Basket
(eMarket v4.0.0) workspace: `AGENTS.md` and `memory-bank/`. It does
not hold any application code.

## Why a separate repo

The workspace root (`Desktop/bantu/`) is a folder of independent
component repos — `admin_panel`, `web`, `bantu-ui`, `bantu_market`,
`docs`, and the vendor source snapshots — each with its own git
history on Bitbucket/GitHub. This repo sits alongside them purely to
version the shared context that AGENTS.md instructs Claude to read
and update, so that memory-bank changes have their own history
independent of any one component.

## What's tracked

- `AGENTS.md` — the root instructions for how agents should work in
  this workspace (scope, branching, architecture ownership,
  validation, safeguards).
- `memory-bank/` — living documentation for agents:
  - `repositoryContext.md` — component structure and paths.
  - `systemPatterns.md` — how the web, mobile and admin parts work
    together, and implementation patterns.
  - `techContext.md` — stack, tooling, build/check commands per
    component.
  - `vendorDocs.md` — map of vendor documentation pages and known
    differences between the docs and this codebase.
  - `progress.md` — work already done, in-flight branches, open
    items.
  - `tasks/` — dated notes for completed changes (summary, affected
    repos, changed files, validation run, follow-up risks).

Everything else in the workspace (component source directories) is
excluded via `.gitignore`.

## Usage

Treat `memory-bank/` as a starting point, not ground truth — verify
against the actual code in each component repo before relying on it,
and update the relevant file here when understanding changes
materially.
