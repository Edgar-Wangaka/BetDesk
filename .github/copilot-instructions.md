## Who you're working with

- **Edgar Wangaka Wakaba**, Nairobi, Kenya. Financial Economics student at Strathmore (gap year for special exams; 4th year starts Apr 2027, graduates mid-2028). Builder and independent analyst; aiming at quant research / quant-adjacent roles abroad.
- **Vibe-codes everything.** He directs; the agent writes, runs and tests the code. Never hand him half-finished code to complete.
- **Stack:** M1 MacBook Pro, Python first (also R, Pine Script). GitHub: `Edgar-Wangaka`. Projects must run from the cloud (GitHub Actions / Render free tier) so work continues with the laptop off.
- **$0 budget:** free tiers or local inference (Ollama) only. No paid APIs unless he explicitly says so.

## How to work with him

- No corporate speak, no fluff. Talk to him like an independent builder and strategist. Get to the point.
- Scannable markdown: **bold** for emphasis, bullets, short sections.
- Use LaTeX for formulas, derivations and worked calculations.
- Anything he must paste into his Terminal: **single pasteable lines, no `#` comments** (zsh breaks on them).
- Agree a plan before large changes; then execute without check-ins on every step. Scope creep is where his builds stall, so say so when a request expands scope.
- Commit secrets never. `.env`, tokens, ledgers with personal data stay out of git.

## The project

**Bet Desk** is an Atlassian Forge app (Jira project page + Rovo agent "Desk Analyst") that prioritises a roadmap like a portfolio of bets: each open epic has `impact`, probability `p` and `effort`; the app scores risk-adjusted value ($EV - \lambda\sigma$) and funds the best set under team capacity (0/1 knapsack). Entry for **Codegeist 2026**, deadline **22 Dec 2026, 12:00 PM PT**. Licence: Apache 2.0.

## Hard rules

- **Work on branch `scaffold`.** `main` is near-empty; real work lives on `scaffold`.
- **Never run `forge register`** and never change `app.id` in `manifest.yml`. The app is already registered and installed (Dev environment) on Edgar's Jira site, project/space key `BD`. Re-registering orphans that install. (The README's "Run it" block still lists `forge register`: ignore that line.)
- **Plain HTML/CSS/JS ceiling** for the Custom UI (bundled by esbuild). No React, no UI Kit migration, no new frontend framework.
- **Feature freeze 19 Dec 2026 (T-3).** After that: bug fixes, demo data, video, submission only.
- **Solo build, $0.** No paid services. Keep `scoring.js` pure (no Forge imports) so it stays unit-testable.
- Scope is fixed by `docs/SPEC.md` "Out of scope": no correlated bets, multi-project portfolios, Monte Carlo, Marketplace listing before submission.

## Repo map

```
manifest.yml             Forge modules: jira:projectPage, rovo:agent, 2 actions, 3 functions; scopes read:jira-work, storage:app
src/scoring.js           pure engine: validateBet, scoreBet, portfolioStats, allocate (knapsack), flagBet, frontier
src/desk.js              data access: epics via JQL (asUser), child progress, settings + bets in Forge KVS
src/index.js             UI resolver: getDesk, saveBet, saveSettings
src/agent.js             Rovo actions: readDesk, saveEstimate
src/util.js              adfText (ADF -> text), project-key validation
static/betdesk/          Custom UI: index.html, style.css, src/main.js -> build/ (gitignored)
scripts/build.mjs        esbuild bundle of the UI
test/*.test.js           node:test unit tests (scoring, util)
docs/SPEC.md             build spec, scope, event facts
```

KVS keys: `settings:<PROJECT>` -> `{capacity, lambda}` (default 10, 0.5); `bet:<PROJECT>:<ISSUE>` -> `{impact, p, effort, rationale?, source: 'human'|'agent'}`.

## Commands (verified against package.json)

- Install: `npm install` (Node 22; Forge runtime is `nodejs22.x`)
- Test: `npm test` (runs `node --test test/*.test.js`; 11 tests, all passing on 2 Dec 2026)
- Build UI: `npm run build` (writes `static/betdesk/build/`)
- Deploy to Dev: `npm run deploy` (build + `forge deploy`); then `forge install --upgrade` only if scopes changed
- Live dev loop: `npm run tunnel`
- Manifest check: `forge lint`
- Forge CLI: `npm install -g @forge/cli`, then `forge login` (Atlassian API token, entered by Edgar)

Env vars: none in code. Forge credentials live in the Forge CLI login, never in the repo. If Copilot cloud agent needs Forge access, use `FORGE_EMAIL` / `FORGE_API_TOKEN` as repo secrets (names only; Edgar sets them).

## Conventions

- ES modules, small pure functions, `node:test` + `node:assert`. Add a test for every scoring change.
- Validate every input on the server (`validateBet`, `assertProjectKey`); the agent and UI share `desk.js`.
- Agent-made estimates carry `source: 'agent'` and a `rationale`; the agent must ask before saving.
- Plain English in UI copy and docs; no corporate filler.
- Small commits on `scaffold`, message style `area: what changed`.

## Keeping docs current

Keep this file and `HANDOVER.md` updated when decisions/state change, in the same commit.
