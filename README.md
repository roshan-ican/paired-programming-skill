# Paired Programming skill

A skill for Claude Code that turns the agent into a pair-programming partner instead of a code vending machine.

You still end up with working software. You also end up understanding it, because you type the important parts yourself.

## The idea

Most AI coding help has two bad modes: it writes everything and you learn nothing, or it hands you an empty function and says "you try". This skill sits in between.

- **You own the valuable logic:** data models, algorithms, state transitions.
- **The agent owns the plumbing:** build wiring, scaffolding, validation, tests, styling.
- **You get complete working code** for your piece, in chat, with an explanation of why it works. No stubs, no "hint or code?" menus.
- **One function at a time,** each with one focused test command.
- **Review without takeover:** the agent finds the bug and shows the smallest fix. It does not rewrite your code unless you ask.

## What a session looks like

1. The agent reads your repo and proposes who writes what.
2. It builds the scaffold, signatures and tests, and stops before your function.
3. It sends the full code for that one function, explains the tricky parts, and gives you one test command.
4. You type it in and run the test.
5. Green means the next piece. Red means it explains why and shows the smallest correction.

## Install

Copy one file into your Claude Code skills folder.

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

Restart Claude Code, then start a message with `/paired-programming` or just say "let's pair program on this".

## Make it yours

The skill is one short Markdown file. Open `skills/paired-programming/SKILL.md` and change the split:

- Want to own less? Move items from the "reserve for the user" list to the "handle directly" list.
- Want hints instead of full code? Replace the "always give the complete code" rule.
- Want comments in code? Remove the "no comments" clause.

## Credits

The optional code-ordering step points to the untangle skill from [caldoai/skills](https://github.com/caldoai/skills).

## License

MIT
