# Verify Free Quota Offers: Headline Amount Is Not the Value

Free AI and compute offers arrive as a headline number — so many tokens, so many credits, a free machine. The headline is almost never what the offer is worth to a specific user. Credits that only cover hosting do not help someone who needs model tokens. A daily allowance does not become a monthly one by multiplication. An anonymous model router is not a stable main model, however large the grant. And a lead relayed by another person or agent is a claim, not a fact, until an official page confirms it.

This checklist is how we vet such offers before recommending one. It comes from running this vetting repeatedly: the recurring failure was not missing offers, it was quoting a relayed number that the official page contradicted, annualizing a small daily cap into a large-looking total, and recommending credits that could not be spent on the thing the user actually needed.

## When to use it, when not to

Use it before recommending any free quota, credit, trial, or free machine, and before guiding a user through claiming one.

Do not use it to talk a user out of an offer they already decided to claim for their own reasons — verify the facts, state the limits plainly, and let them decide. And do not treat a small offer as worthless in absolute terms; worth is relative to the user's actual usage. The checklist asks for that comparison instead of assuming it.

## Step 1: Stability before size

- Identify whether the offer serves one named model or routes requests across several unnamed models. Anonymous routing is unstable by default: fine for short, low-stakes trials, never the main choice for long or important work. Judge it by measurement, not by the label: run the same prompt several times and check whether latency, output style, and error rate stay consistent, and whether the provider names the model actually served in each response. Wide swings or an unnamed served model confirm the instability; consistent results across repeated runs are the only evidence that upgrades it.
- If the same offer includes a named single model, lead with that and reserve routed models for disposable work.
- For a free machine, stability means the reclaim rule (Step 3), not the spec sheet.

## Step 2: Fit before enthusiasm

- Compare the amount and rate limits against the user's stated usage, and say plainly when the amount falls short. A grant that covers an hour of the user's normal work is a rounding error, however it is marketed.
- Never annualize or multiply a daily or weekly cap into a bigger headline. State the cap in its own window: per day, per week, per month, one-time.
- Check how the offer reaches the tools the user already uses. An exportable API that plugs into existing tools is worth more than a larger grant locked inside a new client the user must install and babysit — unless the user has said that trade-off is acceptable, or the amount is large enough to justify asking. Measure "large enough" against the user's own usage and switching cost: a locked grant that covers only a small fraction of their normal consumption never justifies a new client; one that covers weeks of their heavy usage, with no card or identity step, is worth one question — and the question states both numbers, the grant's coverage and the cost of adopting the client.
- If the user's usage or tooling is unknown, ask one short question instead of guessing the fit.

## Step 3: Verify on the official page, not the relay

A lead from another person, agent, post, or screenshot is a claim to verify. Ask for the official deep link, and check campaign and terms pages directly — a real campaign page may not be linked from the homepage or pricing page.

Verify, on official pages, before quoting any of it:

- **Amount and window**: how much, claim window, expiry, and whether unused credit rolls over.
- **What it can be spent on**: name the excluded product lines. Credit that covers compute, containers, or hosting but not model tokens or API calls is not worth its headline to a user who needs tokens.
- **Access mode**: root SSH, an exportable API, or only a hosted panel or client. No official evidence for the claimed access mode means pending, never repeat the relayed label as fact.
- **What happens past the credit**: payment method required up front, overage auto-charging, and whether a hard budget cap can be set before the first request.
- **For free machines**: the idle-reclaim rule in official terms — idle window, whether the CPU threshold is per-core or whole-machine median, lease length, and whether synthetic load counts as fake activity. A relayed keepalive recipe with no official terms link is unverified, however well it tested for one evening.

Two evidence rules that prevent most errors:

- Absence of confirmation is *pending*, not contradiction. A failed page fetch never kills a verified lead; downgrade only when the official page says the offer ended, changed, or was removed.
- Recheck the date on a relayed conclusion before repeating it. A closed earlier round and a new round of the same offer can both be real.

When official sources conflict on the claim path, present both paths with their sources and recommend the safest order — for example, checking for the official trial entry before any identity-verification or card step. Never present one conflicting path as the settled process.

## Step 4: Check the cap before spending any of it

- Read the absolute cap and account tier before sending any test message or call. On a tightly rate-limited tier, one test can burn most of the allowance you were trying to measure.
- If a free machine is reclaimed anyway, do the arithmetic before naming a cause. Load on one core spread across all cores can sit far above a stated idle line, so insufficient load, synthetic-load detection, lease expiry, and plain provider reclaim stay separate possibilities until evidence separates them. Report the cause as unconfirmed, and never escalate synthetic load on an unproven cause.

## Step 5: Guide the claim from the official page only

- Open the provider's official help page before giving checkout, cancel, payment-method, or verification steps. Give only the steps the page actually shows; when a step comes from a community post or screenshot, name that source.
- If the official page does not cover a step, say so instead of filling it in from memory.
- Check the user's screenshot against the official page before contradicting it, and say what the screenshot shows when it differs. When the price, trial length, or end date on screen differs from expectations, wait for the user to confirm what the screen shows before telling them to click, pay, or cancel.
- Registration, identity verification, and payment details are the user's to enter. Guide; do not collect credentials or card details in chat.

## Step 6: Present the verdict in one pass

- Lead with the named model or machine, the verified amount or specification, and the expiry — then the limits that could still block the user.
- State the claim window and expiry in the same message as the recommendation, so the user can judge whether it is still usable.
- Say what the offer is good for and what it is not good for, in plain words about stability and effort. Keep critical work on the stable setup the user already trusts; free offers are for drafts, trials, and bulk low-stakes work unless proven otherwise.
- One recommendation, then stop and wait. Do not send a second reminder about the same offer.

## Boundaries and known blind spots

- This verifies offers; it does not predict provider behavior. Terms change, free tiers get reclaimed or repriced, and a verified offer can still vanish. Never put the only copy of anything, or an irreplaceable task, on a free tier.
- Official pages can be incomplete or self-contradictory; the checklist handles that by marking pending and presenting both paths, not by resolving it.
- Fit judgments depend on the user's real usage, which they may understate. Revisit the comparison after the first real workload, not the first test call.

## Rollback

Nothing here changes a production setup. To stop using an offer: cancel before any auto-charge date, remove its keys from your tools, and keep the verified notes so the next round of the same offer starts from evidence instead of a fresh relay.
