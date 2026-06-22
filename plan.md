# NanoClaw Fork — Sync & Refactoring Plan

## Context

This is a fork of [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw). The upstream remote has been added and the fork is currently in sync with upstream/main.

## Goals

1. **Keep fork synced with upstream** — Upstream remote (`qwibitai/nanoclaw`) has been configured for ongoing sync.
2. **Refactoring** — Planned refactoring pass to customize and improve the codebase for local use.

## Upstream Sync Status

- **Upstream remote:** `https://github.com/qwibitai/nanoclaw.git`
- **Last synced:** 2026-06-22
- **Status:** Fully up to date with upstream/main

## Upstream Branches Available

- `upstream/main`
- `upstream/feat/add-github-skill`
- `upstream/feat/create-skill`
- `upstream/feat/discord-threads-and-buttons`
- `upstream/feat/remote-control`
- `upstream/feature/diagnostics`
- `upstream/skill/apple-container`
- `upstream/skill/compact`
- `upstream/skill/ollama-tool`
- And others

## Next Steps

- [ ] Complete refactoring pass
- [ ] Evaluate upstream skill branches for integration
- [ ] Keep fork synced periodically via `git fetch upstream && git merge upstream/main`
