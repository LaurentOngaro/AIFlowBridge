# Style rules

> Part of the [agent instructions](../../AGENTS.md).

## DO

- **Chat interactions** with the agent (thinking, questions, answers, reflections): French.
- **Code, comments, docs:** English only. The one exception is `_Private/**` (and local agent instructions in `.github/` or `.kilocode/`): documents there may be written in French (user decision, 2026-10-07), since `_Private/**` is gitignored and excluded from the VSIX, so it never leaves the machine. Everything else stays English, including the rule text itself.
- **Line length limit (180 characters):** The line length limit is fixed at **180 characters** (`max_line_length = 180`, `printWidth: 180`) across all source code, scripts and configuration files (`.ts`, `.js`, `.py`, `.ps1`, `.sh`, `.json`, `.yaml`). Never artificially wrap code or strings at 80, 100 or 120 characters.
- **Uniform line endings (Linux / Windows / Git):** UTF-8 without BOM on all text files. `LF` (`\n`) is mandatory everywhere (`* text=auto eol=lf` in `.gitattributes`) for code, Markdown, config and Unix scripts. `CRLF` (`\r\n`) is strictly reserved for native Windows scripts (`*.bat`, `*.cmd`, `*.ps1`, `*.reg`). Ensure `git config --local core.autocrlf false` and never create commits that only change line endings.
- **Markdown prose:** no arbitrary line break inside a sentence (`MD013: false`, `proseWrap: preserve`), with a 180-character soft ceiling at sentence boundaries. Tables, code blocks, and frontmatter are exempt.
- **User-facing strings:** English.
- **TypeScript:** strict typing, ES modules (`import` / `export`), `async/await`, `const` over `let`, `interface` for object shapes, `type` for unions/aliases.
- **No `any`** unless unavoidable - prefer `unknown` and narrow.
- **API keys** stored in VS Code `SecretStorage` (OS keychain) - never in `settings.json` or repo files.

## DON'T

- **No Chinese localization files** (`package.nls.zh-cn.json`, `README.zh-cn.md`, ...). Project is English-only by design.
- **No em-dash (U+2014) or en-dash (U+2013).** Strictly forbidden across all files (code, comments, titles, lists, documentation). Use plain ASCII hyphen-minus (`-`, U+002D) or `->`. Reason: these characters are almost exclusively used by AI assistants in French/English prose, not by humans in their daily writing. Their presence in a tracked file is a strong signal of AI-generated content.
- **No smart quotes / ellipsis.** ASCII `'` `"` `...` instead of curly variants. Mostly enforced automatically by `MD026` in `markdownlint`.
- **French diacritics are required, not optional** (é è ê ë à â ç ô ù û ï î ÿ, plus uppercase É È Ê Ë À Â Ç Ô Ù Û Ï Î Ÿ, plus æ, œ). Keep them in every French word. Stripping accents or degrading French text to plain ASCII is strictly forbidden - the source-of-truth file is UTF-8.
- **Box-drawing characters and arrow symbols** (`->` `=>` `<-`) are OK for diagrams and table separators.

## Markdown conventions

- **One sentence per line.** No line break inside a sentence, no matter the line length. The table row is allowed to wrap, but the prose never does.
- **Soft ceiling of 180 characters per prose line.** When a single-paragraph line exceeds 180 characters, split it at the last safe sentence boundary that keeps each chunk at or below 180 characters. A safe boundary is `[.!?]` followed by a space and an uppercase letter. Headings, list items, table rows, blockquotes, code fences, indented code blocks, and YAML frontmatter are exempt and are passed through verbatim. Lines that contain no safe boundary (long URL, hash reference, ...) are left untouched rather than broken mid-word. Apply with `python3 _helpers/scripts/formatMarkdownProse.py <file-or-dir> [...]`; dry-run with `--check` (exit 1 on diff); override the ceiling via `MAX=200 python3 _helpers/scripts/formatMarkdownProse.py ...` (default `MAX=180`). A directory target is walked recursively for `*.md` files; hidden directories and `node_modules` / `dist` / `out` / `__pycache__` / `.venv` / `venv` / `_Private` are pruned automatically. Formatter lives in `_helpers/scripts/formatMarkdownProse.py` alongside the other public utility scripts.
- **ATX headings** (`#`, `##`) surrounded by blank lines (`MD022`), without trailing punctuation (`MD026`).
- **Fenced code blocks** surrounded by blank lines (`MD031`) with a language hint (e.g. ` ```bash `).
- **Tables** use GFM pipes + hyphens (`MD055`, `MD056`, `MD058`, `MD060`), surrounded by blank lines and aligned automatically with Prettier.
- **Mandatory post-edit formatting & linting (0 `markdownlint` warnings):** After creating or modifying any `.md` file, always run:

  ```bash
  npx --yes prettier --prose-wrap preserve --end-of-line lf --write "<file.md>"
  npx --yes markdownlint-cli2 --fix "<file.md>"
  ```

  and verify that `npx --yes markdownlint-cli2` returns `Summary: 0 error(s)`.

## TypeScript conventions

- **No `// @ts-ignore`** without a one-line justification comment.
- **No `console.*`** in source files. Use `logger.info` / `logger.warn` / `logger.debug` from `src/logger.ts`.
- **No silent error swallowing.** Empty `catch {}` blocks require a justification comment.
- **Pure functions preferred** for unit-testable logic. Side effects live at the call site so the function can be tested in isolation.
- **No comments unless asked.** If a comment is necessary (security, non-obvious behavior), it goes in English.

## Logging conventions

Prefix log messages by area:

| Prefix           | Source                                                                        |
| ---------------- | ----------------------------------------------------------------------------- |
| `[AIFlowBridge]` | `src/aiflowbridge/index.ts`, `src/runtime/*`                                  |
| `[Gateway]`      | `src/aiflowbridge/gateway/*`                                                  |
| `[Telemetry]`    | `src/aiflowbridge/telemetry*`                                                 |
| `[Vision]`       | `src/provider/vision/*`                                                       |
| `[MiniMax]`      | `src/provider/minimax.ts`, related                                            |
| `[Xiaomi]`       | `src/provider/xiaomi.ts`, related                                             |
| `[DeepSeek]`     | `src/provider/index.ts`, related                                              |
| `[OpenRouter]`   | `src/aiflowbridge/gateway/openrouter-headers.ts`, related (gateway-only path) |

All logs go through `src/logger.ts` (`vscode.LogOutputChannel`). Inspect via `AIFlowBridge: Show logs`.

## What to delete before committing

- Temporary debug `console.log` left in source.
- Trailing whitespace, mixed line endings.
- Accidentally added `.bak` / `.orig` / `.swp` files.
- Files inside `_Private/` that should never land in the public repo.
