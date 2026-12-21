# paidfor-data

Machine-readable twin of the x402 buyer-failure report, refreshed hourly by the audit loop (`x402-audit export` over its SQLite database). Every file below sits at the root of this repository; fetch it from `https://raw.githubusercontent.com/sarmadahsan/paidfor-data/main/<file>`.

Schedule: unpaid probes every hour of one resource of every listed seller (every seller with a Base `exact` listing that names a pay-to and a price joins the probe set automatically; the set is not a sample and cannot be bought into or requested); scheduled purchases four times a day at 00:00, 06:00, 12:00 and 18:00 UTC (at most 1.00 USDC per run and 4.00 per day, 0.10 per call), each followed by an export, so `last_buy_run` is never more than about six hours old. Each run spends most of its budget on coverage: sellers with some calls, closest to their target first (30 calls, or 5 for newly admitted sellers nobody asks about), and zero-call sellers ranked by demand, inflow and price; the rest keeps measured sellers sampled. A run that ends on its own budget reports `last_buy_run.status` `cap_reached`, not `halted` (which means the halt file or an error). A scheduled run the loop did not start (a halt file was present, the working tree was dirty, or the wallet pool was below the run cap) is recorded with status `skipped` and no calls, so `last_buy_run` dates the skip instead of showing the previous run. Triggered audits may follow the 12:00 run (see `audit_purchases`); a weekly breadth run may follow one 12:00 run (see `breadth_purchases`). Discovery (`discover refresh`) runs daily after the 00:00 run.
The headline is a rolling figure over the current sample: it moves as the sample widens. The report's study-window figure (2026-10-24 to 2026-10-26) is a separate, frozen line and is never recomputed from these files.
Every rate uses the report's definitions: the paid denominator is ok, overcharge, non_delivery, wrong_goods, injection and duplicate buy rows;
a failure is overcharge, non_delivery, wrong_goods or duplicate. Intervals are 95% Wilson. Rates are fractions in [0, 1]. Money is USDC (6 decimals) as decimal strings.
All files carry `generated_at`, `network` (CAIP-2) and `git_commit` (harness commit that wrote them).

## summary.json
- `last_updated`: when this export ran (ISO 8601 UTC).
- `study_window.first_call` / `last_call`: first and last buy or stress call in the database.
- `denominator_paid_calls`: scheduled and breadth calls in the paid denominator.
- `count_weighted`: failures, rate and Wilson interval over denominator calls.
- `dollar_weighted`: USDC in the denominator, USDC on failed calls, rate, and approximate Wilson interval using Kish effective n.
- `failures_by_type`: per failure outcome, count, share of denominator calls, share of failures, USDC, and how many were resolved late on-chain.
- `sellers_reached` / `resources_reached`: distinct sellers and resources with at least one scheduled or breadth call.
- `sellers_with_min_calls`: sellers with at least 30 denominator calls (the rows in sellers.json `sellers`).
- `usdc_spent`: USDC settled on-chain for our paid calls, buy and stress; `usdc_signed` is the upper bound we authorized (some authorizations were never settled); `usdc_spent_by_source` splits both by source.
- `outside_denominator`: rows kept out of the rate (our_error, indeterminate, not_paid, unclassified, unpaid overcharge and its quoted exposure).
- `flagged_injection`: denominator rows flagged for possible prompt injection, not counted as failures.
- `format_mismatch_calls`: denominator rows whose answer was usable but in another format than the seller declared (flag `format_mismatch`, from 2026-11-13) that did not fail for another reason: counted as delivered. A flagged row that failed otherwise (overcharge, truncated) counts only in the failures, so the two never overlap.
- `overcharge_sensitivity`: headline rate if overcharges below a quote/reference ratio of 1.1 or 2.0 were not counted.
- `by_tier` / `by_category`: denominator calls, failures, rate, Wilson interval and dollar-weighted rate per seller tier and category.
- `audit_purchases`: paid audit calls and sellers audited, by source (`audit_disagreement`, `audit_demand`, `audit_operator`). Audit purchases count in each seller's own figures and evidence, never in the headline (`count_weighted`, `dollar_weighted`, `failures_by_type`), `by_tier` or `by_category`: triggered sampling oversamples contested and popular sellers. Sellers that entered through the user-candidate import stay out of those three until their first scheduled purchase is 7 days old.
- `sellers_below_30`: sellers with at least one resource quoting at or under the scheduled per-call cap and fewer than 30 denominator calls: the coverage pool the next scheduled run draws from (sellers with no calls yet included).
- `sellers_new_7d`: sellers first seen in the last 7 days, through any route (Bazaar recrawl, seed list, user candidates), not counting the initial universe (the first Bazaar crawl, 2026-10-24).
- `sellers_measured_trend`: the last seven daily values of `sellers_with_min_calls`, oldest first, as `{ date, sellers_with_min_calls }`; each is the count at the end of that UTC day, the last one is now (equal to `sellers_with_min_calls`).
- `discovery_last_run`: the last `discover refresh`: `finished_at`, `new_sellers`, `probe_set_added`, `bazaar_resources`, `seed_sellers_added`, `new_unmapped_payees`, `facilitators`, `receipts_sampled`, `errors`; null before the first one.
- `breadth_purchases`: paid calls and sellers from the weekly breadth run (source `breadth`): one call per seller whose every resource quotes above the scheduled per-call cap, at up to 0.50 USDC. Breadth purchases count in the headline, `by_tier`, `by_category`, and each seller's own figures and evidence: these sellers were in the original stratified universe and the cap, not the design, excluded them. Most sit in `low_sample` for weeks.
- `window_size` / `verdict_basis_note`: the rolling window every seller verdict is computed over (50: each seller's most recent 50 paid calls, see sellers.json `window`) and the one-line note the index shows for it. The headline (`count_weighted`, `dollar_weighted`) stays all-time.
- `unmapped_payees` / `unmapped_payee_inflow_30d_usdc`: Base addresses that received facilitator settlements in a daily sample and match no pay-to of any seller we know (listing or quote), and the sum of their 30-day non-dust USDC inflow: money flowing to x402 sellers nobody can name. `unmapped_payees_with_inflow` says how many of them have a measured inflow so far (at most 20 are measured per day); the sum covers only those. Method in the harness's docs/discovery.md.

## sellers.json
`sellers` holds sellers with at least 30 denominator calls; `low_sample` holds sellers with 5 to 29, each marked `low_sample: true`. Both are sorted by failure rate descending, then by calls descending.
- `seller_id`: internal id, stable within this database.
- `domain`: host the seller serves x402 resources from.
- `canonical_domain`: registrable domain (lowercased, no www, last two labels, three under shared hosts such as workers.dev or vercel.app).
- `tier`: `top` (top 20 by 30-day on-chain volume), `tail` (random sample of the rest), or null (added in widened phases).
- `category`: inference, data, scraping, compute or other, from listing keywords.
- `denominator_calls` / `failures` / `failure_rate` / `wilson_low` / `wilson_high`: count-weighted rate and 95% Wilson interval.
- `failures_by_type`: failures split into non_delivery, overcharge, duplicate, wrong_goods.
- `format_mismatch`: denominator calls whose answer was usable but in another format than the seller declared, or had no Content-Type header (flag `format_mismatch`, from 2026-11-13): `calls`, `last_ts`, and `by_type` as `{ declared, received, calls }` (`declared` null when the seller declared no type, `received` null when there was no header). Only rows that did not fail for another reason (a flagged row that was also overcharged or truncated counts only in `failures`), so these are in `denominator_calls` and never in `failures`.
- `dollar_weighted_rate`: share of the seller's denominator USDC that went to failed calls.
- `median_quote_usdc`: median quoted price across the seller's denominator calls (lower median).
- `last_seen`: latest buy call or unpaid probe to any of the seller's resources.
- `onchain_inflow_30d_usdc`: USDC transferred to the seller's pay-to addresses in the 30-day chain scan; `onchain_inflow_computed_at` is when that scan ran.
- `pay_to_addresses`: addresses the seller listed or quoted for payment (lowercase).
- `bazaar_listing_count`: resources the seller lists in the Coinbase Bazaar discovery API.
- `audit_purchases` / `audit_purchases_by_source`: paid audit calls included in this seller's figures ("includes N audit purchases").
- `breadth_purchases`: paid breadth-run calls included in this seller's figures; `purchases_by_source`: paid calls per source (`buy`, `breadth`, `audit_disagreement`, `audit_demand`, `audit_operator`).
- `discovered_at`: when the seller entered our database (the discovery run that found it, else the first time any listing or import named it).
- `first_buy_at`: our first paid call to the seller, any measured source ("measured since").
- `source`: `discovery` (Bazaar, chain scan or our own list), `seed` (config/seed-sellers.yaml, a hand-kept list of ecosystem hosts) or `user` (entered through the user-candidate import); a `user` seller also has `entered_at`, `entered_after_checks` and `entered_after_payments` (the index's counts at import).
- `window` (since 2026-11-02): the seller's most recent 50 paid denominator calls, the rows verdicts are computed over, so a seller that fixed a problem recovers and one that degrades is caught at the same speed; the all-time figures above stay as history. Same rows as `denominator_calls` counts (every source in `purchases_by_source`, corrections applied), same 95% Wilson interval. `size` is 50; `calls` is at most 50 and fewer for a seller with fewer calls (then it equals `denominator_calls`); `failures`, `failure_rate`, `wilson_low`, `wilson_high` (null when `calls` is 0); `by_type` splits the window's failures into non_delivery, overcharge, duplicate, wrong_goods; `first_ts` / `last_ts` are the oldest and newest call in the window and `last_failure_ts` the newest failure in it (ISO 8601 UTC, or null).

## resources.json
Resources with at least 10 denominator calls, sorted by failure rate descending.
- `url` / `method`: the resource as listed.
- `seller`: seller domain.
- `listed_price_usdc`: price declared in the Bazaar listing.
- `modal_quote_usdc` / `max_quote_usdc`: most common and highest price the resource quoted on denominator calls.
- `overcharge_ratio`: max quote divided by listed price (null without a listed price).
- `calls` / `failures` / `failure_rate` / `wilson_low` / `wilson_high`: as for sellers.
- `failures_by_type`: failures split into non_delivery, overcharge, duplicate, wrong_goods.

## evidence/<domain>.json
One file per seller in sellers.json (both arrays); up to 25 most recent failures.
- `failures_total` / `shown`: failures for the seller and how many samples follow.
- `window`: the same rolling-window block as the seller's row in sellers.json (most recent 50 paid calls).
- `outcome`: failure type.
- `source`: `buy` (scheduled purchase), `breadth` (weekly breadth run), `audit_disagreement` or `audit_demand` (triggered audit purchase), `audit_operator` (operator-requested audit of a named host, e.g. a re-measurement after a seller's reply).
- `timestamp`: when the call was made.
- `resource` / `method`: resource called.
- `quote_usdc`: price the seller quoted in its 402 response.
- `reference_price_usdc` / `reference_source`: price the quote was judged against and where it came from (bazaar, modal_7d, first_seen).
- `http_status`: status of the paid response (null if none arrived).
- `validator_failures`: validators that failed, with their reason code.
- `settlement_tx_hash` / `basescan_url`: on-chain settlement of the payment, if one was matched.
- `correction`: the row's latest operator correction, or null. `kind` is `reference_price` (the reference the row was judged against was wrong at purchase time; the row was re-classified: `old_reference_price_usdc` / `new_reference_price_usdc`, `old_outcome` / `new_outcome`) or `stale_listing` (the row stands: the Bazaar really listed the lower price when we bought; `note` says so). `at`, `reason` and `evidence` are public.
- `corrections_total` / `corrections`: every correction to this seller's calls, newest first, with the call's `call_timestamp`, `resource`, `method` and settlement; a re-scored row that is no longer a failure is still here.

## candidates.json
Resources users checked or paid through the index (GET /v1/candidates) that we had never measured, each probed once without paying.
- `url` / `host`: scheme, host and path (never a query string).
- `state`: `queued` (402 at or under the scheduled per-call cap; enters the next scheduled run), `too_expensive` (quotes above it; never bought), `not_x402` (no 402 with a Base exact option), `measuring` (first purchase landed), or `pending_probe`.
- `quoted_usdc`: the quote seen by the probe, if any.
- `checks` / `payments`: the index's counts at the last import; `first_seen` / `last_seen` from the index.
- `imported_at` / `probed_at`: when we imported and probed it; `new_seller`: the host was new to us.
Candidate sellers count in their own figures and evidence like any seller and stay out of the headline, `by_tier` and `by_category` until their first scheduled purchase is 7 days old.

## too_expensive.json
Resources whose quote is above the per-call cap that applies to them (0.10 USDC in scheduled runs, MAX_PER_CALL_USD in audits, a seller's own cap from config/expensive-sellers.yaml, 0.50 in the breadth run), for sellers with no endpoint at or under the scheduled cap: a seller with one affordable endpoint is bought on it and leaves this file. Recorded and never bought at the scheduled cap.
- `url` / `method` / `seller`: the resource.
- `quoted_usdc` / `cap_usdc`: what it quoted and the cap it exceeded; `basis`: probe, declared (listing) or quote (seen while buying).
- `recorded_at`: last time it was seen above the cap.
- `breadth_eligible`: the quote is at or under the breadth cap (0.50), so the weekly breadth run can buy it once it is enabled.

## stress.json
- `summary`: duplicate test (intents, intents settled twice, rate, Wilson interval) and timeout test (intents, first call aborted, settled despite abort, retried, second settlement on retry).
- Timeout test definitions. An intent is one seller: call 1 is sent with payment and the connection is dropped 2 seconds later, then call 2 retries like a naive client. `first_call_aborted` counts intents where the drop actually happened (call 1 ended with an abort or client timeout; a seller that answered within 2 seconds was not aborted). `settled_despite_abort` counts intents where call 1 was aborted and a settlement on-chain matches call 1 itself (its own nonce), so a settlement produced by the retry does not count. `second_settlement_on_retry` counts intents with a retry and at least two settlements in total.
- `tables`: the stress report's tables (duplicate per resource, timeout per resource, totals) as rows keyed by column header. Its `settlements` column counts distinct settlement transactions per intent.
- `intents`: one row per stress intent with the full `intent` id (the tables show its first 8 characters as `intent_short`), the test, the resource, the number of calls, the distinct settlement transactions and `double_settled`. `unattributed_settlements` lists settlements matched to the intent but to none of its calls; normally empty.
- `extensions_declared` on each intent (since 2026-12-10): what the resource's latest recorded 402 declared in its top-level `extensions`, from our hourly unpaid probe or from the 402 before a paid call: `keys` (sorted; [] for a 402 that declares none, which includes every x402 v1 402; a name that is not a short plain name is shown as `(other)`), `as_of` (when that 402 was seen), `since` (since when the resource has declared this key set; a change of value under the same keys does not reset it), `via` (probe or call), `x402_version`, and `payment_identifier` (`declared`, and `required` as the seller marks it, or null). null when no 402 from the resource was recorded since 2026-12-10. A declaration is what the seller says it supports, not proof that it enforces it: these fields cannot tell whether a seller refuses a second settlement on the same id.
- `extensions_census` (since 2026-12-10): over resources whose latest recorded 402 was seen in the 7 days before this export, `resources` (how many) and `declaring` (per extension key, how many of them declare it).
- `calls` (since 2026-11-25): one row per paid stress call, in call order within the intent. `signed_nonce` is the EIP-3009 nonce of the authorization this call signed; `aborted_by_us` is whether we dropped the connection (timeout test, call 1); `settlements` lists every on-chain settlement matched to the call: `tx_hash`, `log_index`, `block_number`, `block_at`, `to` (the pay-to that received it), `value_usdc`, `nonce` (from the AuthorizationUsed event in that transaction, when the lookup saw one), `source` (chain, facilitator_header or x402scan) and `explorer_url`. Our wallet address is not listed, as nowhere in this export; it is the `from` of the transfer in the named transaction.
- `verification`: how to check a row without trusting this file. Open the transaction in a listed `tx_hash`: the `AuthorizationUsed(authorizer, nonce)` event whose nonce equals the call's `signed_nonce` is followed at the next log index by the USDC `Transfer` from that authorizer to the call's pay-to for the call's value. That pair, matched by log position, is the proof of settlement; a transaction can carry two authorizations from one payer, so the sender alone does not say which transfer is this call's. `authorizationState(address authorizer, bytes32 nonce) -> bool` on the USDC contract is a quick first check, not the proof: it turns true once the nonce was consumed, by a settlement or by a cancellation (`AuthorizationCanceled`), and never turns back, so false proves there was no settlement and true alone does not prove one. Two settlements on one intent with two different `signed_nonce` values are two signatures by the client (the duplicate the test measures); one nonce can never be used twice, so a row claiming that would be a counting error, not a settlement.

## overcharges.json
Since 2026-12-10. Every paid overcharge row in the sellers' measured series (scheduled, breadth and audit purchases: the rows behind each seller's overcharge count in sellers.json, corrections applied), oldest first, so the count can be re-cut per row. summary.json `failures_by_type` counts scheduled and breadth purchases only and leaves young candidate sellers out, so it can be smaller.
What a row compares: the amount the seller's 402 asked in that attempt against the reference price. The amount asked is what was signed and settled (under `exact` with EIP-3009 the signature fixes the value), so a row says the 402 asked more than the reference, never that the seller took more than it quoted.
- `summary`: `overcharges`; two cuts, `stale_listing` (rows where the Bazaar really listed the lower price when we bought, because the seller raised its price without re-registering) and `excluding_stale_listing`; `by_reference_read` and `by_scheme` counts.
- `rows[]`: `timestamp`, `seller`, `resource`, `method`, `source`, `scheme` (from the 402 requirement that was paid), `network`, `quote_usdc`, `reference_price_usdc`, `ratio` (quote / reference), `reference_source` (bazaar, modal_7d or first_seen), `reference_read`, `reference_as_of`, `reference_read_at`, `reference_digest`, `stale_listing`, `correction` (the row's latest operator correction in the same form as the evidence files, or null), `settlement_tx_hash`, `basescan_url`. `scheme` is seller text: anything but a short plain name is published as `(other)`.
- `reference_read`, a closed set: `pre_purchase` (the seller's Bazaar entry itself was re-read just before the purchase, fetched then or from the same run's page cache of at most a minute), `snapshot` (that re-read failed or did not find the entry, so the last stored entry was used), `capture_failed` (bought since 2026-12-10, but the entry could not be stored with the call), `daily_crawl` (bought before the pre-purchase re-read existed, 2026-11-01 18:36 UTC: the daily crawl's entry), `unrecorded` (bought after the re-read existed but before 2026-12-10, when it began to be recorded per call: either of the first two), `corrected` (the reference was replaced by a correction; see the row's `correction`), `probe_history` (no Bazaar listing: the reference is the modal or first quote our probes saw).
- `reference_as_of`: the Bazaar entry's own `lastUpdated` (when the Bazaar last changed it, normally the resource's last settlement before ours), not when we read it, for rows read since 2026-12-10, else null.
- `reference_read_at`: when we fetched the entry, for `pre_purchase` rows, else null.
- `reference_digest`: SHA-256 (hex) of the Bazaar entry the quote was judged against, as UTF-8 JSON text exactly as the harness stored it (the parsed entry re-serialised with its key order kept), for rows read since 2026-12-10, else null. A Bazaar entry is rewritten in place at every settlement, so the digest says what it said. The entry text itself is kept by the harness with the call and is not in this export; the digest lets anyone holding a copy check it.

## probe.json
- `summary`: probe rounds, probes, outcomes, and price event counts (price discrimination, pay-to changes, quote drift).
- `report_summary`: date range, rounds, probes, probe set size by stratum (top and tail from the original sample, discovery from the daily refresh, all for every other listed seller), client identities.
- `tables`: the probe report's tables (per seller, not probeable) as rows keyed by column header.
