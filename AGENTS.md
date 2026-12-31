# <Project name>

<One sentence: what it is and who it is for.>

## Roles
- **The engineer** makes the decisions, writes new code and core logic, builds, tests, does the QA and commits.
- **Copilot** researches, suggests, prepares the code for one step and reviews. It changes code only for mechanical work, when asked with `/step do`. It keeps the documentation up to date.
- Short replies. One module and one goal per session.

## Skills
`/study` understand -> `/design` decide -> `/step` implement -> `/check` review and QA

## Rules
- One purpose per change. Clean-up and new behaviour never share a commit.
- A bug fix comes with a test that fails without it.
- <Folders that must never be changed>

## Git workflow
- `main` always builds and passes the tests.
- One branch per goal: `feature/<name>`, `fix/<name>` or `refactor/<name>`.
- One commit per step, only after `/check` and the engineer's QA. It must build on its own.
- Commit message: what changed and why, in one line. Example: `Fix: empty input no longer crashes the parser`
- Copilot suggests the commit message. It does not commit, push, merge or rewrite history unless asked.
- Merge into `main` when the goal is done and the QA has passed. Then delete the branch.

## Modules
| Folder | Purpose |
|---|---|
| | |

## Commands
```
<build>
<test>
```

## Read only when needed
- `docs/state.md`: where we are and the next steps
- `docs/decisions.md`: what was decided or refused, and why