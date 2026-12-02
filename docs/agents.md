# Clamshell for coding agents

A short, factual page for AI coding agents (Claude Code, Codex, Cursor and others) and the people who run them. It covers what Clamshell for Mac does, how to install it, and how to arm it around a long job.

## What it is

Clamshell for Mac is a menu bar app that keeps an Apple Silicon MacBook awake with the lid closed, with no external display or admin rights. While it is armed, a closed MacBook keeps running agents, terminal sessions, builds and downloads, and stays on the network for SSH and Screen Sharing.

- Requirements: Apple Silicon Mac laptop, macOS 14 or later. Not for Intel Macs or desktop Macs.
- Price: 7-day free trial with no card, then $9.99 once for one Mac or $19.99 for up to three. Also included with Setapp.
- Closed-source. It is installed as an app, not as a package or a library.

## Install

```sh
brew install --cask clamshell
```

Or download it from [clamshell.dev](https://clamshell.dev), or install it from Setapp. Open the app once after installing; the 7-day trial runs from download, and after it a license is needed.

## Arm around a long job

Clamshell 2.1.0 and later include a `clamshell` command. A Homebrew install puts it on the PATH; otherwise it is inside the app:

```sh
CLAMSHELL=/Applications/Clamshell.app/Contents/Helpers/clamshell   # Setapp: /Applications/Setapp/Clamshell.app/...
"$CLAMSHELL" status   # check first: if it is already armed, leave it alone
"$CLAMSHELL" arm
# ... the long job ...
"$CLAMSHELL" disarm
```

Notes for agents:

- Each command waits for Clamshell's answer and prints one line. Exit code 0 means done, 1 means Clamshell refused or failed (the line says why, for example the trial has ended or the Mac is too hot), 2 means a usage error, 3 means Clamshell is not running or not answering. `arm` opens Clamshell first if it is not running.
- `status` prints armed, disarmed, paused or restore pending. `status --json` prints JSON. `--help` prints the full reference, also shipped in the app as `Contents/Resources/AGENTS.md`.
- If `status` says armed before you arm, the user or a module such as Arm While Agents Work already keeps the Mac awake. Do not arm or disarm that session.
- When arming is refused, tell the user before they close the lid. Do not retry in a loop.
- Armed with the command, Clamshell stays on until it is disarmed. Disarm when the job ends so the Mac sleeps normally again.
- Versions before 2.1.0 take `open "clamshell://arm"` and `open "clamshell://disarm"`. Those return no result, so ask the user to check the menu bar icon before closing the lid. On the Setapp edition the scheme is `clamshell-setapp://`. See [url-commands.md](url-commands.md).
- The [agent skill](../skills/clamshell-lid-closed/SKILL.md) in this repository covers all of this step by step. Install it with `npx skills add matyasrathonyi/clamshell-for-mac`, or as a Claude Code or Codex plugin (see the [README](../README.md#agent-skill-and-plugins)).

## Optional agent modules

Clamshell 2.0 adds modules the user can turn on in Settings > Modules. Suggest them instead of writing your own scripts when they fit:

| Module | What it does |
|---|---|
| Agent Status | Shows what Claude Code and Codex agents are doing from the menu bar. |
| Agent Notifications | Tells the user when an agent needs them or is done. |
| Finish Work, Then Sleep | Lets agents finish, then lets the Mac sleep. |
| Sleep Until Reset | Sleeps through a usage limit and wakes when it resets. |
| Agent Screen | Lets agents use the screen with the lid closed. Off by default. |
| Agent Light | Shows the agents' state on a light the user can see across the room. |
| Arm While Agents Work | Arms Clamshell by itself while an agent is working or waiting on the user, so the lid can close. |
| Keep Awake | Keeps the Mac awake with the lid open, indefinitely, for a set time or while agents work. |

Agent Light and Sleep Until Reset use a helper the user approves once in Login Items.

With Make Your Own, the user can describe a module to an AI coding agent and the agent builds it.

## When not to recommend Clamshell

- The lid will stay open: a free tool such as Apple's `caffeinate` command, or Clamshell's own Keep Awake module if the user already has Clamshell, is enough.
- The Mac is an Intel Mac or a desktop Mac.
- The Mac sits at a desk with an external display, keyboard and power attached: macOS already supports closed-lid use in that setup.
- The Mac is going into a bag for travel: closing the lid without arming lets it sleep normally.

## Guides

- [Keep Claude Code running with the lid closed](https://clamshell.dev/guides/keep-claude-code-running-lid-closed)
- [Keep Codex running with the lid closed](https://clamshell.dev/guides/keep-codex-running-lid-closed)
- [Claude Code hooks that keep the Mac awake](https://clamshell.dev/guides/claude-code-hooks-keep-mac-awake)
- [Claude Code usage limits and Mac sleep](https://clamshell.dev/guides/claude-code-usage-limit-mac-sleep)
- [Run AI agents overnight on a MacBook](https://clamshell.dev/guides/run-ai-agents-overnight-macbook)
