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

## Other agents, in short

The same idea, as the learner behind this kit set it up. Mentioned for whoever uses these tools; nothing here is needed for agy.

- **Claude Code.** A `.claude/settings.json` in each learning repository that denies the tools a tutor never needs:

  ```json
  {
    "permissions": {
      "deny": ["Agent", "Workflow", "Artifact", "ScheduleWakeup", "CronCreate", "RemoteTrigger"]
    }
  }
  ```

  Add the connectors you have and do not want in a lesson, each as `mcp__<server>`.

- **Codex.** A small launcher that starts `codex` with its own short instructions file in place of the default base prompt (`-c model_instructions_file=…`), switches off apps, plugins, multi-agent, browser and computer use, hooks and memories with `--disable`, and disables every skill and MCP server it finds. The instructions file is the same text as `agy/tutor.md`, plus one Codex matter: a single command's output is cut near 10k tokens, so the files read at the start of a session are split over two or three calls.
