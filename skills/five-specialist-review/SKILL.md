# Five-Specialist Review: Independent Reviewers With Veto Power

Batch work fails in a specific way: the maker checks the output against the maker's own checklist, the checklist passes, and the result is still wrong — off-brief, repetitive, factually thin, or simply mediocre. Self-review cannot catch this, because the same blind spots produced the work and the check.

This workflow fixes that structurally. Reviewers who did not make the work review it in parallel, each owning exactly one dimension, each holding a veto. A vetoed item is redone, not argued through. A final reviewer then ranks what survived against a benchmark and vetoes the tail that has no defect but no quality either.

We run this on recurring batch production (content batches and multi-module code). The first full run was a batch of ten items: independent reviewers vetoed seven of the ten that had passed self-check; after rework, the human judge rated the batch good, having rejected the previous self-reviewed batches as not up to standard. That gap is the reason this exists. One batch is one data point — your mileage will differ, which is why Step 7 makes you record your own numbers.

## When to use it, when not to

Use it when: output comes in batches, quality varies item to item, repetition across batches is a risk, or a single item is expensive to get wrong.

Do not use it for small, cheap, reversible work. The full workflow costs materially more tokens and wall-clock than direct generation — four to five reviewer passes plus rework rounds. We have not metered an exact multiplier; measure yours on the first run before committing to it as a default. Scale down instead:

- Small job: self-check only.
- Medium job: four specialists, no final reviewer.
- High-cost single item: four specialists plus final reviewer.
- Large batch: candidate pool (below) plus all five.

If you cannot spawn reviewers who genuinely did not see the production process, do not role-play the specialists in one window. Downgrade to a single-agent stepwise self-check and say plainly that no independent review happened. Fake independence is worse than none, because it manufactures confidence.

## Step 1: Over-produce candidates, cut the weakest

Prepare more candidates than you need and cut the weakest before production. How many extra depends on candidate cost: cheap text ideas, prepare about 1.6x and cut hard; expensive candidates (rendered images, built modules), prepare only a few spares and cut on the plan instead of the product. Record why each was cut. Never resurrect a cut candidate to fill a quota; a short batch of strong items beats a full batch padded with the ones you already judged weak.

## Step 2: Fix the benchmark before making anything

Write down, before production:

- The original request, verbatim.
- The benchmark: what "good" is compared against. Three kinds, depending on who judges:
  - The user judges directly (images, text, video): use previously approved output as the benchmark.
  - The user judges results, not internals (code, tools): use a plain-language acceptance checklist.
  - The user judges conclusions (research): specialists judge the evidence.
- Hard rules: keep this list short. Every hard rule is a constraint reviewers enforce mechanically; a long list turns review into box-ticking.
- Report-only dimensions: things to measure and report (style mix, length distribution, topic spread) without quotas. Quotas become targets, and targets become a new uniformity.

No benchmark from real output? Use a provisional one and keep working — but then the final reviewer may only veto items clearly below it, never declare the batch "meets standard."

## Step 3: Four specialists, one dimension each, veto each

Spawn four reviewers in parallel. None of them made the work. Each gets the original request, the finished items, the benchmark, and the hard rules — and reviews only their dimension:

1. **Fit** — does each item actually answer the request? Cover the labels and titles: can you still tell what each item is for? An item that needs its caption to make sense does not fit.
2. **Quality** — is each item good at delivery size and conditions (thumbnail, real device, real data)? Blank surfaces, broken rendering, placeholder content, and "technically present but unusable" all fail here.
3. **Repetition** — compare this batch against the previous two batches side by side, not just within itself. Same style, same structure, same elements creeping back across batches is invisible from inside one batch. For code and spec work, swap this seat for **consistency/regression**: does the change break architecture or existing behavior?
4. **Content** — are the facts, sources, and claims real and current? Stale sources, invented numbers, and several items quietly built from one source all fail here.

Five is the cap. A sixth reviewer mostly duplicates blind spots and adds latency.

## Step 4: Evidence both ways

- A veto must cite the rule or benchmark line it violates and attach raw evidence (the actual item, the actual output, the actual numbers). "Feels weak" is not a veto.
- A pass from Quality or Content must also attach evidence: what was actually tested or verified. A pass with no evidence is treated as a rubber stamp and sent back.
- The coordinator may not override a veto, soften it, or average it away. The coordinator's job is routing rework, not judging.

## Step 5: Rework routing

- Small local fix: back to the same specialist for re-review.
- New approach or replacement item: full four-specialist re-review. Fixing A breaks B often enough that partial re-review is how defects ship.
- Two consecutive veto rounds on the same item: change the approach, not the polish. Still failing after that: report the blocker instead of padding the batch.

## Step 6: Final reviewer ranks against the benchmark

One more independent reviewer, who also made nothing, ranks the surviving items strongest to weakest and compares the weakest against the benchmark. "No hard defects" is not a pass. If the tail is clearly below benchmark, it is vetoed even though every specialist passed it. This seat exists because checklists cannot see mediocrity.

The final reviewer also answers one structural question: is the output getting narrower over time — same styles, same structures, same safe choices? A review process that only removes defects will slowly sand everything into one approved shape. Someone has to watch for that.

## Step 7: Report in this order

1. Defects and limitations first — what is still wrong or unverified.
2. Veto and rework counts, as real numbers from this run.
3. Cross-batch repetition found, and distribution or regression results.
4. Cost, if measurable; if not measurable, say so instead of estimating.
5. One specific question for the human judge.

Record the judge's verdict verbatim in a running ledger. "Continue" is an instruction, not approval — do not log it as a pass. Keep the ledger hot (last two or three batches, current benchmark, frequent failure modes) and archive the rest. The ledger is a record, never a whitelist: new approaches stay allowed, they just get logged.

Two self-correcting rules:

- Three consecutive batches with zero vetoes or no added value: propose downgrading — fewer specialists or self-check only.
- First-draft veto rate not falling after three batches: the problem is production, not review. Fix how items are made instead of adding reviewers.

## Boundaries and known blind spots

- Run in production on two tracks before this was written up: recurring visual/content batches of ten (veto and rework counts recorded per batch in a ledger), and a multi-module code build checked against a real database. The ledger numbers are ours; treat them as an existence proof, not a promised rate. Other task types (research reports, video) use the same seats with adapted checks, but those adaptations are reasoned, not yet proven — treat them as provisional.
- Vision reviewers miss physical-plausibility defects (wrong proportions, malformed objects, pasted-on look). For visual batches, keep a fast human glance at thumbnails before delivery.
- Reviewers share the base model's blind spots. Independence removes the maker's bias, not the model's. The benchmark and the human judge are the backstop.
- Cost is real: reviewer passes plus rework add up, and we have no metered multiplier to quote you. That is why the sizing decision above comes first — decide whether the job deserves it before you spawn anyone.

## Rollback

The workflow produces reports and rework, not irreversible changes. To stop using it: drop the specialist seats, keep the ledger and benchmark, and self-check against them. Nothing in your production pipeline needs to change back.
