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
