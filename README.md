# engineer-led-copilot

A lightweight GitHub Copilot workflow in VS Code for engineers who own their code: you make the decisions and write the core, Copilot handles research, mechanical changes, documentation and a first review.

## Why

Letting an AI agent write everything is fast at first. Later the code is fragmented, and nobody knows why it looks the way it does. This template keeps the engineer in charge: small steps, recorded decisions, and no change that you have not read.

## The workflow

| Command | What you get | Changes files? |
|---|---|---|
| `/study <module or problem>` | Facts about the code, with file and line as proof | No |
| `/design <goal>` | One recommended design in small steps; you decide | `docs/`, after your decision |
| `/step` | The code for one step, ready for you to write | No |
| `/step do <change> in <folder>` | A mechanical change or documentation, done for you | Yes, in the folder you name |
| `/check` | A review of your diff and a QA list | `docs/` and `README.md`, after your QA passed |

The commands run only when you type them. You build, test and commit.

## Getting started

1. Create a repository with **Use this template**, or copy `.github/skills/`, `docs/`, `AGENTS.md` and `.gitignore` into an existing project. Merge files that you already have.
2. Fill in `AGENTS.md`: the project's name, rules, modules and commands. Keep it short, because Copilot reads it in every session.
3. Open the folder in VS Code and sign in to [GitHub Copilot](https://code.visualstudio.com/docs/copilot/overview).
4. Open the Copilot chat in agent mode and type `/`. The four commands should be in the list.
5. Start with `/study` and one module.

## Example

```text
/study src/parser
/design empty input must not crash the parser
/step
    you write the code, build and test
/check
    you do the QA and commit
```

Use one goal per session, then start a new chat. `docs/state.md` tells the next session where to continue.

## Working in VS Code

- Select code before you ask: Copilot sees the selection, so you do not have to paste it.
- Read every change in the **Source Control** view before you commit, also the documentation.
- Build and test in the built-in terminal, and paste only the first error into `/check`.

## What is inside

```text
AGENTS.md             roles, rules and commands; always read
.github/skills/       the four commands
docs/state.md         where the project is, and the next steps
docs/decisions.md     what was decided or refused, and why
```

To adapt a command, edit its `SKILL.md`. They are plain text and not tied to a language or framework.

## License

See [LICENSE](LICENSE).
