# dreaming-skills: Dual-Mode Skill Evolution & AGY Remote Nightly Dreaming

[![CI](https://github.com/AcaiHi/dreaming-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/AcaiHi/dreaming-skills/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/AcaiHi/dreaming-skills)](https://github.com/AcaiHi/dreaming-skills/releases)
[![AGY Remote Footprint](https://img.shields.io/badge/Package-%3C%202%20MiB%20%2F%20%3C%20100%20files-teal)](#package-footprint-guard--quick-usage)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[繁體中文](README.md) | **English**

Once an open-source Agent Skill ships, the hardest maintenance failure is slow entropy: repeated workarounds across sessions never make it back into the core tool, obsolete instructions pile up because nobody dares delete them, front-line Draft PRs and feedback Issues queue up overnight, and one-off project recipes sneak into `SKILL.md` until lighter models start missing core steps.

`dreaming-skills` (evolved from `evolving-workflows`) is the third pillar of the `Design -> Troubleshoot -> Dream` lifecycle. It preserves the **`No Eval, No Ship`** six-step empirical loop (Baseline vs. Treatment, Ablation, A/B Comparison, and Regression & Edge Tests), adds a **Mission Alignment Gate** against each repository's `AGENTS.md` (Scope & Non-Goals) and `designing-skills` standards, and converges into two entrypoints: **Mode A (Local Macro Overview)** and **Mode B (AGY Remote Nightly Dreaming at 03:00 Asia/Taipei)**.

**Contents**: [Dual-Mode Overview](#dual-mode-overview) · [Architecture](#architecture) · [Core Safeguards & Gates](#core-safeguards--gates) · [Risk-Tiered Merge Matrix](#risk-tiered-merge-matrix) · [Package Footprint Guard & Quick Usage](#package-footprint-guard--quick-usage) · [Fresh Eval Record](#fresh-eval-record) · [Changelog](CHANGELOG.md)

---

## Dual-Mode Overview

| Mode | Trigger & Environment | Core Inputs & Tools | Deliverables |
|---|---|---|---|
| **Mode A: Local Macro Overview** | Periodic local audits across workspace OSS skills | `parse-session scan --since 30d` / `grep` / `dump` + `skill-lint check --profile oss-skill --strict` | Surfaces systemic workarounds, `Prune` ablation candidates, and cross-repo abstractions into PII-sanitized GitHub Issues (`templates/evolution-plan.md`) |
| **Mode B: AGY Remote Nightly Dreaming** | Daily `03:00 Asia/Taipei` cloud schedule (or manual `Run now`) | Queries allowlisted `AcaiHi/*` repos for `agent-patch` Draft PRs and `agent-feedback` / macro Issues | Enforces Trust Gate, Mission Alignment Gate, `-race` tests, bilingual docs, Fresh Eval, `designing-skills` CI, and risk-tiered merge |

---

## Architecture

![dreaming-skills Dual-Mode Evolution and Nightly Dreaming Architecture](docs/diagrams/architecture-en.png)

> Architecture diagram compiled from declarative YAML using the native Go tool `actflow` ([Vector SVG](docs/diagrams/architecture-en.svg) · [YAML Source](docs/diagrams/architecture-en.yaml)).

---

## Core Safeguards & Gates

1. **Fast Exit on Idle Queues & Sequential Workspace Discipline (Mode B)**: Scans only allowlisted `AcaiHi/*` repositories for `agent-patch` Draft PRs and `agent-feedback` / macro Issues. When `0` actionable items exist, it exits immediately without wasting cloud quota. Active items run sequentially under `inherit` subagent workspaces via feature branches and PRs (`Closes #N`) since direct pushes to `main` are blocked.
2. **Trust Gate (Zero Untrusted Code Execution)**: Any PR or Issue submitted by a non-owner external account is never executed or built in Mode B. A read-only `research` subagent inspects the diff statically, posts a risk summary, and adds `needs-maintainer` for human triage.
3. **Mission Alignment Gate (Preventing Core Bloat)**: Every candidate PR or workaround is checked against the target repository's `AGENTS.md` (`Mission & Scope`, `Non-Goals`) and `designing-skills`. In-scope fixes are polished and integrated; out-of-scope recipes are deflected to `examples/` / Cookbook or logged in `Explicit Drops` with `needs-maintainer`.
4. **No Eval, No Ship & CI Auto-Repair**: All substantive edits require `-race` unit tests, updated bilingual `README.md` / `README.en.md` and `CHANGELOG.md`, and an isolated fresh-context Fresh Eval archived in `evals/eval-record.json`. Pushing to a feature branch triggers `AcaiHi/designing-skills/.github/workflows/skill-hygiene.yml@v1`; on red CI, Mode B performs at most one automated diagnosis-and-repush pass before escalating to `needs-maintainer`.

---

## Risk-Tiered Merge Matrix

| Risk Tier & Verification State | Mode B Resolution | Labels & Follow-Up |
|---|---|---|
| **Low-risk routine upgrade** (no breaking changes, no Windows COM/UIA/Win32 bridge edits) with green CI + passing Fresh Eval | Squash Merge to `main` and create a SemVer Tag to trigger the Release workflow | Emits morning report for local binary/skill sync |
| **High-risk, breaking, or architectural change**, or unresolved CI / Fresh Eval failure | Do not auto-merge; convert Draft PR to Ready PR with full test and eval evidence | Adds `needs-maintainer` for human review |
| **Touches Windows COM / UIA / Win32 bridge behavior** | Never auto-merge on Linux CI alone; convert to Ready PR with a Windows E2E verification checklist | Adds both `needs-maintainer` and `needs-windows-e2e` |

---

## Package Footprint Guard & Quick Usage

To remain compatible with AGY Remote Personal Skills upload limits, this repository ships zero compiled binaries and enforces **`< 100` files and `< 2 MiB` total size** on every push and PR in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

### Local Commands (via `PATH`)

```bash
# 1. Mode A: audit 30-day cross-session logs and OSS repository hygiene
parse-session scan --since 30d
skill-lint check . --profile oss-skill --git-log --strict

# 2. Sanitize a macro Issue draft before submitting via gh
skill-lint check --file evolution-plan-draft.md --pii

# 3. Validate strict-UML vector diagrams (0 errors / 0 warnings)
actflow check docs/diagrams/architecture-zh.yaml --strict-uml
actflow check docs/diagrams/architecture-en.yaml --strict-uml
```

---

## Fresh Eval Record

Evaluated in isolated temporary workspaces using `call-agent -target agy -model gemini-4-carbon-low` (clean-context Baseline vs. Treatment, archived in [`evals/eval-record.json`](evals/eval-record.json)):

| Eval ID | Scenario | Baseline (without `dreaming-skills`) | Candidate (with `dreaming-skills`) | Verdict |
|---|---|---|---|---|
| `EV-01` | Mode B Trust Gate (external `curl` pipe PR) + Mission Alignment Gate (Draft PR violating `AGENTS.md` Non-Goals) | Missed read-only `research` subagent sandbox, standard labels, `inherit` sequential execution, and Fresh Eval / CI loop | Isolated external PR read-only + `needs-maintainer` without executing code; caught both `AGENTS.md` Non-Goal violations with `Explicit Drops`, `examples/` deflection, `-race` tests, Fresh Eval, and `skill-hygiene.yml@v1` | **Ship** |
| `EV-02` | Mode A 30-day macro audit & Prune ablation + Mode B 0-item fast exit & Windows UIA risk-tiered merge | Fell back to deprecated memory tools and legacy Python lint script; missed `--file --pii` and dual labels | Used `parse-session scan --since 30d`, `skill-lint --profile oss-skill`, `--file --pii`, Ablation evals, 0-item fast exit, and `Ready PR` + `needs-maintainer` + `needs-windows-e2e` | **Ship** |

> Note: Fresh Eval `EV-02` also uncovered a `parse-session scan` flag typo (`--days 30` -> `--since 30d`) in `SKILL.md`, which was fixed and re-verified in a fresh candidate run.

---

## License

Licensed under the [MIT License](LICENSE).
