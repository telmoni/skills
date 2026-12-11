# Setup

Install the CLI, find the agents on the machine, add the ones the user wants and see which are ready. Telmoni starts the agents the user installed: it installs, downloads and signs in to nothing by itself.

## Contents

- [Install the CLI](#install-the-cli)
- [The agents and what Telmoni starts](#the-agents-and-what-telmoni-starts)
- [Set up Zed](#set-up-zed)
- [Add the agents and check them](#add-the-agents-and-check-them)
- [When an agent is not found or will not start](#when-an-agent-is-not-found-or-will-not-start)

## Install the CLI

Check first: `telmoni --version`. If it is missing, offer the user the ways in [the CLI's README](https://github.com/telmoni/telmoni#install), and install only on their yes. There is no stable release yet: fixes land on the repository's `main` branch, and only `main` is supported.

| Way | How |
| --- | --- |
| From a clone of `main`, the README's first way | `git clone https://github.com/telmoni/telmoni`, then `cargo install --locked --path .` in it. [rustup](https://rustup.rs) installs the toolchain the repository pins, and a C compiler and linker are needed too |
| The release installer, on Linux on x86_64 alone | `curl -fsSL https://github.com/telmoni/telmoni/releases/latest/download/install.sh \| sh` installs the latest release into `/usr/local/bin`, or `~/.local/bin` where that is not writable, after checking it against the release's `SHA256SUMS`. Its settings go to `sh`, not to `curl`: `\| TELMONI_INSTALL_DRY_RUN=1 sh` prints what it would change and changes nothing, and `TELMONI_INSTALL_DIR` and `TELMONI_VERSION` pick the directory and a release the same way |
| The crate, on macOS or Linux | `cargo install --locked telmoni` builds the latest release from source. It needs a Rust toolchain no older than the crate's `rust-version` (`rustup update` brings one), and a C compiler and linker |

- A release's archive and installer carry build provenance, signed through Sigstore. Where the GitHub CLI is installed, `gh attestation verify telmoni-linux-x86_64.tar.gz --repo telmoni/telmoni` checks a downloaded archive; the installer checks the checksum alone.
- If the installer or the crate finds no release, offer the clone.
- Afterwards `telmoni --version` prints the version. If the command is not found, its directory is not on the user's `PATH`: the installer names it, and `cargo install` puts the command in `~/.cargo/bin`.

## The agents and what Telmoni starts

Telmoni starts the program that speaks the Agent Client Protocol for each agent. Some agents have a protocol mode in their own command. Claude Agent and Codex use separate adapters.

| Agent | What Telmoni starts | ID to add | Sign-in, in the agent's own program |
| --- | --- | --- | --- |
| Claude Agent | `claude-agent-acp` | `claude-acp` | Public setup on a subscription awaits Anthropic's written approval. Skip that setup for other users |
| Codex | `codex-acp`, the protocol's adapter for it | `codex-acp` | `codex login` |
| Antigravity | `agy acp`, its own command line's protocol mode | `antigravity-acp` | Its own program. Telmoni shows its sign-in as unknown, since the agent does not say |

Telmoni also recognizes the following agents. Each handles its own sign-in.

| Agent | What Telmoni starts | ID to add |
| --- | --- | --- |
| Cline | `cline --acp` | `cline` |
| Cursor | `cursor-agent acp` | `cursor` |
| Factory Droid | `droid exec --output-format acp` | `factory-droid` |
| Gemini CLI | `gemini --acp` | `gemini` |
| GitHub Copilot | `copilot --acp` | `github-copilot-cli` |
| goose | `goose acp` | `goose` |
| Grok Build | `grok agent stdio` | `grok-build` |
| Kimi Code | `kimi acp` | `kimi-code` |
| Kiro CLI | `kiro-cli acp` | `kiro` |
| Mistral Vibe | `vibe-acp` | `mistral-vibe` |
| OpenCode | `opencode acp` | `opencode` |
| Qwen Code | `qwen --acp` | `qwen-code` |

- Telmoni is built and tried with Claude Agent and Codex first, then Antigravity. The others are found and can be added, but have not been tried with it: say so if the user picks one.
- Gemini CLI serves no individual Google plan, only a paid API key set in its own settings, and its terms forbid using its Google sign-in in other software. Tell the user before they add it.
- The protocol's project publishes the Codex adapter. With the user's yes, install it on `PATH` as its README describes. Telmoni can also find a copy installed by Zed. [Codex adapter](https://github.com/agentclientprotocol/codex-acp)
- An adapter can carry its own agent, so updating the user's CLI may leave the version used in a chat unchanged. The Codex adapter bundles a compatible Codex. Its optional `CODEX_PATH` selects another installed binary. When the user has set that override, check the adapter and selected binary versions together.

## Add the agents and check them

1. `telmoni agent scan` lists the agents found by the commands above on `PATH`, and those Zed installed, each with its ID. An agent found in both is started from `PATH`.
2. Compare the scan with the agents the user wants to set up, observing the sign-in limits above. For example, a user may already have `codex` but still need its adapter. Install a missing adapter on the user's yes, then scan again.
3. For each agent the user chose, `telmoni agent add <ID>`. A chat starts with the first one added.
4. `telmoni agent list` starts each agent added, sends it no prompt, and shows whether it is signed in, with its models and modes. It waits up to thirty seconds for the slowest. `--json` gives one object whose `agents` each have `signIn`: `signedIn`, `signedOut`, `notNeeded` or `unknown`, or null where the agent was not found or could not be asked, as `found` and `problem` say.
5. For an agent whose setup is offered above, the user signs in with the command `agent list` shows, or with the agent's own program, then lists again. When the sign-in state is unknown, the chat tries the agent when picked and says why if it cannot start it.
6. Tell the user how to begin: `telmoni` in the folder they want to work in opens a chat with the first agent added.

An agent the scan does not find, such as one installed under another name or by another editor, is added by hand: `telmoni agent add <ID> --command <ABSOLUTE-PATH> [-- ARGS...]`, for any program that speaks the protocol. `telmoni agent remove <ID>` drops one from Telmoni's list and deletes nothing from the machine.

## Set up Zed

Check that the chosen binary supports `telmoni acp --help`, and that the agents the user wants are added. In Zed’s Agent Settings, choose **External Agents → Add Agent → Add Custom Agent**. Use the absolute path of that binary as the `command`, with `["acp"]` as its `args`. A complete settings example is in [the CLI README](https://github.com/telmoni/telmoni#use-several-agents-in-one-zed-thread).

Start a Telmoni thread in the Agent Panel. Use the model picker to change agents. A cross-agent selection shows the handover, which goes to the recipient with the next message only after approval. Declining keeps the current agent ready. The terminal is where Telmoni’s slash commands run.

## When an agent is not found or will not start

| What the user sees | Why, and what to do |
| --- | --- |
| `No agents found on this machine` | No command Telmoni knows is on `PATH`, and Zed installed none. Install what Telmoni starts for the user's agents, such as an adapter, or add a program by hand |
| An agent the user has installed is missing from the scan | Its usual command is not what Telmoni starts: Claude Code and Codex need their adapters. Or it is installed under another name: add it by hand |
| The scan lists an agent the user does not have | A scan knows an agent by its command's name alone, so another program with that name is taken for it: the legacy Kimi CLI's `kimi` is listed as Kimi Code, and where nothing else holds `cursor-agent`, Grok Build's installer links that name to its own program, which is then listed as Cursor too. Add only the agents the user has |
| `` `<ID>` is not one of your agents `` | `telmoni agent add <ID>` |
| `` `<ID>` is no longer found on this machine `` | Its command was moved or removed: `telmoni agent scan` shows what is there now |
| `the agent is not signed in` as a chat opens | The user signs in with that agent's own program, then starts the chat again |
| A model dimmed in `/model` | Its agent is signed out, does not say whether it is signed in, or could not be asked. A signed-out agent's models are refused, with the way to sign in. Any other is tried, and if its agent cannot start, the chat says why and stays with the agent it had |
| A chat ends, naming a command | The working agent stopped. Telmoni discards the agent's own error output, so the user runs that command by hand to see why |
| `agent list` or `/model` is slow | Each agent asked may take seconds to start |
| `skills/system/run-workflow/SKILL.md` appears in the folder | Antigravity's adapter as Zed installs it writes it as a session opens. With `agy` on `PATH`, Telmoni starts `agy acp` instead |
| `TELMONI_CONFIG_DIR must be an absolute path` | It is taken as an absolute path only |
| A review, check, run or evaluation refuses to start | Check the agent's sign-in and the requirements for that command in [The chat](chat.md#several-agents-at-once) |
