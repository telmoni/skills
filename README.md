# Telmoni Skills

An agent skill for [Telmoni](https://github.com/telmoni/telmoni), an Agent Client Protocol orchestrator: one chat in the terminal or Zed’s Agent Panel with the coding agents you already use, each signed in as you signed it in.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add telmoni/skills --skill telmoni
```

Or copy `skills/telmoni/` into your coding agent's skills directory. Copy the whole folder, so its references come with it.

## Use

Paste this into your coding agent:

> Install the Telmoni skill from github.com/telmoni/skills and use it to set up Telmoni on this machine with the coding agents I already use.

The skill helps the agent install the `telmoni` CLI, find the agents on the machine and the protocol adapters they need, add the ones you choose, and show which are signed in. It explains the chat: moving between agents, memories every agent is given, undoing a turn, and what reviews, checks, runs and evaluations need today. It can name your project's test command for runs and evaluations, and troubleshoot an agent Telmoni does not find or start.

The skill is instructions alone: it holds no credentials, and the agent asks before installing anything. Like Telmoni, it signs in to nothing for you: you sign in to each agent in its own program, and approve a `telmoni login` yourself. Telmoni needs no account for the chat, and no API key.

## Maintain

The guidance follows the CLI, [`telmoni/telmoni`](https://github.com/telmoni/telmoni): its README, `ARCHITECTURE.md` and command help, the agents it knows (`KNOWN` in `src/agents.rs`) and the chat's commands (`COMMANDS` in `src/chat.rs`). When the CLI changes, check the skill's commands and flags, the agents and their adapters, what reviewers, runs and tests can reach, and the exit statuses against those sources. Describe what the CLI does, never what is only planned.
