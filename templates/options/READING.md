# Reading log

An option. [Trail Atlas](https://github.com/jointsome0-lgtm/atlas) (command `tatlas`, package `trail-atlas` on PyPI, MIT) keeps a record of who read what, in a Git repository of its own: the learner's reading in the learner's own words, and an agent's reading apart from it.

Worth adding when a branch leans on a book, a course or long articles and the learner wants one history of reading across all branches. A branch that is all practice does not need it. Offer it when the first reading comes up, not during setup.

## What a record is

- **A history of reading, not a step done.** Steps, and XP if used, stay in each branch's PROGRESS.md. The roadmap's sources still choose what to read.
- **The learner's reading is recorded when the learner says so**, with what they said. Nothing is inferred from a link being opened.
- **An agent's reading is the agent's.** When a tutor reads a chapter to prepare a step, that record has the agent as its actor and never counts as the learner's.

## Setting it up

The install and the place of the store need the learner's approval.

```sh
uv tool install trail-atlas          # or: pipx install trail-atlas

export TRAIL_ATLAS_STORE=~/learn/reading-store    # also in the shell profile
tatlas --store "$TRAIL_ATLAS_STORE" init
tatlas --store "$TRAIL_ATLAS_STORE" profile --id <learner> --kind person --name "<Name>"
tatlas --store "$TRAIL_ATLAS_STORE" profile --id agy --kind agent --name "agy"
```

The store is a Git repository outside every other repository, private to its owner. A remote copy is optional and private.

## Recording

The learner's reading, written down by the tutor:

```sh
tatlas --store "$TRAIL_ATLAS_STORE" add \
  --material https://linuxcommand.org/tlcl.php --portion "chapter 6" --action read \
  --actor <learner> --original "<the learner's own words about it>" \
  --recorded-by agy --model <model> --copy <session id>
```

`tatlas list` shows the records, and `tatlas mark` sets a material as the focus or for later. `tatlas --help` has the rest.

## Rules for the tutor

Copy these into the hub's TUTORING.md when the learner takes the option.

- The store's path is in `$TRAIL_ATLAS_STORE`; pass it as `--store`. If the variable is unset, ask the learner. Never guess a path and never create a second store.
- A record of the learner's reading has the learner as `--actor`, their own words in `--original` and the agent that writes it in `--recorded-by`. The tutor's remarks go in `--commentary`, apart from the learner's words.
- Each agent tool has one profile of kind `agent`, made at its first record. The model goes in `--model` and the session in `--copy`, never in the profile.
- If the store has a remote and is used from several machines, pull before writing on a machine that may be behind.
