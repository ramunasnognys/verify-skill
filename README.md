# `/verify` — Runtime Verification Skill for Claude Code

A [Claude Code](https://claude.com/claude-code) skill that verifies a code change
works by **running the app and observing it** — not by reading code, running tests,
or typechecking.

## Installation

Clone this repo directly into your Claude Code skills directory as `verify`:

```bash
git clone https://github.com/ramunasnognys/verify-skill ~/.claude/skills/verify
```

Then, inside Claude Code:

```
/verify
```

To update later: `git -C ~/.claude/skills/verify pull`.

## What it does

Given a change (a diff, a branch, a PR, or "does X work?"), `/verify`:

1. Finds the scope of what changed.
2. Identifies the **surface** where a user meets the change (CLI, HTTP endpoint,
   GUI, library export, …).
3. Builds / launches the app and drives it to that surface.
4. Pokes at adjacent edge cases.
5. Captures evidence (stdout, response bodies, screenshots).
6. Returns a single verdict with file-cited findings.

## When to use it

- After implementing a feature, before pushing or merging.
- When a PR claims to do X and you want independent runtime confirmation.
- When you fixed a bug and need proof the fix lands at the surface the user
  actually touches.
- When CI is green but you don't trust that the *feature* works.

## When **not** to use it

- For a code review of structure / safety / style → use `/code-review` or
  `/review`.
- For a design audit of a UI → use `/design-review`.
- For systematic bug hunting on a deployed site → use `/qa`.
- For docs-only or types-only diffs → there's nothing to run; the skill reports
  `SKIP`.

## How to invoke

```
/verify
/verify <optional description of scope>
```

Examples:

```
/verify
/verify does the new --dry-run flag actually skip writes
/verify review this project find and fix any issues
```

## Core principle

> Verification is runtime observation. You build the app, run it, drive it to
> where the changed code executes, and capture what you see. That capture is your
> evidence. Nothing else is.

The skill **explicitly refuses to**:

- Run the test suite as "evidence" (that proves CI works, not that the change
  works).
- Run the typechecker as "evidence".
- Import a function and call it from a Python/Node REPL (that's a unit test you
  just wrote — the real callers end at a CLI, socket, or window; go there).

Tests in the diff are the *author's* evidence — not a surface. A tests-only PR
returns `SKIP`.

## How it picks a surface

| Change reaches      | Surface the skill drives                            |
|---------------------|-----------------------------------------------------|
| CLI / TUI           | terminal — type the command, capture the pane       |
| Server / API        | socket — send the request, capture the response     |
| GUI / web app       | pixels — drive under headless browser, screenshot   |
| Library             | the public export — `import pkg`, not `import ./src`|
| Prompt / agent config | the agent — run it, capture behavior              |
| CI workflow         | GitHub Actions — dispatch it, read the run          |

If the change is buried in an internal function, the skill follows its callers
outward until it reaches one of these surfaces.

## Workflow

1. **Find the change.** `git diff @{u}..` for branch state, `git diff HEAD` for
   uncommitted, `gh pr diff` for PRs. Diff is ground truth; any description is a
   *claim* about the diff.
2. **Get a handle.** Looks for `.claude/skills/verifier-*` or `run-*` first;
   otherwise cold-starts from README / `package.json` / `Makefile`. Timeboxes
   setup at ~15 min.
3. **Drive it.** Smallest path that makes the changed code execute:
   - Changed a flag → run with the flag.
   - Changed a handler → hit that route.
   - Changed error handling → trigger the error.
4. **Push on it.** Probes adjacent inputs the author probably didn't test: empty
   values, conflicting flags, malformed payloads, Ctrl-C mid-op, stale state,
   concurrent sessions.
5. **Capture.** Stdout, response bodies, pane dumps, screenshots — not "I observed
   that…".
6. **Report.**

## Output format

The skill returns a single structured block:

```
## Verification: <one-line what changed>

**Verdict:** PASS | FAIL | BLOCKED | SKIP
**Claim:** <what it's supposed to do — read from the diff>
**Method:** <how it got a handle, what it launched>

### Steps
1. ✅/❌/⚠️/🔍 <action on the running app> → <observation>
   <evidence: pane capture, body, screenshot path>

**Screenshot / sample:** <one frame a reviewer looks at>

### Findings
- ⚠️ <things worth interrupting for>
- <other observations, probe results, friction notes>
```

`🔍` marks a **probe** — a deliberate step *off* the claim's happy path, trying to
break it. A Steps list that's all ✅ and no 🔍 is a happy-path replay; the verdict
can still be PASS but the work was only half done.

## Verdicts

| Verdict     | Meaning |
|-------------|---------|
| **PASS**    | The app was run, the change did what it should at its surface. *Not* "tests passed" or "code looks right". |
| **FAIL**    | The app was run and the change doesn't do what it claims, or it breaks something else, or the claim and the diff disagree materially. |
| **BLOCKED** | The skill couldn't reach a state where the change is observable (build broke, dep missing, server wouldn't come up). Not a verdict on the change itself — comes with exact stopping point. |
| **SKIP**    | No runtime surface exists. Docs-only, types-only, tests-only changes. One line why. |

Rules:

- No partial pass. "3 of 4 passed" is **FAIL** until 4 pass or are explained away.
- When in doubt → **FAIL**. False PASS ships broken code; false FAIL costs one
  human re-look.
- Ambiguous output → **FAIL** with the raw capture attached; no interpretation.

## What "findings" should contain

Not just bugs. The skill is the only reviewer that actually *ran* the thing, so
anything that made it pause is worth surfacing:

- Bug / claim mismatch.
- Confusing error message on bad input.
- Slow response that wasn't documented.
- Default that seems wrong for the common case.
- Pre-existing breakage encountered while driving the surface.
- Probe that held: "🔍 `--from ''` → clean `error: --from requires a value`" —
  tells the author what was covered without them having to guess.

What the skill **won't** put in findings:

- Lint nits and style.
- Things visible from reading the PR page (red CI, review comments from other
  bots) — those are already in front of the reviewer.
- Speculation about code paths not exercised.

## Anti-patterns the skill avoids

| Anti-pattern | Why it's wrong |
|--------------|----------------|
| `pytest -q && echo PASS` | Re-runs CI; proves nothing about the change. |
| `tsc --noEmit && PASS` | Same — typecheck is CI's job. |
| `from mypkg import foo; print(foo(1))` | A unit test you just wrote — the real call site never ran. |
| Claiming PASS on a feature you couldn't actually drive | False confidence — should be BLOCKED. |
| Quoting another tool's verdict as your own observation | Not your observation; doesn't count as evidence. |

## Example invocations

```
# After implementing a new feature
/verify

# Verifying a specific claim
/verify does the new retry logic actually back off exponentially

# Whole-project sweep
/verify review this project find and fix any issues

# Verifying a PR
/verify gh pr 123
```

## Related skills

- `/code-review` — diff review for correctness, safety, structure. Static; doesn't
  run the code.
- `/review` — pre-merge PR review for SQL safety, trust boundaries, conditional
  side effects.
- `/qa` — systematic end-to-end testing of a deployed web app, with a fix loop.
- `/design-review` — visual / UX audit of a running UI.
- `/investigate` — root-cause debugging for a reported bug.

`/verify` is the "does this change actually work when you run it?" skill — distinct
from "is the code good?" (`/code-review`) and "are there any bugs on the site?"
(`/qa`).

## License

[MIT](./LICENSE).

---

> **Note:** This is a community reimplementation of the behavior of Claude Code's
> built-in `/verify` skill, authored as a standalone, installable, and editable
> skill. It is not an official Anthropic distribution.
