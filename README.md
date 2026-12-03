 <p align="center">
  <img src="./improvise.png" alt="Improvise" width="220" />
</p>

<h1 align="center">Improvise Skill</h1>

<p align="center">
  <strong>Less complexity. More solutions.</strong><br />
  The shortest path between a problem and something that works.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Skill-black?style=flat-square" alt="Claude Code Skill" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License" />
</p>

---

## 🛠️ What is it?

**Improvise** is a skill for Claude Code built around one simple principle: don't overcomplicate what doesn't need to be complicated.

Its goal is to encourage pragmatic development. Understand the problem, find the simplest approach, make the necessary changes, and verify that everything works.

It's not about writing careless code. It's about avoiding:

- Unnecessary architectures.
- Unrequested refactoring.
- Dependencies for simple problems.
- Agents working without a good reason.
- Tests and processes that waste time.
- Spending context investigating things that don't matter.

**Smart laziness is engineering, too.**

## 💤 When should you use it?

Use Improvise whenever you need to:

- Create or implement features.
- Fix bugs and investigate errors.
- Refactor or review code.
- Plan technical changes.
- Continue existing work.
- Solve a problem that seems simple but someone wants to turn into a six-month project.

## ⚙️ How does it work?

| Stage | What happens |
|---|---|
| 01. Understand | Identifies what needs to be done and what defines completion. |
| 02. Investigate | Looks only at relevant files and information. |
| 03. Simplify | Chooses the smallest correct solution, reusing what already exists. |
| 04. Solve | Implements the solution and fixes the actual cause of the problem. |
| 05. Verify | Runs appropriate tests and checks the results. |
| 06. Finish | Reports anything still pending, if necessary, and stops making changes. |

## 📏 Core principles

- **Don't invent work:** Do what was requested, not what your creativity suggests.
- **Less is more:** Avoid unnecessary abstractions and dependencies.
- **Don't work for nothing:** Use parallel agents only when they genuinely help. No more than two by default.
- **Don't cheat on tests:** Never hide errors by removing important checks.
- **Security is not optional:** Be careful with permissions, authentication, data, and secrets.
- **Never pretend something worked:** Clearly state what was implemented and what was tested.
- **Know when to stop:** Solved? Verified? Then you're done.

## 📦 Installation

Place the `improvise` folder inside your Claude Code skills directory.

**Windows**

```powershell
%USERPROFILE%\.claude\skills\improvise\
```

**Linux / macOS**

```bash
~/.claude/skills/improvise/
```

The folder structure should look like this:

```text
improvise/
├── SKILL.md
├── README.md
└── improvise.png
```

**Important:** Make sure the identifier at the beginning of `SKILL.md` is correct:

```yaml
---
name: improvise
---
```

Renaming the folder does not automatically change the name defined inside the file.

## 📝 How should it respond?

No massive reports for a two-line fix.

The preferred response looks something like this:

```text
Done: Fixed the authentication issue.

Verified: Typecheck and tests passed successfully.

Pending: Nothing.
```

No need to list every file, every command, or every AI thought. Just what actually matters.

## 💡 Philosophy

Improvise doesn't want to reinvent the wheel.

It wants to make the wheel turn.

You don't need 15 files to solve a three-line problem. You don't need three agents to change a button. And you definitely don't need to turn every task into a complete overhaul.

**Do what's necessary. Do it right. Test it. And go live your life.**

<p align="center">
  <strong>If it works, it's secure, and it's verified, don't overcomplicate it.</strong>
</p>

---

## 📄 License

Distributed under the [MIT License](LICENSE).
