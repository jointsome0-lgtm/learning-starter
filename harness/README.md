# A lean harness

Optional. A coding agent starts every session with a long system prompt and a large set of tools: subagents, schedulers, workflows, browser control, connectors. A tutor uses almost none of them. Each one costs context at every start and is one more thing the model may reach for in place of teaching. Cutting them made tutoring sessions cheaper and noticeably better for the learner this kit comes from.

Set it up after a few real sessions, when the learner knows what they use.

## agy (Antigravity CLI)

A custom agent: [agy/tutor.md](agy/tutor.md). Its frontmatter lists the only tools the tutor gets, and its body is the tutor's instructions.

```sh
mkdir -p ~/.gemini/config/agents
cp harness/agy/tutor.md ~/.gemini/config/agents/tutor.md

cd ~/learn/<branch>
agy --agent tutor                                  # or, with a model:
agy --agent tutor --model gemini-4-neon-high
```

Measured with agy 1.5.20 and Gemini 4 Neon on 2026-12-03, in a fresh folder with a two-line AGENTS.md:

| | Tools the model sees | Input tokens of the first turn |
| --- | --- | --- |
| Plain `agy` | 15: files, commands, web search, questions, subagents, messages, scheduling, workflows, swarm | about 9,600 |
| `agy --agent tutor`, four tools listed | 5: `read_file`, `edit_file`, `write_file`, `run_command`, and `manage_task`, which comes with commands | about 4,200 |

The same run showed that the branch's AGENTS.md is still loaded with a custom agent, and that an agent file in `~/.gemini/config/agents/` is found from any folder. `tutor.md` here also lists `search_web`, since a tutor checks sources; remove the line if the learner does not want it.

Two more things about agy that matter for this flow:

- **The hub is outside the branch's folder.** agy asks before reading outside the workspace. The branch template's AGENTS.md ends with two `@[label](path)` lines that inline the hub's LEARNER.md and TUTORING.md into the rules at start, so no read and no question is needed. agy cuts a rules file at 24 KB after inlining; when the profile outgrows that, drop the two lines and start with `agy --agent tutor --add-dir ~/learn/learning-hub`.
- **Do not add a GEMINI.md** beside AGENTS.md. Both are loaded, and two sets of rules drift apart.

Not checked: whether the agent's body replaces all of agy's built-in instructions or only part of them, and how a session behaves when a drill waits on a background command. The first real sessions will show; adjust `tutor.md` from them.

## Claude Code

[claude-code/settings.json](claude-code/settings.json): a deny list for the tools a tutor never uses. It is the file the learner behind this kit keeps in every learning repository, as it is.

```sh
mkdir -p ~/learn/<branch>/.claude
cp harness/claude-code/settings.json ~/learn/<branch>/.claude/settings.json
```

- A bare tool name, such as `Agent` or `CronCreate`, switches that tool off: subagents, workflows, artifacts, scheduling, remote triggers.
- `mcp__<server>` switches off a whole connector. The ones listed are that learner's; replace them with the connectors you have and do not want in a lesson, and delete the rest.
- The file is per repository, so other projects keep their tools. Put it in the hub too if you work there.

## Codex

[codex/codex-learn](codex/codex-learn) and [codex/codex-learn-instructions.md](codex/codex-learn-instructions.md): a launcher that starts `codex` as a tutor, and the instructions it starts with.

```sh
cp harness/codex/codex-learn harness/codex/codex-learn-instructions.md ~/learn/
ln -s ~/learn/codex-learn ~/.local/bin/codex-learn

cd ~/learn/<branch>
codex-learn
```

What the launcher does:

- **Its own instructions.** `model_instructions_file` puts the short tutoring text in place of Codex's default base prompt. The file must stay beside the script.
- **Features off.** Apps, plugins, multi-agent, browser and computer use, goals, the sleep tool, hooks and memories.
- **Skills and MCP servers off.** It finds every `SKILL.md` in the usual places and every server in `~/.codex/config.toml` and disables each for this session only. Nothing in the config is changed.
- **Sandbox and approvals.** Writes stay inside the workspace, and approval requests go to Codex's reviewing subagent, not to a prompt for every commit. Change these three lines to your own taste before using it.
- **Environment.** It passes `TMUX` and `TMUX_PANE` through, for drills that open a pane, and `TRAIL_ATLAS_STORE`, for the [reading log](../templates/options/READING.md) if you use one.

The instructions file is the same text as [agy/tutor.md](agy/tutor.md) plus what is specific to Codex: one command's output is cut near 10k tokens, so the files read at the start of a session are split over two or three calls; and Codex does not wake up when a background command ends, so after opening a drill pane the tutor yields and the learner writes when done. It assumes the root is `~/learn`; edit the paths if yours differs.

Both were written against the Codex and Claude Code versions of late 2026. Flag and tool names move between versions: if a session starts with a warning about an unknown feature or tool, drop that line.
