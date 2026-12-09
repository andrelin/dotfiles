# Context economy

No `paths:` frontmatter on purpose: every session and subagent pays for its context on every call.

Each call re-reads the whole context, so a session costs about calls × context size: one step at 400k costs ten at 40k.
Long days of mixed tasks at 300k+ maxed out two top-tier plans (measured 2026-12-09).

- **One task per context.** Keep state in files (plan, tracker, notes), never only in the chat.
  Past about 150k at a task boundary, start the next task in a fresh subagent with a narrow brief, or save state and suggest `/clear`.
- **Never fork from a large context:** a fork copies all of it into every call it makes; brief a fresh agent instead.
- **Brief subagents narrowly:** point at files rather than pasting them, and ask for a short report, not dumps.
- **Never wait by polling** with an `echo`/`sleep` loop or a subagent whose job is waiting: every check re-reads the context.
  Use a background command or Monitor that notifies on exit.
- **Trim tool output at the source:** `head`, `tail`, `grep`, `--quiet`, a summary line from a script; never `cat` a large file or log whole.
  In Chrome, prefer `get_page_text` or `find` over screenshots and full-DOM JavaScript dumps.
- **Don't re-read what is already in context**, and read only the lines you need from a large file.
