---
name: windows-chinese-text-agent-skill
description: Use when working on Windows projects with Chinese filenames or content, especially when reading, summarizing, diffing, or modifying text through PowerShell, cmd, Git, Python, or shell-driven tools may produce mojibake or encoding-related output problems.
metadata:
  short-description: Read Windows Chinese text safely
---

# Windows Chinese Text Agent Skill

Use this skill when a task involves Windows shell commands, Chinese paths or text, Git output, or suspected mojibake such as unreadable Chinese comments. Also use it before relying on terminal output from files that may contain Chinese, even if the user did not explicitly report an encoding problem. The guidance is suitable for other AI coding agents, but this folder is packaged in Codex skill format.

## Core Behavior

When a task may involve Chinese text on Windows, do not wait until the user explicitly asks about mojibake. Before relying on terminal output as source content, make the shell and reader choice encoding-aware.

If command output appears garbled, do not summarize, transform, or rewrite files based on that garbled output. First distinguish among terminal display encoding, file encoding, Git path quoting, and actual file bytes. Do not rewrite or convert a file solely because terminal output appears garbled.

## Default Shell Choice

Prefer PowerShell 7 (`pwsh`) when available. Check common locations in this order when the active shell is unclear:

- `pwsh` on `PATH`
- `%LOCALAPPDATA%\Programs\PowerShell\7\pwsh.exe`
- `%ProgramFiles%\PowerShell\7\pwsh.exe`
- Codex bundled `pwsh` if the task is only inside Codex

Keep Windows PowerShell 5.1 (`powershell`) available for compatibility, but do not assume its legacy encoding behavior is appropriate for Chinese text.

## Session Encoding

When Chinese text will be inspected, diffed, generated, or piped and the current shell encoding is uncertain, make the session UTF-8 friendly before relying on the output:

```powershell
$utf8NoBom = New-Object System.Text.UTF8Encoding $false
[Console]::InputEncoding = $utf8NoBom
[Console]::OutputEncoding = $utf8NoBom
$OutputEncoding = $utf8NoBom
$env:PYTHONIOENCODING = 'utf-8'
$env:LESSCHARSET = 'utf-8'
```

For `cmd.exe`, prefer `chcp 65001` when working with UTF-8-capable tools, but do not assume it changes the encoding used internally by legacy programs.

## Reading and Writing Files

When reading files that may contain Chinese, prefer tools and flags that preserve UTF-8. In PowerShell, use explicit encodings where available, such as `Get-Content -Encoding UTF8` and `Set-Content -Encoding utf8NoBOM`.

If UTF-8 reading produces mojibake, try an alternate read path before drawing conclusions. Some older Windows files may be ANSI/GBK, while modern Markdown, source, and configuration files are often UTF-8.

Before modifying encodings or rewriting files, inspect the user-visible risk and preserve existing content. Do not silently normalize an existing ANSI/GBK file to UTF-8 unless the task or project convention requires it. Ask for permission before changing user-level shell profiles, global Git config, PATH, installed tools, or other persistent machine settings.

## Git Defaults

For Chinese filenames and commit/log text, prefer these global settings when the user approves persistent configuration:

```powershell
git config --global core.quotepath false
git config --global i18n.commitEncoding utf-8
git config --global i18n.logOutputEncoding utf-8
```

If Git still warns about inaccessible global ignore files or config paths, report the exact path and warning instead of treating it as a repository problem.

## Text Repository Hygiene

For Markdown, source, configuration, and other text repositories on Windows, assume UTF-8 only when the file content or project convention supports it. Some older files may be ANSI/GBK, so check before converting.

Be careful with editor-generated local state files, cache files, and workspace/session files. They may be machine-local, frequently rewritten, or unsuitable for broad repository changes.

After modifying Chinese text files, verify the resulting content and inspect the diff for unintended encoding-only changes or whole-file rewrites.
