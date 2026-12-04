# Claude learnings

This file contains random learnings related to how to use Claude. Main resource is https://code.claude.com/docs/en/overview

Initial version: 4.12.2026
Edited: 4.12.2026

## What you can stop doing

Every one of these was good advice when it was written. Most were workarounds for something the model couldn't reliably do yet, and the models have since caught up. If a few are still habits, here's why it's safe to drop them.

| The old advice | Why it's gone |
| :- | :- |
| The context window is your main constraint, manage it aggressively | Most current models have a 1M-token window and compaction happens on its own, so running out is rare. `/clear` between tasks is still worth doing, because a focused context gets you better answers and costs less. |
| Add IMPORTANT or ALL CAPS to instructions Claude keeps missing | Older models sometimes needed the emphasis. Current ones follow a plainly worded line, and piling on emphasis mostly makes Claude over-apply the rule. If it's a rule that can't bend, turn it into a hook or a deny rule. If the line is getting lost in a long file, the file needs to be shorter. |
| Use subagents to protect your context window | Running out of context is rarely the problem anymore. Subagents are still great for parallel work, keeping noisy output out of your way, and independent review, but each of those costs extra tokens. |
| Delegate to a subagent for a better answer | Handing the same task to a subagent doesn't make the answer any better. A fresh reviewer does help, because it hasn't seen your reasoning, which is a different thing from delegating. |
| `think hard`, `think harder`, `be thorough` in the prompt | Effort is the control for that. Those phrases are ordinary prompt text that nudges Claude within its effort setting rather than keywords that raise it. `ultrathink` still works: it asks for deeper reasoning on that single turn without touching your effort setting. |
| Tell Claude to keep going, loop until done, don't be lazy | Current models usually carry on through an agreed task without being told, and lines like that are more likely to cause over-work than fix a stall. Giving Claude a check to pass is different, and still worth doing. If a run does stop short, say `continue`, and for runs nobody's watching, `/goal` or a `Stop` hook enforces it. |
| Describe your architecture and file layout in `CLAUDE.md` | Claude reads the repo itself. Only write down what isn't in there. |

If any other advice on this page ever starts to feel like busywork, that's probably a sign it belongs in this table too.

## Settings

### /config
- There's a learning output mode so claude asks you to write some code

### /doctor
- Health check and improve your setup and its performance
- /doctor prompt-audit: flags instructions that were written for older models, point at files that no longer exist, or contradict each other.

### /skill-doctor & /skill-creator
- Use when creating or improving a skill

### /status
- Account, settings, usage

## Change the model and effort
The medium default is plenty for everyday feature work with a clear scope. The times you'd move it, with `/effort` in the session:

- Raise with `/effort high` or `/effort xhigh` when getting it right depends on cases that are quick to overlook. A bug in code you didn't write, a flaky test, or a schema change where Claude has to find every reader of the old shape. Claude then checks more edge cases and verifies more of its work before answering.
- Lower it with `/effort low` when you're going back and forth quickly and reviewing each result anyway: brainstorming, a first sketch, a rename across a few files. Claude gets you a starting point sooner, and since you're steering every step, the extra deliberation wouldn't have changed much besides the wait.
- Save max for a hard problem you want Claude to work through without you, like hunting for a security vulnerability. On ordinary tasks it tends to overthink.
- When only the next message needs it, put ultrathink in that prompt instead of changing the setting.

For the model itself, the default Opus 5.5 handles most coding well and Sonnet costs less on routine work.


## Best Practices
Tell Claude what it can't see, give it a check to run and enforce rules that can't have exceptions.

- Use auto mode: fewer approval prompts, risky actions still checked. https://code.claude.com/docs/en/permission-modes

### Tell Claude what it can't see
Only write down what Claude can't find by reading the repo, or what it would otherwise spend time rediscovering every session. 

Usually Claude already knows most of what you might be tempted to write down about your codebase.

What it can't see:
- Deploy process that lives in someone's head
- Decisions made in a meeting
- Environment variables in your tests

What maybe write down:
- Info that would take few minutes to dig from the codebase and it has to redo it for every new session.

A good test before you write anything down for Claude:

- Could it find this by reading the code?
- Would it actually go and look?
If both are yes, leave it out.

### Give Claude a check to run
- Add to Claude.md what to run
- In prompt: `run the auth tests after, and keep going until they pass.`
- `/goal all tests in tests/auth pass and lint is clean` rarely needed, mainly for long running tasks
- Stop hook. Runs whenever Claude tries to end its turn. Added to `.claude/settings.json`.
- `/code-review` uses fresh subagent
- `/verify` has Claude build and run the app and look at the result. That catches the kind of problem that tests and typechecks miss.

#### Review against spec
`use a subagent to review the rate limiter diff against SPEC.md, check every requirement is implemented and the listed edge cases have tests, report gaps that affect correctness and skip style`

Don't drop the "skip style". If you do the agent will always find something and starts adding unnecessary code.

### Enforce rules that can't have exceptions
Claude follows CLAUDE.md rules most of the time but it's not guaranteed! Consider using hooks to limit access add permissions config to `.claude/settings.json` (see `Limit access`).

For example to force typecheck after any change add a Stop hook for it.

- List files that must never be read (secrets, API keys)
- Checks that have to pass before anything counts as done
- Budget to stay under

#### Limit access
- `deny` rules hold in every permission mode including `auto` and `bypassPermissions`.
- Doesn't apply to a script that opens the file. Use `/sandbox` (below) to cover that.

```json .claude/settings.json
{
  "permissions": {
    "allow": ["Bash(pnpm tsc --noEmit)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)", "Read(./.env.local)", "Read(./secrets/**)"]
  }
}
```

Turn on `/sandbox` in a session to enforce OS-level filesystem limitations.

### Keep CLAUDE.md short
- Add only things Claude can't work out from the code itself
    - How to confirm work in this repo: tests, typecheck, lint commands, how to run single test.
    - Places where code is misleading: using old pattern, directories that look unused but aren't.
    - Decisions that aren't in repo e.g. how deploys work.
    - Anything you had to correct twice

```markdown CLAUDE.md
# Commands
- Install: pnpm install
- Run one test file: pnpm vitest run path/to/file.test.ts
- Typecheck: pnpm tsc --noEmit

# Conventions
- Use the error helpers in src/lib/errors.ts, never throw raw strings
- src/legacy/ is still live but don't copy its patterns into new code

# Gotchas
- Integration tests need DATABASE_URL set, see .env.example
```



### Add Code intelligence plugin if you work in a typed language
If you work in a typed language, a code intelligence plugin lets Claude jump straight to a definition instead of reading through many files to find it. https://code.claude.com/docs/en/plugins/code-intelligence

With a language server running, Claude gains diagnostics and code navigation.

### Scope rules to one part of the codebase
If a rule only matters in one part of the codebase, put it in [`.claude/rules/`](https://code.claude.com/docs/en/memory#path-specific-rules) with a `paths:` filter so it only loads when Claude is actually working there. For example, this `.claude/rules/api.md` loads for TypeScript files under `src/api/`:

```markdown .claude/rules/api.md
---
paths:
  - "src/api/**/*.ts"
---
- Validate request bodies with the zod schemas in src/api/schemas/, don't hand-roll checks
- Every new endpoint needs an entry in openapi.yaml, CI fails without it
```

### Put team procedures in skills
- Lighter on context than CLAUDE.md as it only reads full file when task calls for it.
- `disable-model-invocation: true` for skills like `release`

## Write a specific prompt
| Instead of | Try |
| :- | :- |
| *"fix the login bug"* | *"users report login fails after the session times out. look at token refresh in src/auth/, write a failing test that reproduces it, then fix it"* |
| *"add a calendar widget"* | *"follow the pattern in HotDogWidget.php and build a calendar widget that lets you pick a month and page between years. no new libraries"* |

## Workflows

### /init
Generate starting version of CLAUDE.md from your codebase. After this you mostly have to remove lines, try to stay under 200.

### Brainstorming
```text
I want to add rate limiting to the public API but haven't thought it through yet. Interview me until you could write the spec, then write it to SPEC.md.
```

Once SPEC.md exists, start a fresh session to build from it, so the build begins with a clean context and a written definition of done. It's also the file you'll point the reviewer at later

## Random

### "be ambitious"
One phrase that does still help is `be ambitious`. Claude tends to read a request conservatively and build the smallest thing that satisfies it, since it can't see how much you were hoping for. When you want the fuller version, with the edge cases handled and the natural follow-on included, say so:

```text
build the settings page from the mockup. be ambitious: empty and error states, the save flow wired up, keyboard navigation, not just the layout
```

### Exploring
And when you're exploring rather than fixing something specific, a vague prompt like `what would you improve in this file?` is completely fine. You'll correct a bit more as you go, and that's the trade-off.

### Command output
- pipe from your shell with cat error.log | claude -p "what's going on here".

### /usage
- See break down of the usage down by skill, subagent, plugin and MCP server.
- Flags long context or frequent cache misses

### Steering the session
- Watch the first minute and step in if Claude heads off
- `Esc` stops claude
- `/rewind` or `Esc` on empty prompts opens `rewind menu`
- Checkpoints don't cover changes that for example only a `Bash` command touched.
- `/clear` to start over
    - `/clear oauth-migration` names the session so you can come back
    - When not to clear: if the next task builds directly on this one, keep going. If you want to keep only part of the history, run `/compact` with a focus instruction, e.g. `/compact keep only the storage ADR decisions`. That gives you a summary aimed at what you need.
- `/btw` to answer quick question without adding it to the history.
- `/rename oauth-migration` to name a session so it's easier to resume with `claude --resume oauth-migration`. `claude --continue` to continue most recent one.

### Run Claude from a script
- `claude -p "prompt"`
- `--bare` skips hooks, skills, MCP servers and CLAUDE.md.
```bash
for file in $(cat files.txt); do
  claude --bare -p "Migrate $file to the new logger API and commit. Reply OK or FAIL." \
    --allowedTools "Read,Edit,Bash(git add *),Bash(git commit *)" \
    --permission-mode dontAsk \
    --max-turns 20
done
```

### Run sessions in parallel
- `claude -w feature-auth` starts a session in a new worktree, the desktop app runs several of these side by side, and cloud sessions run them in the cloud instead of on your machine.

- A worktree is a fresh checkout, gitignored files like .env aren't there and dependencies aren't installed. List the gitignored files you need in a `.worktreeinclude` at the repo root (same syntax as `.gitignore`) and Claude Code copies them into every worktree it creates:

```
.env
.env.local
config/dev-credentials.json
```

For large directories there's the worktree.symlinkDirectories setting, or keep the install command in CLAUDE.md so Claude runs it whenever it starts in a new checkout.

### Start runs on a schedule or an event
-  `/loop 15m check CI on this branch, and if it's red pull the failing job's log, fix it and push`
- `/schedule` sets up a cloud scheduled task that runs on a timer. It needs a claude.ai login rather than an API key. You can add a GitHub-event trigger by asking Claude, or an API trigger at claude.ai/code/routines.
    - Before you leave a cloud scheduled task running, protect main with a GitHub branch rule the task can't bypass. And watch the first few runs of anything new before trusting it unattended. https://code.claude.com/docs/en/routines#repositories-and-branch-permissions

## Let Claude run without you
Before you leave a task running on its own, it's worth going through these five questions with that specific task in mind:

- Does it know what done looks like? A goal condition, a spec file, or a failing test it has to turn green.
- Can it check its own work? The test suite, a Stop hook, some kind of review step.
- What's it allowed to touch? Permission rules, dontAsk, the sandbox, a worktree, the one branch it may push to.
- What stops it? --max-turns, --max-budget-usd, a spend limit.
- Where does the result go, and who signs off? A PR, a comment, or a summary, and then a person approving the merge, the deploy, or anything else you can't take back.

## Prompt caching


## Related resources

* [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works.md): the loop, the tools, and what loads at startup
* [Explore the context window](https://code.claude.com/docs/en/context-window.md): what uses space in a session and when it loads
* [Extend Claude Code](https://code.claude.com/docs/en/features-overview.md): the choice between skills, hooks, MCP, subagents, and plugins
* [Choose a permission mode](https://code.claude.com/docs/en/permission-modes.md) and [Configure permissions](https://code.claude.com/docs/en/permissions.md)
* [Manage costs effectively](https://code.claude.com/docs/en/costs.md)
* [Run Claude Code programmatically](https://code.claude.com/docs/en/headless.md) and [Automate work with cloud scheduled tasks](https://code.claude.com/docs/en/routines.md)
* For team leads and admins: [Set up Claude Code for your organization](https://code.claude.com/docs/en/admin-setup.md)