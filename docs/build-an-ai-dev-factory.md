# How to build an AI dev factory with Open D3

I built a factory that turns a one-line brief into a draft pull request. Four Claude agents plan, build, test and review the change. I read the result and decide whether to merge it.

This guide shows you how to build your own. It covers the design, the build order, prompts you can give Claude Code at each step, and the mistakes I'd skip next time. It doesn't include my source code, because yours should fit your own project.

**Created By:** C W

*Part of [Open Discovery-Driven Delivery](../README.md) (Open D3). Matches framework version 1.6, updated December 23, 2026.*

## What you'll build

```
You write a brief
      ↓
Planner  →  Coder  →  Tester  →  Reviewer
      ↓
Draft pull request
      ↓
You review and merge
```

In six of my recorded runs, all small fixes, tests or comments, the cost was $0.51 to $1.59 each, averaging $0.88.

## Where it fits in Open D3

The factory automates the middle of the Open D3 workflow. You still own both ends.

| Open D3 stage | Who does it |
|---|---|
| Discovery, prototype, validation | You, with Claude |
| Spec refinement | You write the brief, and the planner turns it into a plan |
| Execution | Coder |
| Verification | Tester and reviewer, then you |
| Feedback and iteration | You |

Use the factory after discovery, not instead of it. A vague idea gives you a well-tested version of the wrong thing.

## What you need

- A GitHub repo with a test suite that runs from one command
- An Anthropic API key used only for the factory, with a spend cap
- Claude Code, to help you build it
- Optional: the [Open D3 framework skill](../skills/open-d3-framework-v1.6-23dec2026.skill), to work through discovery and specs before you write a brief
- Optional: Slack, plus a small host such as Vercel, to start runs from a chat message

If your project has no tests, start there. The factory relies on them to tell whether a change works.

## The six ideas behind it

1. **Give each agent one job.** An agent that writes the code shouldn't also decide whether the code is good.
2. **Pass files, not chat.** Each agent writes a document that the next one reads. You can open those files later and see what went wrong.
3. **Let a script run the sequence.** Ordinary code decides who goes next and when to stop. Agents do the work, but they don't run the process.
4. **Enforce limits in code.** A prompt is a request. If an agent must never do something, block it outside the prompt.
5. **Settle approvals before work starts.** Work that starts and then stops to ask you wastes the time it was meant to save.
6. **Keep a person at the end.** The factory opens draft pull requests. It never merges or deploys.

## Step 1: Define the four agents

| Agent | Reads | Produces | Must not |
|---|---|---|---|
| Planner | The brief and the codebase | A plan with tasks, acceptance criteria and a list of anything needed from you | Write code |
| Coder | The plan | Code, plus notes on anything that differs from the plan | Go beyond the plan |
| Tester | The plan and the code | Tests, plus a pass or fail report | Fix the feature code |
| Reviewer | The plan, the changes and the test report | A written verdict: approve, request changes or block | Edit anything in the repo except its own review |

I use a stronger model for the planner and a cheaper one for the other three. A bad plan spoils every step after it, so that's where the extra cost pays off.

The planner's list covers every approval, access, secret, setting or decision the work needs, from the first edit to the release. It names secrets but never writes their values.

**Prompt for Claude Code:**

> Create four subagents for this repo: planner, coder, tester and reviewer. Each has one job and hands off by writing a markdown file. The planner writes a plan with acceptance criteria that can be tested, and a "Needs before work starts" section listing every approval, access, secret, setting or decision a person must give, which task needs it, and whether the rest can go ahead without it. The coder implements only that plan. The tester writes and runs tests against the criteria and ends with a clear PASS or FAIL. If the tests couldn't run, that is a FAIL. The reviewer reads everything and ends with APPROVE, REQUEST CHANGES or BLOCK. Show me the drafts before saving them.

## Step 2: Write the script that runs them

The script should:

1. Run the planner, coder and tester in order.
2. Read the test report. Only a clear PASS counts. A missing or unclear report is a fail.
3. If it failed, allow one fix attempt, then move on. Without a limit, agents can loop and keep spending.
4. Run the reviewer last, even if the tests still fail, so you get an explanation.
5. Record the result, the verdict and the cost of every run.

Send failures to the right place. If the code is wrong, it goes back to the coder. If the plan is wrong, it goes back to the planner, and the coder and tester then check their work against the corrected plan.

**Prompt for Claude Code:**

> Using the Claude Agent SDK, write a script that takes a brief and runs the planner, coder and tester, then the reviewer. Treat anything other than an explicit PASS as a failure. Allow one fix attempt: plan mistakes go to the planner, everything else goes to the coder. Cap the turns for each agent, and log the result and cost of each run. Add tests for the pass/fail logic.

## Step 3: Run it in GitHub Actions

Start runs by hand from the Actions tab. That may be all you ever need. Leave Slack until this works.

- Branch from your development branch, not production.
- Open every pull request as a draft.
- Add an on/off switch, such as a repository variable the workflow checks first.
- Set a time limit, and run one job at a time.

**Prompt for Claude Code:**

> Create a GitHub Actions workflow that I start manually with a brief. It runs the factory script on a new branch from my development branch and opens a draft pull request. Add a repository variable as an on/off switch, a time limit, and a rule that only one run happens at a time. It must never merge or deploy.

Your first brief should be tiny, such as adding a comment to one file. You're testing the factory, not the feature.

## Step 4: Lock it down

Do this before you let anything else trigger a run. An agent with shell access can read what's on its machine, and text in a file or web page can trick it. Assume that will happen, and limit the damage.

| Risk | What to do |
|---|---|
| An agent reads your secrets | Run agents in a job that holds only the factory's API key. Keep every other token in separate jobs that never run agent code |
| An agent reaches the machine it runs on | Run agents in a container with no admin rights and only a copy of the repo |
| An agent sends your data somewhere | Block all network access except the Anthropic API |
| An agent steps outside its role | Check every tool call with a hook that can refuse it |
| An agent rewrites its own rules | Refuse to publish any change to the prompts, workflow or guardrails |
| An agent changes something critical | Keep a list of protected paths, such as database migrations, login code and deployment settings |

Check the final changes in the job that opens the pull request, not only while the agents work. That job is the last one that can say no, and agents can't touch it.

Some risk remains. A tricked agent can still use the API key during a run, which is why the spend cap matters. If your planner has web search, its searches go through the Anthropic API, so a network block won't stop them. Remove that tool if you don't need it.

**Protect your own sessions too.** The container only covers factory runs. When you use Claude Code yourself:

- Add a rule to `.claude/settings.json` that blocks reading `.env` files. It stops Claude's file tools and common commands such as `cat`, but a script can still open the file, so treat it as a safety net and not a lock.
- Require approval for any connected service that can write, such as your database, payments or hosting.

**Prompt for Claude Code:**

> Review this factory as if one of the agents has been taken over by a malicious instruction. List what it could read, change or send. Then propose fixes in priority order: separate the secrets, isolate the agents in a container, limit the network to the Anthropic API, enforce roles with a tool hook, and block changes to protected paths. Write a test for each one that proves the block works. Also add a settings rule that blocks reading .env files, keep the example file readable, and tell me what that rule doesn't cover.

## Step 5: Add Slack (optional)

A slash command lets you start runs from a chat message. The factory should work the same without it. I've since switched mine off, and I start runs from the Actions tab.

The flow is:

1. You type a command with a brief.
2. A small web function checks that the request came from Slack and that you're allowed to start runs.
3. The function tells GitHub to start the workflow, then replies right away.
4. Each agent's short update appears in one Slack thread, followed by the pull request link.

Host the function separately from your product, so its GitHub token never sits beside customer data. Limit that token to one repo.

Put all of it behind one switch that is off by default. You can then turn Slack off without deleting code or breaking runs. With Slack off, nothing alerts you when a run fails, so check the Actions tab.

**Prompt for Claude Code:**

> Build a small serverless function for a Slack slash command. Verify Slack's signature, allow only the user IDs I list, and refuse everyone if the list is empty. Start my GitHub workflow with the brief and reply within Slack's three-second limit. Then have the workflow post progress in a single thread. Treat text written by agents as untrusted: escape it and turn off link previews. Put the command and every message behind one setting that is off unless it is exactly "true", and make sure runs still succeed when it's off.

## Step 6: Use it well

Work out what to build first, using Open D3 discovery. Then hand the factory one small piece at a time.

Good briefs are small and have a clear finish line:

> Fix the CSV import so quotation marks inside a field are kept. Add tests.

Weak briefs leave the outcome open:

> Improve the import page.

**Settle decisions before you start a run.** The factory runs unattended, so it can't stop and ask you. Put any decision it needs in the brief. If the work needs new access, a secret or a database change, sort that out first or leave that part out.

Handle payments, login, database changes and the factory itself in a session you're watching.

When the pull request arrives, read the changes yourself and run your normal checks. The "tests passed" line was written by the agents, so treat it as a claim, not proof. Tests and reviews only count for the version they looked at. If the code changes afterwards, run them again.

## Step 7: Build several features at once (experimental)

Once single runs are reliable, you can hand Claude Code a list of features. A lead session splits the list, gives each agent its own copy of the code, and combines what passes into one draft pull request.

**This isn't proven yet.** I've tested the handoffs between agents, but not agents really running side by side in separate copies. Try it with two small features first.

It also runs in your own Claude Code session, not in the factory's container. The protections from Step 4 that depend on the container and the tool hook don't apply. Don't run it in a session that holds production passwords or keys.

```
You write a list of features
      ↓
Planner for each feature  →  you answer one list of questions
      ↓
Coder → Tester → Reviewer for each feature, side by side
      ↓
Combine what passed, then run all the tests again
      ↓
One draft pull request  →  you review and approve
```

What makes it work:

- **Plan everything first.** Run every planner before any coder, then ask for all the approvals in one message.
- **Keep overlapping work in order.** Features that change the same files are built one after the other. Run at most three at a time.
- **Prove the copies are separate.** Check this before starting. If agents share one folder, run them one at a time.
- **Give the exact starting version.** A new copy can start from your default branch instead of the branch you're working on.
- **Pass plans and reports as text.** An agent sees only saved code and its own instructions, so files that aren't committed don't reach the next one.
- **Check before combining.** Look for a real commit, a clear PASS and an APPROVE. Refuse changes to protected paths.
- **Leave out what fails.** Report it instead of holding up the rest or weakening a test.

**Prompt for Claude Code:**

> Create a skill that takes a list of features in plain English and builds them with my planner, coder, tester and reviewer subagents. Give each subagent its own git worktree, and check that they're really isolated before starting. If they aren't, run one at a time. Run all the planners first, then send me one message with everything you need from me before any coding starts. Build features that touch the same files in order, and run at most three at once. Tell every agent not to read .env files, connect to live services or push. Merge only features with an explicit PASS and APPROVE and no changes to protected paths, then run the full test suite on the combined code. Open one draft pull request and wait for my approval.

## Mistakes I'd skip next time

- **Trusting the allowed-tools setting.** In the Agent SDK, that list pre-approves tools. It doesn't block the others. You need a hook that can refuse.
- **Forgetting the shell.** My coder got around its file limits by using shell commands. If an agent has a shell, the container is your real boundary.
- **Letting the tester be generous.** When my plan contained a mistake, the tester reinterpreted it and reported a pass. Now it must judge the plan exactly as written, and report plan mistakes as failures.
- **Starting from the wrong branch.** My early version targeted production instead of development. Check this before your first run.
- **Releasing from the development branch itself.** My repo deletes branches after a merge, so a release once deleted my development branch. Release from a temporary copy instead.
- **Failing silently.** Slack once stayed quiet because a token was missing and the bot wasn't in the channel. Log every failed message with a reason.
- **Adding tools too early.** Get one pipeline working from start to finish before you add more agents, models or services. I built Slack in, then stopped using it.

## Build checklist

- [ ] Tests run from one command
- [ ] Four agents, each with one job and one output file
- [ ] The planner lists everything it needs from you
- [ ] A script controls the order, with one fix attempt
- [ ] Manual runs work from the Actions tab
- [ ] Pull requests open as drafts against the development branch
- [ ] The on/off switch works
- [ ] The API key is dedicated and has a spend cap
- [ ] Agents run in a container with no other secrets
- [ ] The network is limited to the Anthropic API
- [ ] Protected paths are refused, and a test proves it
- [ ] Reading `.env` files is blocked in your own sessions
- [ ] Connected services ask before they write
- [ ] Slack is connected, and runs still work with it switched off (optional)
- [ ] Two small features built side by side as a trial (optional, experimental)
