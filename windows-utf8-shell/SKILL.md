---
name: windows-utf8-shell
description: Use when working on Windows projects with Chinese filenames or content, especially when PowerShell, cmd, Git, Python, or text files may show mojibake or encoding-related output problems.
metadata:
  short-description: Keep Windows shell work UTF-8 friendly
---

# Windows UTF-8 Shell

Use this skill when a task involves Windows shell commands, Chinese paths or text, Git output, or suspected mojibake such as unreadable Chinese comments. The guidance is also suitable for other AI coding agents, but this folder is packaged in Codex skill format.

## Default Shell Choice

Prefer PowerShell 7 (`pwsh`) when available. Check common locations in this order when the active shell is unclear:

- `pwsh` on `PATH`
- `%LOCALAPPDATA%\Programs\PowerShell\7\pwsh.exe`
- `%ProgramFiles%\PowerShell\7\pwsh.exe`
- Codex bundled `pwsh` if the task is only inside Codex

Keep Windows PowerShell 5.1 (`powershell`) available for compatibility, but do not assume its legacy encoding behavior is appropriate for Chinese text.

## Session Encoding

Before commands that read, print, diff, generate, or pipe Chinese text, make the session UTF-8 friendly:

```powershell
$utf8NoBom = New-Object System.Text.UTF8Encoding $false
[Console]::InputEncoding = $utf8NoBom
[Console]::OutputEncoding = $utf8NoBom
$OutputEncoding = $utf8NoBom
$env:PYTHONIOENCODING = 'utf-8'
$env:LESSCHARSET = 'utf-8'
```

For `cmd.exe`, use `chcp 65001` before inspecting Chinese output.

## Reading and Writing Files

When reading files that may contain Chinese, prefer tools and flags that preserve UTF-8. In PowerShell, use explicit encodings where available, such as `Get-Content -Encoding UTF8` and `Set-Content -Encoding utf8NoBOM`.

Do not conclude a file is corrupt solely because terminal output is mojibake. First distinguish among terminal display encoding, file encoding, Git path quoting, and actual file bytes.

Before modifying encodings or rewriting files, inspect the user-visible risk and preserve existing content. Ask for permission before changing user-level shell profiles, global Git config, PATH, installed tools, or other persistent machine settings.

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

