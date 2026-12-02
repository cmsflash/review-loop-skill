---
name: review-loop
description: "Drive a PR or stack to green by iterating on automated feedback only: read Devin's inline findings and every failing CI check, measure re-review latency and wait it out, fix only what is verifiably correct, and hand judgement calls to the human. Never acts on review comments from a human account, even ones an agent posted on the human's behalf. Use when a PR has Devin comments, CI is red, Devin keeps commenting after every push, or a review backlog needs draining. Triggers: 'Devin commented', 'address the Devin review', 'CI is failing', 'fix the checks', 'run the review loop', 'loop until green', 'any new Devin comments'."
---

# Looping a PR stack to green on automated feedback

Devin re-reviews on every push and CI re-runs on every push, so a stack
converges by iteration, not in one pass. The loop is: push, wait, read the new
automated findings (inline review comments **and** failing checks), fix only
the ones that are verifiably right, push again. Anything that needs a
judgement call is collected and handed to the human at the end, not argued
with and not guessed at.

Devin and CI are signals, not oracles. Devin's findings have in practice been
mostly correct and occasionally wrong; CI failures are sometimes the
environment rather than the change. Verify each against the code before
changing anything.

## Human comments are out of scope — always

The loop acts on **automated** feedback only. A comment from a human account
is never addressed inside the loop, even when it is mechanical, even when it
looks trivially correct, and even when an agent clearly wrote it on the
human's behalf. What matters is the posting account, not the prose:

- `user.type == "Bot"` (Devin posts as `devin-ai-integration[bot]`) → in scope.
- `user.type == "User"` → **out of scope**. Collect it verbatim for the report
  and leave it untouched. Do not fix, reply, resolve, or react. This holds
  when the comment says an agent wrote it ("Suggestion from Codex (AI
  agent)", posted from a reviewer's account): the reviewer chose to post it,
  so it is theirs. Hand each such comment to the human as its own decision,
  one per comment; never group several into one item, and never treat one as
  a Devin-style finding.

Classify every comment before reading its content, so a persuasive human
comment does not slip through on merit:

```bash
gh api --paginate repos/<owner>/<repo>/pulls/<n>/comments \
  -q 'sort_by(.created_at) | .[] | "[\(.created_at)] \(.user.type) \(.user.login) \(.path):\(.line // .original_line)\n\(.body)\n---"'
```

The reason is scope, not ability: a human comment is a conversation the human
started with their teammate, and closing it out silently takes that
conversation away from them. Surface it; let them decide.

A PR table may count open threads as AI, Tricky AI and Human comments (the
`decisions-md` skill). That count never changes who acts: the loop handles
Bot-account threads only, whatever a table calls a thread.

## Reading Devin's findings

Findings are **inline review comments**, not issue comments. The issue endpoint
is empty; do not conclude a PR is clean from it.

Each PR in a stack is reviewed separately, so sweep every number, not only the
one just pushed. A resolved finding arrives as a **new comment** starting
`✅ **Resolved**:`, not as an edit to the original. Count open Bot findings by
excluding those:

```bash
gh api --paginate repos/<owner>/<repo>/pulls/<n>/comments \
  -q '[.[] | select(.user.type == "Bot") | select(.body | startswith("✅") | not)] | length'
```

Severity markers, most to least urgent: `🔴` `🟨` `🟡` `🔍`. `🟨` is the
security-flavoured one and is worth reading first even though `🔴` outranks it.
`🔍` is analysis, not a bug; it usually asks for a description or scope fix.

## Reading CI

Checks come from two APIs and `gh pr checks` merges them; read it first, then
drill into whichever failed:

```bash
gh pr checks <n> --repo <owner>/<repo>
gh api repos/<owner>/<repo>/commits/<head-sha>/status   -q '.statuses[] | select(.state != "success") | {context,state,description,target_url}'
gh api repos/<owner>/<repo>/commits/<head-sha>/check-runs -q '.check_runs[] | select(.conclusion != "success") | {name,conclusion,html_url}'
```

Read the failing job's **log**, not its summary line. A BuildBuddy `Build`
failure is a link to an invocation page; the runner log is on that page and
names the exact target and error.

Before fixing, decide whether the failure is the change or the environment:

- **Environment** when the same head, or a sibling head in the stack with the
  same tree, passed the same check, and the log names something outside the
  diff (a missing external repository, a stale snapshot, an `I/O error`
  under `bazel-out`, a timeout). Re-run it. On BuildBuddy the invocation page
  has a `Re-run` button; use that rather than pushing an empty commit, which
  would re-trigger every check and another Devin round. One clean re-run
  closes it; a second identical failure is no longer "environment".
- **The change** when the log names a file or target in the diff. Reproduce
  locally with the same command the CI step runs (read it out of the CI
  config — for this repo `buildbuddy.yaml`), fix, and push through the normal
  cycle.

A stack's **base** PR can fail a check its child passes with the same tree:
the two run on different runner snapshots. That is environment evidence, not
a reason to touch the base.

## Timing the wait

Both signals have latency and it varies. Measure it rather than assuming —
compare push time against Devin's status transitions and the checks' end
times on the PR at hand:

```bash
gh api repos/<owner>/<repo>/commits/<head-sha>/statuses --paginate \
  -q '.[] | select(.context == "Devin Review") | "\(.created_at) \(.state) \(.description)"'
```

Wait **twice the slowest observed latency**, and re-widen when a later round
runs slower. One stack ranged 1.4–4.7 minutes early and 7.3 minutes later, so
the wait grew from ~10 to ~15 minutes mid-loop. Under-waiting is the common
failure: a 5-minute wait calibrated on an early 2-minute sample missed a later
round and looked like "Devin is done".

A push is settled when, after a full wait, there are no new non-`✅` Bot
comments **and** every check has reached a terminal state. Do not call it
green while any check is still pending.

## Frozen artifacts

Some files in a stack are measured, not written: a prompt whose F1 was
recorded in the PR body, a schema pinned to an external table, a fixture that
is a copy of a real artifact. A finding against the *text* of such a file --
"this sentence contradicts that one", "this claim is false for half the set" --
is usually correct as prose and still not a fix to make: changing the file
invalidates the number the PR reports. Leave those findings open, say so in the
round report, and let the human decide whether a re-measurement is worth it.
Byte-compare the frozen file against its recorded version after every restack;
a rebase can change it without anyone intending to.

## Deciding what to fix

Fix now when the finding is mechanical and checkable: a wrong operator, a
falsy-value bug, an order-dependent test, an unhandled input shape, a CI log
naming a target in the diff. Reproduce the claim in a scratch script or a
failing test before editing.

Accumulate for the human when the finding implies a design choice: what a
partial reward should mean, whether one bad input should abort a batch, how
strict a new contract should be. These are cheap to list and expensive to
guess at. Each is a Tricky AI comment: the thread that manages the PR puts it
to the human as one decision per thread and lists the thread's id in
`_support/tricky_comments.json`, as the `decisions-md` skill describes. A
finding you fix, refute or answer is an AI comment and never a decision.

Do not argue with Devin: it re-reviews the code, not the conversation. Reply to
and resolve its threads as the push cycle below describes; never resolve a
human's thread.

## Fixing without creating new findings

A fix can be worse than what it replaced. On one stack, digesting a callable by
qualified name fixed cross-process instability and introduced a collision
across every lambda and `functools.partial` — a false match, which is silent,
in place of a false mismatch, which is loud. Devin caught it the next round.
On another, five consecutive rounds each found an edge case in the previous
round's fix to the same function; by the third, the right move was to redesign
the function around an authoritative key instead of patching the matcher.

Prefer refusing an input you cannot handle over guessing at it, and check
whether a strictness fix breaks callers relying on the previous looseness.

Mutation-check every fix, and pass `--nocache_test_results` to Bazel. A cached
green result will "pass" against mutated code and make a vacuous test look
real; two mutation checks in one session were invalid for exactly that reason.

## The push cycle for a stack

Run the loop stack-wise, one round across every PR, not PR by PR:

1. Pull `main`, then read every open finding on every PR in the stack before
   editing anything. A finding on an upper PR often belongs to a lower one --
   the file it names was introduced there -- and fixing it where it lives
   means the fix flows up through the restack instead of being repeated.
2. Fix bottom-up, on the branch that owns the code. Reproduce first.
3. Keep every branch at **one commit**: squash the fix into the branch's
   commit (`git reset --soft <parent> && git commit -F <message>`) and extend
   the commit body with what changed and why. A reviewer reads the body as the
   PR description; a "fixup" commit tells them nothing.
4. Restack upward, one branch at a time, with `git rebase --onto <parent>
   HEAD~1`. Resolve each conflict by hand -- `rerere` and a stale base will
   happily produce a merge that is syntactically clean and wrong (a
   self-dependent Bazel target, a hunk from both sides). Read every resolved
   file, not just the markers.
5. Run the test suite at **every** tip after a restack, not only the branch
   that changed. Then the repo's done-gate (format, lint, target coverage).
6. Push the whole stack in one submit (`gt submit --stack --force
   --no-interactive`), then the side branches. Record push time: it is what you
   measure the re-review latency against.
7. Wait for Devin and CI on the new heads (see Timing the wait), then repeat
   from step 1 until a round produces no verified finding and no failing check.

With Graphite, `gt modify --commit` on the owning branch and `gt submit
--stack` do steps 3 and 6; `gt restack` does step 4 but refuses branches that
are checked out in a worktree, which is where a stack usually lives. Without
Graphite, `git push --force-with-lease` the bottom branch, rebase each child on
its new parent, and push those with `--force-with-lease` too.

Retarget a PR's base before pushing its branch: pushing a base branch that
already contains a child's head makes GitHub mark the child **merged** and
delete it, and a merged PR cannot be reopened.

When a bottom PR merges mid-loop, `git pull --ff-only` `main`, rebase the next
branch onto `main` with `--onto`, re-point its tracking parent (`gt track
<branch> -p main`), and cascade. GitHub retargets the children's bases itself.
Check that the squash commit's tree matches your branch tip before trusting it
(`git diff --quiet <squash> <branch>`); other PRs land between your base and
the merge, so a non-empty diff is normal only when it touches files outside
your change.

A colleague's comment that a fix resolves gets exactly one reply -- `Done` --
and the thread resolved, in the same pass as the push that carries the fix.
Nothing else is posted on a human thread; the diff and the commit body carry
the explanation.

Devin's threads are resolved by you, not by Devin: it posts `✅ Resolved`
follow-ups only sometimes, and an open bot thread blocks the merge wherever
`required_review_thread_resolution` is on. Once a finding is addressed in
code, reply `Done` and resolve it; for a refuted or analysis-only finding,
reply with the one-line reason and resolve it. Verify each against the current
head first -- a thread anchored to unchanged lines is re-reported every round
even after the fix, so "still open" does not mean "still true".

## What actually gates a merge

Read the branch rules (`gh api repos/<o>/<r>/rules/branches/main`) and the
repo's own approval check before saying anything is mergeable. A ruleset with
`required_approving_review_count: 0` does not mean approvals are optional: an
`OWNERS`-style check-run (here `core/lib/owners/check_pr.py`, the `Owners`
status) can require a non-author owner's approval and is listed as a required
status check. Its approvals persist across pushes unless dismissed, and it only
runs for PRs based on `main`, so a mid-stack PR shows no status until the PR
below it merges and GitHub retargets it. Report the gate as the check's own
output states it ("Owners approval required"), not as you infer it.

## A merge is driven until it lands

From the moment a PR has everything it needs from the human (his greenlight
and, where the repo has one, his merge gate) until GitHub reads it `MERGED`
with a merge commit, one thread owns that merge and watches it actively. The
PR may be **running a step**; it is never left **stuck**. "Waiting on CI",
"waiting for the incident to clear" and "in the queue" are not states you may
report: name the step that is running and the evidence that it is moving.

Every few minutes, until merged, read and be able to state:

- GitHub's own verdict (`mergeStateStatus`). `CLEAN` is the only "mergeable".
  "Nothing is failing" is not: a **required check that is missing** blocks
  exactly like a failed one. Compare the checks present on the head with the
  required list of the base branch's rulesets and name the missing ones.
- For each check not done: does a check-run exist **for this head**, is it
  queued or running, and since when (the status history or the CI run's own
  page). Judge presence from the commit's check-runs; the
  `actions/runs?head_sha=` filter has returned an empty list for a head whose
  checks existed.
- For a PR in the merge queue: its entry's state and how long it has held it.

Act on the first sign of a stall, do not wait it out:

| Sign | What it usually is | Act |
|---|---|---|
| A required check absent 10 minutes after the push | The event that starts it was lost (a push during a provider incident) | Re-trigger: push the identical tree as a new commit (lease on the old head); a gate keyed on the diff survives that. Check the check appears within minutes |
| A check pending far past its usual time | Queued for a runner, retrying after a disconnect, or lost | Open the run and say which; re-run once if it is CI's own failure |
| `BLOCKED` with nothing failing and the gate confirmed | A missing required check, or an approval rule | Name it from the rulesets; never report it as "checks passing" |
| A provider incident is open | Maybe the cause, maybe not | Verify on this PR: do new events run for other PRs now, and does a run exist for this head? An incident explains a delay, not a missing run |
| The gate reads pending again | The head or the base changed | Tell the human at once, with the gate link |

Tell the human only what needs him (a gate to confirm again, an action only he
may approve). Everything else you investigate and fix yourself, and you report
what you found and did, not that you are waiting. A merge is reported as done
only with `mergedAt` and the merge commit quoted.

## Reporting a round

Give the human, each round:

- which Devin findings were fixed, and the evidence each was real
- which CI failures were fixed, and which were re-run as environment (with
  the invocation link and the passing re-run)
- the Tricky AI comments, by PR, each with its decision number
- **every human-account comment, verbatim and untouched**, by PR
- Graphite links (`https://app.graphite.com/github/pr/<owner>/<repo>/<n>`)

Say plainly when a finding was Devin catching a defect in one of your own
earlier fixes. That pattern is the signal the area needs human attention.
