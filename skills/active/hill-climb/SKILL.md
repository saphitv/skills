---
name: hill-climb
description: >-
  Use when the user says "hill climb" to iteratively improve code, UI, writing,
  or other qualitative artifacts using blind A/B pairwise comparisons instead of
  absolute scores.
---

# Hill Climb

Iteratively improve a target by measuring **rate of improvement** between pairs
of versions instead of asking models for absolute scores (which anchor around
6–8 and stall).

## Branch & PR Rules

- **Stay on the current branch/worktree of this thread.** Never create, switch
  to, or push extra branches.
- Base all work on the current `HEAD` (or current files if not in git). Never
  rewrite or alter commits from before the climb started.
- If a PR is opened or updated, it must use this thread's branch.

## Roles

Keep three roles separate (fresh subagent context per role) so no agent juggles
two goals at once:

1. **Orchestrator (you):** Runs the loop, manages baselines and commits,
   randomizes `A`/`B` labels, keeps or drops changes, and decides when to stop.
   Never grades.
2. **Climber:** Fresh subagent whose only goal is to make the best improvements
   it can against the criteria.
3. **Comparer:** Fresh subagent whose only goal is blind pairwise judgment
   (`A` or `B`, and by how much).

> **Model diversity (optional):** If multiple model families are available, pair
> a different family for the Comparer than the Climber and alternate across
> rounds to cancel out each family's blind spots.

## Scale

The Comparer picks the better option (`A` or `B`) and rates the improvement
margin on a 4-step scale:

- `no real difference`
- `a sliver`
- `a real piece`
- `most of it`

## Workflow

### 1. Setup

- Confirm the **target** (files, UI, copy, prompt, etc.) and **criteria** (a
  few concrete principles if subjective).
- Ensure a clean starting point on the current branch (do not discard unrelated
  user changes). Record the starting `HEAD` (or snapshot) as the baseline.
- Cap rounds at 5 by default unless the user specifies otherwise.

### 2. Each Round

1. **Climb:** Dispatch a fresh Climber from the current baseline.
   - Ask for small, atomic, non-overlapping improvements — each as its own
     commit directly on the current branch (no new branches).
   - Run relevant checks/tests on candidates; drop anything broken before
     comparing.
   - *(Simpler fallback for overlapping edits or non-git targets: test one
     atomic candidate at a time against the current baseline — keep it if it
     wins, otherwise revert/restore before trying the next.)*

2. **Compare (blind A/B):** Walk the round's commits in order. For each commit
   vs. its parent:
   - Randomly assign parent and child to **`A`** and **`B`**.
   - Send both versions as **snapshots** (files, excerpts, or screenshots) to a
     fresh Comparer. Never send a before/after diff, commit messages, round
     numbers, or any hint of which version is newer.

3. **Keep or Drop:**
   - **Keep** if the child wins by at least **`a sliver`**.
   - **Drop** if the parent wins (regression) or the margin is
     **`no real difference`**.
   - Rebuild only the kept commits from this round cleanly onto the round's
     starting baseline on the **same branch** (dropping any later commit that
     depends on a dropped one). Never touch commits from before the climb.

4. **Stop Check:**
   - **Stop** when no changes are kept, or when most changes in the round do
     not exceed `a sliver` (rate of improvement is near zero — close to the
     peak), or when the round cap is reached.
   - Otherwise, start the next round from the updated baseline.

## Subagent Prompts

### Climber

```text
Goal: Improve <target> according to: <criteria>.
Make small, atomic, non-overlapping improvements directly on the current branch,
one commit per improvement. Do not create or switch branches.
Do not score your work or worry about stopping. Just make it as good as possible.
```

### Comparer

```text
Compare Option A and Option B against these criteria: <criteria>.
Pick which option is better and by how much, using ONLY this scale:
- no real difference
- a sliver
- a real piece
- most of it

Reply with:
WINNER: A | B | TIE
MARGIN: no real difference | a sliver | a real piece | most of it
REASON: <1-2 sentences>
```

## Notes

- **Stuck at a local maximum?** If improvements flatten out before the result
  feels right, do not force more rounds — try a genuinely different approach or
  refine the criteria.
- **Keep a brief round log:** Summarize each round's candidates, blind verdicts,
  kept/dropped decisions, and why the climb stopped.
