# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project Overview

**Gemini Pro Chat** is a minimal web UI for Google's Gemini Pro model. It is a
server-rendered [Astro](https://astro.build) application using [SolidJS](https://www.solidjs.com)
for interactive components and [UnoCSS](https://unocss.dev) for styling. The
backend talks to Gemini via the `@fuyun/generative-ai` SDK and streams responses
back to the browser.

> Note: `package.json` still carries the name `chatgpt-api-demo` and several
> files (env var names, comments) reference OpenAI. This project was forked from
> a ChatGPT UI; the actual provider is **Google Gemini**. When in doubt, the
> Gemini-named values are authoritative.

## Tech Stack

- **Framework:** Astro 2.x (`output: 'server'`)
- **UI runtime:** SolidJS (via `@astrojs/solid-js`)
- **Styling:** UnoCSS (`unocss.config.ts`) + plain CSS (`src/message.css`, `src/slider.css`)
- **LLM SDK:** `@fuyun/generative-ai` (a fork of Google's generative AI SDK that supports a custom base URL)
- **Markdown/Math/Highlighting:** `markdown-it`, `markdown-it-katex`, `markdown-it-highlightjs`, `katex`, `highlight.js`
- **PWA:** `@vite-pwa/astro`
- **Package manager:** **pnpm** (`pnpm@7.28.0`). A `package-lock.json` also exists, but pnpm is the canonical tool (CI, Docker, and Netlify all use pnpm).

## Commands

```bash
pnpm install          # install dependencies
pnpm dev              # start dev server (astro dev)
pnpm build            # production build (node standalone adapter)
pnpm build:vercel     # build for Vercel edge   (OUTPUT=vercel)
pnpm build:netlify    # build for Netlify edge  (OUTPUT=netlify)
pnpm preview          # preview a production build
pnpm lint             # eslint over .js,.jsx,.ts,.tsx,.astro
pnpm lint:fix         # eslint with --fix
```

There is **no test suite**. CI runs lint only (`.github/workflows/lint.yml`).
Always run `pnpm lint` before committing.

## Environment Variables

Copy `.env.example` to `.env` for local development. Variables prefixed with
`PUBLIC_` are exposed to client code (and are read in the browser); the rest are
server-only.

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | **Required.** Google Gemini API key. |
| `API_BASE_URL` | Optional custom base URL for the Gemini API (default `https://generativelanguage.googleapis.com`). |
| `HEAD_SCRIPTS` | Optional scripts injected before `</head>` (analytics, etc.). |
| `PUBLIC_SECRET_KEY` | Shared secret used to generate/verify request signatures. |
| `SITE_PASSWORD` | Optional site password(s). Comma-separated for multiple. If unset, the site is public. |
| `PUBLIC_MAX_HISTORY_MESSAGES` | Max number of historical messages sent for context (default `99`). |
| `HTTPS_PROXY` | Optional proxy for outbound Gemini API calls (used in Docker). |

## Architecture

### Request flow

1. **`src/pages/index.astro`** renders the page (`Header`, `Generator`, `Footer`)
   and runs an inline script that POSTs to `/api/auth` to check the stored
   password; on failure it redirects to `/password`.
2. **`src/components/Generator.tsx`** is the core client component. It owns the
   chat state, persists `messageList` to `localStorage`, builds the request, and
   streams the response. Note the internal model: the UI stores messages with
   `role: 'assistant' | 'user'` and a `content` string, but the API expects
   Gemini's shape (`role: 'model' | 'user'`, `parts: [{ text }]`). Generator
   converts between these.
3. **`src/pages/api/generate.ts`** is the streaming endpoint. It validates the
   message history, checks `SITE_PASSWORD`, verifies the signature (only in
   `PROD`), then delegates to `startChatAndSendMessageStream`.
4. **`src/utils/openAI.ts`** wraps `@fuyun/generative-ai`. It instantiates the
   client (optionally with `API_BASE_URL`), starts a `gemini-pro` chat with the
   provided history, and returns a `ReadableStream` of decoded text chunks.
5. **`src/pages/api/auth.ts`** validates the password against `SITE_PASSWORD`.

### Auth / signatures (`src/utils/auth.ts`)

- `generateSignature` builds `SHA-256(`${timestamp}:${lastMessage}:${PUBLIC_SECRET_KEY}`)`.
  It uses `crypto.subtle` when available, falling back to `js-sha256`.
- The client (Generator) generates a signature for each request; the server
  verifies it via `verifySignature` **only when `import.meta.env.PROD`** is true,
  so signature checks are skipped in dev.
- The optional timestamp-expiry check in `verifySignature` is currently commented out.

### Conversation constraints

Gemini requires strictly alternating user/model turns ending on a user turn.
`Generator.tsx#convertReqMsgList` collapses consecutive same-role messages to
satisfy this. Keep this in mind when touching message-list logic.

## Key Files & Directories

```
src/
  pages/
    index.astro          # main page + client auth check
    password.astro       # password entry page
    api/generate.ts      # streaming chat endpoint (gemini-pro)
    api/auth.ts          # password validation endpoint
  components/
    Generator.tsx        # main chat UI + state (SolidJS)
    MessageItem.tsx      # renders a single message (markdown/katex/highlight)
    ErrorMessageItem.tsx
    SystemRoleSettings.tsx
    Slider.tsx / SettingsSlider.tsx
    Header.astro / Footer.astro / Logo.astro / Themetoggle.astro
    icons/               # SolidJS icon components
  utils/
    openAI.ts            # Gemini SDK wrapper (misnamed; not OpenAI)
    auth.ts              # signature generation/verification
  layouts/Layout.astro
  types.ts               # ChatMessage / ChatPart / ErrorMessage
  message.css, slider.css
plugins/disableBlocks.ts # Vite plugin that strips #vercel-disable-blocks regions for edge builds
hack/                    # Docker entrypoint + runtime env-var injection
astro.config.mjs         # adapter selection (node/vercel/netlify) + PWA config
unocss.config.ts
```

## Deployment

The adapter is chosen at build time by the `OUTPUT` env var (`astro.config.mjs`):

- **Default / Docker:** `@astrojs/node` standalone.
- **Vercel:** `OUTPUT=vercel` → `@astrojs/vercel/edge` (`vercel.json`).
- **Netlify:** `OUTPUT=netlify` → `@astrojs/netlify/edge-functions` (`netlify.toml`).

For Vercel/Netlify edge builds, the `disableBlocks` Vite plugin strips any code
between `#vercel-disable-blocks` and `#vercel-end` markers in `generate.ts`
(used to remove Node-only code such as proxy agents that edge runtimes reject).

### Docker

`Dockerfile` builds the node standalone output. At container start,
`hack/docker-entrypoint.sh` runs `hack/docker-env-replace.sh`, which **sed-replaces
`({}).VAR_NAME` placeholders** in the built `dist/**/*.mjs` files with real
environment-variable values. This is how runtime env vars are injected into an
already-built image. `docker-compose.yml` exposes port 3000.

## Conventions

- **Path alias:** `@/*` → `src/*` (see `tsconfig.json`).
- **Linting:** `@evan-yang` config + `eslint-plugin-astro`. `no-console` is an
  error except `console.error` (allowed). Prefer `console.error` for logging.
- **Styling:** Prefer UnoCSS utility classes; component-specific styling lives in
  the `.css` files.
- **Solid components** are written as default-exported functions; `.astro` files
  are static/server components.
- Keep the Gemini message shape (`role: 'model' | 'user'`, `parts`) intact at the
  API boundary; the `assistant` ↔ `model` mapping happens in `Generator.tsx`.

## Gotchas

- Despite OpenAI-flavored names (`openAI.ts`, `OPENAI_API_MODEL`,
  `chatgpt-api-demo`), this is a **Gemini** app. The model is hardcoded to
  `gemini-pro` in `src/utils/openAI.ts`.
- Signature verification is bypassed in development (`import.meta.env.PROD`
  guard), so requests work locally without a matching `PUBLIC_SECRET_KEY`.
- `maxOutputTokens` is hardcoded to `8000` in `openAI.ts`.
- Chat history is stored in the browser's `localStorage` (`messageList`), not on
  the server.
```
