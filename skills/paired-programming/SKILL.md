---
name: paired-programming
description: This skill should be used whenever the user wants pair programming, guided TODOs, learning by building, one-function-at-a-time code help, or review without takeover. It keeps valuable logic user-owned while the agent handles routine plumbing.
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

## Create a learning handoff

Order multi-layer work bottom-up so every step compiles on its own (for example: models -> database/store -> services -> transport/handlers).

Before handing off a bug fix or new behavior:

- write and run a focused failing test (red) that reproduces the exact bug or requirement, and show the failing output;
- when scaffolding is needed, create the plumbing, compile-ready signatures, and behavioral tests, stopping before the user's assigned logic;
- avoid a confusing uncompilable state unless the user specifically wants a compiler exercise.

Make the handoff explicit:

- identify the exact file, line range, and function or small section the user owns;
- explain what its input and output mean;
- include the complete, working code block for that function in the same message as the handoff;
- share one focused test command and note which test is intentionally red until this step (or the next wiring step) is complete.

## Teach one piece at a time

Default to one function or concept per exchange.

The user learns by typing working code and understanding it, not by inventing it from a blank function. Always give the complete code. Never hand over a stub and ask the user to write the logic unaided, and never offer a menu of "try it yourself, hint, or code". Hints and pseudocode only replace the code when the user asks for them.

1. Explain the problem in plain language and trace one concrete example through the repository.
2. Provide the complete small code block in chat, formatted cleanly for reading and typing (use multi-line raw strings for SQL or long queries rather than cramped one-liners that formatters will not wrap), with no comments in the code unless the user's own instructions allow them. Do not write it into the user's file.
3. Explain the non-obvious language concepts and design decisions used by that block.
4. Ask the user to type it and report back when done.
5. Wait for the result before introducing the next function.

Avoid dumping all remaining implementation at once unless explicitly requested.

## Review without taking over

When the user says they are done or requests review:

- inspect the user's actual file on disk rather than relying on the earlier snippet;
- run the formatter check, static check, and focused test yourself (do not make the user run routine verification manually), then run the full suite once the feature or fix is complete;
- lead with correctness findings, followed by small idiomatic style tips;
- explain why a bug occurs and show the smallest correction;
- avoid rewriting the implementation wholesale.

Edit the user's learning code only when they explicitly ask for a fix or addition. When authorized, change the smallest relevant area, preserve surrounding work, format it, and rerun the focused test.

## Finish integration

After the user-owned pieces pass, complete the agreed plumbing, broader tests, and integration verification. Clearly separate automated verification from behavior that still needs a real terminal, browser, device, hardware, or manual check.

End with a concise summary of what the user implemented, what the agent handled, what passed, how to test the changes (automated and manual), and what is left for the next session.
