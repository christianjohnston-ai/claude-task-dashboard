# Build your Claude Code dashboard around one question: what is the next session that needs me?

I run a lot of Claude Code sessions at once, and every time I switch back to one I lose a few minutes working out where
it was. This repo has three ways to fix that, from two minutes to a full dashboard. The page has a Copy button for each:
https://christianjohnston-ai.github.io/claude-task-dashboard/

## Level 0: two minutes, no app

Paste [CLAUDE_MD_BLOCK.md](CLAUDE_MD_BLOCK.md) at the end of your project's `CLAUDE.md` (or `~/.claude/CLAUDE.md` for
every project), then start a new session. Every reply that finishes a piece of work ends with a comeback block (what
happened, next steps, open items), and every decision comes as a card (the question, each option and what it leads to,
a recommendation, the context).

````text
## Comeback and decision cards

I run several sessions at once and come back to this one cold. When a reply finishes a piece of work, or stops because you need me, end it with this block. Skip it for a quick answer to a quick question.

COMEBACK
Done: what happened, in one or two plain lines.
Next: the next steps, in order.
Open: what is still open, or "none".

When you need a decision from me, write it as a card after the COMEBACK block, one card per question:

DECISION 1 of 2: the question, in one sentence.
A) the first option: what happens if I pick it.
B) the second option: what happens if I pick it.
Recommend: A, because why. Trade-off: what I give up.
Context: what I need to know to decide without scrolling up or asking you.

Start those lines with exactly these words (COMEBACK, Done:, Next:, Open:, DECISION, Recommend:, Context:) and no other formatting, so my dashboard can read them.
````

## Level 1: the session queue, about 10 minutes

A small page on your computer that reads Claude Code's own session files and shows which session needs you next: the
ones waiting on you first, then running, then idle, each with its comeback card, its open decisions and a button that
copies the resume command. It only reads your sessions, and it needs no API key or setup.

1. Make an empty folder and open Claude Code in it: `mkdir session-queue && cd session-queue && claude`
2. Paste the whole prompt from [START_HERE.md](START_HERE.md).
3. It builds the page, opens it in your browser, and checks three of your sessions against their files with you.

````text
# Build me a Claude Code session queue

I run several Claude Code sessions at once, and every time I switch back to one I lose minutes working out what it was doing. Build me one small local page that answers three questions: which session needs me next, what it needs me to decide, and what happened while I was away. This folder is empty. Build it here, small enough to finish tonight.

## Rules

- Read-only on Claude Code: never write, move or delete anything under `~/.claude` or `$CLAUDE_CONFIG_DIR`. The app keeps its own files (cache, Done marks) in this folder. Keep everything you make while building in this folder too, scratch scripts and test output included (nothing in `/tmp`).
- Nothing to configure, no API key. One server file plus one `index.html` with its CSS and JS inside. Check `node --version` and `python3 --version` (Windows: `py --version`), use what's there, standard library only, no installs.
- Listen on `127.0.0.1` only. Refuse requests whose Host header isn't `127.0.0.1:<port>` or `localhost:<port>`, accept POSTs only with the header `X-Queue: 1`, send no CORS headers.
- Mac, Linux and Windows: build paths with the language's path functions.

## Where the sessions are

Transcripts are `~/.claude/projects/<folder>/<session-id>.jsonl` (Windows: `%USERPROFILE%\.claude\projects`), or `$CLAUDE_CONFIG_DIR/projects` when that variable is set. Each top-level `.jsonl` is one session and its name is the session id. Skip the `<session-id>/subagents/` folders, but count their newest change time as activity for the parent. The same id can sit in two folders (a symlinked path): keep the newest file. Files can be hundreds of MB, so read only files changed in the last 7 days ("Show older": 30), read the last 2 MB for state and the first 64 KB once for the folder and first message, and cache each file's result by path, size and change time.

Before writing the parser, inspect three of my transcripts with a script that prints only each line's `type`, its keys and the content block types. Never print whole lines: they hold my conversations. What you should find (check it, versions differ):

- One JSON object per line. Only `type` `user` and `assistant` matter for state. Skip lines where `isMeta`, `isSidechain` or `isCompactSummary` is true.
- An assistant line has `message.content`, usually one block (`text`, `thinking` or `tool_use`), and `message.stop_reason`. One reply spans several lines.
- A user line is a tool result (a `tool_result` block) or a real message (a string, or `text` blocks). A message starting `[Request interrupted by user` means I stopped it.
- `timestamp` (ISO, UTC) and `cwd` are on user and assistant lines.
- Title: the newest `custom-title` line (`customTitle`), else the newest `ai-title` (`aiTitle`), else my first message cut to 80 characters.
- `entrypoint` is `cli` in a terminal and contains `sdk` for `claude -p` runs started by scripts.

## Waiting, running, idle

Take the newest user or assistant line that isn't skipped:

1. An assistant line whose `stop_reason` is set and isn't `tool_use`, or that has `isApiErrorMessage`: the turn ended. **Waiting on you** since its timestamp, unless I pressed Done after that, or it ended over 3 days ago (then idle).
2. My message starting `[Request interrupted by user`: **idle**.
3. Anything else: a turn is in progress. Activity = newest change time of the file and its subagents folder. Under 10 minutes ago: **running**. 10 minutes to 24 hours: **waiting on you**, chip "quiet 25m, may need permission". Older: **idle**.

Order: waiting first, longest wait at the top, then running, then idle (newest last turn first, showing that same time; file times can change without a new turn). Waiting chips: "decision" (an open decision card), "question" (the reply ends with "?"), "error", "quiet", else "finished". Headless runs (`entrypoint` contains `sdk`) sit behind a toggle that says how many are hidden. Write `stateOf()` as a small pure function, with tests built from fake lines.

## Comeback and decision cards

For each waiting session, show what its last turn did:

- If I put the comeback block in my CLAUDE.md, the last reply ends like this. Parse it, matching the words at line start and ignoring `*`, `#`, `>` and code fences:
```
COMEBACK
Done: what happened.
Next: the next steps.
Open: what is still open, or none.

DECISION 1 of 2: the question.
A) option: what happens if I pick it.
B) option: what happens if I pick it.
Recommend: A, because why. Trade-off: what I give up.
Context: what I need to know to decide.
```
- No COMEBACK block: write one with a cheap one-shot call, input over stdin:
  `claude -p --model haiku --tools "" --no-session-persistence --strict-mcp-config --disable-slash-commands --setting-sources "" --system-prompt "<instruction>" --output-format json`
  Check these flags in `claude --help` once, yourself, while you build, and write the list into the server. Don't read `--help` from the app: read through a pipe its output gets cut short. Never run a summary without `--no-session-persistence`; if a call fails with `error: unknown option '--x'`, drop only that flag and retry (drop `--model` if haiku fails). The trimming flags keep each call tiny. The instruction: reply only with the COMEBACK block, plus a DECISION card for each choice the reply asks me to make. A choice Claude already made is not a decision. Make a DECISION card only when the reply asks me to choose, approve or answer something before work can go on; choices Claude reports having made go under Done. Most replies need none. Give a Trade-off only when there is a recommendation. Copy a recommendation only if the reply gave one, otherwise write `Recommend: none stated`; on summary cards, label the Recommend line "suggested by the summary". Send my last message (first 2,000 characters), Claude's reply text from that turn (last 6,000) and the tools it used with counts. Run it from a cache folder in this project, with my environment minus every variable starting `CLAUDECODE` or `CLAUDE_CODE_` (keep `CLAUDE_CONFIG_DIR`). `--no-session-persistence` writes no transcript, so it never lands in the queue.
- Cache each card by session id plus the `uuid` of the turn's last assistant line, in a file here, so a finished turn is summarized once. Summarize waiting sessions automatically, 2 at a time at most; others only when I click "Summarize". Label each card "from the session" or "summary".

## The page

- Header counts ("Waiting on you 4, Running 2, Idle 31"), refreshed every 5 seconds without losing scroll or open rows. Tab title "(4) Queue".
- One row per session: chip, time waited, title, project folder name, and two buttons. Down to a 390 px wide window every row still shows all of them: wrap the title instead of hiding columns. **Copy resume command**: `cd "<cwd>" && claude --resume <id>` (Windows PowerShell: `cd "<cwd>"; claude --resume <id>`), cwd from the session's first line that has one. **Done** (waiting rows only): Undo for 8 seconds, stored here; a newer turn brings the row back.
- Click a row to open its comeback card and decision cards: the question in bold, each option with what happens, the recommendation, the context.
- No transcripts found: say which folder it read and mention `CLAUDE_CONFIG_DIR`.

## Done means

1. Start the server, print the URL, open it in my browser.
2. Pick three sessions on the page (one waiting, one running if any, one idle) and check each by hand against its transcript: state, wait time, title, folder. Check that two comeback cards match their transcripts. Show me a short table.
3. Tell me the one command that starts it tomorrow.
````

## Level 2: the full dashboard

Every task gets its own Claude Code chats, and one screen tells you which chats are running, which are waiting on your
answer, and which are done.

1. Make an empty folder and open Claude Code in it: `mkdir task-dashboard && cd task-dashboard && claude`
2. Paste the whole prompt from [PROMPT.md](PROMPT.md).
3. Answer its six setup questions: where your tasks live, which project folders, how much a chat may do on its own,
   your OS, and whether you want phone pings.
4. Check its one-screen plan and say `go`. It builds one feature at a time and shows you each one working in a browser.

It keeps its own task list by default, or connects to ClickUp, Linear, Notion, Todoist, GitHub Issues or Jira.
Everything runs on your own computer, on `127.0.0.1`.

What it builds:

1. Task list: Every task in a table, a board or a sessions view, with badges for its chats: running, waiting on you.
2. Task page: The task on the left, its Claude chats under it, the open chat on the right.
3. Chat: Talk to Claude Code from the page. Replies stream in, tool calls fold into one line, and you can queue, stop or attach.
4. Task context in every chat: A short standing note on every turn (with the comeback block and the decision cards), and the task's details sent once.
5. Chat states: what's running, what's waiting on me, what's done: Running comes from the server, never a guess. A finished reply waits on you until you mark it read.
6. Waiting-on-you view and Queue mode: Every chat waiting on you in one rail, each with its comeback card, and a keyboard pass through your day: j, k, w, e.
7. Each chat keeps a checklist: decisions vs to-dos: Claude keeps a task list per chat. Items that need you are marked as decisions and show up on top.
8. Chats can look at their siblings (read-only): A chat can read what the other chats on the same task already did, through four read-only routes.
9. File other sessions under a task: Sessions started in a terminal or by a background job show up under the right task.
10. Files and deliverables: Open and Show-in-folder buttons on every file Claude makes, and a Files section per task.
11. Long jobs that outlive a chat: Hour-long work runs in tmux or screen, with a watchdog that restarts it and flags questions.
12. Phone pings (optional): A notification when a long job asks you something or finishes.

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
- Keep a task list (feature 7). Write each decision you need from me as a card: `DECISION 1 of N: <question>`, each option with what happens if I pick it, `Recommend:` your pick and the trade-off, `Context:` what I need to decide.
- When a reply finishes work or stops for me, end it with `COMEBACK`, then `Done:` (one or two lines), `Next:` and `Open:`, before any decision cards.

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

**Comeback card:** every chat that waits on me shows a card above its messages, so I know where it stands before I read anything: what happened (one or two lines), the next steps, the open items, and its open decisions drawn as cards (the question, each option with what happens, the recommendation, the context). Take it from the `COMEBACK` block and `DECISION` cards at the end of the last reply when they're there (feature 4). Otherwise write it with a cheap, separate one-shot run with no tools that saves no transcript (`claude -p --model haiku --tools "" --no-session-persistence --strict-mcp-config --disable-slash-commands --setting-sources "" --system-prompt "<instruction>"`; the last four flags skip my CLAUDE.md, skills and MCP servers, which keeps each call tiny; check them in `claude --help` once while you build and hard-code the list, because `--help` read through a pipe gets cut short, and never run a summary without `--no-session-persistence`), and cache it per finished turn so each turn is summarized once. A choice the chat already made is not a decision: draw a decision card only when the reply asks me to choose, approve or answer something before work can go on (most replies need none); if the reply gave no recommendation, write `Recommend: none stated`, and label a summary's Recommend line "suggested by the summary". `x` makes one on demand for any chat. Show the card in the Sessions view and in Queue mode.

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

## If something breaks

- It finds no sessions: Claude Code keeps them in `~/.claude/projects` (Windows: `C:\Users\<you>\.claude\projects`),
  or in `$CLAUDE_CONFIG_DIR/projects` if you set that variable.
- On Windows the resume command is for PowerShell. If you run Claude Code inside WSL, run the queue there too.
- The queue's summaries use a little of your Claude usage: one short call to the smallest model per finished turn that
  doesn't already end with a comeback block, kept so no turn is summarized twice.
- Almost every session says "Waiting on you" (54 on my test Mac at first): press Done on the ones you've handled; a newer
  turn brings them back. Sessions started by scripts with `claude -p` sit behind "Show headless runs".
- A folder ending in `-queue-claude-run` appears in your sessions folder: a summary call saved its own transcript. The
  prompt says to always pass `--no-session-persistence` and never read `claude --help` from the app (read through a pipe
  it gets cut short). Delete that folder and ask Claude to check the summary command.
- `error: unknown option '--...'`: your Claude Code is older than one of the summary flags; the queue drops only that
  flag and retries. Updating Claude Code fixes it.
- A Recommend line says "suggested by the summary": the session gave no recommendation and the small model guessed.
- `404 (Not Found)` in the browser console: the page has no tab icon. Harmless.

## License

MIT. Free to use and change.

Made by Christian Johnston (@christianjohnston.ai). Checked December 20, 2026.

Not affiliated with or endorsed by Anthropic. Claude and Claude Code are products of Anthropic.
