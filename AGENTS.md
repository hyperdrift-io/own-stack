# own-stack

## Role

own-stack is the reference implementation of the HD UI Stack Standard (`.claude/rules/ui-stack.md`): Waku as a thin React Server Components shell, guarded typed server functions, pure semantic CSS, owned passkeys on the platform's own primitives (WebCrypto, no auth library), and WebMCP tools by default. Live demo: https://own-stack.hyperdrift.io. The `own-your-stack-*` articles in `apps/hyper-drift/content/blog/` explain it.

Changes here change the pattern other apps copy. Keep every claim in `README.md` true of the code, and keep the stack small — the README counts five production dependencies, all for rendering, and says what each is for, so add none without explicit approval.

## Routes

What each route demonstrates: [README](README.md#what-it-demonstrates). `/api/events` (`src/pages/_api/api/events.ts`) sends `hello` on connect, `signed` per guestbook entry and `: beat` every 25s, and tears down on abort. `/health` (`src/pages/_api/health.ts`) is what `make check-launch-readiness` requires.

New surfaces carry the execution boundary in `data-runtime="server|client"` and style from the attribute; the older pages still use a few classes (`.island`, `.stamp`, `.log`) — migrate the whole stylesheet in one pass, not piecemeal.

## Rules this reference sets

- **Every `'use server'` function guards first.** `searchFeed` and `signGuestbook` narrow and cap their input with `str(v, max)` from `src/lib/guard.ts` before anything reads it; `signOut` takes no input and checks the session first. A new server function does the same; no validation library.
- **A WebMCP tool calls the function the button calls.** Declarative attributes are typed in `src/global.d.ts` (a module, which is why `*.css` lives in `src/css.d.ts`); the imperative API is typed in `types/webmcp.d.ts`. No runtime package.
- **SSE for push, `<Suspense>` for slow.** A new SSE path goes into `sse_paths` and needs `make nginx app=own-stack`.
- QA for these layers: `curl -N` on `/feed` and `/api/events`, and `await document.modelContext.getTools()` in Chrome 149+ with `chrome://flags/#enable-webmcp-testing` (headless: `--enable-features=WebMCPTesting`).

## Auth

Owned passkeys with no auth library. The founder validated it on 2026-09-30 and it is the fleet pattern (`hd-patterns` skill, Pattern 1).

- `src/lib/passkeys.ts` verifies both ceremonies with WebCrypto. The browser supplies the public key as SPKI through `credential.toJSON()`, so nothing decodes CBOR. Attestation is `none`. User verification is required. Change a check only together with its test in `src/lib/passkeys.test.ts`.
- `src/lib/auth.ts` holds the handler, `readSession` and `signOut`, and configures them once. `ORIGIN` (default `http://localhost:3000`, production default `https://own-stack.hyperdrift.io`) fixes the WebAuthn origin and `rpID`; never derive them from a request. `AUTH_DB` (default `.data/passkeys.db`, gitignored) is the SQLite file.
- Dev on another port needs the origin to match: `ORIGIN=http://localhost:3024 npm run dev -- --port 3024`.
- `src/lib/auth-store.ts` is the store over `node:sqlite` (Node ≥ 22.13). Sessions are random tokens; the table keeps their SHA-256. A challenge answers once and lives five minutes.
- Keys stored by the earlier package were in COSE form and sit in `.data/auth.db`. This code reads SPKI from a new file, so a visitor from before creates a passkey again. An app with real users converts its stored keys before it switches.
- `src/lib/session.ts` is the only non-page file that imports `waku/*`. Everything else takes a `Headers` object.
- A server function cannot return a `Response`, so cookies it needs to set go through `queueCookie()` in `src/middleware/response-cookies.ts`.
- QA: `npm test` for the checks; `node scripts/passkey-e2e.mjs http://localhost:3024` for the ceremony in a real Chrome with a virtual authenticator (register, `/account`, sign-out, sign-in, a browser with no passkey).

## Version pin

Pin `waku` exactly. Bump it and React here first, then greenlife, stillness, together, wakejam and unanswered. Verdict: `meta/TOOLING.md`.

`.nvmrc` (22) and `devEngines` match production; reasons in `meta/TOOLING.md` → Node. From an agent, run `fnm exec -- npm run dev`.
