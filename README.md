# fastconv-bl

A 100% **Blood** (Anomaly) CPU/GPU media converter — clean-room architecture built on Blood's compile-time memory safety (zero `unsafe`, no GC, no lifetimes), typed effect capabilities (`needs` / `fails`), structured concurrency, and built-in property/model verification.

> **Status:** Rules, guardrails, and agent skills are set up. No implementation code has been committed yet — ready to start building from a clean slate.

## Rules & Guardrails

- [`AGENTS.md`](AGENTS.md) (`GEMINI.md` / `CLAUDE.md` symlink here) — Package routing, allowed workspace dependencies, hard invariants #1–#11, Blood workflow, git discipline, and delegation rules.
- [`RULES.md`](RULES.md) — Concrete, verifiable subsystem & review-prevention rules (`R-MEM-*`, `R-CORE-*`, `R-CODEC-*`, `R-MEDIA-*`, `R-IO-*`, `R-GPU-*`, `R-CLI-*`, `R-UI-*`, `R-MOBILE-*`, `R-BUILD-*`, `R-PROC-01`).
- [`blood-lint.json`](blood-lint.json) — Blood linter policy.
- [`.agents/skills/`](.agents/skills/) — Project skills for coding agents:
  - [`blood`](.agents/skills/blood/SKILL.md) — Official Anomaly Blood language skill & references (`language.md`, `errors.md`, `traps.md`).
  - [`blood-architecture`](.agents/skills/blood-architecture/SKILL.md) — Domain-first, effect-typed Blood architecture checklist.
  - [`prove-it-works`](.agents/skills/prove-it-works/SKILL.md) — Mandatory verification, property/model checking, and benchmark proof protocol.
- [`.agents/fastconv-bl-rules.json`](.agents/fastconv-bl-rules.json) — Per-subsystem Open Code Review (OCR) ruleset (mirrored to `~/.agents/skills/open-code-review/fastconv-bl-rules.json` in `~/NASDaten/Bo/Code/agent-config.git` and auto-synced across `SCHWARZBAER2`, `botop1-HP`, and `botop2-MD` every 5 minutes via `agent-config-sync.timer`; verified by `check-fastconv-rules-sync`).
- [`.githooks/pre-commit`](.githooks/pre-commit) — Blocks accidental direct commits to `main` (installed in `.git/hooks/pre-commit`).
- [`.github/workflows/ci.yml`](.github/workflows/ci.yml) — Linux x86_64 & ARM64 Blood CI (`blood check`, `blood lint`, `blood test --all-reaching`), automatically active once `workspace.blood` or `package.blood` is added.

## Getting Started

1. Ensure `blood` is installed and on `PATH`:
   ```sh
   export PATH="$HOME/.blood/bin:$PATH"
   blood --version
   ```
   (Or install via `curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh && sh install.sh`.)

2. Enable the repo's pre-commit hook on fresh clones:
   ```sh
   cp .githooks/pre-commit .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit
   ```

3. Start on a feature branch (never commit directly to `main`):
   ```sh
   git checkout -b feat/workspace-scaffold
   ```

4. Scaffold `workspace.blood` and `pkg/domain/package.blood` (`caps: []`) following [`AGENTS.md`](AGENTS.md) and [`.agents/skills/blood-architecture/SKILL.md`](.agents/skills/blood-architecture/SKILL.md).

## License

AGPL-3.0-only — see [`LICENSE`](LICENSE). (The vendored official Blood agent skill under `.agents/skills/blood/` is MIT-licensed by Anomaly; see [`.agents/skills/blood/LICENSE`](.agents/skills/blood/LICENSE).)
