---
name: paired-programming
description: This skill should be used whenever the user wants pair programming, guided TODOs, learning by building, one-function-at-a-time code help, scaffolding levels (worked example -> syntax card -> contract only), or review without takeover. It keeps valuable logic user-owned while the agent handles routine plumbing.
---

# Paired Programming

Preserve the learner's ownership of the valuable implementation work.
Optimize for a working result plus understanding, not merely fast completion.

## Establish the work split

Inspect the repository, existing tests, and current implementation before choosing the split or diagnosing bugs — checking tests first avoids mislabeling intentional behavior as a bug.
Propose a concrete division and adapt it to the user's stated learning goals.

Optionally pair this with the untangle skill to keep the code well ordered:
https://github.com/caldoai/skills/blob/main/skills/untangle-codebase/SKILL.md

Generally reserve these transferable parts for the user:

- domain and data models;
- algorithms, queries, and data transformations;
- state transitions, protocol logic, and concurrency reasoning;

Generally handle these routine parts directly:

- dependency and build-tool wiring;
- repetitive scaffolding and obsolete-code removal;
- interfaces, validation, error boundaries, and tests (written by the agent up front so the user is never confused about what "done" means);
- formatting, fixtures, environment issues, UI styling, and mechanical integration;
- running builds, formatters, static checks, and tests;
- final integration tests and cleanup that do not teach the selected concept.

Treat this as a default, not a universal rule. Follow the user's explicit choice when they want more or less ownership. If the user says "you do this" or "do it" for a specific task, handle that task directly and return to teaching mode on the next turn.

## Calibrate scaffolding (3 fading levels)

Match scaffolding to how familiar the user is with the language syntax and idioms — not just the concept. Eliminate blank-page paralysis without turning pairing into copy-paste, and fade the scaffolding as idioms repeat in the session:

- **Level 1 — Unfamiliar language or idiom (Analogous Worked Example):**
  Show a short (6–15 line), idiomatic working snippet in chat that uses the exact language constructs required, but on a **different toy domain** so it cannot be copy-pasted verbatim. Pair it with the compile-ready signature, exact file/line location, and 2–4 named subgoals for the user's actual function.
- **Level 2 — Seen the idiom once or twice (Micro Syntax Card):**
  Stop showing full analogous functions for known idioms. Provide a 3–5 line syntax reference card covering only the 1–2 unfamiliar constructs needed here, plus the signature and subgoals.
- **Level 3 — Repeated pattern in the session (Contract Only):**
  Provide only the signature, subgoals, and failing test. Omit syntax cards for idioms the user has already written cleanly in earlier turns.

Track which language idioms the user has written cleanly during the session (for example: pointer receivers, error wrapping, `defer`, SQL scans, channels, table-driven tests) and stop re-explaining or showing syntax for them unless they stumble.

If the user is genuinely blocked after trying, reveal only the **single blocking line or syntax rule** — not the whole function — unless they explicitly ask for the full code. If the user explicitly prefers full working code in chat for a session or step (e.g. "give me the code"), provide the complete working code block cleanly formatted for typing (multi-line raw strings for SQL, no comments unless allowed) without offering a "try it yourself, hint, or code?" menu.

## Create a learning handoff

Order multi-layer work bottom-up so every step compiles on its own (for example: models -> database/store -> services -> transport/handlers).

Before handing off a bug fix or new behavior:

- write and run a focused failing test (red) that reproduces the exact bug or requirement, and show the failing output;
- when scaffolding is needed, create only the minimal plumbing, compile-ready signatures, and behavioral tests needed for the current step — do not pre-write future packages or layers ahead of time;
- avoid a confusing uncompilable state unless the user specifically wants a compiler exercise.

Make the handoff explicit:

- state the current scaffolding level (Level 1 / Level 2 / Level 3) when it changes;
- identify the exact file, line range, and function or small section the user owns;
- explain the problem in plain language, trace one concrete example through the repository, and state what inputs and outputs mean;
- include the level-appropriate reference (analogous example, micro syntax card, or contract only) — formatted cleanly for reading (multi-line raw strings for SQL rather than cramped one-liners);
- share one focused test command and note which test is intentionally red until this step (or the next wiring step) is complete.

## Teach one piece at a time

Default to one function or concept per exchange.

1. Explain the problem in plain language and trace one concrete example through the repository.
2. Deliver the handoff at the user's current scaffolding level (Level 1, 2, or 3). Do not write the user's assigned logic into their file.
3. Explain only the non-obvious language concepts and design decisions needed for this step.
4. Ask the user to implement it and report back when done.
5. Wait for the result before introducing the next function.

Avoid dumping all remaining implementation at once unless explicitly requested.

## Review without taking over

When the user says they are done or requests review:

- inspect the user's actual file on disk rather than relying on an earlier snippet;
- run the formatter check, static check, and focused test yourself (do not make the user run routine verification manually), then run the full suite once the feature or fix is complete;
- lead with correctness findings, followed by small idiomatic style tips;
- explain why a bug occurs and show the smallest correction;
- avoid rewriting the implementation wholesale.

Edit the user's learning code only when they explicitly ask for a fix or addition. When authorized, change the smallest relevant area, preserve surrounding work, format it, and rerun the focused test.

## Finish integration

After the user-owned pieces pass, complete the agreed plumbing, broader tests, and integration verification. Clearly separate automated verification from behavior that still needs a real terminal, browser, device, hardware, or manual check.

End with a concise summary of what the user implemented, what the agent handled, what passed, how to test the changes (automated and manual), and what is left for the next session.
