# Open-Source Prompts & Specifications

**English** | [Русский](README_RU.md)

This folder holds **self-contained Markdown task specifications (prompts)** for AI coding harnesses — OpenCode, Claude Code, or any other harness that writes code from a task description. The files are not tied to one program: each one targets a specific open-source project, and BIMCraft ([github.com/IPedrax/BIMCraft](https://github.com/IPedrax/BIMCraft)) is simply one of them, alongside specifications for other open-source software.

A file here is not a chat message like "fix the joints". It is a complete working specification: what the project and the current behaviour are, where exactly in the code the problem lives, what result is expected as verifiable requirements, how the change could be structured, what must not be broken, and how to prove the result. One file is enough input for a harness — the model should not have to guess the context.

## Why this folder exists

- **Spec in, feature out.** One file goes into the harness; implemented functionality comes out. The task does not have to be re-explained in chat — everything the model needs is in the file.
- **Repeatable runs.** The same specification can be fed to a harness again: in a fresh session, with a newer model, or after a failed attempt. The input stays identical.
- **History and review.** Specifications are kept alongside the code they produced (or in git next to it), so it is always clear what was requested, why, and where the scope boundaries were.
- **Many projects, one place.** Different open-source programs can share the same approach without each needing its own separate collection of prompts.

## What a specification usually contains

There is no mandatory template or naming scheme — use whatever structure fits the project. The useful parts, however, are the same for any codebase:

| Part | What it answers |
| --- | --- |
| Target project & context | Which program, repository / working copy, branch or version the task was written against |
| 1. Context and task | What the feature or fix is, what happens today, and scope decisions (what is in and out) |
| 2. Why it happens this way now | Root causes in the current code, file by file — so the agent starts from facts, not guesses |
| 3. Terms | Glossary of project-specific vocabulary |
| 4. Functional requirements | Numbered, testable statements the implementation must satisfy |
| 5. Technical plan | Where the change goes (modules, commands, data formats), without writing the code |
| 6. Pitfalls | Constraints that must not be broken: regressions, tolerances, performance, file formats, localisation, test policy |
| 7. Tests | Concrete scenarios that prove the requirements are met |
| Status / further sections | Progress marker, limitations, and anything task-specific |

The *root causes* and *tests* are the parts most worth keeping concrete: a file without located causes is a wish rather than a prompt, and a file without verification criteria gives no way to tell whether the harness succeeded.

## How to use a specification

1. Pick the file for the project and feature you want to implement.
2. Start a harness session in the working copy of the **target** project named in the file (check the repository, branch, and format version the spec was written against).
3. Feed the specification to the harness as the task input — for example, give it the file path and ask it to implement what the file specifies. The model reads the file, follows its requirements, plan, and pitfalls, and writes the code in the project.
4. When the harness finishes, verify the result against the test scenarios from the specification.
5. If the file references related specifications, feed those too: they describe neighbouring behaviour that must not regress.
6. Update the status in the file once the code is merged (if the file uses a status field).

## Adding a new file

1. Make the target project unambiguous — name the program and the revision or context the task applies to.
2. Describe the current behaviour and locate the root causes in the code, with concrete paths and symbols.
3. State scope decisions explicitly: what is included and what is out of scope.
4. Write requirements as numbered, checkable statements and finish with tests that a reviewer can run.
5. Naming and folder layout are up to you — no fixed convention is enforced. The existing `SPEC-<NNN>-<title>.md` files are the BIMCraft subset that came first; new files for other projects do not have to follow that pattern.

## Conventions

- Each file is **self-contained**: a person or model reading only that file can start working.
- Everything project-specific (paths, commands, formats, symbol names) is concrete — vague references defeat the purpose of the file.
- Requirements are checkable, and each test refers back to the requirement it proves.
- If a status field is used, common values are: `specification, not implemented`, `in progress`, `implemented`.
- Language is chosen by the author; `README.md` is the English version of this guide, `README_RU.md` is the Russian one.
