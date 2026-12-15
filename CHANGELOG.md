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
