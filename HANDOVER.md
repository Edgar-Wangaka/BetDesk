# Bet Desk: handover (state as of 2 Dec 2026)

Read `.github/copilot-instructions.md` first. Work on branch **`scaffold`**.

## Where it stands

- **Done (on `scaffold`):** scoring engine (EV, $\sigma = \text{impact}\sqrt{p(1-p)}$, risk-adjusted value, knapsack allocation, portfolio stats, flags, efficient frontier); Jira project page with editable impact / p / effort and capacity / $\lambda$ settings in Forge KVS; Rovo agent **Desk Analyst** with `read-desk` and `save-estimate` actions; frontier SVG card.
- **Tests:** `npm test` -> 11/11 pass; `npm run build` succeeds (2 Dec 2026).
- **Forge:** app registered and installed on Edgar's Jira site, **Dev environment**, project key `BD`. Whether the latest `scaffold` (agent + frontier) has been deployed is **not confirmed**: redeploy and check.
- **Not done:** live-site verification of the agent, demo data, screenshots, demo video, Devpost submission, `rovo:mcp` bonus module, Sentry (SPEC lists it; Forge needs an egress permission for it, so it is optional).
- `main` is near-empty. A leftover branch `scaffold-improvements` was already merged into `scaffold`.

## Ranked TODOs to submit by 22 Dec 2026 (12:00 PM PT = 23:00 Nairobi)

1. **Deploy and verify on the live site.** `npm run build && forge lint && forge deploy`, then in Jira project BD: Apps -> Bet Desk loads, estimates save, allocation updates; Rovo chat -> Desk Analyst can call `read-desk` and `save-estimate`. Fix whatever breaks (scopes, action inputs). Never `forge register`.
2. **Seed a demo project.** 8 to 12 realistic epics in BD with descriptions and child issues (some done), half estimated by hand, half left for the agent. Capacity tight enough that the knapsack drops a high-score bet.
3. **Make the repo judge-ready.** Merge `scaffold` into `main` (or make `scaffold` the default branch) so the public repo shows the real code. Fix the README "Run it" block (drop `forge register`, explain that judges install via the install link). Add 2 or 3 screenshots to `docs/`.
4. **Judge access.** In the Forge developer console, enable distribution / sharing and generate an install link; deploy to the environment that link uses (`forge deploy -e production` if needed). Same app id; this is not re-registering.
5. **Verify Devpost rules** on the Codegeist 2026 page (SPEC flags these as unverified): judging criteria, video length limit, track choice (likely *Software teams*), repo and licence requirements, bonus eligibility (**Best Rovo Agent**).
6. **Demo video** (keep under 3 min unless Devpost allows more; voice-over, public YouTube): problem (roadmaps are capital allocation) -> project page with funded set -> change $\lambda$ / capacity, set changes -> frontier -> Desk Analyst estimates unestimated epics, asks, saves -> agent challenges a flagged estimate. Record on the seeded BD project.
7. **Devpost submission:** title, tagline, description (problem, model, how built with Forge + Rovo, challenges, what's next), repo URL, video URL, install link, screenshots, track and bonus selection. Submit by **21 Dec**, not on deadline day.
8. **Optional, before freeze (19 Dec) only:** `rovo:mcp` module exposing `read-desk` for the Best MCP App bonus. Calibration loop (Brier scores) stays after submission.

## Pitfalls

- `forge register` or editing `app.id` breaks the existing install. Don't.
- Adding manifest scopes forces `forge install --upgrade` on the site; Edgar approves that consent screen himself.
- `static/betdesk/build/` is gitignored; `forge deploy` without `npm run build` ships a stale or missing UI. Use `npm run deploy`.
- Epic search uses `/rest/api/3/search/jql` with `maxResults=100`; child progress caps at 200.
- Default branch `main` is near-empty: Copilot cloud agent and judges see `main` unless told otherwise.
- Forge `asUser()` calls fail in a tunnel without a signed-in Jira user; test on the site.

## Ready-to-paste Copilot agent prompts

1. `On branch scaffold of this Forge app, run npm test, npm run build and forge lint, fix any errors without changing app.id or running forge register, and summarise what you changed.`
2. `Write scripts/seed-demo.md: a step-by-step list of 10 realistic epics (summary, description, 2-4 child issues each, which children are done, and impact/p/effort for half of them) for a demo of Bet Desk in Jira project BD, chosen so that capacity 10 forces the knapsack to skip one high-score bet.`
3. `Rewrite the README "Run it" section for Codegeist judges: remove forge register, add how to install from the shared install link, how to open Apps -> Bet Desk and the Desk Analyst agent, and keep the model table. Do not touch code.`
4. `Add a rovo:mcp module to manifest.yml that exposes the existing read-desk action as an MCP tool, following current Forge docs; run forge lint; do not change app.id or existing module keys.`
5. `Draft docs/DEVPOST.md: tagline (under 200 chars), inspiration, what it does, how we built it (Forge, Rovo agent, knapsack, KVS), challenges, accomplishments, what we learned, what's next, plus a 2:45 demo video script with timestamps based on this repo's actual features.`
