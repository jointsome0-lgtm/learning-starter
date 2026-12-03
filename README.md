# learning-starter

A starting kit for learning with a coding agent as your tutor: your own profile, your own branches, one small step at a time, and a map of it all as a skill tree.

Nothing here is a curriculum. The agent talks with you first, writes down who you are and what you want, and only then proposes branches, with you. The branches in [examples/](examples/README.md) belong to another learner; they show what the forms look like in use and are not meant to be followed.

## Быстрый старт

Нужны `git` и агент в терминале. Набор проверен с Antigravity CLI (`agy`) и Gemini 4 Neon, но подойдёт любой агент, который читает `AGENTS.md`.

```sh
mkdir -p ~/learn && cd ~/learn
git clone https://github.com/jointsome0-lgtm/learning-starter
cd learning-starter
agy
```

И первое сообщение агенту:

> Прочитай BOOTSTRAP.md в этой папке и начни с фазы 0. Задавай по одному вопросу за раз и ничего не создавай на диске, пока мы не договоримся. В папку examples/ пока не заглядывай.

Дальше агент сам ведёт: сначала разговор, потом твой профиль, потом твои ветки. Настройка занимает несколько подходов, прерваться можно в любой момент: следующая сессия продолжит с того же места.

## What is inside

| Path | What it is |
| --- | --- |
| [BOOTSTRAP.md](BOOTSTRAP.md) | What the agent does in the first sessions, phase by phase |
| [templates/hub/](templates/hub/) | The hub: the learner's profile, the tutoring rules, the list of branches |
| [templates/branch/](templates/branch/) | One learning branch: tutor rules, topics, progress |
| [templates/stage/](templates/stage/) | One stage of a branch: its checklist and session record |
| [templates/options/](templates/options/README.md) | Things to add only if wanted: experience points, locked branches, a reading log |
| [examples/](examples/README.md) | Another learner's files, for reference |
| [harness/](harness/README.md) | Settings that keep the agent lean: a tutor agent for `agy`, a deny list for Claude Code, a launcher for Codex |

## How it works

- **A hub and branches.** The hub holds who you are (`LEARNER.md`), how you want to be taught (`TUTORING.md`) and the list of your branches. Each branch is a folder of its own with its route and its record. Everything is plain Markdown under Git, on your machine.
- **A stage is planned when it starts.** A roadmap names topics, not steps. Before a stage, a short diagnostic without help shows what you can already do; only the gaps become steps. Nothing you know is taught again, and no long path is laid out ahead.
- **One small step.** A short explanation, a guided attempt, a review, then a variation you do alone. You do the work; the tutor gives a hint when you ask. A step is done when you can do it without help.
- **An honest record.** What you did alone, what help you got and what the agent did are written down apart. A passing run or a ticked box proves nothing by itself.
- **No debt.** No quotas, no deadlines, no streaks. A missed week owes nothing.
- **A map.** [cognition-tree](https://github.com/jointsome0-lgtm/cognition-tree) reads the same files and draws all branches as one tree: steps are nodes, done steps fill in, the current step is ringed. It runs locally and the page stays with you.

## After setup

You end up with this, and the kit is no longer needed:

```
~/learn/
  learning-hub/      your profile, your rules, your list of branches
  learn-…/           your branches, one folder each
  cognition-tree/    the map, if you want it
```

To study, open the agent in a branch folder and say what you want to do next.

## License

[MIT](LICENSE).
