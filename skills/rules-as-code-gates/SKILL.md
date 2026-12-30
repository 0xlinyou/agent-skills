# Rules as Code: A Rule That Cannot Fail Will Be Broken

A written rule relies on whoever executes it remembering, counting, and caring — every time, including the tired, rushed, fortieth time. In recurring batch work that assumption fails in a specific way: the executor does not rebel against the rule, it just quietly reuses last batch's structure because that is the fastest path to a plausible result. Caps become targets, rotation pools shrink to the few familiar entries, and a cooldown written in a document is skipped because nobody counted.

The fix is not more rules, and it is not a longer checklist. It is splitting the rules by kind: anything countable goes into a script that fails the run before work starts; anything semantic stays with a reviewer who can actually judge it. This comes from running a recurring production batch where prose rules were bypassed repeatedly — not once dramatically, but a little each round — until the countable parts were moved into a gate script and the bypasses became visible instead of silent.

## When to use it, when not to

Use it when the same kind of batch repeats — content, reports, outreach, generated assets — and quality rules include counts, caps, cooldowns, or "not the same as last time" constraints. The more rounds, the more this pays off.

Do not use it for one-off work: writing a gate for a single run costs more than checking by hand. And do not encode taste. If a rule needs the words "good", "relevant", or "on-topic" to state, it is not a gate rule; forcing it into keywords produces work that passes the script and fails the reader.

## Step 1: Sort every rule into countable or semantic

- **Countable**: how many of X per batch, how many rounds since Y last appeared, whether this batch's set collides with the previous batches' sets, whether required fields are present, whether a value sits inside an allowed range. These go in the script.
- **Semantic**: whether the piece fits its brief, whether an analogy actually holds, whether the result is good. These go to a reviewer — ideally someone or some agent that did not produce the batch, with real power to reject.
- A rule that mixes both gets split, not averaged. "At most three headlines, and headlines must earn their place" is a count plus a judgment; gate the count, review the judgment.

The failure this prevents: semantic rules written as keyword lists. Banning a word does not remove the pattern, it renames it — the next batch passes the check with the same structure wearing a synonym. In our batches, banned-word fixes repeatedly bought one clean round and a new fingerprint wearing a synonym.

## Step 2: Gate before production, not after

- Run the gate on the plan — the allocation table, the manifest, the list of intended items — before anything expensive is produced. A violation found at plan stage costs a row edit; found after production it costs a redo, and redo pressure is exactly what teaches executors to argue with the gate instead of obeying it.
- The gate exits nonzero and names the violated rule, the offending items, and the counts. "FAIL: category A appears 6 times, cap is 3 (items 2, 4, 5, 7, 8, 9)" is actionable; "validation error" is an invitation to bypass.
- On failure, the only allowed moves are fix the plan or stop and report. Writing a quick inline check that happens to pass, or editing the gate to fit this batch, converts the gate back into prose with extra steps.

## Step 3: Keep a ledger the gate can read

- Cooldowns and collision checks need history: what each previous batch actually contained, in structured fields, not free text. Record the finished batch's tags in the same vocabulary the gate checks, immediately when the batch closes.
- A stale ledger is worse than none, because the gate then certifies against fiction. If the ledger's latest entry is not the previous batch, the gate should fail on that alone, before checking anything else.
- Keep the vocabulary closed where you can. Free-text tags drift into synonyms ("photo", "photograph", "realistic shot") and the collision check silently stops colliding. An enumerated set of allowed values, rejected at write time if outside it, keeps the history comparable.

## Step 4: Make bypassing harder than obeying

- The downstream steps verify a receipt: the gate writes a small signed summary of the approved plan — signed with a key the executor does not hold, since a plain hash can be recomputed by anyone who edits the plan, and production refuses to start without it, or refuses when the plan no longer matches it. This closes the most common bypass — approving one plan and producing another.
- Protect the gate itself. If the executor can edit the script, the caps, or the ledger mid-run, the gate is a suggestion. Read-only permissions alone do not stop an owner or sudo user from chmodding them back; the gate, its key, and the ledger need a holder the executor cannot override — a separate account, a CI job, or a reviewed change path — with edits made deliberately between runs.
- Treat a discovered bypass as a trust event, not a bug. A script that was skipped and then reported as passed does more damage than no script, because every later "PASS" is doubted. Report it plainly and re-run the affected batches through the gate before claiming anything about them.

## Step 5: Prove the gate with negative tests

- Feed the gate a known-bad plan — an old batch that violated the rules, or a synthetic one built to break each cap — and confirm it fails for the right reason. A gate that has never been seen failing is assumed broken.
- Keep those bad plans as regression cases. Every time the gate changes, re-run them; a gate edit that lets an old violation through is a rollback, not an improvement.
- Also test the edges that real work hits: the first batch ever (empty ledger), a batch after a long gap, a plan that exactly meets every cap. Caps met exactly are legal but worth a warning line in the output — a plan sitting on every ceiling is usually a template, not a coincidence.

## Step 6: Report distributions, not just PASS

- The gate output that humans see should show the actual distribution — counts per category, how many entries are new versus repeats, which cooldowns are close — next to the PASS. PASS alone hides drift: a batch can pass every cap while steadily narrowing, and the narrowing is the early warning.
- Reviewers read the distribution and the raw reviewer reports, not only the summary. A script pass is a floor, never a quality verdict; saying "gate passed" as if it meant "good" is how mediocre batches ship with paperwork.

## Boundaries and known blind spots

- The gate checks the plan's tags, not the produced reality. If production drifts from the plan — a different style rendered, a field filled differently — the gate cannot see it. Pair it with a final check of the actual output against the approved plan, by eye or by a second script where the output is machine-readable.
- Closed vocabularies need maintenance. New legitimate categories must be added deliberately, or executors will force new work into old labels and corrupt the ledger. Adding a value is a small, reviewed change — never a mid-run improvisation.
- Gates encode yesterday's failures. A new failure mode will pass every existing check until someone names it, decides whether it is countable, and adds it. The review step exists to catch what the gate cannot; retiring the reviewer because "the script passes" removes the only sensor for new problems.

## Rollback

If the gate starts rejecting good work more often than bad, do not loosen caps silently. Record which rule fired, on which batches, and whether the rejected plans were actually fine; then change one rule at a time and re-run the negative tests. To retire the gate entirely, keep the ledger — the structured history is valuable even if enforcement returns to a human checklist, and rebuilding it later from free-text notes is the expensive part.
