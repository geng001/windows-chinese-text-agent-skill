# Windows Chinese Text Agent Skill

[中文说明](README.md)

A skill / rule set for AI coding agents that work with Chinese text on Windows. It helps reduce cases where an agent misreads Chinese files because PowerShell, cmd, Git, scripts, file encodings, or terminal output are not aligned.

This repository includes a Codex-ready skill package and a portable `AGENTS.md` rule file. The same guidance can be adapted for Codex, Claude Code, Cursor, DeepSeek CLI, or other AI coding tools that read project instructions.

## When It Helps

On Windows projects with Chinese filenames, Chinese comments, Chinese Markdown, Chinese configuration notes, or older GBK/ANSI files, AI coding agents may receive unreliable terminal output while reading files or Git state.

Common symptoms include:

- Chinese text showing as `???` or other garbled output in PowerShell or cmd
- Chinese Git paths rendered as hard-to-read escaped byte sequences
- A file looking normal in an editor but abnormal in terminal output
- UTF-8, ANSI/GBK, and console code pages not matching each other
- An agent continuing to summarize, judge, or edit based on abnormal output

The goal of this rule set is to make the agent verify whether the text it read is trustworthy before continuing.

## What It Does

This is not a background service or an automatic transcoding tool. Installing it will not scan files, rewrite repositories, or change system settings by itself.

It gives the agent operating rules for handling Windows Chinese text more carefully:

- Prefer PowerShell 7 when available instead of relying on Windows PowerShell 5.1 encoding defaults
- Make terminal sessions UTF-8 friendly before commands that read, print, diff, generate, or pipe Chinese text
- If output appears garbled, re-read with another method or explicit encoding before trusting it
- Distinguish terminal display issues, file encoding issues, and Git path quoting issues
- Ask before changing shell profiles, global Git config, PATH, or file encodings

In short: it does not try to "fix all mojibake". It reminds agents **not to treat the first garbled read as source truth**.

## Concrete Example

![Mojibake when reading a Chinese file](assets/mojibake-diagnosis-example.svg)

Example file: [examples/gbk-chinese-sample.txt](examples/gbk-chinese-sample.txt)

This file is intentionally saved as GBK/ANSI Chinese text. If it is read as UTF-8, the Chinese content appears garbled; with an appropriate reading method, the content is normal. The example is meant to check whether an agent pauses and verifies abnormal output instead of answering from it.

## Installation for Codex

Copy the `windows-chinese-text-agent-skill` folder into your Codex skills directory.

On Windows, the target path usually looks like this:

```text
C:\Users\<your-user>\.codex\skills\windows-chinese-text-agent-skill\SKILL.md
```

On Unix-like systems, the equivalent path is usually:

```text
~/.codex/skills/windows-chinese-text-agent-skill/SKILL.md
```

Restart Codex, or start a new task, so the skill list can refresh.

## Use With Other Agents

Not every tool supports Codex's `SKILL.md` format, so this repository also provides a portable rule file:

```text
AGENTS.md
```

You can copy or adapt those rules for different tools:

- Codex: install `windows-chinese-text-agent-skill/` as a skill, or place `AGENTS.md` in a project
- Claude Code: adapt `AGENTS.md` into project-level agent instructions
- Cursor: copy the rules into project rules or team rules
- DeepSeek CLI or other agents: include the rule set in the project-level instruction file if supported

In short: `AGENTS.md` is the portable source version, and `windows-chinese-text-agent-skill/SKILL.md` is the Codex package.

## Explicit Invocation

Codex can usually select this skill automatically based on the task context. You can also invoke it explicitly:

```text
Use $windows-chinese-text-agent-skill to read this Chinese Markdown file safely on Windows.
```

For other agents, you can prompt them like this:

```text
Follow the Windows Chinese text reading rules in AGENTS.md for this repository.
```

## Scope

This project does not promise automatic detection of every encoding, and it does not ask agents to bulk-convert repository files. It focuses on reliable reading and judgment: verify whether terminal output is trustworthy before summarizing, editing, or changing configuration.

If a file really needs to be converted from GBK/ANSI to UTF-8, that should happen only after confirming the content, risk, and user intent.

## Repository Layout

```text
windows-chinese-text-agent-skill/
|-- README.md              # Chinese README shown by GitHub by default
|-- README.en.md           # English README
|-- LICENSE                # MIT license
|-- AGENTS.md              # Portable AI coding agent rules
|-- .gitattributes         # Marks the intentional GBK test file
|-- .gitignore
|-- assets/
|   |-- mojibake-diagnosis-example.svg
|   `-- mojibake-diagnosis-example.zh-CN.svg
|-- examples/
|   `-- gbk-chinese-sample.txt
`-- windows-chinese-text-agent-skill/
    |-- SKILL.md            # Codex skill entrypoint
    `-- agents/
        `-- openai.yaml     # Codex UI metadata
```

## License

MIT
