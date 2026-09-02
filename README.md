# 面向 AI 编码代理的 Windows 中文文本读取规则

[English README](README.en.md)

这是一个给 AI 编码代理看的 Windows 中文文本读取规则集。它不负责自动修复乱码，而是提醒 agent 在通过 PowerShell、cmd、Git 或脚本读取中文文件时，不要盲信第一次终端输出；如果输出异常，应先检查 shell 编码、文件编码和 Git 路径显示，再继续总结、判断或修改。

这个仓库包含一份可直接安装到 Codex 的 skill，但规则本身尽量保持通用。你可以把同一套规则改写给 Codex、Claude Code、DeepSeek CLI、Cursor 或其他能读取项目指令的 AI 编码代理使用。

## 为什么需要它

很多时候，用户并不会问“为什么乱码”。更常见的请求是：

```text
帮我看看这个文件写了什么。
帮我总结一下这个 Markdown。
帮我检查这个配置文件有没有问题。
```

但 AI 编码代理通常会通过 PowerShell、cmd、Git 或脚本来读取文件。在 Windows 上，如果 shell 编码、文件编码或 Git 路径显示方式不匹配，代理看到的内容可能已经是乱码。它如果继续基于乱码内容做总结、判断或修改，就容易误读文件，甚至把原本正常的文件改坏。

常见原因包括：

- 旧版控制台代码页不是 UTF-8
- Windows PowerShell 5.1 的编码行为比较旧
- Git 默认会把非 ASCII 路径转义显示
- 代理、终端、shell 之间的网络或环境变量不一致
- 文件本身确实是 ANSI/GBK，而不是 UTF-8

## 这个 skill 到底做什么

它不是一个后台程序，也不会在安装后自动扫描你的文件。它也不是“自动转码工具”。

它更像是一份给 AI 编码代理看的操作说明：当任务发生在 Windows 上，并且涉及中文文件名、中文内容、PowerShell/cmd、Git 输出或疑似乱码时，代理应该先用更稳的方式读取和判断文本，而不是直接相信第一次终端输出。

在 Codex 里，触发方式大概是：

1. 你的任务里出现 Windows、中文路径、中文内容、Git 输出、PowerShell/cmd 或乱码等信号。
2. Codex 根据 `SKILL.md` 的描述选择加载这个 skill。
3. 加载后，Codex 会按里面的规则行动：优先考虑 PowerShell 7，设置 UTF-8 友好的会话，读取中文文件时注意编码，看到乱码时先重新判断来源。

所以它真正改变的是 agent 的工作习惯：

- 读取中文文件前，尽量先让终端环境适合 UTF-8。
- 如果输出乱码，不要继续拿乱码内容做总结或修改依据。
- 先判断是终端显示问题、文件编码问题，还是 Git 路径转义问题。
- 只有确认需要修改时，才考虑转换文件编码。
- 修改 profile、Git 全局配置、PATH 或文件编码前，先征得用户确认。

## 一个具体例子

![读取中文文件时的乱码前后对比](assets/mojibake-diagnosis-example.zh-CN.svg)

这个例子更接近真实使用场景：用户只是让 agent 读取一个中文配置文件，并没有主动问“为什么乱码”。如果第一次读取结果是乱码，agent 不应该直接基于乱码内容回答，也不应该立刻重写文件；它应该先换一种读取方式或调整终端编码，确认内容到底是什么。

仓库里也提供了一个真实测试文件：[examples/gbk-chinese-sample.txt](examples/gbk-chinese-sample.txt)。它是故意保存为 GBK/ANSI 编码的中文文件，用来观察 agent 在读取中文文件时是否会误信乱码输出。

## 能解决哪些问题

- Git 中文文件名显示成转义路径
- PowerShell 或 cmd 里中文注释、Markdown、源码文件显示乱码
- 读取中文文件后，agent 基于乱码内容误总结、误判断、误修改
- Git commit/log 文本和路径输出涉及中文
- 在转换文件编码前，先做更安全的诊断
- 谨慎处理文本仓库中由编辑器自动生成的本地状态文件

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
Use $windows-utf8-shell to read this Chinese Markdown file safely on Windows.
```

如果是其他 agent，可以直接告诉它：

```text
请遵循 AGENTS.md 里的 Windows UTF-8 shell 规则处理这个仓库。
```

## 适用边界

这不是“万能乱码修复工具”。它不会要求 agent 自动批量改编码、重写文件或修改系统配置。

它真正做的是：让 agent 更稳地读取和判断 Windows 中文文本，避免把乱码输出当成真实内容，也避免在没有确认风险前擅自修改用户机器上的持久配置。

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

