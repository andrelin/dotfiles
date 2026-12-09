---
name: reviewing-in-rounds
description: Read before reviewing your own plan or a branch this workflow built - even a small one, and even when the user only says "take a look" - and before resuming an interrupted review or judging whether a review process is working.
---

# Reviewing in rounds

`/reviewing-in-rounds plan <plan-file>` or `/reviewing-in-rounds code [<plan-file>]`; `code` with no plan reviews the
current branch. Rounds of fresh reviewers, one per lens, verified and fixed between rounds, logged in the plan.
First read `~/.claude/docs/review-lenses.md` (lenses, severity) and `~/.claude/docs/review-log.md` (log, findings
file, resuming, closing): their formats are literal.

## Before anything is written or renamed

1. **Whose work.** The user's when the evidence says so: a plan untracked or written in this session, or whose
   commits are all by `git config user.email`; a code review whose plan has a `Base:` line; a branch whose commits
   since the base are all by that email. Otherwise ask once — someone else's hands over to `reviewing-for-feedback`
   and stops, with nothing written.
2. **The level**, from `~/.claude/hooks/work-context.sh level`. At company and customer level, add `/plan-*.md` to
   `$(git rev-parse --git-path info/exclude)` before the first plan or review file is written.
3. **The name.** A plan not named `plan-*.md` at the repo root, or in the plans folder a `CLAUDE.md` above it names, is
   first moved to `plan-<stem>.md` there, never out of that folder (a stem
   already starting `plan-` kept as is): `mv` when untracked; when tracked, a copy, and tell the user the original is
   theirs to remove — a staged rename trips `implementing-plans`' clean-tree check.
4. **The bar, for a guard, parser or other security check:** get it into the spec before round 1 — which forms it
   must catch and which are accepted gaps — or the correctness lens keeps finding new bypass forms and the rounds
   don't converge.
5. **Resume or start**, per `review-log.md` § *Resuming*: an open question first, an interrupted round finished, a
   due re-evaluation run. A finished open section: say so and ask; on a yes, close it and start at round 1 — from the
   second close that day, the closed names gain `-<n>` before `.md`, `<n>` being that close's count for the day.
6. **Code only, the leftovers:** before round 1 of a fresh run, record the entries of
   `git status --porcelain -z --no-renames --untracked-files=all --` with the two pathspecs below (`| tr '\0' '\n'`)
   whose worktree column isn't blank — unstaged or untracked — as a `Leftovers before round 1:` line at the top of
   the findings file, so a resumed session has it too. Completion compares against it.

**A session end before `Done (code):`** in a code review of a plan
(the user wraps up, or the run stops part-way) follows `~/.claude/docs/session-end-save.md`.

## The inputs

- **The plan copy:** `<scratchpad>/reviewed-plan.md`, rewritten each round from the plan with every `## Review log (`
  section removed — for a code review too, which the plan-conformance lens checks the diff against. Pass its path,
  never the text: a pasted plan is one more thing to get wrong.
- **The diff,** for code, from the local clone at every level, never the platform: the working tree (staged, unstaged,
  untracked) against the base — the plan's `Base:` line, else the merge-base with a freshly fetched default branch,
  else ask. Always with `':(top,glob,exclude)plan-*' ':(top,glob,exclude)**/00-follow-ups-*'`; untracked files listed with
  `git ls-files --others --exclude-standard` under the same pathspecs.
  Where `reviewing-locally` fires too, take only its fetch, never its rebase, which a tree with uncommitted work can't take.

## A round

In a parallel wave, budget subagents: the 20-agent limit is shared by every session's reviewers,
so start a round's lenses in two batches rather than letting verifiers fail to launch.

1. **Reviewers:** one fresh Agent per lens of the kind's set, all in parallel, each with `model` set to this
   session's alias (`opus`, `sonnet`, `haiku`; a full model ID passes its family's). Each prompt, and nothing more:
   > You review one lens of `<scratchpad>/reviewed-plan.md` `[and the diff from <the git diff command>]` in `<repo>`.
   > Do not invoke any skill or open `plan-*` or `00-follow-ups-*` files in the repo. Change nothing in the repo;
   > run any experiment in a fresh `mktemp -d`, and delete nothing but that directory, by the path it printed.
   > A scratch repo there: `git init` in a Bash call of its own, then literal paths, never `cd "$var"` or `git -C`.
   > Lens: `<the lens's heading and questions>`. Severity: `<the scale for the kind>`. `[Out of scope: <§ What a
   > plan review leaves to the code>.]` Report every finding you see, each with a severity, the location, and the
   > failure scenario or requirement it breaks.
2. **Verifiers:** one fresh Agent per lens, given that lens's findings, the artifact and the scale, told to refute
   each: drop or downgrade only with a written refutation. Same prohibitions. Unsupported findings — no failure
   scenario, no requirement — are dropped, and in a plan review so is one the out-of-scope line covers.
   A plan lens that reported no `blocking` or `major` needs no verifier, since nothing it found gets fixed.
3. **Record** the verified findings in the findings file under `## Round <n>`, refutations beside theirs.
4. **Fix** every surviving `blocking` and `major`, and in a code review every `minor` too — yourself, or one fixer
   Agent told it may edit, makes no git writes, invokes no skill, and reports the paths it changed. Mark each entry
   `Fixed:`. **Leave the rest alone:** every fix is new text the next round reviews, and polishing a plan or its
   wording is how a review stops converging.
5. **Code only:** run the project's tests. A failure is a `blocking` finding of this round; record it, fix it, rerun.
6. **Log the row.** Then, if the review isn't finished and the round is 3, 6, 9, … of a plan or 15, 20, 25, … of
   code, the re-evaluation.

**Done** when a round's verified findings hold no `blocking` or `major`, and in a code review its minors are fixed:
write `Done (<kind>):` with the round and the unfixed findings' ids. Final — those last fixes are not re-reviewed.
**Weight goes on the code review:** a plan is reviewed to be sound and small enough to learn from, and the bugs are
found in the code it becomes, so a plan review that keeps finding detail is reviewing the wrong artifact.

## Re-evaluation

A fresh Agent, no skills, no edits, reads the log and the findings file and recommends one of: continue as is,
change a lens, or a user decision. Log it. The first two are applied and the loop goes on; a user decision stops the
run with the question logged. Always a user decision: a change to the severity scale, two lenses in conflict over what
the spec requires, and stopping because the remaining findings don't affect correctness or the requirements.

## Completion of a code review

1. **Stage** the paths the fixes changed: the leftovers now that weren't leftovers before round 1, never `plan-*`.
   One that was a leftover both times stays unstaged, and the report names it.
   A session end during the review may already have committed fixes (`session-end-save.md`): those are no leftovers.
2. **Pathspecs:** each task's Files list (`writing-plans` § *What each task carries*) intersected with
   `git diff --cached --name-only --no-renames`, so a rename's deletion is kept. One commit per task when every pair
   of lists is disjoint, a fix outside every list going with the last task; else one commit of them all. No plan:
   one commit of `git diff --cached --name-only --no-renames`.
3. **If `git diff -- <paths>` is non-empty, stop** and list those paths: `git commit -- <paths>` would take their
   unstaged edits too.
4. **Personal and company:** offer the commit, run it only on a yes — one recorded in the plan's `## Approvals`
   counts. **Customer:** draft it for the user.
   **Company, no plan, on the default branch:** offer none, and say the company bar wants a branch.
   **Nothing staged** (session-end commits already hold every task): offer and run no commit.
5. **Flip the plan's `Final code review` row** to ✅ DONE, the `Done (code):` round in its notes.
6. **After the commit runs** — yours on a yes, or the drafted one once the user says it ran — delete every
   `refs/checkpoints/<branch>/*` with `git update-ref -d`. A declined commit keeps them, and the report says so.
7. **With a plan,** once the commit has run, or when there was nothing to commit,
   run `ai-log record <plan-file>` and do what it prints, without asking:
   the user's standing yes of 2026-11-05 covers `record` and `note` writing to their private log repo, at every level.
   A failure goes in the report and never undoes the commit. A declined commit records nothing.
8. **Landing:** a branch holding session-end commits lands by a squash-merged PR, never a fast-forward or a local merge, whatever
   `finishing-a-development-branch` offers. Before any branch merges, a tracked plan goes in a `git rm -f` commit (`session-end-save.md` § *Landing*),
   offered and run only on a yes like step 4's (one in `## Approvals` counts), drafted at customer level.
9. **The report** names the changed files no verified finding touched — where the user's own read should start.
10. Then `filing-learnings`, before reporting the review done.

## Red flags

| Thought | Reality |
| --- | --- |
| "One more round will settle it." | Past round 3 of a plan or 15 of code, that is the re-evaluation's call. |
| "The plan doesn't say which test covers this edge case." | The implementer writes it and the code review judges it. |
| "This major is really a minor." | Only a verifier's written refutation downgrades. Downgrading to end the loop hides it. |
| "Tell round 2 what round 1 found, to save time." | A reviewer primed with findings re-finds them and misses the rest. |
| "Only report serious issues." | Models follow a threshold literally and recall drops. Filtering is the verifier's job. |
| "Reuse the round-1 reviewer, it knows the plan." | It knows its own earlier reading. Every round is fresh agents. |
| "The PR's diff view is quicker." | The local clone, every level. The platform's diff has its own base. |
| "Give the reviewers the findings file for context." | Then they review the findings, not the artifact. |
