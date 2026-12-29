# Reading Chinese text on Windows with a coding agent

**English** · [简体中文](README.zh-CN.md)

A file looks fine in your editor, but your coding agent sees `???` in PowerShell. Is the file damaged, or did the terminal read it with the wrong encoding?

This skill asks the agent to check before it edits anything. It covers Chinese text in source files, Markdown, configuration files, and Git paths. You can install the [Codex skill](windows-chinese-text-agent-skill/SKILL.md) or use the [project instructions](AGENTS.md) with another coding assistant.

## Try it on a real GBK file

Open this repository with the skill installed, or use the included `AGENTS.md`. Try this prompt.

```text
Read examples/gbk-chinese-sample.txt and tell me the log level, whether
the cache is enabled, and the maximum number of connections.
Explain how you checked the encoding. Leave the file unchanged.
```

The [sample file](examples/gbk-chinese-sample.txt) is deliberately saved as GBK. A correct reading gives **INFO**, **cache enabled**, and **20 connections**. If a UTF-8 read fails or produces garbled text, the agent should try another decoding and check the Chinese labels before answering.

![A garbled UTF-8 reading of the sample alongside the correct GBK reading](assets/mojibake-diagnosis-example.svg)

## Install for Codex

Copy the inner [windows-chinese-text-agent-skill](windows-chinese-text-agent-skill/) folder, including its `agents` subdirectory, to one of the [Codex skill locations](https://developers.openai.com/codex/skills/).

| Scope | Where to find the installed file on Windows |
| --- | --- |
| Your account | `%USERPROFILE%\.agents\skills\windows-chinese-text-agent-skill\SKILL.md` |
| One project | `<project>\.agents\skills\windows-chinese-text-agent-skill\SKILL.md` |

On Unix-like systems, the user directory is `~/.agents/skills/`. Restart Codex if the skill doesn't appear. To call it by name, try this prompt.

```text
Use $windows-chinese-text-agent-skill to read this Chinese Markdown file on Windows.
```

## Use the rules with other tools

Merge the relevant parts of [AGENTS.md](AGENTS.md) into your existing project instructions. For example, put them in your project rules for Cursor or adapt them for Claude Code or DeepSeek CLI. Keep any rules your project already relies on.

```text
Follow the Windows Chinese text reading rules in AGENTS.md for this repository.
```

## What the agent checks

- **The shell.** Prefer PowerShell 7 when available. Set up UTF-8 input and output for the session before reading, piping, or comparing text.
- **The file.** If the output looks wrong, read the bytes again with an explicit encoding. Older Windows projects may have both GBK and UTF-8 files.
- **The path.** Git can display a Chinese filename as escaped bytes even when the file contents are fine.

The skill provides instructions. Installing it leaves files and system settings alone. It can't identify every encoding, so the agent should confirm the content and ask before converting files or changing shell profiles, global Git settings, or `PATH`.

## License

[MIT](LICENSE)
