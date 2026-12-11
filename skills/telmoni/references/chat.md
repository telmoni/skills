# The chat

What the user does in `telmoni chat`, for explaining it and for answering why something refused. The user types every command here at Telmoni's prompt, and `/help` lists them for the version installed.

## Contents

- [Opening and ending a chat](#opening-and-ending-a-chat)
- [Moving between agents](#moving-between-agents)
- [Memories](#memories)
- [What a turn changed, and undo](#what-a-turn-changed-and-undo)
- [Several agents at once](#several-agents-at-once)
- [Reopening and forgetting chats](#reopening-and-forgetting-chats)

## Opening and ending a chat

- `telmoni`, or `telmoni chat`, in the folder to work in starts the first agent added; `telmoni chat --agent <ID>` starts another. The agent works in that folder, on its own default model.
- The chat does not open when that agent is signed out: the user signs in with the agent's own program and starts the chat again.
- One agent changes files in the folder at a time. A permission the agent asks for is answered in the chat, by number, or `y`, `a` or `n` for allow once, allow always or reject where the agent offers them. What "always" covers is that agent's own.
- At a terminal, each turn is followed by the tokens the agent said it used, and `/usage` shows what each agent has said since the chat opened. A turn that reported nothing is said to be not counted, never guessed.
- Ctrl-C stops the agent's turn and keeps the chat. Pressed again, or with no turn or check going, it ends the chat at once, stopping any review, run or tests still at work. `/quit` or `/exit` ends it too, but first asks whether to wait for or stop anything still working.
- Keep to one chat in a folder: a second chat there runs too, and nothing tells either of the other.

## Moving between agents

- `/model` lists the working agent's models, numbered, then each other agent with its models, and `/model <number>` changes the working agent's model. `/mode` lists the working agent's modes, and `/mode <number>` picks one.
- A line that starts with another agent's ID or a model's name moves the chat there: `/codex fix it the way you would`, `/opus = review what codex did`, or a name alone to move without a message. At a terminal, typing `/` lists the names a line can start with, and Tab completes one. A name that matches nothing sends nothing, and one two agents share is written `<agent>/<model>`.
- Use `/brief <name>` to preview a hand-over. Telmoni includes the opening developer message for a new agent and excerpts from the messages it missed, with more of the most recent answer. The opening can be project instructions. Read the developer's later requests and decisions in order. Earlier agents' reports describe what they saw or proposed. The Git status in the brief describes the checkout now.
- When an excerpt omits a decision, a recorded chat has a path to the full exchange. Use it only within the user's scope. The user can also include the missing decision or constraint in the message to the next agent. The first hand-over to an agent is shown for a yes. Later moves to that session go straight through.
- A move typed during a turn or a check waits for it to end. An agent moved back to is sent only what it missed.
- After a move that was cut off, `/handoff` shows what was saved and how far it got, and `/retry` sends it again only on a fresh yes.

## Memories

- `/remember <fact>` saves one line of at most 500 characters for the folder the chat is in. One that looks like it holds a key, a token or a password is refused.
- Every session that starts in that folder, in any chat, opens with the folder's memories at the head of its first message, newest first, as many as fit in 2,000 characters. Agents already talking in the chat are told a new one with their next message.
- `/memory` lists the folder's memories and what each session of the chat was given, and `/memory retire <number>` stops one being given.
- Memories belong to the folder alone: a chat in a subfolder, or in another checkout, is given none of them. Each agent's own memory and instruction files are left as they are.
- An agent in the chat cannot save or search memories itself yet. When it should remember something, the user types `/remember`.

## What a turn changed, and undo

In a Git working tree the chat takes a snapshot of the files Git lists before each message and after each turn, into a store of its own. The user's repository, its index and its branches are only read.

- `/changes` lists the files the last turn changed, and `/changes <file>` shows how one changed.
- `/undo` puts a turn's files back as they were before it, on a yes, one turn at a time; `/redo` takes the last undo back.
- A snapshot never holds `.env*`, `credentials.json`, a repository inside the folder or anything behind a link, and covers at most 256 MiB.
- Outside a Git working tree there are no snapshots, and these commands say so.

## Several agents at once

The user sees what each agent will be sent and where it will work before saying yes. Reviews and checks start in a temporary copy of the working files. Runs and evaluations start each agent in its own clone. In each case the agent can reach the user's other files and the network just as it can when the user runs it directly.

| Command | What it does |
| --- | --- |
| `/ask <agent> <question>` | Another agent answers the question from its own copy while the working agent goes on. Telmoni declines the reviewer's protocol permission requests |
| `/check [agent]` | Another agent checks what the chat's turns changed. The working agent fixes or answers each finding, and the checker looks once more |
| `telmoni check [--with <ID>]` | The same outside a chat, for what the working files hold against the last commit. The findings are printed for the user and sent to no agent. Exit status 0 is nothing found, 3 findings and 5 not checked |
| `/run <agent or model> = <task>` | Another agent works on its own task in a clone of the repository while the chat goes on. `/diff <number>` shows what it changed, `/keep <number>` merges that into the user's files on a yes (`/undo` takes it back), `/discard <number>` deletes the clone, and `/run <number> = <message>` sends it back to work |
| `/eval <agents or models> = <task>` | Up to three agents or models, between commas, each do the task in a run of their own, from the same files; with no task, they are given the last request in the chat. The runs are tested and compared, `/eval <number>` shows a comparison again, and `/keep` of one run records the choice. `telmoni eval "<task>" --models a,b` starts a chat with that request, and `telmoni eval list` and `telmoni eval show <NUMBER>` read the record |
| `/runs`, `/stop <number>`, `/board` | `/runs` lists the working agent and each review and run, and `/stop` stops a review or a run. At a terminal, `/board` shows them all on one screen, with the other agents the chat has started |

At most three runs work at once. The project's tests run on each run's files where `.telmoni/settings.json` names them: see [the project's test command](../SKILL.md#the-projects-test-command).

**Reviews and checks** need Linux, a Git working tree and an agent ready to start. The temporary copy includes tracked and nonignored untracked files in the chat's folder. It skips links, multiply hard-linked files, `.env*`, `credentials.json`, `scratch/` and `target/`. Telmoni deletes the copy when the reviewer stops.

**Runs and evaluations** work on Linux and macOS. They need a recorded chat in a Git working tree. A run gets the repository's history and the working files from the start of the run or, during a turn, from before that turn. Files excluded from the working snapshot can still be present in the repository's history or committed tree. Keeping a run's changes needs Git 2.38 or later.

## Reopening and forgetting chats

- Each chat is recorded under `chats/` in the CLI's configuration directory, readable by the user alone. It is never synced: parts of it go only to the agents in the chat, as the chat itself does. A chat whose record cannot be written says so as it opens and goes on unrecorded, with no runs or evaluations, and cannot be reopened.
- `telmoni resume` lists the chats held in the folder, newest first. Run in the folder a chat was held in, `telmoni resume <CHAT>` reopens it, with the agent that last worked in it or the one `--agent` names; anywhere else it refuses. Each agent starts a new session and is caught up from the record, after the user sees what it will be sent.
- `telmoni forget <CHAT>` deletes a chat's record, its snapshots and its runs' clones, once it is closed. The folder's memories and evaluations stay. Chats are kept until forgotten.
