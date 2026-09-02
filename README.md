# 面向 AI 编码代理的 Windows UTF-8 Shell 规则

[English README](README.en.md)

这是一个小而实用的规则集，适合在 Windows 上处理中文路径、中文文本、Git 输出、PowerShell、cmd 和 UTF-8 编码问题时使用。

这个仓库包含一份可直接安装到 Codex 的 skill，但规则本身尽量保持通用。你可以把同一套规则改写给 Codex、Claude Code、DeepSeek CLI、Cursor 或其他能读取项目指令的 AI 编码代理使用。

## 为什么需要它

在 Windows 上，中文内容有时看起来像“文件坏了”，其实并不一定。常见原因包括：

- 旧版控制台代码页不是 UTF-8
- Windows PowerShell 5.1 的编码行为比较旧
- Git 默认会把非 ASCII 路径转义显示
- 代理、终端、shell 之间的网络或环境变量不一致
- 文件本身确实是 ANSI/GBK，而不是 UTF-8

这套规则的目标不是自动修复一切乱码，而是让 AI 编码代理在关键时刻先停一下：优先使用 PowerShell 7，让终端会话更适合 UTF-8，先判断乱码来源，再决定是否需要修改文件或配置。

## 能解决哪些问题

- Git 中文文件名显示成转义路径
- PowerShell 或 cmd 里中文注释、Markdown、源码文件显示乱码
- Git commit/log 文本和路径输出涉及中文
- 在转换文件编码前，先做更安全的诊断
- 谨慎处理文本仓库中由编辑器自动生成的本地状态文件

## 它具体怎么工作

这个 skill 不是一个后台程序，也不会在安装后自动扫描你的所有文件。

它更像是一组给 AI 编码代理看的工作规则：当任务涉及 Windows、中文路径、中文内容、PowerShell/cmd、Git 输出或疑似乱码时，Codex 会根据 `SKILL.md` 的描述选择加载它。加载后，agent 会更倾向于先检查终端编码、文件编码和 Git 路径显示方式，再决定下一步。

所以它的作用不是“发现乱码后自动修复”，而是让 agent 在处理中文文件时少犯三类错误：用错 shell、用错读取编码、把显示乱码误判成文件损坏。真正要修改 profile、Git 全局配置、PATH 或文件编码时，仍然应该先征得用户确认。

## 一个具体例子

![乱码诊断前后对比](assets/mojibake-diagnosis-example.zh-CN.svg)

这个例子展示的是：同一个文本文件，如果直接按 UTF-8 读取，可能会看到一堆乱码；但换一种编码读取后，中文内容可能是正常的。这个 skill 会提醒 agent 先做这种判断，而不是一上来就说“文件坏了，我帮你重写”。

## Codex 安装方式

把 `windows-utf8-shell` 文件夹复制到你的 Codex skills 目录。

Windows 上通常是：

```text
C:\Users\<你的用户名>\.codex\skills\windows-utf8-shell\SKILL.md
```

类 Unix 系统上通常是：

```text
~/.codex/skills/windows-utf8-shell/SKILL.md
```

复制后重启 Codex，或者开启一个新的任务，让 skill 列表刷新。

## 给其他 AI 编码代理使用

不是所有工具都认识 Codex 的 `SKILL.md` 结构，所以这个项目也提供了通用版：

```text
AGENTS.md
```

你可以根据不同工具复制或改写其中的规则：

- Codex：安装 `windows-utf8-shell/` 作为 skill，或者在项目中放置 `AGENTS.md`
- Claude Code：把 `AGENTS.md` 中的规则放进项目级 agent 指令
- Cursor：把规则放进项目 Rules 或团队规则
- DeepSeek CLI 或其他 agent：如果支持项目指令文件，就把这套规则放进去

简单说：`AGENTS.md` 是通用规则源文件，`windows-utf8-shell/SKILL.md` 是 Codex 可安装包。

## 使用方式

在 Codex 中通常不需要手动调用。只要任务涉及 Windows shell、中文路径、中文文本、Git 输出或疑似乱码问题，Codex 就可以自动选择这个 skill。

也可以显式调用，例如：

```text
Use $windows-utf8-shell to inspect why this Chinese .gitignore displays as mojibake.
```

如果是其他 agent，可以直接告诉它：

```text
请遵循 AGENTS.md 里的 Windows UTF-8 shell 规则处理这个仓库。
```

## 适用边界

这不是“万能乱码修复工具”。它不会要求 agent 自动批量改编码、重写文件或修改系统配置。

它真正做的是：让 agent 更稳地判断问题来源，避免把所有乱码都误判为文件损坏，也避免在没有确认风险前擅自修改用户机器上的持久配置。

## 仓库结构

```text
codex-windows-utf8-shell-skill/
|-- README.md              # 中文说明，GitHub 默认展示
|-- README.en.md           # 英文说明
|-- LICENSE                # MIT 开源许可证
|-- AGENTS.md              # 通用 AI 编码代理规则
|-- .gitignore
`-- windows-utf8-shell/
    |-- SKILL.md            # Codex skill 主文件
    `-- agents/
        `-- openai.yaml     # Codex 界面展示信息
```

## 许可证

MIT

