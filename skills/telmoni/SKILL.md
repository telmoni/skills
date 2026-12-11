---
name: telmoni
description: Installs, sets up and troubleshoots Telmoni, the command-line tool that puts the coding agents the user already works with behind one chat in the terminal or Zed’s Agent Panel over the Agent Client Protocol, and explains how to work in that chat, from moving between agents and saving memories every agent is given to undoing a turn and having another agent review, check or compete on a task. Use when the user mentions Telmoni or the `telmoni` command, wants several coding agents in one chat or to hand a task from one agent to another, or asks why Telmoni does not find, start or sign in to an agent.
---

# Telmoni

Telmoni is one chat in the terminal or Zed’s Agent Panel with the coding agents installed on the machine behind it. The `telmoni` command ([telmoni/telmoni](https://github.com/telmoni/telmoni)) starts each agent over the Agent Client Protocol, signed in as the user signed it in, and moves the chat from one agent to another when the user says. It runs no agent of its own, and the chat needs no account and no API key. Each agent calls its own vendor, and Telmoni keeps its chats, memories and evaluations on the machine.

If you are one of the agents in a Telmoni chat, do the work the chat sent you: this skill is for when the user asks about Telmoni itself.

Decide what the user wants first:

| The user wants | Do this |
| --- | --- |
| Telmoni installed, or their agents found and added | Follow [Setup](references/setup.md) |
| Several agents in one native Zed thread | Follow [Set up Zed](references/setup.md#set-up-zed) |
| To do something in the chat, or to know why a chat command refused | Read [The chat](references/chat.md) |
| Runs and evaluations to run the project's tests | Name the test command, as below |
| Their workspaces on a Telmoni server | Follow *Signing in*, below |

## Rules

- **Sign-ins are the user's.** Never run an agent's sign-in or `telmoni login` for them. Never ask for, accept or repeat a key, token or password, and never open the CLI's `credentials.json` or its Keychain item. Public setup for Claude Agent on a subscription awaits Anthropic's written approval. The project owner's own use continues.
- **No API key.** Telmoni needs no API key, and never asks for one. Each agent uses the sign-in it already has, a subscription or a key. Never advise a key over a subscription.
- **The chat is the user's to drive.** `telmoni chat` and `telmoni resume <CHAT>` open the user's own conversation with their agents, and the chat's commands, such as `/remember`, are typed at its prompt. `telmoni check` and `telmoni eval "<task>"` show what an agent would be sent and start only on the user's yes at an interactive terminal. Tell the user what to run or type. Do not run these yourself, even when you are one of the agents in their chat.
- **What you can run:** `telmoni --help`, `telmoni agent scan`, `telmoni agent list` (it starts each agent added to ask what it can do, and sends no prompt), `telmoni resume` with no chat named, `telmoni eval list`, `telmoni eval show <NUMBER>`, `telmoni status`, `telmoni workspaces` and `telmoni config list`. Add only the agents the user chose.
- **Ask first** before installing anything, the CLI or an adapter, and before `telmoni forget`, which deletes a chat's record, its snapshots and its runs' clones, or `telmoni logout`.
- **Leave the records alone.** Chats, memories and evaluations are kept in the CLI's configuration directory, readable by the user alone: the absolute path in `TELMONI_CONFIG_DIR` where it is set, otherwise `~/.config/telmoni/` on Linux (`$XDG_CONFIG_HOME/telmoni/` where that is set) and `~/Library/Application Support/telmoni/` on macOS. They hold the user's prompts and parts of their code: read them only when the user asks, and prefer `telmoni resume`, `telmoni eval list` and the chat's `/memory`.
- **Check the installed version.** The CLI changes quickly. Before telling the user a command, check `telmoni --help` or `telmoni <command> --help`, or `/help` in a chat. A command not listed there is not built: say so, and do not improvise one.

## The project's test command

Runs and evaluations test what each agent left when the project names its test command in `.telmoni/settings.json`, in the folder the user runs Telmoni in, usually the repository's root:

```json
{"test": "make check"}
```

- Take the command from the project: its README, contributing guide, agent instructions or CI. Do not invent one; ask the user when none is clear.
- `test` is the only setting read. The file is read each time a run or an evaluation is shown, and the command is shown in full before the yes that starts one.
- Each test runs for up to 10 minutes in its own checkout of the files under test. The system shell inherits the user's environment, including their `PATH`, and the test code can reach their files and the network. The checkout starts without ignored build output. An evaluation also runs the command on the starting files for comparison.
- The file belongs in the repository with the project's other settings.

## Signing in

Signing in is for the workspaces on a Telmoni server alone. The chat, memories and evaluations never need it.

1. Ask the user for their deployment's base URL. The CLI has no default: never guess one. A team can run its own server from [telmoni/telmoni-server](https://github.com/telmoni/telmoni-server).
2. The user runs `telmoni login --endpoint <URL>` in their own terminal, opens the address it prints in a browser where they are signed in to the deployment, and types in the code it shows.
3. `telmoni status` shows who is signed in, `telmoni workspaces` lists their workspaces, and `telmoni config set workspace <ID>` chooses one. No other command uses the chosen workspace yet.

Exit status 4 means there is no usable session, and the user signs in again. The deployment serves the CLI's docs at `/docs/cli`.

## Report

Say what was installed or added, each agent's sign-in state as `telmoni agent list` reports it, what the user still has to do (install an adapter, sign in to an agent, approve a login), and which of the chat's features their machine cannot run yet, and why.
