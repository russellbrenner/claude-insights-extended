# claude-insights-extended

Standalone Bun/TypeScript CLI for generating full-history Claude Code insights reports from local session data.

## Why this exists

The built-in `/insights` workflow is useful for short windows, but this project targets broader retrospective analysis over longer date ranges using local data under `~/.claude`.

This repo is intentionally separate from infrastructure repos. It operates on user-local data sources and should have its own release lifecycle.

## v1 goals

1. Discover sessions from local `session-meta` data.
2. Reuse cached facets where available.
3. Recover missing facets for sessions with JSONL transcripts.
4. Classify irrecoverable sessions (no transcript available).
5. Aggregate quantitative usage and outcome statistics.
6. Generate a self-contained HTML report with narrative sections.

## Non-goals

1. Managing or committing `~/.claude/settings.json`.
2. Persisting secrets in repo files.
3. Coupling implementation details to homelab-specific deployment workflows.

## Planned stack

- Bun
- TypeScript
- OpenAI-compatible SDK against LiteLLM endpoint

## Planned CLI shape

```bash
bun run src/cli.ts \
  --since 2026-01-01 \
  --until 2026-04-08 \
  --session-meta-dir ~/.claude/usage-data/session-meta \
  --facets-dir ~/.claude/usage-data/facets \
  --projects-dir ~/.claude/projects \
  --output ./reports
```

## Status

Bootstrap complete. See `plans/2026-04-09-bootstrap-and-v1-implementation.md` for the current implementation plan.
