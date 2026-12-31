# Read-Back Verification: "Tool Said Success" Is Not Done

An agent that reports "saved", "deployed", or "fixed" based on a tool's success message is reporting its intention, not the state of the world. The write can land in the wrong place, land partially, be overwritten by a later step, or succeed against a stale copy — and the success message looks identical in every case. The failures this produces are quiet: a note the agent swore it recorded is not in the file when someone looks; a page reported as updated still serves the old version; a delivery of five items arrives as four, and the missing one is discovered by the recipient.

The fix is a habit, not a framework: before claiming a result, read the result back from where it is supposed to live, through a path independent of the one that wrote it, and compare it against what was intended — item by item, not by overall impression. This comes from production agent work where failures of each kind above showed up in real batches, and where read-back checks caught the next several before the user did.

## When to use it, when not to

Use it whenever an agent makes a claim someone will act on: a file saved, a setting changed, a deployment live, a message sent, a batch delivered complete, a number reported. The higher the cost of the claim being wrong, the less optional the read-back is.

Do not use it as a substitute for judgment. Reading back confirms the artifact exists and matches the plan; it says nothing about whether the plan was good. And do not read back through the same cached view that produced the claim — re-fetching your own summary verifies nothing.

## Step 1: State the claim as a checkable fact before acting

- Write the intended end state in concrete terms first: which file, which fields, how many items, what values, visible where. "Update the notes" cannot be verified; "the notes file contains a new section with these three lines" can.
- For counts, decide the expected number up front. The silent losses we kept hitting were count losses — one item of a batch missing, one attachment of several not uploaded — and they are invisible unless someone compares against an expected total.
- If you cannot state how you would check it, you do not yet know what you are doing. That is the moment to clarify, not after the write.

## Step 2: Read back from the destination, not the receipt

- After writing a file, open the file and look at the relevant lines. After changing a setting, query the setting. After deploying, load the live page — not the local build, not the deploy log. The receipt proves a request was accepted; only the destination proves the state.
- Use an independent path where one exists: a different tool, a fresh fetch, the public URL instead of the admin preview. Independence matters because a recurring failure is writing to the wrong target — a similarly named file, a staging environment, last week's copy — and the writing tool will happily confirm success against the wrong target every time.
- Check identity before content: confirm you are looking at the right file, account, environment, or record. A correct-looking result on the wrong target is still a failure, and it is the kind that survives casual checks.

## Step 3: Compare item by item, and count out loud

- Walk the intended list against the actual list. For batches, enumerate: item 1 present, item 2 present, … item N present. Summaries hide missing items; enumeration exposes them.
- When reading screenshots or long outputs, read all of it before concluding. A stitched or paginated view can repeat one section and omit another, and a conclusion drawn from the first screen ("six items, all good") can be exactly wrong about the total. If the total matters, count from the source list, not from the picture of it.
- Verify numbers by recomputing or re-reading the source, never by copying your own earlier figure. A number repeated from your draft is one number, however many places it appears.

## Step 4: Treat subagent and tool reports as claims, not evidence

- "Fixed", "passed", and "done" from a subagent, a script, or a previous session are claims to verify, not facts to relay. Ask for the artifact — the file, the output, the link — and check the artifact itself. A report about work is one more thing that can be wrong in the same quiet ways.
- This applies to your own past claims too. Before building on "we already set that up", read the current state. Configurations get reverted, records get overwritten by later processes, and memory — human or agent — describes the intended state more reliably than the actual one.
- When verification is impossible — no access to the destination, the check itself fails — say so in the report: "written, not read back because X". An unverified claim labeled as unverified is useful; the same claim labeled as done is a trap for whoever acts on it.

## Step 5: Report the verification, not just the result

- A good completion report names what was checked and how: "saved and read back, three new lines present", "live page loaded, new version visible", "five items delivered, counted five at the destination". This lets the reader calibrate trust and spot the one claim that was not checked.
- Report discrepancies before successes. If the read-back shows a partial result — four of five items, old value in one field — that is the headline, with what will be done about it. Burying it under the parts that worked teaches readers to stop trusting the successes too.
- Keep the check proportional. A one-line note needs a glance; a deployment, a payment, or anything irreversible needs the full independent read-back. Proportionality is about effort, not about skipping: the glance still happens.

## Boundaries and known blind spots

- Read-back verifies state at a moment. It cannot promise the state persists — another process can overwrite, expire, or revert it later. For state that must hold over time, schedule a re-check or monitor; do not stretch a one-time read-back into a guarantee.
- It verifies presence and match, not correctness of content. A file can contain exactly the lines intended and still be wrong. Pair read-back with review where quality matters; the two checks catch disjoint failure sets.
- Independent paths can share a hidden dependency — the same cache, the same replica lag, the same wrong account selected in both tools. When a result matters enough, vary the path more aggressively: a different network, a logged-out view, the raw record instead of the rendered one.
- Verification itself can be gamed by habit: opening the file and not actually looking, counting to the expected number instead of counting what is there. The enumeration in Step 3 exists to make the check physical. If you find yourself "verifying" faster than you could possibly have read, you are performing the ritual, not the check.

## Rollback

If read-back checks start costing more than the failures they catch — usually a sign they are being applied uniformly instead of proportionally — do not drop them. Tier them: full independent read-back for irreversible or user-visible claims, a glance for internal reversible ones, and record which tier each recurring task uses. To retire a check entirely, first look at whether it has caught anything in its lifetime; a check that has caught a real discrepancy even once has paid for a long run of glances.
