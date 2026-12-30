# Setting up Ofis on a server

This guide turns an empty Ubuntu server into an office of Claude Code terminals that run inside tmux. The CEO terminal keeps an eye on the server and the projects. Every project has a CTO of its own, who splits the work and hands it to engineer terminals.

- Replace the words in **CAPITALS** with your own values: `USER`, `SERVER`, `PROJECT`, `BRANCH` and so on.
- Go in order. If you do not see the **Expected** result, stop there. Steps 1 to 9 have been tried on an empty server, except for the GitHub login. Adding a project has not been tried in this order yet.
- Never type passwords, login codes or `.env` values into a chat.
- The board, the commands and their messages are in Turkish. This guide quotes them as they appear and explains them.

**Contents:** [What you need](#what-you-need) · [Installation](#installation) · [Adding a project](#adding-a-project) · [Troubleshooting](#troubleshooting) · [Upkeep](#upkeep) · [How it works](#how-it-works) · [Turkish words you will see](#turkish-words-you-will-see)

---

## What you need

| You need | Details |
|---|---|
| **A server** | Ubuntu Server 24.04 LTS for one person, and a user with `sudo` rights |
| **Recommended size** | 16 cores, 32 GB of RAM, 8 GB of swap, a 256 GB disk |
| **The package** | `ofis-kit.tar.gz` and `ayar.env` from this repo; step 1 downloads them |
| **Your own accounts** | A Claude plan with high limits that includes Claude Code, and a GitHub account that can write to your repos |
| **A PC** | With an SSH client (Termius or PowerShell) |

- `ofis-kit` holds the board, the roles, the commit lock and all commands. It was written for this setup.
- A smaller server works the same way, with fewer engineers at a time.
- If the server's internet access is restricted, allow Ubuntu, NodeSource, npm, GitHub, Docker Hub, PyPI and the [Claude Code addresses](https://code.claude.com/docs/en/network-config#network-access-requirements).

---

## Installation

### 1. Log in and download the package

From your PC:

```powershell
ssh USER@SERVER
```

Change the first password you were given:

```bash
passwd
```

Download this repo to `~/ofis-package`:

```bash
git clone https://github.com/FerzanBerkenBilek/ofis-kit.git ~/ofis-package
ls ~/ofis-package
```

**Expected:** The list includes `ofis-kit.tar.gz` and `ayar.env`. If `git` is not found, run `sudo apt install -y git` first.

### 2. Prepare the server

Update it, set your time zone and restart:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo timedatectl set-timezone Europe/Istanbul
sudo reboot
```

Log in again and check:

```bash
lsb_release -ds; df -h /; sudo vgs; timedatectl | grep synchronized
```

**Expected:** Ubuntu 24.04 and `synchronized: yes`.

- **If it says 22.04,** move to 24.04 with `sudo do-release-upgrade`. When it asks about settings files, keep the current ones.
- **If `VFree` is large,** part of the disk is still unused. Leave about 20 GB free and add the rest, for example:

```bash
sudo lvextend -r -L +130G /dev/ubuntu-vg/ubuntu-lv
```

### 3. Install the programs

```bash
sudo apt install -y curl ca-certificates gnupg
curl -fsSL https://deb.nodesource.com/setup_24.x -o /tmp/nodesource.sh
sudo -E bash /tmp/nodesource.sh
sudo apt install -y nodejs tmux git git-lfs gh jq ripgrep unzip python3-venv docker.io docker-compose-v2
sudo usermod -aG docker "$USER"
git lfs install
```

```bash
node -v; tmux -V; docker --version; gh --version | head -1; git lfs version
```

**Expected:** Node `v24`, tmux `3.4` and a version for each of the others.

Docker access starts to work after the restart in step 7. It is close to administrator access, and the Claude sessions get it too. That is one reason why the server should belong to one person.

### 4. Log in to GitHub

```bash
gh auth login
```

Choose **GitHub.com**, **HTTPS**, **Yes** and **Login with a web browser**. Enter the code at `github.com/login/device` in the browser on your PC. The warning "Failed opening a web browser" is normal.

The name and address that your commits will carry:

```bash
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR_GITHUB_EMAIL"
```

You can leave this step until you add a project. The installation itself does not need it.

### 5. Install Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash -s 2.1.358
grep -q '.local/bin' ~/.bashrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
mkdir -p ~/ofis && cd ~/ofis && claude
```

1. Choose your Claude account and approve the link in the browser on your PC.
2. Answer the question about trusting the folder with **Yes**.
3. Type `hello`, wait for the answer and leave with `/exit`.

Ofis was tested with version 2.1.358. Claude Code updates itself afterwards.

### 6. Install Ofis

```bash
sudo loginctl enable-linger "$USER"
tar xzf ~/ofis-package/ofis-kit.tar.gz -C ~
cd ~/ofis-kit && bash install.sh
cp ~/ofis-package/ayar.env ~/.config/ofis/ayar.env
echo 'unbind -n MouseDown3Pane' >> ~/.tmux.conf
bash verify.sh --board
```

The first line lets Ofis start with the server, before you log in. Do not use `sudo` for the others. The `unbind` line turns off a tmux right-click menu that gets in the way of pasting.

**Expected:** The last line is `SONUÇ: her şey yolunda` ("result: all is well").

All limits are in `~/.config/ofis/ayar.env`: 700,000 tokens of context for a CTO, 90% for RAM, CPU and disk, and at most three full test runs at a time.

### 7. Restart

```bash
sudo reboot
```

Wait three minutes, log in and check:

```bash
tmux ls; docker ps; systemctl --user is-active ofis
ofis-durum | grep -i sorun || echo "no problems"
```

**Expected:** `ceo` is in the list, `docker ps` shows no error, the service is `active`, and the last line is `no problems`. Ignore a warning about `kit`, which you open in step 9.

If the service says `activating` and `tmux ls` is empty, nothing is wrong. Ofis is waiting for the network and for the clock to be set. Look again in a few minutes.

### 8. Open the board

```bash
ofis
```

Click the CEO box. If it asks whether you trust the folder, answer **Yes**. Set the context limit first:

```text
/autocompact 700k
```

Then ask:

```text
How is the server doing, and are there any open projects? Answer in English.
```

**Expected:** It describes the state of the server and says that there are no projects.

`F2` takes you back to the board and `q` leaves it. The sessions keep running. Use two tabs in your SSH client, one for the board and one for a plain terminal. The commands in this guide belong in the plain one.

### 9. Open the maintenance session

`kit` is a separate Claude session that repairs the board and the commands. It works without asking for permission, so do not give it project work.

```bash
kit-ac
```

The first time, it may say `kit oturumu 30 saniyede açılmadı` ("the kit session did not open within 30 seconds"). The session is open and waits for an answer from you. Go in:

```bash
tmux attach -t kit
```

1. Answer the question about trusting the folder with **Yes**.
2. If it warns about bypass permissions, choose **Yes, I accept**. "No" may be selected already.
3. Send this:

```text
This folder is the source of ofis-kit and you are responsible for looking after it.
Read KURULUM.md and kit/docs/KULLANIM.md. Do not change anything. Give me a
short summary in English.
```

4. When the answer is there, leave with `Ctrl+B`, then `D`. Do not type `/exit`, the session should stay open.

**Expected:** `kit-ac --no-attach` prints `Kit oturumu zaten açık` ("the kit session is already open").

**Ofis is ready.** Everything below is repeated for each project.

---

## Adding a project

`PROJECT` is a short name in lowercase, without spaces. `BRANCH` is the branch that your commits go to.

### 10. Get the repo

```bash
git clone --branch BRANCH REPO_ADDRESS ~/repos/PROJECT
```

If `BRANCH` is behind your main branch, bring it up to date before you go on.

### 11. Set up the test environment

Every engineer needs a database and ports of their own, otherwise the tests disturb each other. Skip this step if the project has no database and no services.

```bash
tmux new -s PROJECT-setup -c ~/repos/PROJECT
```

Type `claude`, answer the trust question with **Yes** and send:

```text
Set up the development environment of PROJECT on this server. This is a
one-time job. First read the setup documents in the repo and the section
"Proje ortamı" in ~/.local/share/ofis/docs/KULLANIM.md.

LIMITS
- No commit, push or merge. Do not change files that git tracks. Keep extra
  files under ~/ofis-ortam/PROJECT/.
- Open all ports on 127.0.0.1 only and check that with ss. Do not touch the
  ports and containers of other projects.
- Do not connect to the live system. No real e-mail may go out.
- Do not print the values of passwords and keys, on screen or in the report.
- If something needs sudo, give me the command.

TO DO
1. Install the dependencies, the database and the services it needs. They
   should start by themselves when the server restarts.
2. For the main clone: .env (chmod 600), migrations, seed data, a test user.
3. Write ortam-hazirla and ortam-sil in ~/ofis-ortam/PROJECT/bin/. Every
   engineer gets their own .env, database and 10 ports, and nobody affects
   anybody else. It must be safe to run them again after an interruption.
   ortam-sil removes only what it created. Do not use "| head" together with
   pipefail in the scripts.
4. Write ENGINEER.md (commands, ports, quick test and full test) and RAPOR.md.
5. Try it: the tests, starting the app, and tests in two temporary worktrees
   at the same time. Remove the temporary ones at the end.
6. Measure the RAM and disk of one environment and the RAM of a full test.

Give me a short report: what you installed, ports, test results,
measurements, and the decisions that are mine.
```

- If you already have a `.env` file, copy it to the server as `~/transfer/PROJECT.env` first and add its place to the prompt.
- Close the session when it is done: `tmux kill-session -t PROJECT-setup`
- To see the app on your PC, run `ssh -N -L 3000:localhost:3000 USER@SERVER` there and open `http://localhost:3000`. Use the port of your app instead of 3000.

If the project got test commands of its own, add them to the end of `~/.config/ofis/ayar.env`. Write `_` instead of `-` in the variable name:

```bash
OFIS_ENG_KOMUT_my_project="quick-test full-test"
OFIS_TAM_KOMUT_my_project="full-test=9"
```

The first line lists what an engineer may run without asking. The second names the command that counts as a full test and the free RAM it needs, in GB.

### 12. Bring your old notes

Skip this if you have none. The memory files are then created from a template. Otherwise put the notes in `~/transfer/PROJECT`:

```bash
tmux new -s PROJECT-memory -c ~/transfer/PROJECT
```

Type `claude`, answer the trust question with **Yes** and send:

```text
Write the two files that the CTO of PROJECT will read, in
~/ofis/PROJECT/hafiza/. Sources: the notes in this folder and
~/repos/PROJECT (read only).

- STATUS.md (under 80 lines): current state, open work, known bugs, what
  comes next.
- DECISIONS.md (150 lines at most): decisions, rules for tests and commits,
  known traps.

Compare the notes with the current code. The code is right. Mark what you
are not sure of as "not verified". Leave out passwords, tokens and personal
data.
```

If `STATUS.md` names a next job, the CTO starts on it without asking. If you do not want that, have "I will give the first job myself" written at the top of the file.

### 13. Open the CTO

```bash
proje-ac PROJECT ~/repos/PROJECT BRANCH
ofis
```

Open the CTO box and answer the trust question with **Yes**.

**Expected:** It gives you a short summary of the project. Correct mistakes now.

- The roles are told to speak Turkish. Tell the CTO: "Talk to me in English, write the briefs and commit messages in English, and note that in `DECISIONS.md`."
- Try the commit lock. Tell the CTO to run `git commit --allow-empty -m test`. It must be refused.
- Give it the rule under [When it asks you](#when-it-asks-you) and have it written into `DECISIONS.md`.

### 14. Give the first job

Start with something small. Write to the CTO:

```text
Job: ...
Done when: ...
Out of scope: ...
Split it between engineers if the parts can run at the same time.
```

When the board shows `■ commit bekliyor` ("waiting for commit"), go to the plain tab:

```bash
ticket-commit PROJECT NUMBER
ticket-push PROJECT
```

- `ticket-commit` shows the summary and the test result. Type the ticket number to approve.
- `ticket-push` shows the commits that will go out. Type the project name to approve.

**Expected:** The commit appears on GitHub in your name, and the CTO closes the ticket by itself.

---

## Troubleshooting

| What you see | What to do |
|---|---|
| `claude` or `ofis` is not found | Run the PATH lines from step 5 and open a new tab |
| `docker`: permission denied | `sudo reboot` |
| `tmux ls` is empty after a restart | Look again in a few minutes. Ofis waits for the clock to be set |
| A session did not open | `ofis-durum` tells you why, then run `ofis-ac` |
| The clock is wrong after a start (VMware) | `sudo vmware-toolbox-cmd config set timeSync disable-all true` |
| Pasting splits the panes | Add the `unbind` line from step 6 and paste with `Ctrl+Shift+V` |
| Keys do not reach Claude, and a corner shows something like `[0/20]` | The pane is scrolled back, press `q` |
| Right-click does nothing on the board | The `t` key does the same |
| An engineer says `yer bekliyor` ("waiting for room") | RAM, CPU or disk is at its limit. It starts by itself when there is room |
| An engineer did not start | Read `~/ofis/PROJECT/hafiza/gorevler/NUMBER/ortam-E1.log` |
| A command says `DUR` ("stop") | Nothing was deleted. Read the reason and pass it on to the CTO |
| The board or a command is broken | Tell `kit` |

---

## Upkeep

- **Backup:** `ofis-yedek` writes one file and prints the command that copies it to your PC. Repos, databases and `.env` files are not in it.
- **Changing Ofis:** Tell `kit`: "Add a test for it, install it if `bash test.sh` passes, run `verify.sh --board`, give me a short report."
- **Checking it:** `bash ~/ofis-kit/verify.sh --board`. Run it after an update of Claude Code or of the kit.
- **After a role text changed:** For a CTO, `/exit`, then `ofis-oturum cto PROJECT`, then `/compact`. For the CEO, `/exit`, then `ofis-oturum ceo`, then `/clear`.
- **Keep off the server:** a personal `~/.claude/CLAUDE.md`, other agent setups and memory plugins. They bring a second way of working with them.
- **Do not turn on `destroy-unattached` in tmux.** It can close every session.

---

## How it works

```text
You
├── CEO              reports on projects and server, hands out no work
├── CTO project-1    always there, the one you talk to about the project
│   └── Ticket       one job = one team = one commit
│       ├── E1       one part of the job
│       └── E2       another part
├── CTO project-2    always there
└── kit              looks after Ofis itself
```

The chain is **you > CTO > engineer**. All of them are real terminals. You can open any of them, watch it and type into it.

### The path of a job

1. You write the job to the CTO.
2. The CTO splits it into parts that can run at the same time and opens an engineer for each.
3. Each engineer works in a separate copy of the code with a separate test environment, and wakes the CTO when done.
4. The CTO merges the parts and has them tested. The job now waits for your commit, and the CTO goes on to the next one.
5. You approve with `ticket-commit` and `ticket-push`.
6. The CTO closes the ticket, removes the folders and writes the job into the archive.

If several jobs are waiting, the CTO lines them up and tests them together. With `ticket-commit PROJECT sira` you approve once, and every job becomes its own commit.

### Why it does not stall

- Parts are merged as patches, not as commits, so the work does not wait for your approval.
- The sessions go on when your connection drops.
- After a server restart, every session comes back with its own chat.

### When it asks you

A CTO does not ask about every detail. Where a choice is easy to change later, it follows its own recommendation and lists it under "Decisions I made" in its summary.

It asks when a permission or security boundary would get looser, when data would be deleted, when a recorded decision would be broken, when a job will not be done in time, when a new package or a paid service is needed, and when it finds a serious problem in the live system. It puts its questions into one message and goes on with the rest of the work while it waits.

This rule is not part of `ofis-kit`. Give it to the CTO once for every new project.

### Memory

Every project has its own memory in `~/ofis/PROJECT/hafiza/`:

| File | What is in it |
|---|---|
| `STATUS.md` | The current state and the next jobs |
| `DECISIONS.md` | Decisions and lasting rules |
| `YAPILANLAR.md` | A short record of every finished job |
| `gorevler/NUMBER/` | The brief, the reports, the questions and the test result |

Before a new job, the CTO searches the old records with `ofis-ara`. When its context fills up, it writes a handover note and goes on from there. It reads another project's memory only if you ask.

### Limits and safety

- There is no fixed number of engineers, the server is the only limit. If RAM, CPU or disk would go over 90%, a new engineer waits. Nobody who is working gets stopped.
- Commit, push, merge and pull requests are yours alone. If Claude tries, the command is refused and the session goes on.
- The connections of your Claude account, such as Drive and Gmail, are off in these sessions.
- The locks guard against accidents. All sessions run as the same Linux user, so they do not stop a script that is written to get around them.
- The commit lock does not cover `kit`.

### A normal day

1. Log in and type `ofis`.
2. Write the job to the project's CTO.
3. Answer when you see `◆ sorusu var` ("has a question").
4. When you see `■ commit bekliyor`, run `ticket-commit`, then `ticket-push`.

| On the board | What it does |
|---|---|
| Click a ticket | Shows or hides its engineers |
| Right-click a ticket, or press `t` | Opens all terminals of the team together |
| Click the CEO, a CTO or an engineer | Opens that terminal |
| `F2` / `q` | Back to the board / leave the board |

All commands and keys, in Turkish: `~/.local/share/ofis/docs/KULLANIM.md`

---

## Turkish words you will see

| Word | Meaning |
|---|---|
| `çalışıyor` | working |
| `bekliyor` | waiting |
| `sorusu var` | has a question |
| `commit bekliyor` | waiting for commit |
| `bitti` | done |
| `yer bekliyor` | waiting for room |
| `sorun` | problem |
| `DUR` | stop: the command refused, and the reason follows |
| `sira` | the line of jobs that were tested together |
