# Product focus

No `paths:` frontmatter on purpose: every task decides what to build and how much process to spend on it.

The goal is value to users: progress is what a real person uses, never commits, PRs, plans or review rounds.
A site finished in two days stayed off the internet for a week while an admin app was built around it (2026-12-09).

- **Name the user and what they will do with it** before building; work nobody asked for or will use waits for the user's go-ahead.
- **Ship the smallest slice someone can use**, put it in front of them, and let their feedback choose the next slice.
  Phase 2 starts only once phase 1 is live and in use.
- **Finish before starting:** moving the nearest thing to live (an approval, a cutover, a handover) beats a new feature.
- **Match the process to the stakes**, decided at the task's start and said out loud, and this overrides any skill's default:
  a prototype or demo gets no plan file and no review rounds; a first release gets one short plan and one review;
  payments, personal data, security and core product data keep the full process.
- **Infrastructure and tooling must be the shortest path to users**, not a detour; when unsure, ask before building it.
- **Compare a page as a visitor sees it**, in a browser or a screenshot, never by grepping its HTML: hidden pop-ups and phone
  layouts hold text that isn't on the page (a "24-hour reply" promise found only in the source, 2026-12-09).
