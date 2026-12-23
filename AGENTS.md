# EOS ABX Gate: brief for AI agents

A tap-through page for residents before they start antibiotics in a baby ≥35 weeks with suspected early-onset
sepsis at KCMH. Its definitions are a draft the NICU team has not agreed. `docs/SRS.md` is the spec and holds Pp's
decisions; `docs/TDD.md` explains the code; `docs/CODE_REVIEW.md` lists known issues.

## Guardrails

- **This repo is public, and merging into `main` deploys** (Cloudflare Workers Builds). Open a PR; only Pp says
  merge. A pushed branch may get a preview build. Never run `wrangler deploy` yourself.
- **A clinical threshold, definition or recommendation changes only with Pp's yes.** Change `docs/SRS.md` first,
  then the code and its tests. Never adjust a number to make a test pass.
- **The page stores and sends nothing.** No login, analytics, cookies or `localStorage`, and no network call
  except its own font files. `connect-src 'none'` in `public/_headers` stays.
- **No field that invites patient identifiers**, and no real case in tests, screenshots or issues.
- `tests/fixtures/kaiser-site-2024.json` is the reference for the Kaiser model. Do not edit it to match the code.

## Layout

| Folder | Holds |
|---|---|
| `src/data/` | constants, Kaiser coefficients, questions, Thai and note text |
| `src/logic/` | the clinical rules, as pure functions; the only place a clinical number is compared |
| `src/flow/` | question order, answers in memory; one antibiotic-class rule still sits here (N8 in `docs/CODE_REVIEW.md`) |
| `src/ui/` | drawing and taps; no clinical decision |

## Checks that make a change done

1. `npm ci`, then `npm test` and `npm run build`.
2. `npm run test:e2e`: Playwright journeys. Run `npx playwright install chromium` once first.
3. Before a merge: `npm run test:full`, which adds the bundle-size and load-time tests. CI runs steps 1 and 2 only.
