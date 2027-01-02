# Flat Dispatch: No Relay Layer Between Coordinator and Workers

In a multi-agent pipeline, an expensive layer can be the one that does no work: a relay coordinator that receives tasks from the lead, forwards them to workers, collects their reports, and forwards those back. It looks like organization. In practice it is a silent failure point. When a worker's report is rejected by a gate, or a worker finishes and waits, the relay is the only party who knows — and if the relay itself goes quiet, the lead sees a pipeline that is simply "still running."

We hit this twice in one production line. In the first case the actual production took about 15 minutes and the batch then sat for roughly 80 minutes because a report format was rejected and the relay never surfaced it. In the second, production took about 8 minutes and the closing step went silent for about 35. Both times the work was done; what failed was the forwarding. The fix that held was not a better relay. It was removing the relay: the lead dispatches workers directly, receives their reports directly, and runs the closing gate itself.

## When to use it, when not to

Use flat dispatch whenever one lead can hold the whole batch in view: a handful of workers, a known set of steps, reports the lead actually reads. That covers many agent pipelines people build, including ones that feel big because each worker's task is long.

A relay earns its place only when the lead genuinely cannot address the workers — different trust boundaries, different machines or accounts, or a fan-out so wide that direct tracking is itself the bottleneck. "It keeps things tidy" is not such a reason. Tidiness that hides state is a cost, not a feature.

## Step 1: The lead dispatches and receives directly

- Every worker gets its assignment from the lead and returns its report to the lead. No intermediary rephrases the task on the way down or summarizes the report on the way up; rephrasing loses constraints, and summarizing loses the exact counts and verdicts the lead needs to check.
- The lead runs the gates and the closing step itself. If closing is a script, the lead runs the script and reads its output; delegating "run the gate and tell me if it passed" recreates the relay in miniature.
- Keep the worker count at what the lead can track by name. If a batch needs more workers than that, split the batch into sequential groups the lead dispatches one after another, rather than adding a layer to hold the overflow.

## Step 2: Silence is a state with a deadline, not a sign of work

- At dispatch time, set an expected duration bound for each worker, based on how long similar steps actually took before — not on hope. When the bound passes with neither a report nor an error, the lead treats the step as stalled and investigates. It does not wait longer to be polite.
- A worker that is blocked must say so in a report-shaped message: what it finished, what it is waiting on, and who can unblock it. "Still working" with no artifact and no blocker named is indistinguishable from a dead process.
- The lead reports progress outward on the same clock. A human watching a long pipeline cannot tell a healthy 30-minute step from a dead one; a short status at each step boundary — dispatched, reports in, gate result — costs almost nothing and prevents the human from having to ask whether anything is alive.

## Step 3: When a step stalls, the lead claims it

- The lead does not send a message into the silence and resume waiting. It checks the artifacts the step was supposed to produce: if they exist and are complete, the lead closes the step itself and records that the report never arrived; if they are partial, the lead re-dispatches only the missing part, to a fresh worker, with the partial state named in the assignment.
- Record every stall with its real numbers: how long production took, how long the silence lasted, and which handoff swallowed the signal. Two recorded stalls with the same shape are an architecture problem; one is an anecdote. Our two stalls had different triggers — a rejected report format in one, a silent closing step in the other — but the same hiding place: the relay was the only party positioned to surface either, and it surfaced neither. That shared hiding place is what made removing it a decision instead of a guess.
- Do not let a recovered stall count as a success in the batch record. The batch shipped, but the pipeline failed; writing it down as a normal run guarantees the same silence next time.

## Step 4: Verify the flattening actually happened

- Declaring "we dispatch flat now" changes nothing if the old habit survives in practice. Check the next few runs mechanically: who sent each assignment, who received each report, who ran the gate. If any of those answers is an intermediary, the relay is still there whatever the process document says.
- Watch the end-to-end time, not just the production time. In our line, production was never the slow part; batches that took 8–15 minutes to produce took 40–95 minutes to deliver. After we changed two things at once — flattening dispatch and pinning report formats — the next same-size batches (same item count, same review steps) delivered in about 8–9 minutes total. Because both changed together, we cannot credit either one alone; what the numbers do show is that the silence, not the production, was where the time went. The number to defend is door-to-door.

## Boundaries and known blind spots

- Flat dispatch concentrates load on the lead. The lead's context becomes the bottleneck: it must hold every assignment, every report, and the gate state. For very wide fan-outs this is a real limit, and the honest fix is smaller batches or a second lead with its own batch — not a relay that pretends the load is distributed while the decisions still funnel through one place.
- Direct reports are verbose. Workers reporting to the lead send full findings, not summaries, and the lead pays to read them. That cost is the point — the lead cannot check what it cannot see — but it means report contracts (pinned format, closed verdicts) matter more, not less, once the relay is gone.
- A stall deadline calibrated on fast steps will false-alarm on legitimately slow ones, such as a worker waiting on an external service. Set bounds per step type from observed durations, and let a worker extend its own bound once, explicitly, with a reason.
- Flattening does not fix bad assignments. If workers stall because the task was underspecified, removing the relay only makes the confusion arrive faster and more visibly — which is still an improvement, but a different fix is needed.

## Rollback

If flat dispatch overloads the lead — reports going unread, gates run late, batches queuing behind the lead's attention — do not quietly reintroduce a relay. Split the work into independent batches each with its own lead, or reduce worker count per batch. If a relay truly must return for a trust-boundary reason, give it the two duties whose absence caused the stalls: a hard deadline to surface any rejection or silence to the lead, and a named owner for every stalled step. A relay without those duties is the original failure with a new name.
