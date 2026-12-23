# Open D3 skill guide

`open-d3-framework-v1.6-23dec2026.skill` is the whole Open D3 framework in one file. This guide explains what's inside, how to install it, and what to say to use each part.

[Download the skill](../skills/open-d3-framework-v1.6-23dec2026.skill)

## What's inside

The skill starts with an overview of Open D3. It also holds six smaller skills, one for each part of the workflow. Claude opens the one it needs, so you only install one file.

| Part | What it does | Say this to use it |
|---|---|---|
| **Setup** | Asks up to 11 questions and writes your project's config files | "Help me set up Open D3" |
| **Discovery** | Tests an idea, compares options and settles open questions before anything is built | "Start discovery for: [idea]" |
| **Spec** | Turns the approved idea into a short, testable description of the change, and lists anything needed from you first | "Write the spec" |
| **Verify** | Writes test outlines from the approved spec, not from the code | "Generate tests from the spec" |
| **Sync** | Confirms the work is done, records lessons and closes the spec. Updates tracking files if you use them | "Tests are passing, sync the context" |
| **Orchestrator** | Runs the steps in order and checks each one before moving on | "Run the Open D3 pipeline for: [feature]" |

Small, clear changes can skip Discovery and use a short version of the spec.

## How the parts fit together

```text
Setup (once per project)
  ↓
Discovery
  ↓
Spec
  ↓
Verify (test outlines from the spec)
  ↓
Build (tests must really pass)
  ↓
Release (development first, then production)
  ↓
Sync
```

The orchestrator runs this for you, or you can use any part by itself.

## Install it

**In the Claude app:** add `open-d3-framework-v1.6-23dec2026.skill` as a skill in your settings.

**In Claude Code:** a `.skill` file is a zip file. Unzip it and put the `open-d3-framework` folder in `.claude/skills/` in your project, or in `~/.claude/skills/` to use it in every project.

## Your first feature

1. Say "Help me set up Open D3" and answer the questions.
2. Say "Run the Open D3 pipeline for: [feature]. Product: [product name]."
3. Answer the discovery questions. This is where weak ideas get caught cheaply.
4. Approve the spec before any code is written. It also lists any access, decisions or approvals the work needs, so you're asked once and not partway through.
5. Build until the tests really pass. If the tests couldn't run, that counts as a fail.
6. Check the change in development, approve the move to production, then sync.

Three checks can't be skipped: you approve the spec, the tests really pass, and a person reviews changes to protected areas such as payments, login and customer data. Open D3 keeps a person in charge of direction while AI speeds up the work.

## Building several features at once (experimental)

You can hand Claude a list of features in plain English. It writes a spec for each one, asks for everything it needs in one message, builds them in separate copies of your code, and combines what passes into one draft for you to review.

This is new. Agents running side by side haven't been proven yet, so start with two small features and keep payments, login and customer data out of it.

## Read the full instructions

To see exactly what Claude is told to do, change the file's ending from `.skill` to `.zip` and open it. Everything inside is plain markdown. Start with `SKILL.md`.
