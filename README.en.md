# Windows UTF-8 Shell Rules for AI Coding Agents

[中文说明](README.md)

A small, practical rule set for AI coding agents working on Windows projects with Chinese paths, Chinese text, Git output, PowerShell, cmd, and UTF-8 encoding edge cases.

The repository includes a Codex-ready skill package, but the guidance itself is intentionally agent-neutral. You can adapt the same rules for Codex, Claude Code, DeepSeek CLI, Cursor, or other coding agents that read project instructions.

## Why This Exists

On Windows, Chinese text can look corrupted even when the file itself is fine. Common causes include legacy console code pages, Windows PowerShell 5.1 encoding behavior, Git path quoting, proxy-shell differences, or files that are actually encoded as ANSI/GBK.

These rules teach an agent to slow down at the right moment: prefer PowerShell 7 when available, make terminal sessions UTF-8 friendly, distinguish display problems from file-encoding problems, and ask before making persistent machine-level changes.

## What It Helps With

- Chinese filenames rendered as escaped Git paths
- Chinese comments, Markdown, or source files showing as mojibake in PowerShell or cmd
- Git commit/log text and path output involving Chinese
- Safer diagnosis before converting or rewriting file encodings
- Careful handling of editor-generated local state files in text repositories

## How It Works

This skill is not a background program, and it does not automatically scan every file after installation.

It is a set of working rules for AI coding agents. When a task involves Windows, Chinese paths, Chinese text, PowerShell/cmd, Git output, or suspected mojibake, Codex can select and load the skill based on the `SKILL.md` description. Once loaded, the agent is nudged to check terminal encoding, file encoding, and Git path display before deciding what to do next.

Its job is not to automatically fix every mojibake symptom. Its job is to help the agent avoid three common mistakes: choosing the wrong shell, reading text with the wrong encoding, and treating display mojibake as file corruption. Persistent changes to shell profiles, global Git config, PATH, or file encodings should still require user approval.

## A Concrete Example

![Mojibake diagnosis before and after](assets/mojibake-diagnosis-example.svg)

This example shows that the same text file may look broken when read as UTF-8, but appear normal when read with its actual encoding. The skill reminds the agent to diagnose that difference before saying "the file is corrupted" or rewriting it.

## Installation for Codex

Copy the `windows-utf8-shell` folder into your Codex skills directory.

On Windows, the target path usually looks like this:

```text
C:\Users\<your-user>\.codex\skills\windows-utf8-shell\SKILL.md
```

On Unix-like systems, the equivalent path is usually:

```text
~/.codex/skills/windows-utf8-shell/SKILL.md
```

Restart Codex, or start a new task, so the skill list can refresh.

## Use With Other Agents

For tools that do not support Codex skills, copy the relevant rules from `AGENTS.md` into the instruction file your agent reads.

Examples:

- Codex: install `windows-utf8-shell/` as a skill, or place `AGENTS.md` in a project
- Claude Code: adapt `AGENTS.md` into the project's agent instructions
- Cursor: copy the rules into project rules or team instructions
- DeepSeek CLI or other agents: include the rule set in the project-level instruction file if supported

Different agents use different instruction filenames and loading rules, so treat `AGENTS.md` as the portable source version, and `windows-utf8-shell/SKILL.md` as the Codex package.

## Usage

You usually do not need to call the Codex skill explicitly. It is designed to be selected when a task involves Windows shell commands, Chinese paths or text, Git output, or suspected encoding problems.

You can also invoke it directly in a request, for example:

```text
Use $windows-utf8-shell to inspect why this Chinese .gitignore displays as mojibake.
```

For non-Codex agents, ask the agent to follow the Windows UTF-8 shell rules in `AGENTS.md`.

## Scope

This is not a universal encoding repair tool. It does not tell agents to automatically rewrite files or bulk-convert a repository. Its job is to improve diagnosis and command choices so the agent avoids treating every mojibake symptom as real file corruption.

## Repository Layout

```text
codex-windows-utf8-shell-skill/
|-- README.md              # Chinese README shown by GitHub by default
|-- README.en.md           # English README
|-- LICENSE
|-- AGENTS.md
|-- .gitignore
`-- windows-utf8-shell/
    |-- SKILL.md
    `-- agents/
        `-- openai.yaml
```

## License

MIT

