# Windows Chinese Text Reading Rules for AI Coding Agents

[中文说明](README.md)

Rules that help AI coding agents verify Windows Chinese text reads before summarizing, judging, or editing. It does not automatically fix mojibake; it nudges agents to check shell encoding, file encoding, and Git path display before trusting terminal output.

The repository includes a Codex-ready skill package, but the guidance itself is intentionally agent-neutral. You can adapt the same rules for Codex, Claude Code, DeepSeek CLI, Cursor, or other coding agents that read project instructions.

## Why This Exists

Users usually do not start by asking "why is this mojibake?" More often, they ask for ordinary file work:

```text
Tell me what this file says.
Summarize this Markdown file.
Check whether this config file has problems.
```

But AI coding agents often read files through PowerShell, cmd, Git, or scripts. On Windows, if the shell encoding, file encoding, or Git path display does not match the content, the agent may see mojibake before it ever answers the user. If it keeps summarizing, judging, or editing based on that broken output, it can misunderstand the file or damage content that was valid all along.

Common causes include:

- Legacy console code pages that are not UTF-8
- Windows PowerShell 5.1 encoding behavior
- Git escaping non-ASCII paths by default
- Proxy, terminal, and shell environments behaving differently
- Files that are actually ANSI/GBK rather than UTF-8

## What This Skill Does

This is not a background program. It does not automatically scan files after installation, and it is not an automatic transcoding tool.

It is a set of operating rules for AI coding agents. When a task happens on Windows and involves Chinese filenames, Chinese content, PowerShell/cmd, Git output, or suspected mojibake, the agent should read and judge text more carefully instead of trusting the first terminal output.

In Codex, the flow is roughly:

1. The task contains signals such as Windows, Chinese paths, Chinese text, Git output, PowerShell/cmd, or mojibake.
2. Codex selects this skill based on the `SKILL.md` description.
3. Once loaded, Codex follows the rules: prefer PowerShell 7, make sessions UTF-8 friendly, read Chinese text with encoding in mind, and re-check the source when output looks garbled.

The skill changes the agent's working habits:

- Before reading Chinese files, try to make the terminal environment UTF-8 friendly.
- If output is garbled, do not summarize or edit based on that garbled text.
- First distinguish terminal display issues, file encoding issues, and Git path quoting issues.
- Convert file encodings only when there is clear evidence that conversion is needed.
- Ask before changing shell profiles, global Git config, PATH, or file encodings.

## A Concrete Example

![Mojibake when reading a Chinese file](assets/mojibake-diagnosis-example.svg)

This is closer to the real use case: the user only asks the agent to read a Chinese config file. They did not ask "why is this mojibake?" If the first read is garbled, the agent should not answer from that garbled output or immediately rewrite the file. It should re-read with a better shell or encoding choice and confirm what the file actually says.

The repository also includes a real test file: [examples/gbk-chinese-sample.txt](examples/gbk-chinese-sample.txt). It is intentionally saved as GBK/ANSI Chinese text so you can see whether an agent trusts garbled output or re-reads it correctly.

## What It Helps With

- Chinese filenames rendered as escaped Git paths
- Chinese comments, Markdown, or source files showing as mojibake in PowerShell or cmd
- Agents mis-summarizing, misjudging, or mis-editing after reading garbled output
- Git commit/log text and path output involving Chinese
- Safer diagnosis before converting or rewriting file encodings
- Careful handling of editor-generated local state files in text repositories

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
Use $windows-utf8-shell to read this Chinese Markdown file safely on Windows.
```

For non-Codex agents, ask the agent to follow the Windows UTF-8 shell rules in `AGENTS.md`.

## Scope

This is not a universal encoding repair tool. It does not tell agents to automatically rewrite files or bulk-convert a repository. Its job is to help agents read and judge Windows Chinese text more reliably, avoid treating garbled output as source truth, and avoid changing persistent user settings without approval.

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

