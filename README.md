# Paired Programming skill

A skill for **Claude Code, Codex, and Antigravity** that turns the agent into a pair-programming partner instead of a code vending machine.

You still end up with working software. You also end up understanding it, because you type the important parts yourself.

## The idea

Most AI coding help has two bad modes: it writes everything and you learn nothing, or it hands you an empty function and says "you try". This skill sits in between.

- **You own the valuable logic:** data models, queries, algorithms, state transitions, protocol logic.
- **The agent owns the plumbing:** scaffolding, tests, formatting/lint/test runs, UI styling, and verification.
- **Red-test-first handoffs:** the agent checks existing tests first (so intentional behavior isn't misdiagnosed), writes a failing test that proves the bug or requirement, and shows the red failure before you type.
- **You get complete, readable code** for your piece, in chat, formatted cleanly for typing (multi-line SQL, no cramped one-liners), with an explanation of why it works. No stubs, no "hint or code?" menus.
- **Bottom-up, one function at a time:** ordered so every step compiles on its own.
- **Review without takeover:** when you say "done", the agent reads your actual file, runs the formatter, static checks, and tests itself, and points out the smallest fix if anything is off.

## What a session looks like

1. The agent reads your repo and existing tests, proposes who writes what, and writes a failing test for the first piece.
2. It sends the full, cleanly formatted code for that one function (with file path and line range) and explains the tricky parts.
3. You type it in and say "done".
4. The agent inspects your actual file and runs the formatter, static checks, and tests.
5. Green means the next piece. Red means it explains why and shows the smallest correction.
6. At the end, you get a short recap of what was fixed and how to test it both automatically and manually.

## Install

Copy `SKILL.md` into your agent's skills folder.

### Claude Code

macOS, Linux or Git Bash:

```bash
mkdir -p ~/.claude/skills/paired-programming
curl -o ~/.claude/skills/paired-programming/SKILL.md https://raw.githubusercontent.com/roshan-ican/paired-programming-skill/main/skills/paired-programming/SKILL.md
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\paired-programming" | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/roshan-ican/paired-programming-skill/main/skills/paired-programming/SKILL.md -OutFile "$env:USERPROFILE\.claude\skills\paired-programming\SKILL.md"
```

### Codex

macOS, Linux or Git Bash:

```bash
mkdir -p ~/.codex/skills/paired-programming
curl -o ~/.codex/skills/paired-programming/SKILL.md https://raw.githubusercontent.com/roshan-ican/paired-programming-skill/main/skills/paired-programming/SKILL.md
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills\paired-programming" | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/roshan-ican/paired-programming-skill/main/skills/paired-programming/SKILL.md -OutFile "$env:USERPROFILE\.codex\skills\paired-programming\SKILL.md"
```

### Antigravity (CLI, App, and IDE)

macOS, Linux or Git Bash:

```bash
mkdir -p ~/.gemini/config/skills/paired-programming
curl -o ~/.gemini/config/skills/paired-programming/SKILL.md https://raw.githubusercontent.com/roshan-ican/paired-programming-skill/main/skills/paired-programming/SKILL.md
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\paired-programming" | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/roshan-ican/paired-programming-skill/main/skills/paired-programming/SKILL.md -OutFile "$env:USERPROFILE\.gemini\config\skills\paired-programming\SKILL.md"
```

Restart your agent (or run `/skills reload` in Antigravity CLI), then invoke `/paired-programming` or just say "let's pair program on this".

## Make it yours

The skill is one short Markdown file. Open `skills/paired-programming/SKILL.md` and change the split:

- Want to own less? Move items from the "reserve for the user" list to the "handle directly" list.
- Want hints instead of full code? Replace the "always give the complete code" rule.
- Want comments in code? Remove the "no comments" clause.

## Credits

The optional code-ordering step points to the untangle skill from [caldoai/skills](https://github.com/caldoai/skills).

## License

MIT
