# CLAUDE.md

This file guides AI assistants (Claude Code) working in this repository.

## What this project is

**インスタ→note記事ジェネレーター** (Instagram → note article generator) — a small
single-page web app that turns an Instagram post (caption text + optional
photos/videos) into a polished, SEO-optimized [note](https://note.com) article
using Google's **Gemini** API.

The UI is entirely in **Japanese**, and the generated content is Japanese. Keep
all user-facing strings in Japanese.

- **Frontend:** vanilla HTML/CSS/JavaScript — no framework, no build step, no
  dependencies.
- **Backend:** a single Vercel serverless function that proxies requests to the
  Gemini API and relays its streaming (SSE) response.
- **Hosting:** designed for [Vercel](https://vercel.com).

## Repository layout

> ⚠️ **Important quirk:** the real app lives one directory **down** from the repo
> root, and there is a **stale duplicate nested inside it**. Read this carefully.

```
insta-note-tool-/
├── CLAUDE.md                          ← this file (repo root)
└── インスタ→note記事ツール/             ← ACTIVE app — edit files HERE
    ├── index.html                     ← markup + UI structure
    ├── app.js                         ← all frontend logic
    ├── style.css                      ← all styling (~1000 lines)
    ├── package.json                   ← metadata only (no deps, no scripts)
    ├── vercel.json                    ← Vercel routing config
    ├── api/
    │   └── generate.js                ← Vercel serverless function (Gemini proxy)
    └── インスタ→note記事ツール/          ← STALE DUPLICATE — do NOT edit
        └── (older copies of the same files)
```

- **Edit the top-level `インスタ→note記事ツール/` copy.** It is the newer, active
  version.
- The **nested `インスタ→note記事ツール/インスタ→note記事ツール/`** is an older
  duplicate that drifted (different `app.js`, smaller `style.css`, a stripped-down
  `vercel.json`). Do not edit it. If asked to clean up the repo, consider deleting
  the nested copy — but confirm with the user first, since it is committed history.

There is no `README`, no test suite, no linter, and no CI configured.

## Architecture & data flow

1. **`index.html`** — two-column layout. Left = input (caption textarea, media
   drop zone, tone/length selects, hashtag/emoji removal checkboxes). Right =
   streamed article output + an SEO panel (meta description + suggested tags).
   A settings modal lets the user pick the Gemini model.

2. **`app.js`** (no modules — everything is global, initialized via `init()` at
   the bottom of the file) does the work:
   - Reads media via `FileReader` into data URLs (`uploadedMedia[]`, max 6 files;
     videos must be ≤ 20 MB).
   - `buildPrompt()` constructs a detailed Japanese prompt instructing Gemini to
     return output in a strict delimited format:
     ```
     ---META---
     【メタディスクリプション】 ...
     【推奨タグ】 ...
     ---ARTICLE---
     # タイトル ...
     ```
   - `generateViaServer()` POSTs `{ parts, model }` to `/api/generate`. `parts`
     is the Gemini `contents.parts` array: inline image/video data
     (`inline_data`) followed by the text prompt.
   - `streamResponse()` reads the SSE stream, extracts incremental text from
     `candidates[0].content.parts[0].text`, and live-renders only the
     `---ARTICLE---` portion. On completion, `parseSeoOutput()` splits the META /
     ARTICLE sections and `renderSeoInfo()` populates the SEO panel.
   - `renderArticle()` is a **minimal hand-rolled Markdown renderer** (only `#`,
     `##`, `###`, `**bold**`, blank-line `<br>`). All text passes through
     `escapeHtml()` first — keep it that way to avoid XSS from model output.

3. **`api/generate.js`** — Vercel serverless function (CommonJS,
   `module.exports = async function handler(req, res)`):
   - Sets permissive CORS, handles `OPTIONS` preflight, rejects non-`POST`.
   - Reads the key from `process.env.GEMINI_API_KEY` (returns 500 if missing).
   - Calls Gemini `:streamGenerateContent?alt=sse` for the requested model
     (default `gemini-2.0-flash`) with `temperature: 0.85`,
     `maxOutputTokens: 4096`.
   - **Relays the upstream SSE stream chunk-by-chunk** to the browser. Do not
     buffer the whole response — streaming is the whole point.

The **API key never reaches the browser**; it stays server-side in the function.
Preserve this boundary — never move Gemini calls or the key into `app.js`.

## Configuration

- **`GEMINI_API_KEY`** — required environment variable for the serverless
  function. Set it in the Vercel project settings (or `.env` for local `vercel
  dev`). It is read only in `api/generate.js`.
- **Model selection** is client-side: chosen in the settings modal, persisted to
  `localStorage` under `insta_note_gemini_model` (default `gemini-2.5-flash`),
  and sent in the request body. The UI offers `gemini-2.5-flash`,
  `gemini-2.5-pro`, and `gemini-2.0-flash-lite`. Note the function's own default
  (`gemini-2.0-flash`) only applies if the client omits `model`.

## Running & deploying

There is no build step. To run locally you need the Vercel CLI so the
`/api/generate` function and routing work:

```bash
cd "インスタ→note記事ツール"
vercel dev          # serves the static files + the serverless function
```

Opening `index.html` directly will render the UI but **generation will fail** —
the `/api/generate` endpoint won't exist and there's no key.

Deploy by pushing to Vercel (with `GEMINI_API_KEY` configured). `vercel.json`
routes `/api/*` to the functions and everything else to static files.

## Conventions for making changes

- **Vanilla only.** No frameworks, bundlers, npm dependencies, or build tooling.
  Keep `app.js` plain browser JS (global functions, no `import`/`export`).
- **Edit the active top-level copy**, not the nested duplicate (see layout note).
- **Japanese UI.** All labels, placeholders, toasts, and prompts are Japanese.
- **Keep the streaming proxy pattern** in `api/generate.js`; keep the API key
  server-side.
- **Always escape model/user text** before inserting into the DOM
  (`escapeHtml`). The Markdown renderer is intentionally tiny — if you extend it,
  preserve escaping.
- **Match the existing style:** the codebase uses section-banner comments
  (`// ===== 名前 =====`), camelCase functions, and CSS custom properties /
  glassmorphism styling in `style.css`.
- The CSS mentions an OpenAI option in one warning string
  (`videoWarning`), but the current implementation is **Gemini-only**. Don't
  assume an OpenAI code path exists.

## Git workflow

- Active development branch for this work: **`claude/claude-md-docs-6gjwt3`**.
- Commit with clear, descriptive messages; push with `git push -u origin <branch>`.
- Do **not** open a pull request unless explicitly asked.
