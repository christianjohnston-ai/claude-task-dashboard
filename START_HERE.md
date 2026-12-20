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
