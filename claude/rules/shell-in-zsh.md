# Shell commands run in zsh

No `paths:` frontmatter on purpose: the Bash tool runs zsh in every session, whatever the project's language.

- Send a multi-pid kill (`kill $pids`) through bash or a script file, never zsh's Bash tool directly: zsh doesn't
  word-split `$pids`, so the kill silently signals only part of the list.
- Gate a commit or push on the commands' exit codes, never on grep finding a line in their output:
  `grep FAILED` succeeds too, which once let a commit through on a failing suite.
- Wait on a process by its pid (`while kill -0 "$pid"`), or run it in the background and let its exit notify you,
  never with a `pgrep -f` loop: `-f` matches the loop's own shell wherever its command line holds the pattern.
  A bare pattern ran 8 hours (2026-12-04); a bracketed one (`[v]itest`) still matched, the same command line also
  holding a path and the plain word, and ran 4 (2026-12-13).
