# Agent Guide: jsonmask

## Summary
CLI tool to mask sensitive JSON fields (API keys, secrets, passwords) by dot-notation path — safe config sharing in one piped command.

## Issue
There is exactly one open issue (#1) in this repo. Implement it.

## Implementation notes
Build a single-file Python CLI (argparse) that reads JSON from stdin or file, applies field masking by user-specified dot-notation paths (e.g., `db.password`, `secrets.*.key`), and outputs the redacted result to stdout. Support pipe mode (`cat config.json | jsonmask db.password`), file mode (`jsonmask config.json secrets.api_key`), and glob patterns in paths (`secrets.*.token`). Masked values replaced with `***` by default, customizable via `--mask` flag. Use Python stdlib (json, re) — zero dependencies. Acceptance: can pipe an object with nested secrets, mask one or more paths, and get valid JSON out with `***` in the right places.

## Conventions
- Branch naming: `feat/description`
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`)
- PR must close `#1`
- Squash merge on approval
