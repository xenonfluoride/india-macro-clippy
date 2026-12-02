---
name: india-macro-rss-newsletter
description: Capture, review, compose, validate and publish an RSS-only India macro, strategy and technology newsletter with complete candidate review and immutable evidence.
---

# India Macro RSS Newsletter — v2

Read this file and `references/evaluation-rubric.md` completely before an edition. Artifact schemas and examples are in `docs/EDITORIAL_WORKFLOW.md`.

## Evidence capture

1. Synchronize the requested branch using `git pull --ff-only`. Preserve changes on failure. A restricted-network DNS failure needs an approved network retry, not an assumption that GitHub is unavailable.
2. Run `python3 -B work/build_newsletter.py --hours 36`. Record the printed RUN directory. This captures evidence only; it produces no selection or review.
3. Run `python3 -B work/update_market_tape.py --run RUN`. The updater tries Yahoo Finance, then a complete alternate set when Yahoo fails. Use `--alternate` to start with the alternate set. An incomplete or stale snapshot blocks publication. Diagnostics stay in the run.
4. Read `capture.json`, feed failures and `history.json`. Inspect all candidates using `python3 -B work/newsletter.py context --run RUN --offset 0 --limit 40`; follow every next_offset. Do not dump a whole batch and then treat truncated output as a full review.

The active base roster in `work/feeds.py` contains Business Standard Economy & Policy, Business Standard Companies, Economic Times Economy, Mint Markets, Mint Companies, Mongabay India, Hindustan Times India, NDTV India, BBC News India, Economic Times Tech, Mint Technology, YourStory and Inc42. Read all configured inputs for the capture. Feed category does not fix the editorial lane.

Review retained diagnostics for recurring HTTP 403 responses across runs. Retire affected endpoints for new captures and keep the earlier roster available for validation. The Hindu Economy and Technology feeds were retired at 08:46 IST on 27 November 2026.

Use original titles, RSS summaries, URLs, sources and publication timestamps only. Never use web search or article bodies to fill missing facts. Raw responses and parser/drop counts are retained. Future-dated and undated records are excluded; updated-only entries cannot silently become new publications.

During the 26 November through 2 December 2026 IST trial, also review Daybreak from The Ken. Use its RSS show notes to establish the date and novelty of the underlying development. Check reruns, newsletter read-alouds and duplicate events. Follow the [Daybreak trial workflow](../../docs/EDITORIAL_WORKFLOW.md#daybreak-trial) for possible India Long View leads.

## Complete editorial review

Author `review.json` yourself for every candidate ID. Python must not choose stories or synthesize a review. Record event, actor, action_type, india_exposure, mechanism, evidence spans, confidence, materiality, lane, decision and reason. An actor not established by the evidence must be explicitly marked uncertain with a case-specific explanation; never invent one.

Confidence means support for a bounded claim, separate from importance. Estimates, proposals and company statements can be useful if labelled accurately. A report or an executive quote is not automatically commentary. Reject actual stock advice, alerts, routine recaps, consumer reviews, local crime, political churn, unrelated global stories, unsupported commentary and duplicate events. Do not use a phrase blacklist.

Use decisions select, update, eligible, reject or duplicate. Source/theme diversity are soft preferences. Choose five to seven high-confidence distinct events across the three lanes when supported. No fixed Macro cap. If fewer than five survive a complete review, retain the failed run and hold publication.

Give each selected event a stable descriptive event_key. Duplicate records reference a non-duplicate representative via duplicate_of and share its event key; retain their evidence. Review history before selection. An update to a published event needs previous_event_key and a specific new_evidence explanation, not merely a new source URL.

## Composition and semantic verification

Author `edition.json`: issue/date/created_at, cards, hero/hero_card_ids, catalysts and catalyst_review. Preserve RSS headlines. Each brief has claims whose statement strings cover the whole brief and whose evidence strings appear exactly in the source. Do not smuggle new numbers, dates, named entities or completed-action claims into a paraphrase.

Write each card's mechanism and watch as separate, distinct single sentences. They are analysis and a next observable signal, not additional unsupported news. Write the hero from the selected slate. Inspect tomorrow's date-specific items and record why none qualify when appropriate. A stock record-date or conference preview is not a useful catalyst merely because it has a date.

Get hashes with `python3 -B work/newsletter.py verification-context --run RUN`. Conduct a separate evidence-check pass on every final card, its attribution/action status, analysis, novelty, hero and catalysts. Author `verification.json` with specific findings and the exact hashes; the context command does not approve the edition. This can be a second pass by the current session; do not claim an independent reviewer unless one actually reviewed it. Edits after verification require another check and updated verification.

## Render, validate, publish

- `python3 -B work/newsletter.py render --run RUN`
- `python3 -B -m unittest work/test_build_newsletter.py`
- `python3 -B skill/india-macro-rss-newsletter/scripts/evaluate_newsletter.py --run RUN`

Fix source artifacts, not generated HTML. The Newsprint template stacks the first two stories in rendered order, then shows the Market Tape, the numbered remaining stories and exactly one Tomorrow’s catalysts module. Market Tape uses four columns on desktop and two on narrow screens. The edition overview remains in the reviewed data. The page shows the issue date and presents the existing factual statements, mechanism and next signal as bullets. Market Tape labels Yahoo daily-bar snapshots with observation times. The alternate set labels each observation date and source: NSE and Upstox closes, ECB reference cross, and BeCoin Brent futures. All price data stays separate from RSS.

Only when publishing is authorized and all checks pass, run `python3 -B work/newsletter.py promote --run RUN`. Stage the returned `outputs/editions/RUN_ID/` and `outputs/current.json`, plus only intentional pipeline/documentation changes. Commit `chore: refresh newsletter`, then push. Verify Pages completion and the deployed run ID. A successful push alone is not deployment confirmation.

Never restore away evidence or overwrite the legacy three output files. No accepted pointer means the last legacy site stays live. A failed run or price fetch means no push. Preserve failed run directories. Replay/shadow captures cannot be promoted even if they pass historical validation.

Changes to the pipeline require the documentation updates specified in CLAUDE.md. Do not add edition-specific prose or facts to Python.

## Pages deployment retries

Pages assembly and upload run in a build job after validation; a separate dependent job deploys the build’s uniquely named artifact (`github-pages-RUN_ID-RUN_ATTEMPT`). Retry a failed deployment job without rerunning a successful build. This avoids immediate same-job artifact discovery and duplicate names after retries; preserve failed artifacts and confirm the visible deployed run ID before reporting publication.
