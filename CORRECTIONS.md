# Corrections log

## 2026-10-08: Proton VPN source-series annotation

Affected observations: Proton VPN Plus 24-month records immediately before
and after `2026-09-09T06:39:14Z`. Standard pricing
`https://protonvpn.com/pricing` ($83.76 upfront) was replaced by
`https://protonvpn.com/l/special-partner-offer` ($71.76 upfront).
The interpretation is corrected: this is a source switch, not an observed
same-source price cut. Values and URLs are retained. Monthly analysis starts
a separate series and excludes the difference from price-change statistics.
Evidence: operational snapshots `20260909T045337Z.json` and
`20260909T063956Z.json`; see `data/price-history/source-changes.json`.
Included in `price-history-2026-09-v1`. No earlier snapshot was rewritten.

Corrections will record the date, affected observation ID, old value, corrected
value, reason, evidence, and release containing the correction. Earlier tagged
releases and checksums remain unchanged.


## 2026-10-09: USD scope and Amnezia two-year parser correction

`price-history-2026-09-v2` supersedes v1 for current reporting. USD is the only
active research currency. EUR and GBP test observations are excluded, without
conversion. The earlier v1 release and `feeds/price-tracking/` snapshots remain
archived, with their original hashes, for citations and reproducibility. New
sanitized snapshots are published in `feeds/price-tracking-usd/`; the monthly
index lists the active USD revisions.

The Amnezia parser previously recognized only six-month and annual offers.
The original archived pricing capture at `2026-09-02T04:45:06Z` already displayed
“2 Years $80.00”, alongside “6 Months $30.00” and “1 Year $50.00”. The previous
September 1 capture listed only $28 / six months and $48 / one year. USD snapshots
recover the missed $80 / 24-month row only where the original successful pricing
capture contains it. `captured_at` stays at the original capture time;
`extraction_corrected_at=2026-10-09` and
`extraction_correction=amnezia_24_month_parser_omission` identify the later repair.
Raw HTML stays private; each public row carries the original evidence SHA-256.
No prices are backdated into captures that do not show this offer.

September coverage changes from 124 to 114 month-end plans, and from 88 to 78
comparable USD plans: 73 unchanged, four higher and one lower. The newly recovered
Amnezia plan is excluded from opening-to-closing comparisons because it was not
present at the month's opening. All 29 providers remain visible in coverage;
AirVPN, AzireVPN and Mullvad have no extracted USD offers in this release.

The new plan and the shorter-plan increases were first observed in the same
capture. This timing does not establish why Amnezia raised those prices.

## 2026-10-09: Restore genuine native EUR offers

`price-history-2026-09-v3` supersedes v2 for current reporting. AirVPN,
AzireVPN and Mullvad's EUR offers are genuine provider pricing, not test-market
observations. The earlier scope description grouped these with test data
incorrectly. This revision restores their 11 native EUR plans, without currency
conversion, while excluding other non-USD test-market records. USD findings are
unchanged: 114 month-end plans and 78 comparable offers (73 unchanged, four
higher, one lower). Ten EUR offers are comparable and unchanged; AirVPN's
three-day offer has no integral monthly equivalent.

New daily observations use `feeds/price-tracking-native/`, which accepts USD
plus EUR only for these three providers. USD-only feed and v1/v2 releases keep
their original hashes. Each record retains its original observation time,
source URL and evidence hash. Currency summaries and chart comparisons remain
separate; the data does not compare euros with dollars.

## December 28, 2026 — Private Internet Access three-year US offer

The correct upfront charge for `pia/three-year-plus-three-free` was **$79.00 before tax**
 for 39 months. The [12:57 UTC observation](feeds/price-tracking-native/snapshots/2026-12-28T125229Z.json)
and the [corresponding featured feed](feeds/dovpn/snapshots/20261228T125905Z.json)
reported $79.17. The collector missed a new checkout layout and multiplied
the rounded $2.03 monthly equivalent by 39.

The saved US order summary shows a $79.00 subtotal, $6.72 in local sales tax
and an $85.72 total. The [earlier checkout observation](feeds/dovpn/comparison/snapshots/20261228T065910Z.json)
also shows $79.00. The difference of $0.17 was a calculation error. Exclude it
from price-change counts. The original snapshots and checksums remain unchanged.
