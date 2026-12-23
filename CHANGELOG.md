## v0.41: Dec 22, 2026, the buy level

- Rollout to the other per-stock pages (Dec 22, 2026): the
  price map now also sits on the stock overview page, in a
  "The levels" card between the Z4 Score and What it does,
  and on the pitch deck's recommendation slide, with both
  short recipes under it. Same published levels, same map,
  same crossed-level banners as the Action page, all from one
  shared module (src/dashboard/price_map.py). 294 stock pages
  and 294 decks carry it on the Dec 21, 2026 closes; names
  with neither level get no card and no block. Graphics QA
  requires the map on every stock page and deck whose
  published data carries a buy level. No level, score, call
  or Action page content changed.

- Same-day adjustments (Dec 22, 2026, Jordan's review): the
  level drivers on both the buy and trim cards are dollars
  only now, no percentage parenthetical. A crossed level is
  bannered on the price map, in the level's own color:
  "Above the trim level" when the close has run past the
  trim level, "Below the buy level" when it has fallen to or
  under the buy level, each with the distance in dollars.
  First board: 18 names bannered above their trim level
  (ALL, XOM, CVX among them), none below a buy level.
  Watchdog check G now flags only a raw level at or above
  its own night's close (a recipe impossibility) and counts
  crossings as information, since the pages banner them.

- New card on every Action page: the buy level, the price at
  which the page's own machinery says a holder starts adding,
  the mirror of the trim level. The recipe: the simple target
  divided by 1.25, but never closer than 10% below today's
  price; whichever leg is lower sets the level. Hold / Buy /
  Strong Buy names with a simple target publish a level; Sell
  and Strong Sell names publish none (the call governs). The
  driver names the leg that set it and prints both.
- New price map on the same page: one line with the buy level,
  today's price and the trim level, green on the buy side and
  red on the trim side, with the distances in dollars. Dollar
  amounts only above the line, the words below it, no label on
  the price tick itself; labels split sideways when markers
  crowd. It draws whichever markers exist, and no line when
  neither does.
- src/calc/buy_level.py and migration 024 (buy_snapshots,
  buy_published): frozen nightly after trim_level, published
  state on two-night confirmation, like the trim level.
- First board (Dec 21, 2026 closes): level 291, governed 199,
  nolevel 5, nocall 5. The 10% cap sets 120 of the 291.
  AAPL $307 (target leg), ANET $208 and NVDA $127 (pullback
  leg).
- Graphics QA requires the card's number, the recipe and the
  map on every page whose published data carries a buy level.
  Watchdog check G and playbook entry PB-9 watch the logic of
  both levels, detect and report only. Glossary gained "Buy
  level" (41 terms).
- No score, call, action read, trim level or paper-book rule
  changed.

## v0.40: Dec 17, 2026, Tier 1 watchdog and incident playbook

- Patch, Dec 19, 2026: two pick-quality stats join the Paper
  Trade Results page (display only; Paper methodology v1.0
  unchanged). "Return on the money actually invested" is the
  time-weighted return of the invested sleeve alone (cash
  treated as outside the account, buys and sells counted at
  their execution prices), shown beside SPY and the period's
  average cash weight, so the picks can be judged apart from
  the deployment level the divisor rule creates. "Per
  position" reports the dollar-weighted average return,
  median and win share across every position taken so far,
  open at the current mark and closed at their exit. On the
  Dec 18, 2026 data: invested return +3.24% vs SPY +3.53%
  (headline book +2.60%), average cash weight 19.5%, 16
  positions averaging +3.24% dollar-weighted, median +2.70%,
  15 of 16 ahead. Nine new tests cover the math (58 total,
  all passing); the regenerated book JSON differs from the
  prior one only in the added stats keys.
- Patch, Dec 17, 2026 (audit findings M11, M9, L17): three
  nightly-path robustness fixes; failure behavior only, no
  published number, score, call or page content changes.
  M11: the watchdog's paper-page check matched "Page current
  as of" plus a literal space, but the page renders a newline
  before the date, so check B would have false-flagged PB-2
  every morning; the match now tolerates whitespace. M9: the
  yfinance targets refresh looked up every symbol's close in a
  dict built only from symbols with a row on the latest
  indicator date, so one halted stock (the price gate allows
  up to 2% missing) raised a KeyError and aborted the whole
  nightly before any build or publish; symbols with no close
  are now skipped, counted, and logged, and the refresh
  completes for the rest (verified synthetically: the old code
  raises KeyError on a close-less symbol, the new code
  completes with the skip counted; no live refresh was run).
  L17: the news step was documented as fail-soft but ran
  unwrapped in the nightly, so a step-level exception aborted
  the run before publish; it is now wrapped like the paper
  step, logging the failure plainly and continuing to the
  builders and publish, with no change on the success path
  (verified synthetically: the old chain propagates a news
  exception and runs nothing after it, the new chain logs
  NEWS STEP FAILED, runs all remaining steps including
  publish, and returns 0).
- Patch, Dec 17, 2026 (audit finding H3): graphics QA could
  hold the whole site's publish hostage to the paper page. The
  paper step is fail-soft by design, but QA hard-required the
  "Worst peak-to-trough fall" line, which renders only when
  data/paper_book.json carries a max_drawdown key; the JSON on
  disk predated the drawdown commit, so QA on the local files
  failed and, in the nightly, would have blocked all 2,000
  pages over a paper-page degradation. QA now asks only for
  what the JSON being rendered actually carries: the drawdown
  needle applies only when the JSON has the key (and is still
  enforced exactly when it does), and the methodology needle
  reads its version from the JSON instead of hard-coding v1.0,
  so a future methodology bump cannot recreate the same
  outage. The live JSON was regenerated with the current
  production derivation (audit gate OK; the deep diff against
  the prior file is exactly one added key, max_drawdown, with
  NAV, positions, curve and every other value unchanged, and
  paper_book_state untouched), and both directions were proven
  against the real harness: the old keyless JSON now passes QA
  with the line gracefully omitted, and stripping the line
  while the key is present still fails QA on that needle.
- Patch, Dec 17, 2026: the Paper Trade Results page gains its
  first risk stat, max drawdown, the early risk measure Jordan
  approved the same day (the Sharpe ratio stays parked for the
  book's first year, with a 3-month T-bill series to be added
  then). The derivation now computes, for each of the three
  equity lines (paper book, SPY, QQQ), the largest peak-to-
  trough percentage fall in its daily values over the full
  record to date, with the peak and trough dates, and the page
  shows the three together in the Signal stats section with the
  recipe beside them. Display and stats only: no rule of Paper
  methodology v1.0 changes, and the figures derive from the
  same curve the page already plots. Graphics QA now requires
  the drawdown line on a derived paper page.
- Patch, Dec 17, 2026: the site's root-level pages (dashboard,
  Answers, Glossary, Paper Trade Results) trade their loose
  document-style header stacks for one shared top bar, built by
  the new src/dashboard/nav.py so the nightly regenerates it
  forever. The bar is slim and sticky, bleeds to the full
  viewport width while its content stays aligned to each page's
  column, and carries the Z4 Terminal brand (mark plus wordmark,
  linking home) on the left and the four site links on the
  right, the current page lit with an accent pill. Nothing the
  old headers said is lost: the dashboard's snapshot and
  universe line moves to a slim sub-bar directly under the bar,
  with Jordan's "Do the Buy calls pay?" hook kept beside it as
  the Paper Trade Results pointer, and the paper page keeps its
  methodology version, start date and as-of stamp in its header
  area. Same dark palette and fonts, no new assets, no
  JavaScript; on a phone the links wrap inside the bar and it
  never overflows. The 2,000 per-stock pages keep their existing
  headers in this pass, and the private sandbox page is
  untouched. Full graphics QA passes with the page count
  unchanged, and no QA check needed editing: no check pinned the
  old header text, and every paper-page needle still lands.
- Patch, Dec 17, 2026 (Jordan-reported): MCD's market cap
  showed $0.00B. Root cause was upstream of the dashboard:
  McDonald's tags its diluted share counts in millions in XBRL
  (708.3 for Q3 2026, filed unit "shares"), so the stored count
  was 1e6 too small and close x shares collapsed. New
  repair_share_count_scale in edgar_normalize, the share-count
  sibling of repair_net_income_scale: net income and diluted EPS
  are filed unscaled, so implied shares (NI / EPS) arbitrate; a
  stored count off by almost exactly a power of 1000 is rescaled,
  but only when EPS itself is credible as filed (|EPS| <= 1000:
  HAL/TMO/ICE rows carry EPS facts scaled by 1e6, and there the
  shares are the honest field) and the filer's own series
  corroborates (rescaled count near its verified neighbors, an
  era of at least three rows at the same factor, or a count
  absurd on its face; the corroboration gate is what stops an
  EPS scaled by exactly 1000, the BE 2024 shape, from crushing a
  correct count). 248 stored rows across 60 symbols rescaled, all
  in historical periods except the two live victims: MCD $0.00B
  to $197.62B and TEM $0.01B to $10.58B. The same repair also
  fixes, on the next calc run, the DPS and per-share series that
  read these counts (dividends.py's inline millions patch is now
  a backstop, not the only defense).
- Same patch: the dashboard's latest-shares query had no
  tiebreak when an FY row and a Q4 row share the fiscal-year-end
  date and both carry counts (ACN was the only live case), so a
  table rebuild could silently flip the pick. The query now
  prefers the FY row on a tie, the full-year weighted count from
  the latest filing: ACN $133.71B to $136.41B, a determinism
  change, not a data change. Full-board payload diff for the
  patch: exactly those three names; the other 497 caps are
  byte-identical.

- Tier 1 of the automation program Jordan approved on Dec 17,
  2026: DETECT AND REPORT ONLY. Nothing repairs itself yet;
  every repair in the playbook is marked "Tier 2, not yet
  authorized," and becomes allowed only when Jordan authorizes
  that tier for that entry.
- docs/incident-playbook.md (new): one entry per real incident
  class, PB-1 to PB-8, each with symptoms, the detecting
  watchdog check, likely cause, the bounded repair that would
  be allowed at Tier 2, and the escalation path. The entries
  come from the project's actual history: the Pages visibility
  incident and the paper day 0 QA block (both Dec 16, 2026),
  the coverage gate, the paper audit gate, the board refresh,
  the revenue-bug class of Dec 15, 2026, and the silent
  missing-nightly case.
- src/jobs/watchdog.py (new): a read-only morning checker. It
  verifies the nightly ran and succeeded on the latest trading
  day, the public site and paper page carry that date, the
  paper book is launched and current, the Live Board payload
  is from this morning, and git state (recorded, never a
  failure). It also runs the fundamentals tripwire: each
  name's latest-FY stored revenue against the sum of its own
  four stored quarters, flagging gaps over 2%. First run
  coverage: 486 of 494 symbols with an FY revenue row; 5
  flagged (FERG, HON, LHX, NI, WAT on their latest fiscal
  years), all now PB-7 questions for the lane, none
  auto-fixed. The tripwire's blind spot is documented in the
  playbook: an error the annual row and the stored quarters
  share (the HAS FY2022/23 shape) is internally consistent
  and invisible to it.
- The watchdog appends its entry to
  data/logs/watchdog-<date>.log and makes one local commit of
  that log file only, so the operations record lives with the
  project in the private repo. It never pushes, never edits
  code or data, and never re-runs anything. Exit 0 is silent;
  exit 1 reports each flag with its evidence line and playbook
  ID. Cron terminal-watchdog runs it weekdays at about 07:15
  PT, goal-owned, reporting to The Market Lane chat only on
  flags.

## v0.39: Dec 16, 2026, Paper Trade Results

- A new public page, Paper Trade Results, gives the Terminal a
  verifiable track record: a paper $100,000 book that
  mechanically follows the published screen (Call Buy or Strong
  Buy AND action read Accumulate), enters and exits only by
  rules printed on the page, and shows its full ledger and
  equity curve against SPY (headline) and QQQ (secondary).
  Jordan's concept; the spec was frozen as Paper methodology
  v1.0 on Dec 16, 2026, with all five decision points resolved
  by him the same day.
- The rules: executions at the next trading day's adjusted open
  (the stored raw open times that day's adjustment factor,
  adj_close / close, because the raw open is unadjusted and
  mixing the two series fabricates gains and losses across
  splits and dividends); sizing at the book's NAV divided by
  max(20, that night's screen size), with no capacity cap and
  cash-blocked names named on the page as waiting; exits on the
  first of trim level reached, Call below Buy, or read turned
  Trim; a 5-trading-day re-entry cooldown; a modeled cost of
  0.1% per side; no annualized figures until the book is a
  year old.
- The book is derived, never accumulated: src/calc/paper_book.py
  replays the published-state history from the snapshot tables
  through the production published_series functions and
  re-walks the entire book every night. The only stored fact
  is the launch start date (paper_book_state, migration 023),
  written once by the first production run and never moved.
  An audit gate runs first: the replay's latest values must
  equal verdict_published, action_published and
  trim_published, or the step fails and the page keeps its
  last good date. The step runs in the nightly after
  trim_level and is fail-soft, like the publish step.
- The book is forward-only from launch. Snapshot history
  begins Dec 4, 2026 (verdicts) and Dec 11, 2026 (action reads
  and trim levels), so no honest backfill exists and the page
  does not pretend otherwise. Its version log opens by
  recording that the book launched under model v0.38, froth
  cap included. The dashboard header now links to the page,
  graphics QA checks it, and the publish step ships it.
- Patch, Dec 17, 2026 (display only, no methodology change):
  the day 0 equity curve now renders as a chart from the
  first night. A single point used to emit the curve section
  with no SVG, which failed graphics QA on the Dec 16 launch
  run and blocked that night's publish; the builder now draws
  the honest day 0 picture, all three series as rings on the
  one $100,000 starting point on a minimal axis, captioned in
  plain words. Multi-point curves render exactly as before.


## v0.38 — Dec 15, 2026 — the froth cap

- The Z4 Score gains a froth cap: when a stock's latest close
  sits more than 50% above its 200-day average, its Persistence
  and Steadiness pillar scores are capped at 50 before the
  weighted blend. The mechanism it answers: a smooth parabolic
  run scores as "steady" (return per unit of volatility,
  shallow drawdown, positive months all max out on the way up)
  and a long one as "persistent", so extreme extension was
  masquerading as quality in the two price pillars. Business
  and Agreement are untouched; no weights, bands, or verdict
  rules change. Measured before shipping on the Dec 15 board:
  exactly one name is over the trigger (MRNA, +88.9% above its
  200-day), moving Z4 37.7 to 21.9 and its raw call Sell to
  Strong Sell; its published call stays Sell under the
  two-night confirmation rule, and nothing else on the board
  moves. First live run is the Dec 16 nightly. Approved by
  Jordan Dec 15, 2026, after the point-in-time COIN/HOOD
  top test exposed the pattern.


## v0.37.1 — Dec 14, 2026 — the dashboard gets its name

- The header now reads **Z4 Terminal**, Jordan's name for the
  project (his nod to the Bloomberg Terminal), with the Z4 500
  descriptor kept as the subtitle. Page title and og:title follow.


## v0.37 — Dec 14, 2026 — market cap on the dashboard

- The main dashboard gains a Mkt cap column immediately right of
  Close, sortable like every other column: latest close times the
  diluted weighted-average shares from the company's latest SEC
  filing (fundamentals_periods), shown as $T/$B. 491 of the 500
  stocks carry it; the rest (foreign filers whose filings carry no
  share count in our pull, TSM among them, plus names with no
  fundamentals yet) show the standard blank rather than an outside
  estimate. It is a size fact, not a signal: no score, call, or
  action read uses it. Requested by Jordan during the Dec 14
  basket review.


## v0.34.1 — Dec 11, 2026: the action read reaches the dashboard

- The main dashboard gains an Action column immediately
  right of the Call: ACCUMULATE (green), HOLD (amber),
  TRIM (red) chips from action_published, sortable
  (Accumulate > Hold > Trim). Names whose call governs
  show a muted 'call governs'; the one no-map name shows
  'no map'. The two layers now sit side by side at board
  scale, so the board can be scanned by what needs
  attention: 47 Accumulates and 8 Trims tonight.


## v0.34.2 — Dec 11, 2026 — anchor factor guard

The mid-cycle anchor's normalization factor (ten-year
median net margin / latest net margin) is now bounded:
outside 0.25x to 4x the variant no longer headlines. The
trailing anchor leads and the block says why the
normalized figure was withheld, with the factor printed.
Found by the Dec 11 impact scans: near-zero current
margins made the factor explode (HPE 29x, anchor $1,820
on a $42 stock; ANET's factor ~195,600x, anchor
$8,533,952). 28 of 140 mid-cycle decks change headline
(HPE $62, WDC $328, ANET $44 now lead); 112 keep their
mid-cycle headline (MU factor 0.38x, NVDA 0.60x,
unaffected). Same guard on the Action pages via the
shared anchor_block. Glossary's Z4 Anchor entry states
the band.

## v0.35 — Dec 12, 2026 — the trim level

New card on every Action page: the trim level, the
price at which the page's own machinery says a holder
starts trimming into strength. Built from our two own
legs (the simple target and the Z4 Anchor's headline
value) and nothing else. A leg counts only inside the
street's bear-to-bull range extended 20% on each side
(the map is a fence, not an input). Hold / Buy / Strong
Buy names publish the HIGHER eligible leg; Sell /
Strong Sell names publish no level (the call governs,
the action read's doctrine extended); no call yet, no
map, or no eligible leg also publishes none, with the
reason printed. Every leg, its value, and its fence
verdict prints in the driver beside the level.

Design history (Dec 11-12): Jordan's reference numbers
(NVDA ~$215, MU ~$1,200, TSLA ~$450) reverse-engineered
the rule; prototype v1's hard fence ate the anchor on
298 of 445 names and left 142 Sell-side levels above
price, so Jordan softened the fence 20% and governed
the Sell side. First board: level 281, governed 204,
nolevel 10, nocall 5. Sample: MU $1,248 (anchor leg),
NVDA $219 (simple leg), WDC $489, TSM $690, LLY $1,963
(blank under the hard fence). The calc's anchor
replication was verified against all 445 built decks:
zero mismatches.

Frozen nightly into trim_snapshots (migration 022,
src/calc/trim_level.py, runs after action_read);
published state follows two-night confirmation;
trim levels join the forward test's record. Glossary
gained "Trim level" (40 terms). QA now requires the
card on all 500 action pages.

## v0.36 — Dec 12, 2026 — the mobile fix package

Dashboard on phones (<=760px) now shows the columns the
product exists for: ticker, company, close, 1-day %,
Z4 Score, Value, Call, Action. Call and Action were in
the hidden tier until today, along with Value; RSI,
trend, and dividend yield moved to desktop-only. The
ticker column is sticky on horizontal scroll, search
and filter inputs are 16px (no more iOS focus zoom),
and buttons/headers got larger tap targets.

Document pages gained their first responsive rules: a
mobile block in the shared CSS (tighter frame, larger
small-print), tighter slide/card padding on decks and
Action pages, and the deck verdict word scales with
clamp() instead of sitting at 56px on a 360px screen.

Tables: the overview pages' analyst ratings table (7
columns) sat outside a scroll wrapper on all 500 pages;
it is wrapped now, as is the numbers table. Graphics QA
gained a permanent rule: any table with 4+ columns in
its first row must sit in a scroll wrapper, on every
page type. (The audit that prompted this also flagged
the decks' peer table; that one was already wrapped.
The unwrapped wide table was the ratings table.)

Chart labels: cone endpoint labels 13.5 -> 15 (with
wider de-collision spacing), cone grid and axis labels
11 -> 13, hero chart axis/legend 11/11.5 -> 12.5/13,
football field axis/row labels 11/11.5 -> 12.5/13.
A partial fix by design: SVG text still scales with the
canvas, so phone labels land near 6px instead of 4px;
a phone-native cone rendering remains a separate job.
