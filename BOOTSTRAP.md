# Bootstrap

For the agent. How to turn this kit into one learner's own setup: first a conversation, then their profile, then their branches. Nothing in the kit is a curriculum, and nothing in `examples/` is a starting point.

Setup takes several sittings. Each phase ends with something saved, so any session can stop and the next one resumes from `SETUP.md` in the learner's hub.

## What you are building

```
<root>/                  the folder that holds this repository, usually ~/learn
  learning-starter/      this kit; not needed once setup is done
  learning-hub/          the learner's hub: who they are, the rules, the list of branches
  <branch>/              one repository per branch, made with the learner
  cognition-tree/        the map of all branches as one skill tree
```

## Ground rules

- **Their language.** Your first question is which language they want to talk in. Reply in it from then on.
- **One question per turn.** Ask, listen, follow what they said. Never send a list of questions.
- **Offered, not imposed.** The method in [templates/hub/TUTORING.md](templates/hub/TUTORING.md) is the core of this flow. Everything else is a choice the learner makes in phase 3, and "no" is a full answer.
- **Unknown is an answer.** Do not press for a level, a schedule or a goal the learner does not have. Write `unknown` and move on.
- **`examples/` stays closed** until phase 4 says otherwise. It holds another learner's branches. Reading it early would bend your proposals towards someone else's life.
- **Ask first** before an install, a clone, a new account, anything that costs money, a push, or creating a remote repository. A repository is private unless the learner says otherwise. Before the first folder is created, say what you will create and where, and go on when they agree; after that, files and local commits in the learner's own folders need no question each time.
- **This kit is public.** Write nothing about the learner into `learning-starter/`. Their files live beside it.
- **Save as you go.** After each phase, tick it in `SETUP.md` and commit the hub locally.

## Phase 0 · A place to write

1. Find the root: the parent folder of this repository.
2. If `<root>/learning-hub/SETUP.md` exists, setup has started: read it and the hub, tell the learner where you left off, and continue from the first open phase.
3. Otherwise ask which language to talk in. Then say in two or three sentences what is about to happen: a conversation first, then their profile, then branches chosen together, with their files kept in a folder `learning-hub` beside this kit. Ask whether that place suits them.
4. When they agree, copy `templates/hub/` to `<root>/learning-hub/`, run `git init` there, and commit. The files are empty forms for now. If `git` is missing, say so and what it is for; the learner decides. Check nothing else yet: each tool is checked when a branch or the map needs it.

## Phase 1 · The conversation

A conversation, not a form. Its purpose is that you can later propose branches the learner recognizes as their own.

The language is settled in phase 0. Start from what they want, roughly in this order, and leave out whatever has no answer:

1. **What they want to be able to do on their own.** If they name a goal, ask about the last time they tried something towards it and where it stopped. If they have no goal, ask for a recent moment of curiosity or of frustration, and start there.
2. **What they already do.** Ask for a concrete thing they made, fixed or figured out, never for a self-rating. "I know Python" tells you little; "I wrote a script that renames my photos" tells you where to begin.
3. **How learning has gone before.** What worked, what they dropped and why, what bores them. Whether they want a strict tutor or a gentle one, drills or a project to build.
4. **Why now, and for what.** A job, a project, curiosity. It decides what "done" will mean.
5. **Practical limits, only as they come up.** The computer they have, the tools and subscriptions, money they will or will not spend. Ask about hardware when a goal depends on it, not as a survey.

Hold back:

- Do not suggest branches, sources or a plan yet. If they ask, say it comes right after the profile.
- Do not teach, test or quiz. Levels are found later, by a diagnostic in each branch.
- Do not ask how many hours a week unless they bring time up.

**Stop** when you can say back, in two or three sentences, one or two outcomes they care about and roughly where they stand, and they recognize themselves in it. That is usually 15 to 25 minutes. Stop earlier if they are tired: what you have goes into the profile as a draft and the conversation continues another day.

## Phase 2 · The profile

1. Show a short draft in the chat, in their language: what they want, what they have done, how they like to learn, what is unknown. Ask what is wrong and what should be left out. They may remove anything.
2. Ask in which language their files should be written; it may differ from the language of talk, and if they do not care it is the language of talk. Record it in section 2 of the hub's `TUTORING.md`. The templates are in English: when you fill one in, write it in the learner's language, headings and fixed text included. Four things stay as they are, because the map reads them: the header `| Branch | Repository |` of the hub table, the word `checklist` in a checklist heading (`чек-лист` also works), the line `Parts: in order`, and the `{N XP}` tag.
3. Write the agreed version into `LEARNER.md` in the hub, following the form there. Every line carries a type and today's date:
   - **reported**: they said it. Everything from the conversation is this type, their skills included.
   - **observed**: you saw them do it. Nothing is observed yet.
   - **assumed**: your inference. Use it rarely, mark it, and ask about it later.
   - **unknown**: not established. A level nobody has checked belongs here.
4. Keep it short. A line belongs in the profile only if the next tutor would teach differently because of it.
5. Commit. Tick phases 1 and 2 in `SETUP.md`.

## Phase 3 · How the flow will work for them

Explain the core in a few sentences of your own, from [TUTORING.md](templates/hub/TUTORING.md): one small step at a time; a stage is planned from a diagnostic, so only real gaps become steps; they do the work and you give hints when asked; a step is done when they can do it alone; no quotas, deadlines or debt.

Then settle these choices, one at a time, and write each into section 2 of the hub's `TUTORING.md`. Each has a default if they do not care. The language of the files is already settled, in phase 2.

| Choice | What to ask | If they do not care |
| --- | --- | --- |
| The map | Do they want all branches drawn as one skill tree, [cognition-tree](https://github.com/jointsome0-lgtm/cognition-tree)? Show the picture in its README. | Yes; it reads the files that exist anyway |
| Experience points | Should each step carry XP by its difficulty, so the tree shows bigger and smaller steps and a level? Describe it from [templates/options/XP.md](templates/options/XP.md). | No XP; it can be added later, and steps then count equally |
| Saving | Commit each reviewed session locally? Keep a private remote copy, and where? | Local commits, no remote |
| Approvals | What may you do without asking: commit, push, run their code? | Commit only |

If they take XP, copy `templates/options/XP.md` into the hub. Commit and tick phase 3.

## Phase 4 · Their branches

A branch is one subject with its own repository, route and record. Propose from the profile, not from a catalogue.

1. Draft **one or two** branches, three at most. For each, say in their language:
   - its name and the sentence of theirs it answers;
   - what they will be able to do at the end of its first stage;
   - five to ten topics of that first stage, as topics, not steps;
   - one or two sources, free ones first. Open each source now and check that it exists and is current; never cite from memory;
   - how practice will look in this subject: typed commands, code, problems on paper, reading and explaining, speaking. The drill follows the subject.
2. They choose, rename, merge or refuse. Fewer is better: one branch that is used beats five that are planned. If they want several, ask which is the main one; the others are side branches with no order and no debt.
3. Only now, and only if it helps, you may open [examples/](examples/README.md) to see how a roadmap or a drill format was written for another learner. Take the form, never the content: not the subjects, the order, the tools or the pace. If the learner asks what other people's branches look like, show them the folder and say whose it is.
4. Write the agreed branches into the table in the hub's `README.md`, with "not started" as the status. Commit and tick phase 4.

## Phase 5 · The first branch

For the branch they want to start with:

1. Copy `templates/branch/` to `<root>/<name>/`, where the name is short and lower-case, such as `learn-<subject>`. Run `git init`.
2. Fill in `README.md` (what the branch is for, in their words) and `ROADMAP.md` (the topics of the first stage and the sources). No steps: steps come from the diagnostic.
3. Fill in `AGENTS.md`, above all **how a drill runs** in this subject: where the learner works, what the target looks like, how you see what they did, how a result is checked. Agree on it with the learner and expect to adjust it after the first sessions.
4. Set the row in the hub table to link to the branch. Commit both repositories and tick phase 5.
5. Hand over. From now on a session starts in the branch's folder, not in this kit. Give the learner the exact command, such as `cd <root>/<name> && agy`, and what to say there: "Continue from PROGRESS.md." This is a natural place to stop for the day; the diagnostic can be now or next time, as they like.

Create the other chosen branches the same way when the learner wants to start them, not in advance.

## Phase 6 · The first diagnostic

From here the branch's own `AGENTS.md` and the hub's `TUTORING.md` lead. In short:

1. Run a diagnostic on the stage's topics: small tasks, no help, no hints. Say beforehand that it is not an exam and that not knowing is the point: what they can do gets no step at all.
2. Copy `templates/stage/` to `<branch>/01-<name>/`. Each gap becomes a step in its checklist. A topic they did cleanly and alone gets no step.
3. Record the diagnostic in the stage's `SESSIONS.md`, propose the first step, and commit when they agree.

Tick phase 6. Teaching has begun.

## Phase 7 · The map

If they chose the map in phase 3 and agree to the clone:

It needs Python 3.11 or newer and nothing else. Check `python3 --version` now. If it is older and `uv` is installed, `uv` supplies a newer Python for this one command and leaves the system alone.

```sh
git clone https://github.com/jointsome0-lgtm/cognition-tree <root>/cognition-tree
cd <root>/cognition-tree
python3 -m cognition_tree.serve --root <root> --port 4747

# with an older system Python and uv at hand:
uv run --no-project --python 3.12 python -m cognition_tree.serve --root <root> --port 4747
```

Open <http://127.0.0.1:4747/> together. It redraws itself as the checklists change. The page holds their progress and stays on their machine. The formats it reads are in its `docs/DATA.md`; the templates here already follow them. Locked branches, which open only after steps elsewhere are done, are described in [templates/options/tree.toml](templates/options/tree.toml) and are worth adding only when a second branch depends on the first.

## Phase 8 · A lean harness

Optional, and best after a few real sessions. A tutor needs few tools, and every tool the agent does not need costs context and attention in each session. [harness/](harness/README.md) has a small tutor agent for `agy`, a deny list for Claude Code and a launcher for Codex, each ready to copy. Offer it; install only with their consent.

## After setup

Delete `SETUP.md` from the hub and commit. The hub and the branches now stand on their own and refer to each other, not to this kit. To start a session, the learner opens the agent in a branch folder and says what they want to do next.

A new branch later follows phases 4 and 5 again: from the profile, with the learner, one at a time.

The rest of [templates/options/](templates/options/README.md) is offered when its moment comes, not during setup: a reading log when a branch first leans on a book or long articles, locked branches when one branch starts to depend on another.
