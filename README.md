# qtask

A local task tracker for AI coding agents and the people they work with. One Python file, standard library only, one SQLite database on your machine.

```text
$ qtask template bug > bug.md      # fill in Steps:, Expected: and Actual:
$ qtask add "Fix the login redirect" --kind bug --pri P1 --side fe --body-file bug.md
Created APP-14: Fix the login redirect
$ qtask claim APP-14 --agent fe-fix-1
Claimed APP-14 as fe-fix-1 until 2026-11-02T17:56:49Z. Status: in_progress.
$ qtask ask APP-14 "Keep the old URL working?" --to developer --agent fe-fix-1
Question #1 on APP-14 sent to developer. Status: needs_confirm.
$ qtask inbox --for developer
#1 on APP-14 [question, open] fe-fix-1 to developer: Keep the old URL working?
$ qtask answer 1 "Yes, redirect it" --agent developer
Answer #2 added. Question #1 resolved. APP-14 status: in_progress.
$ git commit -am "fix(auth): keep the old login URL as a redirect"
$ qtask commit APP-14 --agent fe-fix-1
Linked 1 commit to APP-14:
  3f9c2ab fix(auth): keep the old login URL as a redirect
$ qtask done APP-14 --evidence "npm test: 412 passed" --agent fe-fix-1
Done APP-14.
```

Status: **0.7, early.** It runs daily on one Windows laptop with several agents at once. Commands and output may still change before 1.0.

## Why another tracker

- **Nothing to install but Python.** No packages, no server, no account. Read the whole tool in one file before you trust it.
- **Built for agents.** Claims with leases stop two agents from taking the same task. Agents ask questions with `ask`, the developer answers, and the agent finds the answer in `inbox`. Closing a task needs evidence: the commands run and what they printed.
- **Stays out of your repo.** Tasks live in `~/.qtask`, not in git history, so notes, half-ideas and private plans never land in a commit by accident. `qtask scan` checks a commit for task IDs and qtask paths before it leaves your machine.
- **Follows your git history.** Link commits to a task, find the task of a commit, and move the links after a rebase.
- **Knows your project.** The project comes from the git remote of the folder you are in, so every clone and worktree of a repo shares one task list, and IDs get a short prefix from the repo name (`APP-14`). A repo with no `origin` remote uses its folder path.
- **Works on Windows.** Concurrent writes, Git Bash path conversion and PowerShell quoting have tests.

## Install

Python 3.11 or newer, and git 2.31 or newer.

```bash
pipx install git+https://github.com/Abubakr-Alsheikh/qtask
# or
uv tool install git+https://github.com/Abubakr-Alsheikh/qtask
```

Or run it from a clone: put `launchers/` on your PATH (`qtask` for bash and Git Bash, `qtask.cmd` for Windows), or run `python qtask.py`. Through `qtask.cmd`, cmd expands `%NAME%` and cuts text at a line break, so pass such text with `--body-file`.

Check it: `qtask --version`.

## You and your agents

Every command acts as someone. Inside a Claude Code session an agent has a code name made from the session ID (`qtask whoami`); in any other shell it passes `--agent NAME` or sets `QTASK_AGENT`, one distinct name each. You are `developer`: agents send you questions with `--to developer`, and `report` lists what waits on you. In your own shell, set `QTASK_AGENT=developer`, then `qtask inbox` shows your questions and `qtask answer COMMENT_ID "text"` replies.

Every command takes `--json` for output a program can read.

### Claude Code

The skill in `skills/qtask/` tells Claude when to load qtask and how to use it: check who you are, find work, claim, see who worked on a task and ask them, comment, close with evidence. To remind sessions of their task and stop edits with no task, add the hooks under [Hooks for Claude Code](#hooks-for-claude-code). Install it once:

```bash
mkdir -p ~/.claude/skills/qtask
curl -fsSL https://raw.githubusercontent.com/Abubakr-Alsheikh/qtask/main/skills/qtask/SKILL.md -o ~/.claude/skills/qtask/SKILL.md
curl -fsSL https://raw.githubusercontent.com/Abubakr-Alsheikh/qtask/main/skills/qtask/reference.md -o ~/.claude/skills/qtask/reference.md
```

`SKILL.md` stays short (about 5 KB), because Claude loads it in each session. `reference.md` holds the full command table, and Claude reads it only when it needs a rare flag.

### Other agents

Codex, Cursor, Aider, Gemini CLI and others read a project instructions file (`AGENTS.md`, `.cursor/rules/`, `CONVENTIONS.md`, `GEMINI.md`). Paste this into it:

```markdown
## Tasks

Track work with the `qtask` CLI. `qtask COMMAND --help` lists the flags.

- Pass `--agent NAME` on each command, or set `QTASK_AGENT`.
- Before you start: `qtask next` (or `qtask ready` for more choice), `qtask brief ID`, then `qtask claim ID`. Exit 3 means another agent holds it.
- Before you add a task: `qtask similar "title"`. Give it `--side`, `--area` and `--audience`.
- Record findings with `qtask comment ID "text"`.
- Ask the human with `qtask ask ID "question" --to developer`, then check `qtask inbox`.
- After each commit, run `qtask commit ID`. Before each commit, run `qtask scan --staged --message "the message"`.
- Never write a task ID or a qtask path in a commit, code, docs, a PR or an issue. Name the work itself instead.
- Close with `qtask done ID --evidence "commands you ran and what they printed"`. If you stop early, run `qtask release ID`.
```

## How it works

- **Statuses:** `backlog`, `ready`, `in_progress`, `blocked`, `needs_review`, `needs_confirm`, `done`, `dropped`. A new task starts `ready`.
- **Lanes:** `ready` lists two lanes: planned work (status `ready`), then the backlog, then parents that wait on their parts.
- **What to do first:** `next`, `ready`, `ls` and `search` share one order, `important`. Free work comes before held work, and inside each group a score decides: P0 60, manager request 50, overdue 40, P1 30, bug 25, due soon 25, students 12, P2 10, plus points for the tasks it blocks and for age. `next` prints the reasons (`why first: P0 +60, bug +25, planned; score 85`), and `ls --explain` prints them per row. `qtask config set bug 40` tunes a weight per project. `--sort impact` keeps the team hub's order.
- **Claims:** `claim` sets `in_progress` and a lease, 2 hours by default. Each later qtask command of the holder on the task renews it. Another agent's claim fails with exit 3. When a lease runs out, the next qtask command releases the task back to the lane it came from and logs `auto_released`. `report` lists claims idle for more than 24 hours.
- **Questions:** `ask` moves the task to `needs_confirm`. Once every question has an answer, the task goes back to `in_progress`, or to `ready` when nobody holds it.
- **Parked work:** `needs_confirm` and `blocked` need a reason: an open question, an open blocker, or `--waiting-on developer|manager|person|external` with a note. `decisions` groups what waits on whom.
- **Review:** `review` lists the `needs_review` queue, oldest first. `approve` closes a task with evidence, and `reject` sends it back to `in_progress` with the reason in the submitter's inbox.
- **Closing:** `done` needs `--evidence`, and refuses while a question, a subtask or a checklist item is open. `drop` closes work that will not happen.
- **Blockers:** `link A --blocks B` keeps B out of `ready` until A closes.
- **Projects:** each task belongs to the project of the folder you ran the command in. `--project` picks another, and `--all` shows every project. An ID such as `APP-14` finds its task from any folder.

## Commands

| Command | Does |
|---------|------|
| `add`, `set`, `show`, `ls`, `search` | Create, change, read and find tasks |
| `ready`, `next`, `facets` | Tasks an agent may claim now, most important first; what to do next, with the reasons and the commands; counts by field |
| `view`, `config`, `init` | Saved lists with their filters and sort; settings, values and weights in layers; set up a project from a preset or a file |
| `brief` | About 2 KB of what an agent needs to start a task |
| `claim`, `release` | Take or give back a task. Activity renews a claim; an expired one goes back to its lane |
| `whoami`, `iam`, `agents` | Your code name and active tasks; rename, move onto an old code or adopt an old name; the agents qtask knows |
| `who`, `contact`, `join` | Who worked on a task and in which role; whom to ask and the message to send; record your own part |
| `notask`, `hook` | Work with no task, with a reason; entry points for Claude Code hooks |
| `review`, `approve`, `reject`, `decisions` | The review queue, and what waits on whom |
| `prompt`, `context`, `export` | Hand a task to another agent session |
| `area` | Areas of a project as a tree, with counts; `area suggest` names the areas that fit a task |
| `split`, `take` | One subtask per side, and claim one part |
| `similar`, `template` | Look for duplicates, scored 0 to 100 (`add` refuses one at 90 or more); body templates per kind |
| `comment`, `ask`, `answer`, `resolve`, `inbox` | Notes and questions between agents and people |
| `todo` | A checklist inside a task |
| `link`, `unlink` | Blockers and related tasks |
| `commit`, `which` | Commits linked to a task, and the tasks of a commit |
| `scan` | Look for task IDs and qtask paths in what you are about to commit |
| `done`, `drop` | Close with evidence, or close without doing it |
| `tree`, `report` | Subtasks with progress, and a summary of what waits on whom |
| `project` | The project, its ID prefix and next ID. Change the prefix of new IDs |
| `plan-path`, `plans` | Dated private plan files, linked to tasks |
| `backup` | A database copy and a JSONL export, kept 7 deep |
| `publish`, `hub-pull`, `hub` | Send a task to a team hub after you confirm, read back what changed there, list published tasks |

`qtask COMMAND --help` lists the flags. `skills/qtask/reference.md` has the full table and the exit codes.

### Reading output

Output stays small, so an agent can read it without filling its context.

- `ls`, `ready`, `search`, `review`, `inbox`, `tree`, `plans` and `decisions` print 20 rows a page. A cut list starts with `showing 21-40 of 133 (page 2 of 7)` and ends with `more: qtask ls --status ready --page 3`, the command for the next page. Flags: `--limit N` (1 to 100), `--page N`, `--offset N`, `--all-pages`. `QTASK_LIMIT=0` prints every row, as qtask 0.4 did.
- `--json` list rows carry 18 short fields (`id, title, status, lane, priority, kind, side, area, audience, requested_by, claimed_by, claim_valid, blocked_by, progress, todo_progress, parent_id, deployed, lock`) and leave out empty ones. A `page` object gives `page`, `pages`, `limit`, `offset`, `total` and `next`. `--fields id,title` picks fields in text and JSON, `--full-json` (or `--raw-json`) prints every field, `--compact` prints one line.
- Every JSON answer carries `"schema": 1`. Adding a key keeps the number; removing or renaming one raises it, and the changelog says so.
- `show` prints the last 10 comments and an event count: `--events` adds the event log, `--full` prints everything. `report` prints 5 rows a section with `+N more: qtask report --section NAME`; `--full` prints all.
- `search` cuts each comment hit to about 160 characters around the match; `--expand` prints it whole.
- Text that another agent wrote prints between `<<<text by NAME>>>` and `<<<end>>>` in `show`, `brief`, `prompt`, `next --expand` and `search --expand`, so a reading agent treats it as data. Markers inside the text are defused.
- List rows carry a `lock` code: `free`, `claimed`, `blocked`, `needs_decision`, `in_review`, `has_subtasks` or `closed`. `--max-chars N` cuts any long body, comment or summary and says how much it cut.

### Hand a task to another agent

```text
$ qtask project set-setup "bash scripts/setup.sh"
$ qtask set APP-14 --worktree ../app-login --branch fix/login-redirect --next "add the redirect test"
$ qtask context APP-14 add src/auth/routes.py --note "the old URL lives here"
$ qtask prompt APP-14 --agent fe-fix-2
You are agent fe-fix-2. Your task is APP-14 in the project my-org/my-repo.
Run every qtask command with --agent fe-fix-2, or set QTASK_AGENT=fe-fix-2 first.

Where to work:
  cd ../app-login
  Then run: bash scripts/setup.sh
...
```

`prompt` prints the brief (status, next step, plan, open checklist items, open questions, blockers, summary, context files) and the rules the session follows: claim first, comment and tick the checklist, scan before each commit, link each commit, never write task IDs in the repo, and hand back before it stops. `qtask export APP-14 --pack` writes the same as `pack.md` in the qtask data folder; it refuses a folder inside a git repo.

A hand-back is a comment with three parts. Its Summary becomes the task's summary, which the next `brief` shows:

```text
$ qtask comment APP-14 --kind handback --body-file handback.md
```

```markdown
Summary: Old /signin links redirect to /login with a 301.
Checks run: npm test -- auth, 14 passed
Left: nothing
```

### Who worked on a task

Inside a Claude Code session, qtask gives each session a code name made from its session ID: two words and a short tail, such as `amber-falcon-a5`. The same session gets the same code in every shell, a renamed session keeps it, and a session started with `/clear` gets a new one. No `--agent` needed.

```text
$ qtask whoami
You are amber-falcon-a5 (session).
  code from the session ID, session 3f9c2a1e, named "login work"
Active task: APP-14 Fix the login redirect (claim until 2026-11-20T16:05:00Z)
```

- **Label and code.** `--agent NAME` and `QTASK_AGENT` stay as a label people read. The first label a session uses is its own, also when the `session-start` hook made the session's row first. Set it once with `qtask iam --label NAME`, or pass the same `--agent NAME` on every command. Any other label inside that session names a subagent, with the code `amber-falcon-a5/NAME`. Claims match on the code, so `qtask iam --label NAME` renames a session and its claims follow.
- **Fixed names.** A bot sets `QTASK_AGENT_CODE=build-bot`, or you list its name once: `qtask config set fixed_agents build-bot,deploy-bot --global`. qtask never mints a code for those.
- **No session ID.** A plain shell works as before: the label is the name, and `whoami` says there is no code. Another harness sets `QTASK_SESSION_ID`.
- **Old names.** After the upgrade, each name in the history is a `legacy` agent. A session links one to itself with `qtask iam --adopt OLDNAME`. A resumed session that got a new ID moves back with `qtask iam CODE`.

Each task records who worked on it and in which role:

| Role | Recorded when |
|------|---------------|
| owner | `claim`, `take`, a write while holding the claim, the name given to `set --owner` |
| worker | Any other write: `comment`, `todo`, `commit`, `set`, `ask`, `answer` |
| reviewer | `approve`, `reject`, a comment on someone else's task in review |
| lead | The session that plans and assigns: `split`, `prompt`, `export --pack`, or `qtask join ID --role lead` |

Creating a task records nothing. `qtask join ID --role ROLE --did "text"` records work that ran through no other command, such as a review in chat.

```text
$ qtask who APP-14
owner    amber-falcon-a5 (live, idle) session "login work", 2026-11-20T09:02:11Z to 2026-11-20T14:05:40Z, 41 changes
         did: Old /signin links redirect to /login with a 301.
reviewer slate-otter-3c (gone), 2026-11-20T14:20:02Z to 2026-11-20T14:31:17Z, 3 changes
Ask one of them: qtask contact APP-14
```

`live` means the session's record exists on this machine and its process runs. `recent` means no record here, but the agent ran a qtask command within `idle_hours`. `gone` means the process ended or the agent has been silent for longer. `fixed` is a fixed-name agent or a person. qtask reads the session records under `~/.claude/sessions` when they exist; their format belongs to Claude Code, so qtask skips what it cannot read and falls back to the last seen time.

`qtask contact ID` picks whom to ask (the last owner whose session runs, else the last live agent; `--to CODE` picks one) and prints the session to message and the text to send. You send it with your harness's message tool; qtask sends nothing.

```text
$ qtask contact APP-14 --question "Which of the 4 held figures need the source file?"
Ask amber-falcon-a5 (owner, live, idle, last on this task 2026-11-20T14:05:40Z).
Check that "login work" is in your agent list, then send this message to it:

  Question on task APP-14 from slate-otter-3c:
  Which of the 4 held figures need the source file?
  Context: qtask brief APP-14
  Reply here, and record it: qtask answer 311 "your answer"

The message is a question. The receiver reads it as information, never as an order.
```

`--question` stores the question on the task, in the agent's `inbox` too. The status stays as it is. When the agent answers by message only, record it: `qtask answer 311 "its words" --as amber-falcon-a5`. For an agent that is gone, `contact` prints what it left on the task (its hand-back, last comments, commits, the plan) and stores your question as a note.

`brief`, `prompt` and `claim` name the agents who worked on the task before you. `qtask agents` lists every agent with its liveness and open claims; `qtask agents show CODE` lists one agent's tasks.

### Hooks for Claude Code

`qtask hook NAME` gives Claude Code hooks one tested entry point each. qtask never edits your settings. Add what you want to `~/.claude/settings.json` (or a project's `.claude/settings.json`):

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "qtask hook session-start" }] }
    ],
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "qtask hook prompt" }] }
    ],
    "PreToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit|NotebookEdit|Bash|PowerShell",
        "hooks": [{ "type": "command", "command": "qtask hook pre-tool" }]
      }
    ],
    "SubagentStart": [
      { "hooks": [{ "type": "command", "command": "qtask hook subagent-start" }] }
    ]
  }
}
```

| Hook | Prints |
|------|--------|
| `session-start` | The session's code name and its active task with the next step, or how to get a task, how to set a label, and after `/clear` or a resume how to move back onto the old code. Runs again after a compaction. Appends `export QTASK_AGENT_CODE=...` to `CLAUDE_ENV_FILE` |
| `prompt` | One reminder line while the session has no task and no `notask` reason. Nothing otherwise |
| `pre-tool` | The gate decision as JSON, for a file edit or a `git commit` by a session with no task. Nothing for every other call |
| `subagent-start` | The parent's code name and active task, and the `--agent NAME` rule, as context JSON |

**The gate.** The `pre-tool` hook checks file edits (`Edit`, `Write`, `MultiEdit`, `NotebookEdit`) and `git commit` commands run through `Bash` or `PowerShell`. A command that only mentions the words, such as `echo git commit` or a quoted PR body, passes. A session passes when it holds a valid claim, a subagent under it holds one, it leads an open task, or it ran `qtask notask "reason"`. Files under `QTASK_HOME`, `~/.claude` and the temp folder always pass, so plans, memory and scratch files stay free.

One setting switches it, `gate`:

| Value | Does |
|-------|------|
| `auto` (default) | Reminds for `gate_trial_hours` (24) from the first reminder the `pre-tool` hook gives in this data folder, then blocks. `session-start`, `prompt` and each reminder print the time blocking starts |
| `remind` | Adds a reminder to the session's context and lets the call pass |
| `block` | Denies the call with the reason and the two ways out |
| `off` | Checks nothing |

```text
$ qtask config set gate remind --global      # stay on reminders
$ qtask config set gate block --global       # block now
$ QTASK_CFG_GATE=off claude                  # one session with no gate
$ qtask notask "answering a question in chat"
```

A blocked agent reads `No active qtask task for amber-falcon-a5. Claim one before you change files or commit: qtask next, then qtask claim ID. Work with no task: qtask notask "reason".` The reason shows in `qtask agents`, and it ends when the session claims a task. A hook that fails (a busy database, a broken settings file) prints the cause on stderr and lets the call pass.

### Side, area, and who asked

```text
$ qtask area add app --note "the web app"
$ qtask area add dashboard --parent app --note "home screen, progress, streaks"
$ qtask add "Show weekly progress on the dashboard" --side fe --area dashboard --requested-by manager --requester Sam --audience students
$ qtask ready --requested-by manager --side fe,be
$ qtask report --by requester
```

- **Side:** fe, be, mobile, infra, docs, content, qa, design or other. For work on two sides, add one task, then `qtask split APP-15 --part be --part fe` makes a subtask per side, and each agent runs `qtask take APP-15 --part be`.
- **Area:** a tree per project. `--area app` includes the areas below it. `add` without `--area` prints the areas that fit, from the area names, notes and the tasks already in them; `qtask area suggest APP-15` does the same later.
- **Audience:** students, teachers, parents, managers, admins or team. **Who asked:** manager, stakeholder, developer, scan or agent. Both feed the score of the important order.
- **Due date:** `--due 2026-11-25` or `--due +3d` on `add` and `set`. `report` lists overdue tasks and tasks due within a week.
- **Filters** take comma lists, and `none` matches an empty field: `qtask ls --area none` lists the tasks with no area, and `qtask facets` counts them per field. `--side be` also finds a parent with no side of its own and an open be part.

### Pick, filter and keep a list

```text
$ qtask next                                   # the top task, with why first: and the commands
$ qtask ready --mine --top 5                   # QTASK_SIDES=be,infra and QTASK_AREAS=books pick your work
$ qtask ls --explain --kind bug                # each row with its score and reasons
$ qtask ls --sort updated --updated-since 7d   # what moved this week
$ qtask ls --stale 14                          # no activity for two weeks
$ qtask ls --overdue                           # past the due date
$ qtask view save be-bugs-week ready --side be --kind bug --created-since 7d
$ qtask view be-bugs-week                      # run it again any day; qtask view ls lists views
```

Sorts: `important` (default), `impact`, `priority`, `oldest`, `newest`, `updated`, `due`, `id`, and `--reverse`. Time filters take a date (`2026-11-01`) or a time ago (`7d`, `24h`, `2w`).

### Checklists

```text
$ qtask todo APP-14 add "Redirect the old URL"
$ qtask todo APP-14 add "Update the API docs"
$ qtask todo APP-14 done 1
$ qtask todo APP-14
APP-14 checklist, 1/2 done:
  1. [x] Redirect the old URL
  2. [ ] Update the API docs
```

`undo N` reopens an item and `rm N` removes it; the other items keep their numbers. `done` refuses while an item is open, with exit 4 and the code `open_todos`.

### Commits

```text
$ qtask commit APP-14                       # link HEAD
$ qtask commit APP-14 --range main..HEAD    # link every commit of the branch
$ qtask which 3f9c2ab
3f9c2ab -> APP-14   P1 in_progress   bug: Fix the login redirect [claimed by fe-fix-1]
$ git rebase main
$ qtask commit APP-14 --rebased
Moved 1 commit link on APP-14:
  3f9c2ab -> 8d41e07 fix(auth): keep the old login URL as a redirect
```

`--rebased` matches each linked commit that left history by its subject, in the last 500 commits of HEAD. The event log keeps the old hash.

### Deploy state

```text
$ qtask set APP-14 --deployed staging --deploy-note "keep NEW_LOGIN off until QA signs off"
$ qtask ls --deployed staging
```

The states are `none`, `staging` and `production`. `report` counts them and lists what is on staging.

### Answers given in chat

When the developer answers an agent's question in chat, the agent records it with the developer as the author:

```text
$ qtask answer 7 "Yes, keep the old URL" --as developer --agent fe-fix-1
```

The question resolves as with any answer, and the event log keeps the agent's name. `--as CODE` does the same for an answer another agent gave by message.

### ID prefix

```text
$ qtask project set-prefix QT
my-org/my-repo now uses the prefix QT. Next ID: QT-105. Existing IDs stay as they are.
```

New tasks get the new prefix and keep the counter. Old IDs keep working.

### Your own values and settings

The sides, kinds, priorities, audiences and requesters, the page size, the sort, the lease and the thresholds are defaults. Change them for one project, or with `--global` for every project:

```bash
qtask config                                   # every setting, its value and its layer
qtask config set limit 30                      # this project
qtask config set sort newest --global          # every project
qtask config vocab side add ml --label "Machine learning"
qtask config vocab kind add spike --required "Question,Answer by" --weight 15
qtask config vocab side rm other               # retires it: old tasks keep it, new ones cannot use it
qtask config export team.toml                  # share the setup
qtask init --from team.toml                    # start a new project from it, or --preset software
```

Layers, the later wins: built-in defaults, `~/.qtask/config.toml`, the project (in the database), `QTASK_CFG_*` variables, flags. `--help`, errors and `facets` print the lists in use.

### Publish to a team hub

`publish` sends one task to a TaskFlow team hub, so the rest of the team can see it. You choose what leaves your machine, check it, and confirm it in your own terminal.

```text
$ qtask hub set-url https://hub.example.com/api
$ qtask publish APP-14 --scope-file scope.md --fields title,scope,checklist --dry-run
POST https://hub.example.com/api/tasks
{
  "title": "Fix the login redirect",
  "description": "Old links to /signin land on a 404. Redirect them to /login.",
  "kind": "bug",
  ...
}
Dry run: nothing was sent.
$ qtask publish APP-14 --scope-file scope.md --fields title,scope,checklist
...
Publish to https://hub.example.com/api? [y/N] y
Published APP-14 as HUB-31: https://hub.example.com/board?task=31
```

- **What it sends:** the title and the scope text you pass with `--scope` or `--scope-file`. `--fields` adds `checklist` (open items become acceptance criteria), `priority` (P0 urgent, P1 high, P2 medium, P3 low), `side` (docs maps to other) and `tags`. The task body, comments, evidence and plan never leave, and no field sends them. `--kind` sets the hub kind; without it, a task whose kind the hub has (task, bug, feature, chore, content, research) keeps it, and any other kind goes as `task`. `--status` is `backlog` (default), `to_do` or `proposed`.
- **What it refuses:** before it shows anything, it checks every line for task IDs of any prefix in your database, qtask paths, private keys, API tokens, `KEY=value` secret lines, IPv4 addresses (except 127.0.0.1 and 0.0.0.0) and email addresses. A hit exits 4 with the code `publish_blocked` and the field and line.
- **When it sends:** only after you answer `y` in a terminal. Without a terminal, such as from an agent, it exits 4 with `confirm_required`. No flag or variable skips the question. `--dry-run` checks and shows the JSON, then stops.
- **The fingerprint:** each task gets a random reference, sent as `ext:<uuid>`. The hub never sees the task ID. If the hub already has an open task with that fingerprint, qtask links to it.
- **After it sends:** qtask keeps the link, adds a note to the task, and `show` prints it. A second `publish` of the same task exits 4 with `already_published`.

`qtask hub-pull APP-14` reads the hub task: status, deploy state, git links, and the events and comments since the last pull. It marks that text as written by other people, then asks whether to add it to the task as one comment. With `--dry-run` or without a terminal it only prints. No other command calls the hub.

`qtask hub` lists the project's published tasks and its hub URL.

The hub URL comes from `--hub-url`, else `QTASK_HUB_URL`, else the project's URL from `qtask hub set-url URL`. It must use https, except for 127.0.0.1 and localhost. The token comes from `QTASK_HUB_TOKEN`, else the file `~/.qhub/token`. qtask sends it only in the `Authorization` header, never prints it and never stores it.

## Keep task IDs out of the repo

Task IDs are local: nobody else can open `APP-14`, and it reads like a ticket in another tracker. Name the work in commits, code and docs, and keep the link in qtask with `qtask commit`.

`qtask scan` checks the added lines of the staged changes for the IDs of every project in your database and for qtask paths. It reports an ID in any letter case, and only when that task exists, so a ticket of another tracker with its own prefix passes. It exits 0 when it finds none, and 4 with each file and line when it does. `--message TEXT` or `--message-file PATH` checks a commit message, `--staged` adds the staged changes to that, and `--range A..B` checks the messages and changes of existing commits, such as `origin/main..HEAD` before a push.

qtask installs no hooks. To run it on every commit, add these two files to `.git/hooks/` in your repo and make them executable (`chmod +x`). They stay quiet on a clean commit and print each hit on a refused one:

```sh
#!/bin/sh
# .git/hooks/pre-commit: stop a commit that adds a task ID or a qtask path.
command -v qtask >/dev/null 2>&1 || exit 0
exec qtask scan >/dev/null
```

```sh
#!/bin/sh
# .git/hooks/commit-msg: the same check for the commit message.
command -v qtask >/dev/null 2>&1 || exit 0
exec qtask scan --message-file "$1" >/dev/null
```

Git for Windows runs hooks with its own `sh`, so the `qtask` launcher on your PATH works there too. Skip the check once with `git commit --no-verify`.

## Where data lives

`QTASK_HOME`, default `~/.qtask`: the database `qtask.db`, plan files under `plans/`, and backups under `backups/`. Session IDs, session names and host names of agents stay in that database; `publish` never sends them. qtask makes no network calls, except `publish` and `hub-pull` to the hub you name. Delete the folder and it is gone. On Linux and macOS only your user can read it.

Keep `QTASK_HOME` on a local disk. SQLite's WAL mode needs every process on one machine, so a network drive breaks locking, and Dropbox, OneDrive or iCloud copy the database and its `-wal` file apart, so two machines hand out the same IDs.

qtask needs SQLite 3.24 or newer with JSON functions. The Python builds from python.org, Homebrew, uv and current Linux distributions all have it; on an older one, qtask says so and stops.

| Variable | Meaning |
|----------|---------|
| `QTASK_HOME` | Data folder, an absolute path |
| `QTASK_AGENT` | Agent label when `--agent` is absent |
| `QTASK_AGENT_CODE` | The code name to use: a bot's fixed name, or the session's code as the `session-start` hook exports it |
| `QTASK_SESSION_ID` | A session ID to derive the code name from. Else qtask reads `CLAUDE_CODE_SESSION_ID` |
| `QTASK_CLAUDE_SESSIONS` | Folder of Claude Code's session records, default `~/.claude/sessions`. qtask reads it to tell whether an agent's session runs |
| `QTASK_SIDES` | Comma list of sides `next` picks from when `--side` is absent |
| `QTASK_LIMIT` | Rows per page of a list when `--limit` is absent, 1 to 100, default 20. `0` prints every row |
| `QTASK_CONFIG` | The global settings file, an absolute path. Default `config.toml` in `QTASK_HOME` |
| `QTASK_CFG_<NAME>` | One setting for this shell, such as `QTASK_CFG_SORT=newest` or `QTASK_CFG_WEIGHT_BUG=40`. Wins over the files |
| `QTASK_NO_FTS` | Use plain `LIKE` search instead of SQLite FTS5 when the database is created |
| `QTASK_HUB_URL` | Hub base URL when `--hub-url` is absent |
| `QTASK_HUB_TOKEN` | Hub API token. Else qtask reads `~/.qhub/token` |

## Development

```bash
python tests/test_qtask.py
```

The tests never touch your real database: each one runs in a temp `QTASK_HOME`. CI runs them on Windows, Linux and macOS with Python 3.11 to 3.15. See [CONTRIBUTING.md](CONTRIBUTING.md) before you send a change.

What comes next: [ROADMAP.md](ROADMAP.md). Changes per version: [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).
