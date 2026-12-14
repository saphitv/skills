# Agent skills

Personal skills for Codex and Claude Code. The current profile installs the nine skills from [Theo Browne's tstack](https://github.com/t3dotgg/tstack), the locally maintained `upload-file`, `bug-hunt`, `hill-climb`, and `mobile-check` skills, pstack’s `statechart` skill, Matt Pocock’s `retro` skill, and shadcn’s `improve` skill.

## Active skills

| Skill | Purpose |
| --- | --- |
| `full-send` | Complete, validate, review, file, monitor, and merge a PR. |
| `full-stop` | Prepare a PR for the user to merge. |
| `council` | Request reviews from Claude Opus 5.5, GPT-6.3 Astra, and Gemini 4 Neon when available. |
| `sol-loop` | Repeat reviews with GPT Sol until agreement. |
| `file-pr` | File a concise PR focused on the problem. |
| `takeover` | Finish an existing PR, branch, or agent thread while preserving contributor credit. |
| `babysit-pr` | Monitor CI and reviews and address valid findings. |
| `modernize` | Rebase an old PR and assess whether it is still needed. |
| `leaving-pr-comments` | Format agent-authored GitHub comments. |
| `upload-file` | Upload a requested file with the existing `upload` command. |
| `retro` | Review a coding session and suggest improvements to the agent environment. |
| `statechart` | Check a TLA+ model and draw its states and shortest bug paths as Mermaid. |
| `improve` | Audit a codebase and write self-contained implementation plans for other agents. |
| `bug-hunt` | Autonomously find real UI bugs, record before/after videos, and deliver a babysat PR. |
| `hill-climb` | Iteratively improve code, UI, or writing on the current branch using blind A/B comparisons. |
| `mobile-check` | Read-only mobile UI review of touched pages at iPhone SE size with screenshots. |

[`profiles/current.txt`](profiles/current.txt) selects all sixteen skills. [`profiles/tstack.txt`](profiles/tstack.txt) selects the nine upstream skills. [`profiles/default`](profiles/default) selects `current`.

Council defaults to Claude Opus 5.5 and GPT-6.3 Astra, both at `high` effort. Use `council 9` to request a score of at least 9/10 from each reviewer. Gemini 4 Neon joins automatically when available, preferring local Antigravity and falling back to a linked environment if local Antigravity cannot run it. Explicitly named council members or effort settings override these defaults. The council reports unavailable members and resolves provider account IDs from the live catalog on each machine.

## Install

Run the installer from a checkout of this repository:

```sh
./scripts/install.sh status
./scripts/install.sh
./scripts/install.sh status
```

It installs into `$CODEX_HOME/skills` and `$CLAUDE_CONFIG_DIR/skills`, defaulting to `~/.codex/skills` and `~/.claude/skills`. Existing copies of selected skills are replaced. Use `--profile tstack` for the upstream skills alone, `--profile all` for every active skill, or pass explicit skill names.

The installer preserves unrelated skills. After reviewing status, remove stale copies previously managed by this installer with:

```sh
./scripts/install.sh prune --yes
```

Unmanaged skills require separate review and removal. Keep backups outside every agent's skill discovery directory. When `~/.agents/skills` contains links to the installed Codex skills, update those links when changing the selected collection.

The machine-specific `.agent-skills.lock.json` records destinations, file hashes, executable bits, and source revisions. It remains untracked. New skills are available on the next turn.

## Security audit trial

`security-audit-testing` is an experimental copy of [Cloudflare's security-audit skill](https://github.com/cloudflare/security-audit-skill), pinned to [`c1c8a8c1471069fb0e188eeaff69b8e8db6564a8`](https://github.com/cloudflare/security-audit-skill/commit/c1c8a8c1471069fb0e188eeaff69b8e8db6564a8). It retains the complete upstream workflow, references, schema, validators, and tests. Only the discovery name, description, provenance note, and UI metadata are adapted for the trial.

Install just the trial in Codex and Claude Code. These commands select the normal Codex home explicitly so install and removal use the same paths even in a T3 session with a symlinked `CODEX_HOME`. Substitute a custom home consistently if needed.

```sh
CODEX_HOME="$HOME/.codex" ./scripts/install.sh security-audit-testing
```

[`profiles/security-testing.txt`](profiles/security-testing.txt) selects the normal collection plus the trial. Use `CODEX_HOME="$HOME/.codex" ./scripts/install.sh --profile security-testing` to install that whole selection. The default remains `current`; a normal install does not add or reinstall the trial.

On the next turn, try `Use $security-audit-testing for a quick security audit of <repo or subsystem>`. Full audits require subagents, Node.js, and the upstream OS-enforced sandbox controls for target-code execution. Source review can proceed when execution is unavailable; the report must disclose the resulting validation gaps.

To remove the installed trial and return to the normal selection:

```sh
CODEX_HOME="$HOME/.codex" ./scripts/install.sh status --profile current
CODEX_HOME="$HOME/.codex" ./scripts/install.sh prune --profile current --yes
```

Prune removes installer-managed copies outside `current`, including this trial; it preserves unmanaged skills. Inspect status for any other stale managed entries before pruning. The repository copy stays available for reinstalling. Revert the trial's import commit as well if you want to discard it from the collection entirely.

Other sources checked on 2026-11-04:

- [Trail of Bits skills](https://github.com/trailofbits/skills) includes focused tools such as `differential-review`, `variant-analysis`, and `fp-check`. These are useful candidates for later trials, rather than a single replacement for Cloudflare's repository-wide workflow.
- [Sentry security-review](https://github.com/getsentry/skills/tree/main/skills/security-review) provides a focused file/diff review. Its current instructions include a blanket exclusion for authenticated code paths and unconditional pattern-based flags; review those rules before adopting it for access-control audits.

## Agent feedback pilot

`agent-feedback` is an optional, locally maintained pilot skill that stays outside [`profiles/current.txt`](profiles/current.txt) and [`profiles/default`](profiles/default). During normal coding, it auto-discovers when an agent hits concrete, unexpected, recurring, or costly tooling, documentation, setup, or shared workflow problems, checks reviewed hints via `search_known_issues` when available, and sends one concise best-effort `report_issue` report without changing task scope or blocking work.

Install just the pilot in Codex and Claude Code:

```sh
CODEX_HOME="$HOME/.codex" ./scripts/install.sh agent-feedback
```

A normal install continues to use `current` and does not add or reinstall the pilot. To remove the installed pilot, inspect the status first. Pruning removes **all** stale managed entries. Only proceed if the pilot is the sole stale skill or you also intend to remove the others.

```sh
CODEX_HOME="$HOME/.codex" ./scripts/install.sh status --profile current
CODEX_HOME="$HOME/.codex" ./scripts/install.sh prune --profile current --yes
```

## Requirements

- An authenticated GitHub CLI, `gh`, for PR workflows.
- Python 3 for the upstream `babysit-pr/scripts/pr-wait` helper and the update checker.
- Access to the requested models for `council` and `sol-loop`. T3 Code supports these through `delegate_task`.
- The existing `upload` command and its machine-local configuration for `upload-file`. Credentials are not stored here.

## Update skills

[`upstreams.json`](upstreams.json) records one update source for each active skill. The nine tstack skills track `t3dotgg/tstack`; statechart tracks `cursor/plugins` under `pstack/`; retro and its bundled writing guide track `mattpocock/skills`; improve tracks `shadcn/improve`; the optional security audit trial tracks `cloudflare/security-audit-skill`; `upload-file`, `bug-hunt`, `hill-climb`, `mobile-check`, and the optional `agent-feedback` pilot are maintained locally.

1. Run `python3 scripts/check-upstreams.py` to find upstream changes.
2. Review every changed tracked path, including supporting scripts and the license. Preserve local adaptations recorded in the map.
3. Update the active skill files and advance `reviewed_commit` only after review. Keep the upstream MIT license in each imported skill.
4. Run `python3 scripts/check-upstreams.py --validate`, `./tests/install_test.sh`, and `python3 -B -m unittest discover -s tests -p '*_test.py'`.
5. Commit and push the change. On each machine, pull the repository, inspect installer status, install, and verify status again.

Installation profiles select skills; they do not define update sources. Add or remove map entries whenever skills enter or leave `skills/active/`.

## Previous collection

[`poteto/`](poteto/) preserves all 82 previous skill directories, including the former active, disabled, and archived collections. It also preserves their README, profiles, update map, installer tests, and P3 setup helper. The original `upload-file` is retained there as part of the snapshot and copied unchanged into the active collection.

The installer reads only `skills/active/` and never installs from `poteto/`. The old P3 profile and setup command are archived. Do not point an agent's skill directory at this repository or recursively install its archive.

## Credits

The nine tstack skills are by Theo Browne, under the [MIT license](skills/active/full-send/LICENSE). They were imported from commit `92e38e2cf677a84a142e8df296861c588542135c`, with the license bundled in every skill. The reviewed commits and local adaptations are recorded in [upstreams.json](upstreams.json). The adaptations configure the council's reviewer lineup and make babysit-pr resolve review threads after their findings are fixed, checked, and pushed.

`upload-file` is the existing locally maintained utility. Historical author credits, licenses, and adaptation notes remain in `poteto/`.

`security-audit-testing` is by Cloudflare, Inc., under its bundled [MIT license](skills/active/security-audit-testing/LICENSE). Its source revision and trial adaptations are recorded in `upstreams.json`.

## Statechart

`statechart` is by Lauren Tan, imported from `cursor/plugins` at `2776ddd2355d6d6c8747d3964600f28daf62f049`, with its [MIT license](skills/active/statechart/LICENSE). The full workflow, renderer reference, executable helper, and test corpus are retained. Codex metadata preserves explicit invocation.

Read [the skill](skills/active/statechart/SKILL.md), then try `Use $statechart to model <flow or protocol> and show the shortest path to each broken rule.` It needs mise and Node 22.18–22.x, Node 23.6+, Bun 1.1.5+, or Deno 2+. Its first run downloads pinned Java and TLC through mise; image rendering uses Pele as described in the bundled reference.

## Retro

`retro` is by Matt Pocock, imported from `mattpocock/skills` at `4ae2317ddb22b046e26455e4f9c9b3aaaf62212d` with its MIT license. The writing-for-agents dependency is bundled as a reference so both Codex and Claude can read it without a separate skill installation. Invocation remains explicit.

## Improve

`improve` is by shadcn, imported from [shadcn/improve](https://github.com/shadcn/improve) at `cac56e1ebd3c279aa9153616cfeac7b174ab90f9`, with its [MIT license](skills/active/improve/LICENSE). The upstream skill and all three reference guides are unchanged.

Try `Use $improve quick` for an audit or `Use $improve plan <description>` for a self-contained handoff plan. The advisor writes plans without editing source code; the `execute` variant requires a host that supports executor subagents in isolated worktrees.
