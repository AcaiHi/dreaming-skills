# AGENTS.md — dreaming-skills

## Mission & Scope
- Single responsibility: converge post-task workflow evolution (`No Eval, No Ship`) with Mission Alignment Gate, local macro audits, and AGY Remote nightly dreaming.
- Core deliverables: dual-mode `SKILL.md`, `reference/eval-playbook.md`, `templates/`, `evals/`, bilingual docs, and `actflow` diagrams.
- Source of truth: keep rules in `SKILL.md` and `reference/eval-playbook.md` concise; record fresh-context verification in `evals/eval-record.json`.

## Non-Goals (Out of Scope)
- Do not build a Go binary or ship executables inside this repo; keep total package footprint strictly `< 2 MiB` and `< 100 files` for AGY Remote upload.
- Do not handle daytime front-line worktree fixes or Issue/PR submission (use `troubleshooting-skills`), nor author static lint rules (use `designing-skills`).
- Do not execute untrusted external PR code in Mode B; inspect read-only via a `research` subagent and label `needs-maintainer`.

## Engineering & Hygiene Red Lines
- Run `skill-lint check . --profile oss-skill --git-log --strict` and `actflow check` (`--strict-uml`) before pushing.
- Preserve `No Eval, No Ship`, zero Emoji, zero PII, zero Mermaid, and zero `Co-Authored-By` trailers across all commits.
- Never push machine-local paths or personal workspace names; keep all CLI examples `PATH`-based.
