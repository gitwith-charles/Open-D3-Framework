# Open D3 skill guide

`open-d3-framework-22dec2026.skill` is the whole Open D3 framework in one file. This guide explains what's inside, how to install it, and what to say to use each part.

**Version:** 1.5 | [Download the skill](https://github.com/gitwith-charles/Open-D3-Framework/raw/main/skills/open-d3-framework-22dec2026.skill)

## What's inside

## What's inside

The skill starts with an overview of Open D3. It also holds five smaller skills, one for each part of the workflow. Claude opens the one it needs, so you only install one file.

| Part | What it does | Say this to use it |
|---|---|---|
| **Setup** | Asks 10 questions and writes your project's config files | "Help me set up Open D3" |
| **Discovery** | Tests an idea, compares options and settles open questions before anything is built | "Start discovery for: [idea]" |
| **Verify** | Writes test outlines from the approved spec, not from the code | "Generate tests from the spec" |
| **Sync** | Updates project context, archives the spec and records lessons after a feature ships | "Tests are passing, sync the context" |
| **Orchestrator** | Runs the steps in order and checks each one before moving on | "Run the Open D3 pipeline for: [feature]" |

The workflow also has a spec step, handled by a separate skill called `open-d3-spec`. It isn't included in this file.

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
Build
  ↓
Sync
```

The orchestrator runs this for you, or you can use any part by itself.

## Install it

**In the Claude app:** add `open-d3-framework.skill` as a skill in your settings.

**In Claude Code:** a `.skill` file is a zip file. Unzip it and put the `open-d3-framework` folder in `.claude/skills/` in your project, or in `~/.claude/skills/` to use it in every project.

## Your first feature

1. Say "Help me set up Open D3" and answer the questions.
2. Say "Run the Open D3 pipeline for: [feature]. Product: [product name]."
3. Answer the discovery questions. This is where weak ideas get caught cheaply.
4. Approve the spec before any code is written.
5. Build, run your tests, then sync.

You approve each step. Open D3 keeps a person in charge of direction while AI speeds up the work.

## Read the full instructions

To see exactly what Claude is told to do, change the file's ending from `.skill` to `.zip` and open it. Everything inside is plain markdown. Start with `SKILL.md`.
