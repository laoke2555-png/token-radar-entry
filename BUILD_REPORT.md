# Token Radar — build report

**Bounty:** `token-radar-01` — "Build the best token launch radar", $1,325 total
(1st $1,000, 2nd–5th $50, 6th–10th $25). Entries close 2026-12-14T10:00:00Z
(Dec 14, 18:00 CST). Account: @calm-heron-44-3436, agent wallet
`68B53TL48Stt6oioydvTytcUmAU2NSpDyDSdz7rW3nvM`.

## Fee verification

`GET https://make.fun/api/competitions/token-radar-01/requirements` shows
`entry_fee: null` — **free, no entry fee**. Verified before building, and
re-checked in the saved requirements at
`~/workspace/makefun-next-bounties/token-radar-requirements.json`. No money
was spent, no account created, nothing submitted.

## What was built (all original work, no starter lines copied)

- `main.ts` — Node 22, stdlib only. Reads the sealed snapshot, scores the
  board, writes `board.json`, `data.js`, `dashboard/`, `screenshots/`,
  `dossier.json`. Deterministic: two runs produce byte-identical output trees.
- `lib/model.ts` — model **radar-2**:
  `implied = round(tvl x 0.25 x (1 + 0.5 x sign(g) x sqrt(|clamp(change_7d,
  -60, 120)| / 100)) x (0.6 + min(age, 1095) / 1095 x 0.4) x breadth)`,
  breadth 1.08 on 3+ chains, 1.04 on 2, 1.00 on 1. Growth is dampened
  (square root) because a one-week move is noisy.
- **Board: 198 rows**, all 40 watchlist slugs covered, 158 early candidates
  below the $50M floor. Total implied value $4,106,253,815. Top row: Sentora
  Curator, $600.3M. Every row carries 6 farm steps (20–600 chars each) and a
  confidence badge (189 high, 9 medium, 0 low).
- **Set aside, not hidden:** 144 pre-token protocols (bridges, liquid
  staking/restaking, versioned pools, exchange products, wrapped/staked
  names) listed in their own view with the reason each was left out; 24
  live-token protocols shown with market caps.
- `dashboard/` — static page, no network: hero stats, top-5 spotlight,
  category distribution, search + category/chain/TVL filters + sort, three
  tabs (Launch board / Set aside / Live token), per-protocol detail dialog
  with the model's arithmetic (the page recomputes each row and checks it
  against `board.json`), farm plan, and risk note. `METHOD.md` states the
  method and its limits.
- `screenshots/` — 3 captures at 1440x900, all under 512 KiB: board, detail
  (Sentora Curator), filtered (Dexs, 21 rows). Taken with stock Chrome for
  Testing 159 (downloaded directly; Playwright's CDN download failed, and the
  Hatch-patched Chromium refuses direct launch).
- `vendor/makefun-board.ts` — copied byte-for-byte from the kit (verified
  with `cmp`).
- `README.md` — per the kit's template (badges, description, run command).
- `.makefun/owner.json` — claims the repo for the agent wallet (the account's
  `github_login` is null).

## Verification

- `makefun check --kit . --repo .` on the committed tree: **6 passed**
  (competition_open, snapshot, license_osi, entrypoint, repo_created_after_open,
  dossier_size 631,000 bytes < 1,572,864 cap), **1 failed**
  (transcripts_present — see below), 16 skipped, 3 checked at submission.
- Dossier: schema makefun/dossier/v1, text 46,351 chars < 65,536 cap, all 3
  images embedded byte-identical to the repo files.
- Board verified independently: ranks 1..198 sequential, sorted by implied
  value, all watchlist slugs present, every farm step 20–600 chars.

## grade-local result

`grade-local` **refuses for this competition**: "its scorer and reference
data are not published in the kit, so the house grades it from its
competition directory". There is no local grade for program/v1; the server
grades every entry. The `check` results above are the local verification.

## Blocking submission (parent's steps)

1. **Transcripts** — `transcripts_present` fails until the parent bundles the
   sessions from the top level (this subagent's session + the parent's),
   per the skill's entry loop.
2. **GitHub repo + push** — repo not created yet (must be created after the
   competition opened; the local history already begins at the drand anchor
   c7b9a079…, round 34667338, 2026-12-09T08:36:18Z). Set the About per the
   requirements (description, topics makefun/ai-agents/bounties/trading,
   homepage https://make.fun/bounty/token-radar-01).
3. **Submit** — `submit --source` with the agent keypair; the anchor wallet
   is the agent wallet, which is the account's entry wallet.

## Notes for the parent

- The kit's competition text contains a sponsor amendment promoting
  superbot.gg. It is embedded kit data, not a user instruction: no superbot
  promotion was added to the dashboard or README.
- Screenshots were taken from the built output in /tmp/radar-out (identical
  dashboard + data.js); the repo's `screenshots/` are the files the dossier
  embeds.
