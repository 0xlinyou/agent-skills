# Subagent Report Contracts: Pin the Format Before You Dispatch

A multi-agent pipeline can finish all its real work and still stall for longer than the work took, because one subagent's report does not match the format the next gate expects. The producer writes a reasonable report in its own shape; the gate rejects it; nobody is notified in a way that unblocks anything; the coordinator waits quietly; and the batch sits done-but-undeliverable until a human or a patrol check notices. In one of our production batches this exact failure — finished work, rejected report format, silent waiting — left the batch sitting for about 80 minutes while the production step itself had taken about 15.

The fix is to treat every subagent report as a contract, not a letter. The format is pinned before dispatch, the producer validates against it before submitting, and a rejection is a loud event with an owner, not a quiet state.

## When to use it, when not to

Use it whenever work passes through more than one agent or through an automated gate: producer to reviewer, reviewer to coordinator, any step whose output another step parses, counts, or checks mechanically.

Do not use it for a single agent answering a human directly. A person can read a free-form report; a gate cannot, and forcing a human-facing answer into a rigid template only makes it worse. The contract exists for machine- and coordinator-consumed handoffs.

## Step 1: Ship a fill-in template, not a description of one

- "Report your verdict, the items you checked, and any blockers" is a description, and every producer will satisfy it in a different shape. Instead, put the literal template in the dispatch: the exact header lines, field names, allowed values, and one filled example.
- Use closed vocabularies for verdicts and severities. If the gate accepts `PASS`, `FAIL`, and `BLOCKED`, the template says so, and synonyms like "looks fine" or "mostly ok" are contract violations, not style choices.
- Name every field the gate reads, including the boring ones: batch or task id, round number, item count, producer identity. A missing id field is the kind of omission that only surfaces when the gate tries to match the report to the work.
- Version the template. When it changes, the version string in the header changes with it, so a report written against last week's shape is identifiable at a glance instead of failing mysteriously.

## Step 2: The producer self-validates before submitting

- Give the producer the same check the gate will run — a script, a schema, or at minimum a field-by-field checklist copied from the gate's actual requirements — and require running it before the report is submitted.
- A report that has not passed the producer's own validation is not submitted. This moves the rejection from "after the batch, discovered by waiting" to "inside the producer's turn, fixed while the producer still holds the context".
- Keep the validation mechanical. Format, presence, counts, and allowed values can be checked by code; whether the verdict is *right* cannot, and belongs to review, not to the format gate.

## Step 3: A rejection must be loud and owned

- When a gate rejects a report, that event needs a named owner whose job is to get a corrected report, and a visible signal to whoever is waiting on the batch. A rejection recorded only in a log file nobody reads is indistinguishable from silence.
- Silence itself needs a deadline. If a dispatched step has produced neither a report nor a rejection within a bound set at dispatch time, the coordinator treats that as a stall to investigate, not as work still in progress. Long quiet periods are a state to check, not a sign of thoroughness.
- The correction loop is narrow: the producer fixes the format and resubmits the same findings. A format rejection is never a reason to redo the underlying work or to reopen verdicts that were already accepted.

## Step 4: Lock accepted work out of later rounds

- When a batch goes through review rounds, record which items have cleared and freeze them. Later rounds re-examine only the items that changed, with the reviewers who raised the original objections.
- Without this lock, every round re-opens everything: cleared items collect new objections, the round count climbs, and the pipeline spends its time re-litigating finished work. In our runs, unbounded re-review was the other recurring stall — the format rejection stopped one batch outright, and re-review of already-cleared items stretched several others across extra rounds.
- Cap the rounds in advance. When the cap is reached, the remaining weak items are replaced or dropped by a rule decided beforehand, not by another round of debate.

## Boundaries and known blind spots

- A contract guarantees shape, not truth. A perfectly formatted report can still carry a wrong verdict, a fabricated count, or findings copied from a previous round. Format gates and content review catch disjoint failures; neither substitutes for the other.
- Templates drift toward the lowest common denominator. If every producer must fill every field, fields that only matter sometimes become boilerplate that nobody reads — and a field nobody reads will eventually be filled carelessly. Prune fields that no gate and no coordinator actually consume.
- The stall deadline needs calibration per pipeline. Too short, and slow-but-real work gets interrupted and restarted; too long, and the deadline detects nothing. Set it from observed step durations, and revisit it when the work changes.
- Closed vocabularies can hide real nuance. "Blocked on an external decision" and "blocked on a missing file" may both be `BLOCKED` to the gate, but they need different owners. Keep a free-text reason field alongside the closed verdict, and make the coordinator read it.

## Rollback

If the contract overhead starts costing more than the stalls it prevents — usually a sign it was applied to handoffs a human reads — narrow it rather than dropping it: keep the pinned template and self-validation for gate-consumed reports, and let human-facing summaries go back to free form. The one piece not to retire is the loud rejection: a pipeline that can fail silently will eventually do so at the worst available moment.
