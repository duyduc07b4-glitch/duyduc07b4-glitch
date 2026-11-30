# Small, honest tools — built in the open

I run a small software factory that designs, builds and tests compact tools with a strict quality gate: every product below is zero-dependency plain Node.js (unless noted), MIT-licensed, and ships with a real automated test suite whose count is stated in its README.

## Flagships

- **[ai-os](https://github.com/duyduc07b4-glitch/ai-os)** — a small, auditable job-running core for AI agents: persistent queue, hash-chained journal, policy gate, sandbox backends (namespaces / one-shot Docker / microVM), worktree isolation, an authenticated dashboard, project memory, and OpenTelemetry-style tracing. Latest release: [v0.8.0](https://github.com/duyduc07b4-glitch/ai-os/releases/tag/v0.8.0).
- **[mini-hrm](https://github.com/duyduc07b4-glitch/mini-hrm)** — a small HRM web app (employees, departments, leave approval, attendance) with a Vietnamese UI, self-service password change, sign-out of other sessions and login sessions that survive server restarts. 137 tests. Latest release: [v0.3.0](https://github.com/duyduc07b4-glitch/mini-hrm/releases/tag/v0.3.0).
- **[ai-factory-kit](https://github.com/duyduc07b4-glitch/ai-factory-kit)** — the free edition of the playbook and templates this factory runs on.

## Japanese text & data tools

- **[jp-address-split](https://github.com/duyduc07b4-glitch/jp-address-split)** — split a Japanese address into prefecture / city / town / rest.
- **[jp-normalize](https://github.com/duyduc07b4-glitch/jp-normalize)** — normalize Japanese text (width, kana, dashes) in one pass.
- **[jp-csv](https://github.com/duyduc07b4-glitch/jp-csv)** — CSV reading/writing that survives Japanese Excel (Shift_JIS, full-width commas).
- **[jp-proof](https://github.com/duyduc07b4-glitch/jp-proof)** — a rule-based Japanese proofreader (rules JP001–JP007).
- **[zenkaku-guard](https://github.com/duyduc07b4-glitch/zenkaku-guard)** — catch full-width / half-width mix-ups before they break forms and CSVs. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/zenkaku-guard`.
- **[wareki-cli](https://github.com/duyduc07b4-glitch/wareki-cli)** — Gregorian ⇄ Japanese era （和暦） conversion on the command line. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/wareki-cli`.
- **[shukujitsu](https://github.com/duyduc07b4-glitch/shukujitsu)** — Japanese national holidays for any year, computed from the rules.
- **[invoice-jp](https://github.com/duyduc07b4-glitch/invoice-jp)** — Japanese invoice （適格請求書） totals with the 10% / 8% reduced tax rates. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/invoice-jp`.
- **[tedori-jp](https://github.com/duyduc07b4-glitch/tedori-jp)** — estimate take-home pay （手取り） from gross salary, FY2025 rates.
- **[kana-drill](https://github.com/duyduc07b4-glitch/kana-drill)** / **[kanji-drill](https://github.com/duyduc07b4-glitch/kanji-drill)** — kana and kanji practice drills.
- **[yasashii-check](https://github.com/duyduc07b4-glitch/yasashii-check)** — check Japanese text against やさしい日本語 (plain Japanese) guidelines.

## Developer utilities

- **[tok-forge](https://github.com/duyduc07b4-glitch/tok-forge)** — a CLI proxy that compresses command output (git, tests, grep, ls) before an AI agent reads it: fewer tokens, fail-open, zero dependencies. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/tok-forge`.
- **[mcp-wrap](https://github.com/duyduc07b4-glitch/mcp-wrap)** — wrap any command-line tool as an MCP server over stdio. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/mcp-wrap`.
- **[eval-forge](https://github.com/duyduc07b4-glitch/eval-forge)** — an offline evaluation harness for prompts and agents. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/eval-forge`.
- **[scrub-forge](https://github.com/duyduc07b4-glitch/scrub-forge)** — scrub PII from text and logs (check-digit-validated detectors, no false hits). Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/scrub-forge`.
- **[cron-forge](https://github.com/duyduc07b4-glitch/cron-forge)** — cron expression builder, explainer and next-run calculator. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/cron-forge`.
- **[jsonl-forge](https://github.com/duyduc07b4-glitch/jsonl-forge)** — validate, filter and reshape JSON Lines files. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/jsonl-forge`.
- **[csv-diff](https://github.com/duyduc07b4-glitch/csv-diff)** — diff two CSVs by key column, not by line noise. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/csv-diff`.
- **[dotenv-doctor](https://github.com/duyduc07b4-glitch/dotenv-doctor)** — diagnose .env files against a template. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/dotenv-doctor`.
- **[vaultfile](https://github.com/duyduc07b4-glitch/vaultfile)** — encrypt a file with a passphrase (AES-256-GCM). Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/vaultfile`.
- **[qr-forge](https://github.com/duyduc07b4-glitch/qr-forge)** — generate QR codes from the spec, no dependencies. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/qr-forge`.
- **[prompt-forge](https://github.com/duyduc07b4-glitch/prompt-forge)** — a small prompt-template engine with variables and tests. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/prompt-forge`.
- **[md-toc](https://github.com/duyduc07b4-glitch/md-toc)** — generate and check Markdown tables of contents. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/md-toc`.
- **[ics-forge](https://github.com/duyduc07b4-glitch/ics-forge)** — CSV/JSON event lists to standards-compliant .ics calendar files. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/ics-forge`.
- **[srt-forge](https://github.com/duyduc07b4-glitch/srt-forge)** — convert, shift, resync and validate SRT/WebVTT subtitles. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/srt-forge`.
- **[deck-forge](https://github.com/duyduc07b4-glitch/deck-forge)** — Markdown/CSV notes to Anki flashcards. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/deck-forge`.
- **[chapter-forge](https://github.com/duyduc07b4-glitch/chapter-forge)** — subtitle files to YouTube chapter lists. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/chapter-forge`.
- **[wav-forge](https://github.com/duyduc07b4-glitch/wav-forge)** — WAV cleanup: info, trim, normalize, split. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/wav-forge`.
- **[sub-l10n-kit](https://github.com/duyduc07b4-glitch/sub-l10n-kit)** — subtitle localisation tables: extract, check, merge. Also installable as an Agent Skill: `npx skills add duyduc07b4-glitch/sub-l10n-kit`.

Everything is a work in progress, built and published in the open. Issues and pull requests are welcome.
