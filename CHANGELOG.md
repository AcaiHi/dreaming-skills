# Changelog

All notable changes to `AcaiHi/dreaming-skills` (evolved from `evolving-workflows`) are documented in this file.

## [v1.0.0] - 2026-12-14

### Added
- **Dual-Mode Evolution Architecture (`SKILL.md`)**:
  - **Mode A (Local Macro Overview)**: combines 30-day cross-session mining (`parse-session scan --since 30d`, `grep`, `dump`) with multi-repo `skill-lint check --profile oss-skill --strict` audits to surface systemic workarounds, `Prune` ablation candidates, and cross-repo abstractions into PII-sanitized GitHub Issues (`templates/evolution-plan.md`).
  - **Mode B (AGY Remote Nightly Dreaming, 03:00 Asia/Taipei)**: queries allowlisted `AcaiHi/*` repos for `agent-patch` Draft PRs and `agent-feedback` / macro Issues with immediate `0`-item fast exit, `gh` OAuth + feature-branch PR workflow, and sequential `inherit` subagent execution.
- **Mission Alignment Gate & Trust Gate**: enforces alignment against target repo `AGENTS.md` (`Mission & Scope`, `Non-Goals`) and `designing-skills` (deflecting out-of-scope additions to `examples/` or Cookbook), and isolates external non-owner PRs to read-only `research` subagent review + `needs-maintainer` without executing untrusted code.
- **Risk-Tiered Merge & Release Contract**: auto Squash Merge + SemVer Tag Release for low-risk changes with green `designing-skills` CI and passing Fresh Eval; converts high-risk / breaking / Windows COM/UIA changes to Ready PRs labeled `needs-maintainer` (and `needs-windows-e2e`).
- **Governance, CI & Bilingual Documentation**: added 16-line `AGENTS.md`, `.github/workflows/ci.yml` (`AcaiHi/designing-skills/.github/workflows/skill-hygiene.yml@v1` + `< 2 MiB / < 100 files` AGY Remote footprint guard), `evals/evals.json`, Fresh Eval archive `evals/eval-record.json`, `README.md` (`zh-TW`), `README.en.md` (`en`), and `actflow --theme clean --strict-uml` (`0E/0W`) diagrams under `docs/diagrams/`.

### Changed
- Evolved `evolving-workflows` (`v0.1.0`) into `AcaiHi/dreaming-skills` while preserving `No Eval, No Ship` and the six-step empirical loop (`Harvest -> Hypothesize -> Design Evals -> Apply -> Fresh Eval -> Decide & Archive`).
- Updated `reference/eval-playbook.md` with Mission Alignment Gate and Trust Gate rules, aligned `templates/eval-record.json` with optional `model` tracking, and added an `AGENTS.md` alignment column to `templates/evolution-plan.md`.
- Fixed `SKILL.md` `parse-session scan` flag from `--days 30` to `--since 30d` (caught during Fresh Eval validation).

## [v0.1.0] - 2026-12-07

### Added
- **Initial `evolving-workflows` Baseline**: established the `No Eval, No Ship` six-step workflow evolution loop (`Harvest -> Hypothesize -> Design Evals -> Apply -> Fresh Eval -> Decide & Archive`).
- **Evaluation Playbook & Templates**: added `reference/eval-playbook.md` (Baseline vs. Treatment, Ablation, A/B Comparison, and Regression & Edge Tests), `templates/eval-record.json`, and `templates/evolution-plan.md`.
