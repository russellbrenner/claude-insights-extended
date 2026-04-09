# Project: claude-insights-extended

## Purpose

Build a standalone CLI that generates extended insights reports from local Claude Code usage data across configurable date ranges.

## Scope boundaries

1. This repo reads local data from `~/.claude` by default.
2. This repo does not own global Claude settings management.
3. This repo must not commit secrets or API keys.

## Stack decision

- Backend/runtime: Bun + TypeScript

## Implementation rules

1. Use environment variables for authentication (`LITELLM_API_KEY`, optional endpoint override).
2. Do not parse secret-bearing values from `~/.claude/settings.json`.
3. Keep all input paths configurable via CLI flags.
4. Reuse cached facets before attempting extraction.
5. Treat missing transcripts as unrecoverable, never fabricate session facets.

## Testing and verification

1. Unit tests must pass before marking any phase complete.
2. Run dry-run mode before any extraction pass.
3. Run a small date-range extraction before full-history runs.
4. Keep report output deterministic except for narrative LLM sections.

## Repository hygiene

1. Keep plans in `plans/` and commit them.
2. Keep generated reports out of git history.
3. Use clear, incremental commits with required traceability trailers.
