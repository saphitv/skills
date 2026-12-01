---
name: bug-hunt
description: Autonomously find real user-facing bugs, reproduce them in the live UI, fix and review them, and deliver a babysat PR with before-and-after videos.
---

# Bug Hunt

Run end-to-end without asking the user questions or permission to run the app, browser, or recordings. Your only deliverable is a ready, babysat PR with real UI proof so the user can review and merge it themselves. Never merge the PR.

## 1. Find and vet bugs

- Fan out read-only subagents across the codebase (or the user's requested area) to look for real, user-facing bugs. Ignore style nits, speculative edge cases, and documented trade-offs.
- Verify each candidate in source yourself. Pick 1–3 high-confidence, related bugs that fit one focused PR on a new branch from the default branch.

## 2. Reproduce in the real UI (before editing)

- Follow the repo's verification guide (`verify-app` if present). Start the app and sign in through the real login flow using seeded/synthetic data.
- Drive the browser like a real user: real cursor clicks, typing, scrolling, and page reloads. Never fake states, bypass auth, mutate the DOM, or call internal APIs to reach or trigger the bug.
- Drop any bug you cannot reproduce this way.
- Record a **before** video for each confirmed bug, noting the exact role, locale, viewport, and URL. Keep temporary captures in `.tmp/` or `/tmp/` (never commit them).

## 3. Fix, test, and review

- Apply the smallest fix for each reproduced bug and add focused regression test(s) that fail without the fix.
- Run the repo's lint, typecheck, and test checks.
- Run the `sol-loop` skill to review and tighten the diff.

## 4. Record after videos and stitch

- Repeat each bug's exact setup (same role, locale, viewport, seeded data, and real cursor flow), including a reload to prove persistence, and record the **after** clip.
- Stitch each before/after pair sequentially into one H.264 `.mp4` (`fps=30`, `yuv420p`, `+faststart`) with a top-left label box (`Before` / `After`), e.g.:

```sh
ffmpeg -nostdin -hide_banner -loglevel error -y -i before.webm -i after.webm \
  -filter_complex "[0:v]fps=30,setsar=1,drawtext=text=Before:x=20:y=18:fontsize=24:fontcolor=white:box=1:boxcolor=black@0.78:boxborderw=8[a];[1:v]fps=30,setsar=1,drawtext=text=After:x=20:y=18:fontsize=24:fontcolor=white:box=1:boxcolor=black@0.78:boxborderw=8[b];[a][b]concat=n=2:v=1:a=0[out]" \
  -map "[out]" -c:v libx264 -preset fast -crf 19 -pix_fmt yuv420p -movflags +faststart out.mp4
```

- Upload each `.mp4` as a GitHub PR attachment using `scripts/upload-pr-attachment <out.mp4>` from this skill's directory (uses `gh` auth on `github.com`, no browser sign-in needed). Do **not** use `upload-file`, and do **not** open GitHub/GitCafe in a browser to ask the user to log in. If the upload script fails, keep the `.mp4` out of git and share/embed its local path directly in the final chat response instead.

## 5. File and babysit the PR

- Open a real (non-draft) PR using `file-pr`, structured with these sections:

```markdown
## Problem
<!-- Plain-language expected vs. actual behavior for each bug. -->

## Change
<!-- Brief summary of the fix (no implementation inventory). -->

## Proof
<!-- One line stating the shared role, locale, and viewport. -->

### <Bug title>

<uploaded before-and-after video URL>

## Verification
<!-- Observed real-app results, checks/tests run, and anything unverified. -->

## Preview
<!-- Short note on what to try in the preview. -->

Reviewed with sol-loop: <N> rounds with <model>. Sol verdict: approved
Created with <model> in <harness>.
```

- Monitor CI and review bots with `babysit-pr`. Fix real findings and CI failures, re-verify before pushing, resolve addressed threads, and rebase if needed.
- Stop once CI is green and review threads are settled. Do **not** merge; unwatch the PR before handing back.

## Final response

Keep the final message to: the PR link, a table of fixes with their video links (or local video embeds/paths if PR attachment upload was unavailable), and CI/review status.
