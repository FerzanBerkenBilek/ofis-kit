# Ofis

[![An office building that works through the night: jobs come in at dusk, windows light up as the team works, and one approval is left in the morning](images/cover.gif)](https://ferzanberkenbilek.github.io/ofis-kit/)

Ofis is a Claude Code team that lives on your own server. In the evening you write a job to the CTO. The CTO splits it, a team works on the parts side by side, and the result is merged and tested. In the morning one thing is left for you: the approval.

*Ofis* is Turkish for *office*. You can click through the board yourself in the **[interactive tour](https://ferzanberkenbilek.github.io/ofis-kit/)**.

## Real terminals, not agents

The members of Ofis are not agents. There are no subagents behind the names, and this is not the agent teams feature. Every member is an ordinary `claude` session in its own tmux pane.

- **You can walk in.** Open any terminal from the board, read along, type.
- **Everyone has their own desk.** Their own chat, their own copy of the code (a git worktree) and their own ten ports.
- **They keep going without you.** Close the laptop, lose the connection, go to sleep. After a server restart every session comes back to its own chat.
- **Waiting costs nothing.** A session that waits for work does not use up your Claude limit.

## One job, one team, one commit

![A job card is split into three parts, three engineers work at the same time, the parts are merged into one change and tested, and the job waits for a commit](images/job.gif)

1. **Write.** You tell the project's CTO what you want, in your own words.
2. **Split.** The CTO looks up earlier work in the archive, writes the brief and gives each part that can run on its own to one engineer. There is no fixed team size, the server is the only limit.
3. **Work.** The engineers work at the same time, each in their own folder, and test their own part.
4. **Merge.** The parts become one change without a single commit. If two people changed the same line, the merge stops and names the file and the people.
5. **Test.** The merged result is tested in a folder of its own. If it fails, it goes back to the engineer.
6. **Next.** The job waits for your commit. The CTO does not wait, it opens the next job.

## Who does what

| Role | Job | Stays out of |
|---|---|---|
| **You** | Give the jobs, answer the questions, approve | Nothing, the last word is yours |
| **CTO**, one per project | Splits the job, merges the parts, has them tested, keeps the archive | Writing code |
| **Engineer**, as many as the job needs | Writes and tests one part, leaves when the job is committed | Other engineers' folders |
| **CEO** | Knows every project and the server, answers "what happened last night?" | Handing out work |
| **kit** | Looks after Ofis itself, repairs the board and the commands | Your projects |

## The whole office on one screen

![The board shows three projects with their CTOs, tickets and engineers. A click opens the terminals of a whole team side by side, then the finished ticket moves to the list that waits for a commit](images/board.gif)

Type `ofis` and the board opens. You see every project, every ticket and every engineer, what waits for your commit and who has a question for you. Click a ticket to see its team. Click a person to open that terminal. Press `t` to open the whole team side by side, and `F2` to come back.

| Mark | Meaning | Mark | Meaning |
|:-:|---|:-:|---|
| `●` | working | `□` | waiting for a test |
| `◐` | done for now, a command still runs | `■` | waiting for your commit |
| `○` | waiting | `✔` | done |
| `◆` | has a question for you | `✗` | error |

It all runs over SSH, so your phone works too. The board rearranges itself for narrow screens.

> The pictures and the tour are drawn in English. The real board, the commands and their messages are in Turkish. The setup guide [explains the words](server-setup.md#turkish-words-you-will-see) you will meet.

## The last word is yours

![Claude tries a git push and is turned away at the gate. You type the ticket number, the gate opens, and the job is committed in your name](images/approval.gif)

Claude cannot commit, merge, push or open a pull request here. Two separate locks see to that. One reads each command before it runs, the other sits in git itself and catches scripts as well.

Your side is short. `ticket-commit` shows the message, the files and the test result, then asks. `ticket-push` shows what goes out, checks that you are the author and looks for traces of Claude, then asks.

```bash
ticket-commit store 12     # type 12: one job, one commit, in your name
ticket-commit store sira   # several jobs: one approval, separate commits
ticket-push store          # type store: off to GitHub
```

## It remembers

Every project has its own archive, all of it plain text:

- `STATUS.md`: where things stand and what comes next
- `DECISIONS.md`: what was decided, and why
- `YAPILANLAR.md` ("what was done"): a short record of every finished job, with a warning for whoever touches it next
- `gorevler/` ("jobs"): the brief, the reports and the backups of each ticket

The CTO searches the archive before starting something new. You can do the same with `ofis-ara store coupon`. No project can write into another project's archive.

## It looks after your server

- **Limits.** RAM, CPU and disk stop at 90%. An engineer who would push past that waits for room. Nobody who is working gets stopped.
- **Tests take turns.** At most three full test runs at a time, across all projects.
- **Backups.** Work that is not committed yet is saved every ten minutes. `ofis-yedek` ("backup") packs the archive, the open work and the settings into one file.
- **Your accounts stay out.** The connections of your Claude account, such as mail and files, are not loaded in these sessions.

All of these limits live in one file, `ayar.env`. So does the choice of model for the CTO and the engineers.

## Install

You need Ubuntu Server 24.04, a Claude plan with high limits, and a server that nobody else uses. Run everything as your normal user, not as root.

**1. Tools.** Get Node.js 22 or newer and [Claude Code](https://code.claude.com/docs) from their own sites, run `claude` once and sign in. The rest comes from Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y tmux git git-lfs jq python3-venv iproute2 procps util-linux tzdata curl
```

**2. Your name.** Commits are made with it:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**3. Ofis.**

```bash
git clone https://github.com/FerzanBerkenBilek/ofis-kit.git ~/ofis-package
tar xzf ~/ofis-package/ofis-kit.tar.gz -C ~
cd ~/ofis-kit && bash install.sh && bash verify.sh --board
```

The last line should read `SONUÇ: her şey yolunda` ("result: all is well"). If the installer says that `~/.local/bin` is not in your `PATH`, run the line it prints and open a new terminal.

**4. Your first project.** Answer the trust question once with **Yes** and leave with `/exit`, then open the project and the board:

```bash
cd ~/ofis && claude
proje-ac store <repo> <branch>
ofis
```

The long version, with expected results, project environments and troubleshooting, is in [server-setup.md](server-setup.md) (fourteen steps). There is a [Turkish version](sunucuya-sistem-kurulumu.md) too.

## What is in here

| File | What it is |
|---|---|
| [`ofis-kit.tar.gz`](ofis-kit.tar.gz) | Ofis itself: the board, the commands, the roles, the locks and their tests |
| [`ayar.env`](ayar.env) | The settings, for a look before you install |
| [`server-setup.md`](server-setup.md) | The full setup guide |
| [`sunucuya-sistem-kurulumu.md`](sunucuya-sistem-kurulumu.md) | The same guide in Turkish |
| `index.html` | The interactive tour |
| `images/` | The animations on this page |

## Good to know

- Many teams mean a lot of usage. Your Claude plan should have high limits.
- One server, one person. All sessions run as the same Linux user.
- The locks guard against accidents. They do not stop a script that is written to get around them.
- Ofis does not deploy and does not open pull requests. Those steps stay with you.
- The installation in the full guide has been tried on an empty server. Its steps for adding a project have not been tried in that order yet. If a step does not show what it should, stop there.

Ofis is a custom setup that runs on top of Claude Code. It is not an Anthropic product.
