# learning-hub (an example, shortened)

> **An example, not a plan.** Three rows from another learner's hub, as they stood in December 2026, with the tables that grew around them. A new hub starts with an empty table.

**Current focus:** one main branch, chosen by the learner; the others are side branches, done by mood, with no order, quota or debt.

| Branch | Repository | Current / nearest step | Evidence and status |
| --- | --- | --- | --- |
| Linux | [learn-linux](../learn-linux) | Stage 1, step 1d1, explanation | The diagnostic (eight parts) is done and the stage is planned from its gaps; 4 of 22 steps checked. The final check 2a, OverTheWire Bandit levels 0 to 12, is the one step set ahead. |
| Mathematics (support) | [learn-math](../learn-math) | On demand: the node another branch needs, or the learner's choice | A placement was held first; 6 of 80 items checked. Recurring arithmetic slips are kept in a slip queue in its PROGRESS.md. |

## Completed branches

A branch moves here when the learner records it as completed. cognition-tree then draws it as a constellation in the sky above the tree; once a new step is set, it grows on the tree again.

| Branch | Repository | Completed | Evidence |
| --- | --- | --- | --- |
| Vim | [learn-vim](../learn-vim) | 2026-11-03 | All seven stages closed, from Basics to Visual. A new stage brings the branch back. |

## Locked branches

A locked branch opens only after its prerequisites in the other branches are met. Until then it has no repository and no steps; the learner may open it earlier at any time.

| Branch | Source | Opens after all of | Order inside, once open |
| --- | --- | --- | --- |
| Networks | [Beej's Guide to Network Concepts](https://beej.us/guide/bgnet0/), free | Linux 2a (Bandit levels 0 to 12) | Networks by hand: `curl`, `nc`, `dig`, `ss`, `tcpdump`, `nmap`, against the learner's own machine or a local lab, in the same drill format. |

The same lock in `tree.toml`, which cognition-tree reads:

```toml
schema = 1

[[locked]]
id = "learn-net"
title = "Networks"
note = "Networks by hand, against the learner's own machine or a local lab."
source = { title = "Beej's Guide to Network Concepts", url = "https://beej.us/guide/bgnet0/" }

[[locked.requires]]
repo = "learn-linux"
step = "2a"
label = "OverTheWire Bandit, levels 0 to 12"
```
