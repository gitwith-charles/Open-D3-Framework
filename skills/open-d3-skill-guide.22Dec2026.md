# Open D3 skill guide

`open-d3-framework.skill` is the whole Open D3 framework in one file. This guide explains what's inside, how to install it, and what to say to use each part.

**Version:** 1.5 | [Download the skill](../open-d3-framework.skill)

## What's inside

The skill starts with an overview of Open D3. It also holds six smaller skills, one for each part of the workflow. Claude opens the one it needs, so you only install one file.

| Part | What it does | Say this to use it |
|---|---|---|
| **Setup** | Asks up to 11 questions and writes your project's core files | "Help me set up Open D3" |
| **Discovery** | Tests an idea, compares options and settles open questions before anything is built | "Start discovery for: [idea]" |
| **Spec** | Turns an approved idea into a short, testable spec, and corrects it if it proves wrong | "Write the spec for: [feature]" |
| **Verify** | Writes test outlines from the approved spec, not from the code | "Generate tests from the spec" |
| **Sync** | Confirms the work is done and saves lessons for next time | "Tests are passing, sync the context" |
| **Orchestrator** | Runs the steps in order and checks each one before moving on | "Run the Open D3 pipeline for: [feature]" |

## How the parts fit together

```text
Setup (once per project)
  ↓
Discovery
  ↓
Spec                   you approve it
  ↓
Verify                 test outlines from the spec
  ↓
Build                  tests must really pass
  ↓
Release                development first, then production
  ↓
Sync
```

The orchestrator runs this for you, or you can use any part by itself.

## For small changes

You don't need the full workflow for a quick fix. Say "Write a mini spec for: [change]". You get a goal, a few acceptance criteria and a list of what not to touch. Say yes, then build and test it.

If the change grows or touches a protected area, Open D3 moves it to a full spec.

## When tests fail

- **The code is wrong:** fix the code, not the test.
- **The spec is wrong:** correct the spec, then update the tests.
- **The tests couldn't run:** fix the setup and run them again.

After one failed fix, Open D3 stops and asks you what to do instead of trying again and again.

## Three checks you can't skip

1. **You approve the spec** before anything is built.
2. **The tests ran and passed.** "Couldn't run" counts as a fail.
3. **A person reviews protected areas:** payments, login, customer data, database structure, deployment settings, secrets and AI instruction files.

A person also approves each production release. Other steps are flexible: if you skip one, Open D3 notes the risk and carries on.

## What it asks you to keep

- The spec
- A short log of lessons
- Your project rules

Other tracking files are optional, so solo builders aren't stuck with paperwork. Setup asks how you work and adjusts:

| How you work | Mode | What changes |
|---|---|---|
| On your own | Lightweight | Quick approvals, no extra tracking files |
| Small team | Standard | Shared approvals, tracking files if you want them |
| Regulated or high-stakes | Enterprise | Approval by pull request, full records required |

## Install it

**In the Claude app:** add `open-d3-framework.skill` as a skill in your settings.

**In Claude Code:** a `.skill` file is a zip file. Unzip it and put the `open-d3-framework` folder in `.claude/skills/` in your project, or in `~/.claude/skills/` to use it in every project.

If you installed the older separate Open D3 skills, remove them so Claude uses this version.

## Your first feature

1. Say "Help me set up Open D3" and answer the questions.
2. Say "Run the Open D3 pipeline for: [feature]. Product: [product name]."
3. Answer the discovery questions. This is where weak ideas get caught cheaply.
4. Approve the spec before any code is written.
5. Build, and run your tests until they really pass.
6. Release to development, check it, then approve production.
7. Sync to save any lessons.

Open D3 keeps a person in charge of direction while AI speeds up the work.

## Read the full instructions

To see exactly what Claude is told to do, change the file's ending from `.skill` to `.zip` and open it. Everything inside is plain markdown. Start with `SKILL.md`.
