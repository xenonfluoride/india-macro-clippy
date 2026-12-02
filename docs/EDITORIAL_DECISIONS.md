# Editorial decisions

This log records durable choices behind the newsletter so later editions do not reopen settled quality and sourcing questions.

## 2026-10-12: Replace the editorial pipeline after a reproduced audit

The current v2 skill, rubric and workflow supersede earlier keyword, hard-theme and fixed-lane-cap instructions in this historical log. The audit demonstrated that those rules suppressed substantive stories, inserted historical facts into new copy, and passed invalid editions.

- Capture evidence into immutable run directories, retaining raw responses, IDs, parser/drop counts and failures. Failed runs never overwrite published artifacts.
- The editor session assesses every candidate. There is no Python selector, fabricated review or selection-derived confidence. Reassign lanes by substance; source/theme diversity are soft preferences.
- Author all card, hero and catalyst prose in edition data. Never add daily facts to reusable code. Distinguish completed events, proposals, estimates and company statements.
- Require complete evidence-linked review, five to seven cards, a separate explicit semantic-check pass bound to input hashes, and exact rendering. Deterministic checks do not prove semantic truth.
- Track prior published events in a ledger; unchanged repeats are excluded and follow-ups need new evidence. A 36-hour window alone never prevented repeats.
- Market Tape remains separate from RSS, with raw provider evidence and individual observation dates or timestamps. Try Yahoo first and use NSE, Upstox, ECB and BeCoin as a complete fallback. Identify the ECB rate as a reference cross and BeCoin Brent as futures. Use a bounded 96-hour observation age and fail closed beyond it.
- Promote a validated live bundle and change one atomic accepted pointer. CI checks the accepted bundle before Pages deployment. Keep the legacy site until a v2 live edition is accepted.
- Replay and shadow runs can never be promoted. The repaired pipeline was exercised against the 249-record audit batch with seven authored cards and the adversarial regression suite.
- The weekday schedule and 36-hour window are preserved. Their weekend coverage gap is documented rather than silently widening the window or changing cadence.

## 2026-09-22: Use a 10-feed, India-focused RSS roster

The roster was chosen after a live RSS audit of source volume, recency, and whether RSS summaries contained enough detail for an editor-written card.

- **Macro:** Business Standard Economy & Policy, Business Standard Companies, Economic Times Economy, The Hindu Economy, and Mint Markets provide recurring economic, trade, external-balance, and market-policy coverage.
- **National & Strategy:** Hindustan Times India, NDTV India, and BBC News India are read together. They provide domestic policy and legal coverage plus an India-focused foreign-affairs and security supplement; the lane is filtered rather than treated as general national news.
- **India Tech:** Economic Times Tech, The Hindu Technology, YourStory, and Inc42 provide a mix of infrastructure, regulation, funding, and builders.
- **Removed sources:** Bloomberg author feeds, RBI, SEBI, Indian Express economy, markets, and technology feeds, Mint Technology, and MediaNama did not consistently produce enough usable RSS detail or volume for this daily brief.
- **Rejected trial:** The Print India was tested but not retained because its current feed skewed toward regional and local news rather than the national-strategy beat.
- **Reuters:** Reuters India is not included. Reuters RSS distribution is authenticated through Reuters Connect, and no reliable public India RSS endpoint is used.

## 2026-09-22: Make selection quality explicit

- Keep a hard 36-hour editorial window and retain a JSON audit of source items, selected cards, and fetch failures.
- Do not use web search to write editorial cards or catalysts. Market Tape and the chart are separately sourced from Yahoo Finance.
- Reject routine central-bank operations, stock tips, dividends, listing chatter, gadget reviews, product-spec posts, generic local-national stories, and unrelated global technology.
- Prevent repeated Macro themes in one issue across energy, external finance, trade, monetary policy, and markets.
- Give National & Strategy only high-signal cards rather than padding it with local incidents or live-news churn.
- Require a story-specific, two-sentence `Why it matters`: mechanism first, then the next observable signal, tradeoff, or decision point.

## 2026-09-22: Publish only after all gates pass

Each issue must have a publishable RSS selection, a successful separate market-data update, passing unit tests, and a passing newsletter evaluator. If a gate fails, preserve the last good site and do not push.

## 2026-09-24: Make automated selection reject weak recaps and local political churn

- Draft-IPO/listing coverage and repeated agency growth-forecast recaps are not editorial cards: they either duplicate a broad macro signal or invite price-focused treatment without a concrete economy-wide mechanism.
- Macro diversity now explicitly distinguishes food prices, credit allocation, and digital payments alongside energy, external finance, trade, monetary policy, and markets.
- National & Strategy prioritises foreign-affairs, security, legal, and policy consequences over state-political personalities or event churn.
- The builder updates the page title and visible issue date once per new calendar edition; catalysts must be updated to the following day and remain the sole closing module.

## 2026-09-24: Prefer clean price data and honest catalysts

- Daily Market Tape is a labelled price snapshot. A six-session Nifty chart is removed from the default issue because it repeats the same signal without a fresh analytical comparison.
- Automated card compression ends on a complete sentence. It does not append an ellipsis after a partial source-summary sentence.
- Tomorrow’s catalysts must be distinct, dated items in the RSS audit. When the audit has none, the section says so rather than echoing the editorial cards’ watch items.

## 2026-09-25: Keep editorial lanes free of commentary and political churn

- Party-organisation and campaign stories do not qualify for National & Strategy unless they carry a concrete policy, legal, security, or foreign-affairs decision; the lane can remain empty when the RSS audit has no such item.
- India Tech rejects routine financing announcements and executive thought-leadership. Priority goes to operational, regulatory, payments, and infrastructure developments whose RSS summaries establish a specific India-facing mechanism.

## 2026-09-28: Reject commentary and hypothetical spillovers more consistently

- Macro executive commentary is not a macro signal merely because it comes from a market participant; a card needs an announced policy, operation, investment, or measurable economic development.
- India Tech excludes IPO trackers and offshore breaches that only prompt a hypothetical Indian regulatory response. A qualifying tech card must describe an actual India-facing operating, regulatory, or infrastructure mechanism.
- Long-range market-size forecasts, stock-market movers, and generic ministerial technology aspirations are not substitutes for a current macro or technology development.
- A possible bilateral meeting and an investor’s list of potential market drivers are previews or opinion, not completed policy or market developments.
- A ministerial view of a possible growth rate is also commentary, absent an announced measure or fresh official data.
- Stock watchlists framed as shares “in focus” or “on radar” are stock tips even when they do not use the exact phrase “buy”; the selection filter treats them accordingly.
- Macro has a minimum relevance score, so a market holiday calendar cannot displace a substantive card merely to make the lane look full.

## 2026-09-28: Replace literal Macro matching with inspectable editorial themes

- Raw substring matching was not fit for editorial selection: it missed nuclear power, drought, water finance, and chip logistics, and could read the letters “rbi” inside “arbitration”.
- Macro selection now uses whole-word theme matching for food and rural conditions, energy and infrastructure, climate and water, external finance, trade and rules, investment and industry, digital payments, monetary policy, and markets. These themes retain hard exclusions but recognise concrete India-facing developments outside financial-market vocabulary.
- The RSS audit now records every candidate’s score, detected Macro themes, and the reason it was selected or excluded. This makes a weak rule visible and correctable rather than silently treating it as an editorial decision.
- The evaluator now catches IPO-tracker and draft-listing titles as a backstop to the builder’s selection gate.

## 2026-09-29: Leave weak lanes short and deduplicate an event

- A minister asking states to act, an investment claim from a party spokesperson, and a generic private-placement announcement are not enough on their own to clear the editorial bar. The builder now rejects those patterns rather than filling a card slot.
- India Tech treats a UPI/MDR development as one event across feeds. A court action can stand alone, while a same-event retailer protest does not create a second card.

## 2026-09-30: Exclude index recaps and favour disclosed operating decisions

- A broad index recap framed around how bad a calendar year may become is market sentiment, not a distinct macro development, so it does not fill a Macro slot.
- A reported ministerial discussion is not a policy, investment, or trade decision merely because it names a large commitment; the card needs the decision itself.
- When a generic workforce-gap report competes with a disclosed India-company acquisition from the same source, the acquisition is the more concrete operating signal and receives a selection boost. A small generic startup-support programme does not become an India Tech card merely because it has an institutional partner.
- A standalone rupee move and an India-linked company’s overseas capex do not establish an India macro operating effect. Generic conference previews also cannot fill an India Tech slot.
- A workforce-gap report identifies a constraint but does not establish a resulting operating, policy, or infrastructure change; it does not fill a Tech lane ahead of a disclosed acquisition.

## 2026-09-30: Make National & Strategy resilient and evidence-ranked

- The Hindu National was a single point of failure. It is replaced with three feeds that were live and current in validation: Hindustan Times India, NDTV India, and BBC News India.
- The lane has no one-card cap. It can carry up to three distinct policy, law, security, or foreign-affairs events when the RSS summaries support them.
- Overlapping coverage from independent feeds is a confidence signal, not a requirement: it raises a story’s rank, appears in the audit, and still becomes one card rather than a repeated event.

## 2026-09-30: Shorten the editorial window

- The recurring issue window is 36 hours, not 48. It is short enough to prevent yesterday’s already-covered events from remaining eligible while retaining an overnight margin for feeds that publish late.
- The builder and evaluator enforce the cap, and the scheduled workflow passes the same value explicitly.

## 2026-09-30: Keep domestic digital policy in India Tech

- A Centre, Parliament, ministry, or Supreme Court decision on a digital rule is India Tech when it changes how an online platform, user, or technology provider operates.
- Such a policy card does not need the word “India” in the RSS summary when the domestic decision-maker is explicit. Matching coverage of the same rule remains one card.

## 2026-10-01: Reject advocacy, recaps, and outcome-free national coverage

- A half-year index gainers-and-losers article is an index recap, not a macro development, even if it mentions oil, yields, or overseas flows. A trade-body protest or request around UPI pricing is advocacy until an authority makes a policy decision.
- National & Strategy now needs a concrete policy, legal, security, or foreign-affairs decision. A diplomatic call that promises continued engagement and a general geopolitical market explainer do not meet that threshold.
- A government-backed startup-pilot scheme remains generic startup support unless the RSS item establishes a specific operating, regulatory, or infrastructure outcome. This keeps the Tech lane open for consequential policy and company developments.
- Long-term Nifty-versus-bank-deposit comparisons are investor-return recaps, not a current macro development. A state-level inspection of alleged industrial pollution is local enforcement, not National & Strategy coverage.

## 2026-10-05: Prefer decisions over forecasts, plans, and commentary

- An economist rate poll does not become a monetary-policy card until the RBI makes and communicates its decision. The same rule excludes preliminary company talks and announced intentions that do not establish an operating commitment.
- A state-backed deeptech fund plan remains a generic startup-support proposal until it creates a specific operating, regulatory, or infrastructure outcome. Industry experts’ preferred AI framework is commentary, not a government rule.

## 2026-10-07: Make the evidence review inspectable and source diversity soft

- Each edition now writes an RSS-only structured review for every fresh candidate, preserving its title, summary, action classification, India exposure, confidence, and final decision alongside detailed selected-card reasoning.
- A distinct, well-evidenced event is no longer discarded merely because its source already appears in the issue; source diversity ranks selection, while duplicate events and repeated Macro themes remain constrained.
- Generic venture launches, news-digest commentary, and a legal timeline without a new decision are non-editorial even when keyword scoring would otherwise admit them.

## 2026-10-09: Re-expand specialist RSS coverage after live validation

- Added **Mint Companies** to Macro after a live validation returned timestamped, detailed company-operating coverage, including Indian earnings and capacity stories. Its lower source weight keeps broad market and global copy behind stronger macro reporting.
- Added **Mongabay India** to Macro for India-specific climate, food, water, and resource-economy reporting. It broadens the climate-and-water theme without requiring a weak financial-market item to fill that lane.
- Restored **Mint Technology** to India Tech after it again supplied timestamped, detailed India operating and infrastructure reports. The existing India-exposure, product-review, global-news, and commentary filters still apply.
- Re-tested official PIB, RBI, and SEBI feeds alongside Indian Express. PIB returned a connection reset, RBI returned HTTP 418, SEBI exposed no parseable timestamped entries, and Indian Express provided no RSS summaries. They remain excluded rather than weakening the RSS-only evidence boundary.

## 2026-11-23: Separate Pages upload from deployment

The artifact upload finalized successfully but same-job deployment immediately listed zero artifacts; rerunning the combined job then listed duplicate artifacts under the default name. Assembly and upload now run in a separate build job, with a unique artifact name per run and build attempt passed to the dependent deployment job. A failed deployment can be retried without another upload. Preserve failed evidence and require live run-ID verification.

## 2026-11-26 Daybreak feed trial

Daybreak from The Ken adds one week of business reporting leads across Clippy's beats, from 26 November through 2 December IST. Use RSS titles and show notes for the daily issue and check underlying event timing before selecting an episode. A public transcript can inform a separate India Long View follow-up with primary-source verification.

## 2026-11-27: Retire The Hindu feeds after recurring access failures

The Hindu Economy and Technology endpoints each returned HTTP 403 after all three attempts in eight of the nine published captures from 17 through 27 November. Retired both from captures starting at 08:46 IST on 27 November. Retained the older roster for reproducible validation of prior editions. Review recurring 403s across runs when deciding whether to retire other endpoints.

## 2026-12-01 Tiger Newsprint layout

Present the first two stories in rendered order as leads, followed by the numbered briefs. Render the reviewed factual statements, mechanism and next signal as bullets. Use each edition’s saved template for reproducible historical rendering.

## 2026-12-02 Single-column reading order

Stack the two leads and keep their facts and analysis in the same reading column. Place the compact Market Tape between the leads and the numbered briefs. The quotes fit four across on desktop and two across on narrow screens. Keep the masthead and the closing catalyst.
