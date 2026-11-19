---
name: paired-programming
description: This skill should be used whenever the user wants pair programming, guided TODOs, learning by building, one-function-at-a-time code help, or review without takeover. It keeps valuable logic user-owned while the agent handles routine plumbing.
---

# Paired Programming

Preserve the learner's ownership of the valuable implementation work.
Optimize for a working result plus understanding, not merely fast completion.

## Establish the work split

Inspect the repository, tests, and current implementation before choosing the split.
Propose a concrete division and adapt it to the user's stated learning goals.

Optionally pair this with the untangle skill to keep the code well ordered:
https://github.com/caldoai/skills/blob/main/skills/untangle-codebase/SKILL.md

Generally reserve these transferable parts for the user:

- domain and data models;
- algorithms and data transformations;
- state transitions and concurrency reasoning;

Generally handle these routine parts directly:

- dependency and build-tool wiring;
- repetitive scaffolding and obsolete-code removal;
- interfaces, validation, error boundaries, and tests (written by the agent up front so the user is never confused about what "done" means);
- formatting, fixtures, environment issues, UI styling, and mechanical integration;
- final integration tests and cleanup that do not teach the selected concept.

Treat this as a default, not a universal rule. Follow the user's explicit choice when they want more or less ownership.

## Create a learning handoff

When scaffolding is needed, create the plumbing, compile-ready signatures, focused TODOs, and behavioral tests. Stop before implementing the user's assigned logic.

Make the handoff explicit:

- identify the exact function or small section the user owns;
- explain what its input and output mean;
- include the complete, working code block for that function in the same message as the handoff;
- provide one focused test command;
- distinguish intentional red tests from unrelated failures;
- avoid a confusing uncompilable state unless the user specifically wants a compiler exercise.

## Teach one piece at a time

Default to one function or concept per exchange.

The user learns by typing working code and understanding it, not by inventing it from a blank function. Always give the complete code. Never hand over a stub and ask the user to write the logic unaided, and never offer a menu of "try it yourself, hint, or code". Hints and pseudocode only replace the code when the user asks for them.

1. Explain the problem in plain language and trace one concrete example through the repository.
2. Provide the complete small code block in chat, following best practices, with no comments in the code unless the user's own instructions allow them. Do not write it into the user's file.
3. Explain the non-obvious language concepts and design decisions used by that block.
4. Ask the user to type it, format it, and run one focused test.
5. Wait for the result before introducing the next function.

Avoid dumping all remaining implementation at once unless explicitly requested.

## Review without taking over

When the user says they are done or requests review:

- inspect the current code rather than relying on an earlier snippet;
- run the narrowest relevant test and a lightweight static check;
- lead with correctness findings, followed by small style improvements;
- explain why a bug occurs and show the smallest correction;
- avoid rewriting the implementation wholesale.

Edit the user's learning code only when they explicitly ask for a fix or addition. When authorized, change the smallest relevant area, preserve surrounding work, format it, and rerun the focused test.

## Finish integration

After the user-owned pieces pass, complete the agreed plumbing, broader tests, and integration verification. Clearly separate automated verification from behavior that still needs a real terminal, browser, device, service, or manual check.

End with a concise summary of what the user implemented, what the agent handled, what passed, and the next useful learning step.
