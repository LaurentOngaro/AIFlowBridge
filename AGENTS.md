# AGENTS.md

## Project

AIFlowBridge is a VS Code extension providing multi-provider AI coding assistance through Copilot Chat and an OpenAI-compatible local gateway.
DeepSeek, MiniMax and Xiaomi MiMo are first-class (Path A: Copilot Chat picker plus gateway); Z.ai GLM, MoonshotAI Kimi, Google AI Studio and OpenRouter's 100+ model catalog are gateway-only (Path B, no provider class).
The gateway also runs as a standalone Node.js CLI (`aiflowbridge-server`) without VS Code.

## Quick reference

- **Compile (VS Code ext):** `npm run compile`
- **Compile (standalone CLI):** `npm run build:standalone`
- **Test:** `npm test` (vitest)
- **Package:** `npm run package` (VSIX in `dist/`)
- **Dev loop:** `npm run watch` + F5 in VS Code
- **Local install helper:** `pwsh -File _helpers/scripts/PublishAIFlowBridge.ps1`
- **Private working notes setup:** `pwsh -File _helpers/scripts/SetupPrivateRepo.ps1`

## Project memory and workflow (mandatory)

- **Read `BRAIN.md` and `ACTION_PLAN.md` before starting any task.** `BRAIN.md` holds long-term project memory, architecture decisions, and sanitized context; `ACTION_PLAN.md` tracks short-term actions and blockers.
- **Update `BRAIN.md` and `ACTION_PLAN.md` before every commit.** The git `pre-commit` hook blocks commits that touch neither file.
- **Never commit automatically.** Never run `git commit` unless the user explicitly requests it in the current prompt (e.g. "commit", "fais le commit"). Completing a task, passing tests, updating documentation or bumping versions does NOT authorize creating a git commit. The user always reviews changes and decides when to commit.

## Style rules (apply to every task)

- **Chat interactions:** French (thinking, questions, answers).
- **Code, comments, docs:** English only. Exception: documents stored under `_Private/` (and local agent rules under `.github/` or `.kilocode/`) may be written in French (user decision, 2026-10-07), because `_Private/` is local-only and never published.
- **Line length limit (180 chars):** 180 characters maximum (`max_line_length = 180`, `printWidth: 180`) for all source code, scripts and configuration files (`.ts`, `.js`, `.py`, `.ps1`, `.sh`, `.json`, `.yaml`). Never artificially wrap code at 80, 100 or 120 characters.
- **Markdown prose:** no line break inside a sentence (`MD013: false`, `proseWrap: preserve`), with a soft ceiling of 180 characters at safe sentence boundaries (`MAX=180` in `_helpers/scripts/formatMarkdownProse.py`).
- **Uniform line endings (Linux / Windows / Git):** UTF-8 without BOM everywhere; `LF` (`\n`) mandatory on all code, config, shell scripts and Markdown (`* text=auto eol=lf`); `CRLF` (`\r\n`) strictly reserved for native Windows scripts (`*.bat`, `*.cmd`, `*.ps1`, `*.reg`). Keep `git config --local core.autocrlf false` and never create EOL-only commits.
- **No em-dash (U+2014) or en-dash (U+2013).** Strictly forbidden in all prose, comments, headings, lists and code. Use ASCII `-` (`U+002D`) or `->`.
- **No smart quotes / ellipsis.** ASCII `'` `"` `...`. French diacritics stay as-is in French prose (see `style.md`).
- **French diacritics are NOT to be stripped.** `é`, `è`, `ê`, `ë`, `à`, `â`, `ç`, `ô`, `ù`, `û`, `ï`, `î`, `œ`, `æ` (and uppercase `É`, `È`, `À`, `Ç`...) must be preserved as-is in any French text (chat, comments, docs, private notes). Removing them or degrading French to plain ASCII is a bug.
- **Automatic Markdown formatting & 0 `markdownlint` warning:** GFM tables must be aligned and surrounded by blank lines (`MD055`, `MD056`, `MD058`, `MD060`). After creating or editing any `.md` file, run:

  ```bash
  npx --yes prettier --prose-wrap preserve --end-of-line lf --write "<file.md>"
  npx --yes markdownlint-cli2 --fix "<file.md>"
  ```

  and ensure `npx --yes markdownlint-cli2` reports `0 error(s)` (see [`.agents/skills/markdown-style/SKILL.md`](.agents/skills/markdown-style/SKILL.md)).

- **No Chinese localization files** (`package.nls.zh-cn.json`, `README.zh-cn.md`, ...).
- **TypeScript:** strict, ES modules, async/await, `const` over `let`, `interface` for object shapes.

## Detailed instructions

| Topic                                                  | File                                                                                 |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Style rules expanded, anti-patterns                    | [docs/agent-instructions/style.md](docs/agent-instructions/style.md)                 |
| File structure, design decisions                       | [docs/agent-instructions/architecture.md](docs/agent-instructions/architecture.md)   |
| Model registry 3-tier merge                            | [docs/agent-instructions/registry.md](docs/agent-instructions/registry.md)           |
| Provider pattern + user-defined models                 | [docs/agent-instructions/providers.md](docs/agent-instructions/providers.md)         |
| Gateway singleton + version-aware restart + standalone | [docs/agent-instructions/gateway.md](docs/agent-instructions/gateway.md)             |
| Vision proxy                                           | [docs/agent-instructions/vision.md](docs/agent-instructions/vision.md)               |
| Telemetry, dashboard, metrics                          | [docs/agent-instructions/telemetry.md](docs/agent-instructions/telemetry.md)         |
| Testing conventions                                    | [docs/agent-instructions/testing.md](docs/agent-instructions/testing.md)             |
| Common tasks (add provider/model, build, package)      | [docs/agent-instructions/tasks.md](docs/agent-instructions/tasks.md)                 |
| `_helpers/` vs `_Private/` working-notes pattern       | [docs/agent-instructions/working-notes.md](docs/agent-instructions/working-notes.md) |

## User-facing documentation

The end-user documentation lives under `docs/` (architecture, gateway, vision-proxy, reasoning, providers, dashboard, standalone, troubleshooting, cost, development, kilo-code, jetbrains-ai-assistant, jetbrains-continue, autostart).
Autostart covers Linux systemd, macOS launchd, and Windows Task Scheduler in three separate files under `docs/autostart/`.
It has a different audience and update cadence than the agent instructions above.
