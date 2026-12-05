# Claude Code Task Dashboard: the master prompt

One prompt that has Claude Code build you a task dashboard: every task gets its own Claude Code chats, and one screen
tells you which chats are running, which are waiting on your answer, and which are done.

**Easiest way to copy it:** https://christianjohnston-ai.github.io/claude-task-dashboard/

## How to use it

1. Make an empty folder and open Claude Code in it: `mkdir task-dashboard && cd task-dashboard && claude`
2. Paste the whole prompt from [PROMPT.md](PROMPT.md) (or from the page above, which has a Copy button).
3. Answer its six setup questions: where your tasks live, which project folders, how much a chat may do on its own,
   your OS, and whether you want phone pings.
4. Check its one-screen plan and say `go`. It builds one feature at a time and shows you each one working in a browser.

It keeps its own task list by default, or connects to ClickUp, Linear, Notion, Todoist, GitHub Issues or Jira.
Everything runs on your own computer, on `127.0.0.1`.

## What it builds

1. **Task list.** Every task in a table, a board or a sessions view, with badges for its chats: running, waiting on you.
2. **Task page.** The task on the left, its Claude chats under it, the open chat on the right.
3. **Chat.** Talk to Claude Code from the page. Replies stream in, tool calls fold into one line, and you can queue, stop or attach.
4. **Task context in every chat.** A short standing note on every turn, and the task's details sent once, so Claude always knows what it's on.
5. **Chat states: what's running, what's waiting on me, what's done.** Running comes from the server, never a guess. A finished reply waits on you until you mark it read.
6. **Waiting-on-you view and Queue mode.** Every chat waiting on you in one rail, and a keyboard pass through your day: j, k, w, e.
7. **Each chat keeps a checklist: decisions vs to-dos.** Claude keeps a task list per chat. Items that need you are marked as decisions and show up on top.
8. **Chats can look at their siblings (read-only).** A chat can read what the other chats on the same task already did, through four read-only routes.
9. **File other sessions under a task.** Sessions started in a terminal or by a background job show up under the right task.
10. **Files and deliverables.** Open and Show-in-folder buttons on every file Claude makes, and a Files section per task.
11. **Long jobs that outlive a chat.** Hour-long work runs in tmux or screen, with a watchdog that restarts it and flags questions.
12. **Phone pings (optional).** A notification when a long job asks you something or finishes.

## The prompt

The full text is in [PROMPT.md](PROMPT.md). It is also below, so you can read it here first.

````text
# Build me a Claude Code task dashboard

I run a lot of Claude Code sessions at once, and I lose track of them: which ones are still working, which ones finished, which ones are sitting there waiting for my answer, and which task each one was even about. Build me a small web app on my own computer that fixes this. Every task I'm working on gets its own Claude Code chats, and one screen tells me what's running, what's waiting on me, and what's done.

Below is the spec: how to work with me, the setup questions, the architecture, then the features in the order to build them. Treat it as the source of truth. Where it says "ask me", ask. Where it gives a default, use it unless I say otherwise.

## How to work with me on this

1. Before any code, ask me the questions in "Step 0" in ONE message, then wait for my answers.
2. Then show me a one-screen plan (phases, stack, folder layout) and wait for "go".
3. Build one phase at a time, in the order of the features below. Every phase ends with proof: start the app, open the page in a browser, take a screenshot, look at it, fix what's off, and only then tell me it's done. "It compiles" is not done.
4. Keep a short `BUILD_LOG.md` in the project: what each phase did, how you tested it, what's still open.
5. Keys and tokens live in `.env`, which is in `.gitignore`. Never print one, never commit one, never put one in the page's code.
6. If part of this spec doesn't fit my setup, say what you'd change and why in one short paragraph before you change it.

## Step 0: ask me these first

1. **Where do my tasks live?**
   A) The app keeps its own task list in a local SQLite file. (Default. Fastest to start.)
   B) A tool I already use: ClickUp, Linear, Notion, Todoist, GitHub Issues, Jira or another. Then ask which one, which list or project, and tell me to put its API key in `.env`. Only the bridge talks to that tool's API, never the page. Read tasks live from the tool; don't keep a second copy that can drift.
2. **Which folders hold my projects?** A chat always runs inside one of them. The first one is the default. The app refuses any folder that isn't on this list.
3. **How much may a chat do without asking?** A chat started from the page runs headless, so it can't stop mid-run to ask for permission. Pick one:
   A) Careful: `--permission-mode acceptEdits` plus a list of allowed tools I name (for example `Bash(git:*) Bash(npm:*) Read Edit Write`). (Default.)
   B) Full: `--permission-mode bypassPermissions`. Claude can run any command in that folder. Only if I say so.
4. **How do I pay for Claude Code?** A subscription login, or an API key? (If a subscription: the bridge removes `ANTHROPIC_API_KEY` from each chat's environment, so chats use my login and don't bill an API key by accident.)
5. **Mac, Linux or Windows (WSL)?** And do I have `tmux` or GNU `screen`? (Needed for long jobs, feature 11.)
6. **Do I want my phone pinged when something needs me?** (Optional, feature 12. If yes, ask which service: ntfy, Pushover, Telegram, Slack or plain email.)

## Architecture

Three parts, all on my machine:

- **The bridge.** A small local server (Node or Python, your call; tell me which and why) that listens on `127.0.0.1` only. It is the ONLY thing that starts `claude`, and the only thing that reads Claude Code's files.
- **The page.** A web app (Vite + React + TypeScript unless I say otherwise) that only ever talks to the bridge.
- **The store.** One SQLite file the bridge owns. It holds pointers, never conversation text: the conversation stays in Claude Code's own transcript files.

Security basics, from the first commit:
- Bind to `127.0.0.1`, never `0.0.0.0`.
- At startup the bridge makes a random owner token, saves it to a file only I can read (`chmod 600`), and the page sends it on every call. Refuse calls without it, and refuse browser calls whose `Origin` isn't the page's own. Without this, any website I visit could drive my Claude.
- Chats get their own narrow tokens (feature 8), never the owner token.
- `GET /health` (no token) returns `{ok, version, features: [...]}`. The page turns a feature's buttons on only when the bridge lists it, and when the bridge is down it greys them out with "Start the bridge: <command>" instead of throwing errors.

### How Claude runs (the heart of it)

- **A chat is one Claude Code session id.** A new chat gets a UUID from the bridge. Every message is ONE new process that ends when Claude's turn ends; the transcript on disk is the memory, so nothing hangs around between messages:
  - first message: `claude -p --session-id <uuid> --output-format stream-json --verbose --include-partial-messages --permission-mode <mode> --append-system-prompt "<standing note>"`
  - every later message: the same, with `--resume <session id>` instead of `--session-id`.
  - Send only the NEW message, over stdin (not as an argument: long messages and quotes break arguments). `--resume` reloads the history itself.
  - The working directory is the task's project folder for a new chat, and the chat's stored folder on a resume (a resume must run where the session was born, or Claude can't find it).
- **Stream it.** `stream-json` prints one JSON event per line. The bridge forwards events to the page over a WebSocket (or Server-Sent Events) and the page shows text as it arrives. Fold tool calls into a short activity line.
- **Turns survive a bridge restart.** Start each turn detached, writing its output to a per-turn folder (`meta.json` + `out.ndjson`). A restarted bridge finds turns that are still running and adopts them again, so restarting the bridge never kills a chat.
- **The transcript is the history.** Claude Code saves each session to `~/.claude/projects/<encoded folder>/<session id>.jsonl` (under `$CLAUDE_CONFIG_DIR` if that is set). Find a chat's file by globbing `*/<session id>.jsonl`; don't rebuild the folder name yourself. The page draws history from this file, so a session started in a terminal can be shown too.
- **Clean environment for every turn.** Pass PATH, HOME and what's needed, plus the chat's own token (feature 8). Remove `ANTHROPIC_API_KEY` if I said subscription in Step 0.
- **MCP servers that need a browser login hang a headless turn.** Run turns with `--strict-mcp-config --mcp-config <file>` listing only local (stdio) MCP servers I approve.
- **Limits.** At most N turns at once (default 6; scale it to free memory). Over the limit, a message waits in line with a plain reason ("4 chats are running; this one starts next"). A turn idle for 100 minutes, or running for 180, is stopped and marked "timed out".
- **When a resume fails** (stderr says "No conversation found"), mark the chat read-only with that reason instead of silently starting a new conversation.

### The store (SQLite)

- `sessions`: `session_id` (unique), `task_id`, `cwd`, `title`, `title_source`, `turn_count`, `last_activity`, `last_turn_started_at`, `last_turn_ended_at`, `last_turn_outcome` (`done`, `error`, `timed_out`, `stopped`, `resume_failed`), `marked_read_at`, `come_back_at`, `hidden_at`, `forked_from`, `created_at`.
- Create the row when the CLI announces the session id and the transcript file exists. Fill title and turn count from the transcript (a title set with `/rename` first, then Claude's own summary title, then my first message).
- `tasks` (only if I picked 1A): `id`, `name`, `status`, `due`, `notes`, `project_folder`, `starred_on`, `created_at`.

## Features, in build order

### 1. Task list

The home page. One row per task: name, status, due date, and its chat badges (how many chats, one running, how many waiting on me). Three views with a toggle that's remembered: **Table** (default; group by None, Status or Due date: Overdue, Today, Tomorrow, This week, Later, No date), **Board** (one column per status, drag a card to change its status) and **Sessions** (every chat on every task, see feature 6). Edit name, status and due date in place; every edit shows instantly and rolls back with a message if the save fails. A row can expand to show its chats and open one on top of the list. A "+ New task" button opens a small form: name, project folder, status, due date, notes. A star means "has to be done today": starred tasks sort first everywhere, and a star from an earlier day turns amber with "since <day>" and a "Keep for today" button.

### 2. Task page

The task itself (name, status, due date, notes, checklists, all editable in place), its chats (title, last activity, state chip) and a "New chat" button that asks which project folder to run in. The chat opens in a resizable side panel (also on `Cmd+J`). The URL holds the task id, so a refresh or a link reopens the same task.

### 3. Chat

- Claude's replies drawn as real markdown (headings, lists, tables, code with a copy button), streaming in live, with a LIVE pulse while the turn runs and "Running for 2m 14s".
- Tool calls folded: a run of tool calls between two messages becomes ONE line ("Ran 3 commands, edited 2 files"). Click it to see each call, its input and its output.
- Composer: Enter sends, Shift+Enter adds a line. Guard against double sends: a second Enter while the first send is still starting does nothing.
- **While a turn runs:** sending queues ONE follow-up message, shown as "queued", which starts when the turn ends (however it ended) and survives a bridge restart. "Send now" = stop the running turn, then send.
- **Stop:** shown only while the bridge lists the chat as running. SIGTERM, then SIGKILL after 5 seconds. If nothing was running, say so; never pretend it stopped something.
- **Attach files:** upload into a dated folder with a random prefix (at most 10 files, 25 MB each) and put their absolute paths in the message; Claude reads them with its Read tool.
- Rename and hide a chat. Hiding never deletes the transcript.

### 4. Task context in every chat

Two layers, so Claude always knows which task it's on without me repeating it:

**a) A short standing note on every turn**, passed with `--append-system-prompt`. It lives in the system prompt, so it survives long-conversation compaction. Keep it under 1,200 characters, in one editable file (`standing_note.md`), with a test that checks the length. It says:
- You're a Claude Code chat filed on one task in my dashboard; I see only your replies.
- Each message is a new process that ends with your reply: anything still running in the background stops soon after. Work longer than about an hour goes in its own tmux or screen job (feature 11), filed under this task.
- When you make a file for me, write its absolute path in backticks.
- Keep a task list (feature 7). When you need a decision, head it `DECISION 1 of N`, give the options with what each leads to, give your recommendation, and put the question LAST.

**b) A `[TASK CONTEXT]` block, sent once**, put in front of my message: the task's name, id, status, due date, project, the first 2,000 characters of its notes, its checklists, its last 5 comments if my task tool has comments, and the read-only routes from feature 8 (with the env variable that holds the token, never the token itself). The page folds this block into a small chip so my own words stay on top. The bridge decides when to send it by reading the transcript, with no database column. The first rule that applies wins:
1. My message is a slash command: nothing.
2. A new chat: the block.
3. I pressed "Refresh task context": an updated `[TASK UPDATE]` block.
4. The transcript has no block yet, or its last block names a different task: the block.
5. Otherwise: nothing.

### 5. Chat states: what's running, what's waiting on me, what's done

This is the feature I care about most. The bridge is the only source of truth for what's running; the page never guesses.

- **Running:** the session is in the bridge's list of live turns (`GET /turns`, also pushed over the socket on every change). If the page's copy of that list is older than 25 seconds, show "unknown", never a guessed "not running".
- **Waiting on you:** the last turn ended, I didn't stop it myself, and it ended after my last "Mark read". Errors and timeouts wait on me too. Show what kind of waiting, read from the end of the transcript:

  | Chip | When |
  |---|---|
  | **needs your decision** | the chat's checklist (feature 7) has an open decision, or the last reply has a line like `DECISION 1 of 2` |
  | **asked you a question** | the last reply ends with "?" once trailing markup is trimmed |
  | **finished 4m** | anything else that ended normally |
  | **error 12m** | the turn failed; show the last error line |
  | **timed out** / **stopped unexpectedly** | the turn hit a limit, or started, never reported an end, and nothing has run for 60 seconds |

- **Idle:** everything else (I've read it, or it never ran).
- **My markers.** Mark read (`e`, plus a two-press "Mark all read"), **Come back to** (`c`: parks it in its own "Come back to N" group) and **Hide from queue**, each with an 8-second Undo. A marker is NEVER cleared. It counts only while it's newer than the last turn's start and end, so a new reply brings the chat back to "Waiting on you" on its own.
- **Order:** starred tasks first, then decisions, then questions, then the rest, newest first.
- **Background work:** if Claude answered but left something running, say "Answered at 3:04 PM. Still working in the background", and turn the LIVE badge into "background".
- Write `stateOf(session, liveTurns, now)` and `waitKindOf(lastReply)` as small, pure, tested functions. Every badge in the app calls them, never its own copy of the rule.

### 6. Waiting-on-you view and Queue mode

**Sessions view:** a left rail of every chat across every task, grouped as **Waiting on you N**, **Running**, **Come back to N**, then the rest, with filters (Starred, Last 24h, Running now, Closed). Click a chat to open it on the right with the composer focused. This is the screen I'll keep open.

**Queue mode,** for working through my day: the tasks in the status I'm actively working on (ask me which status that is), in an order frozen for this pass, numbered and ticked off as I visit them. A bar says "3 of 12, 9 to go" and "2 waiting on you". Keys:

| Key | Does |
|---|---|
| `j` / `k` | next / previous task |
| `w` | next chat that's waiting on me |
| `e` | mark read |
| `c` | come back to |
| Cmd+Shift+Enter | send my reply, then go to the next task |

"Next" is smart: it jumps to the next task with a waiting chat (starred first, then the one that's waited longest).

### 7. Each chat keeps a checklist: decisions vs to-dos

Every chat keeps its own short checklist, and the dashboard shows it in a panel next to the chat:
- In the standing note (feature 4), tell Claude: "Before your first real step, write what's left as a task list with the task tools (TaskCreate/TaskUpdate; TodoWrite on older Claude Code). One item per thing I may need to act on. An item that waits on me gets a subject starting `Decision:` and `metadata: {kind: "decision"}`; everything else gets `metadata: {kind: "todo"}`. Before your final reply, no item may still be in progress."
- The panel has four bands: **Needs your decision**, **In progress**, **Still to do**, **Done**. A "Tasks" button in the chat header shows the count of open decisions. "Reply about this" puts a line about that item in my composer and never sends it.
- Where the list comes from, in this order: Claude Code's own task files for that session (look under `~/.claude/tasks/<session id>/`; check what your installed version writes there before relying on it); else the `TaskCreate`/`TaskUpdate`/`TodoWrite` tool calls in the transcript; else a markdown checklist (`- [ ] ...`) in the newest reply.
- Sorting: completed is Done; kind "decision" or a subject starting "Decision:" is a decision; in progress is In progress; everything else is Still to do.
- Refresh every 6 seconds while the panel is open and the chat runs, 30 seconds while open, 60 while closed.
- If the task tools are missing in headless mode, start turns with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` in the environment. Open decisions feed feature 5's "needs your decision".

### 8. Chats can look at their siblings (read-only)

A chat often needs to know what other chats on the same task already did. At spawn, the bridge makes a random token for that one turn, keeps only its SHA-256 tied to the chat's task, and passes the token to the turn as an environment variable. It dies when the turn ends. The task comes from the token, never from a parameter. Four read-only routes accept it:
- `GET /project/siblings`: the task, its parent and related tasks, each with status, due date, chat count and when it was last worked on, with `"self": true` on the chat's own task.
- `GET /project/sessions?task_id=...`: the chats on one of those tasks (title, when, turns, state).
- `GET /project/transcript?session_id=...`: one chat's conversation, folded to what was said and what was done.
- `GET /project/search?q=...`: text search across this project's chats only.

Every route answers `{"ok": true, ..., "reason": "none"}` when there's genuinely nothing to report, and an HTTP error when the call failed, so a chat never mistakes a failure for "nothing happened". Explain the routes in the task context block, and tell Claude to hand long transcript reading to a subagent so its own context stays clean. Owner-only routes (settings, opening files, jobs) refuse chat tokens.

### 9. File other sessions under a task

Work also happens outside the page:
- `POST /project/child_session {session_id, title}` (chat token): files a session the chat itself just started (a long job) under the same task. Insert-only: it never moves a session filed elsewhere. It answers "try again in a few seconds" until the transcript exists, and refuses a session started more than a minute before the turn began.
- Gotcha to handle: a `claude` started from inside another Claude session inherits `CLAUDE_CODE_CHILD_SESSION`, which turns transcript saving off, so it can never be resumed or filed. Start children with a clean environment (`env -i` plus PATH and HOME).
- An "Add a session" button on the task page: paste a session id, or pick from recent transcripts in `~/.claude/projects`. A filed session shows with the same states, and I can keep talking to it (`--resume`).

### 10. Files and deliverables

- A reply whose inline code or bold text is exactly an absolute path that exists gets two buttons: **Open** and **Show in folder**. Check the path on the symlink-resolved location, and only inside my project folders. Documents open in their app, code opens in my editor, and anything that could run (scripts, apps) gets Show in folder only.
- Each task has a Files section. A chat can attach a deliverable to the task through a bridge route (copied into the task's folder, or uploaded to my task tool if it supports attachments, then read back).

### 11. Long jobs that outlive a chat

A chat's process ends with its reply, so anything longer than about an hour runs on its own:
- The chat writes a small launcher script and starts it in a detached `tmux` or `screen` session, with `claude -p ... --session-id <new uuid>` inside, and files that session under the task (feature 9).
- Each job keeps a ledger file with a `## WAITING ON ME` section (questions only), a `TASK: <id>` line that ties it to its task, and a final line `STATUS: DONE`. At a hand-off it starts its own successor; it never parks "start the next one?" as a question.
- A watchdog (cron, launchd or a systemd timer, every 10 minutes, outside every Claude session) reads a registry of jobs. It starts a successor that never started, restarts a dead or stuck job a few times, then flags it.
- A "Jobs" panel shows each job: running, waiting on me, stalled, done.

### 12. Phone pings (optional)

The watchdog (not the bridge) sends one short notification when a job asks me something or finishes, through the service from Step 0. At most 6 an hour, and a "pings failing since <time>" line on the dashboard if sending breaks.

### Nice to have, after the rest works

- **Fork a chat:** `--resume <id> --fork-session --session-id <new uuid>`, to try another direction and keep the original. Show the copy nested under the original as "copy of ...".
- **Explain this reply** (`x`): a cheap, separate one-shot run with no tools (`claude -p --tools "" --no-session-persistence`) that turns a long reply into a short catch-up.
- **Context meter:** tokens used at the last reply; show "unknown", never 0.
- **Time on task:** count time on each task page only while I was active in the last 5 minutes.
- **Tab title:** `(3) Tasks` when 3 chats are waiting on me.

## Done means

Run this checklist yourself in a real browser, with screenshots in `BUILD_LOG.md`:
1. Create a task, open it, start a chat, ask something small: the reply streams in; the chat shows Running, then "Waiting on you: finished".
2. Mark it read: it goes Idle. Send another message: it comes back to "Waiting on you" by itself when the reply ends.
3. Ask it to put one decision on its checklist and ask me about it: the chip says "needs your decision", the checklist panel shows it under Needs your decision, and the Sessions view lists it first.
4. Send a message while it's running: it shows "queued", then runs. Press Stop mid-run: it stops within 5 seconds, and the next message still resumes the same session.
5. Restart the bridge while a chat is running: the chat keeps going and the page shows it again.
6. Start a session in a terminal, file it with "Add a session": it shows with its history, and I can reply to it.
7. Walk Queue mode with `j`, `w`, `e` and Cmd+Shift+Enter.
8. The bridge refuses a call without the owner token, and a browser call from another origin; a chat token can read the four project routes and nothing else.
9. Narrow the window to phone width: the task list and the Sessions view are still usable.

When all nine pass, tell me the one command that starts everything each morning, and how to add a project folder later.
````

## License

MIT. Free to use and change.

Not affiliated with or endorsed by Anthropic. Claude and Claude Code are products of Anthropic.
