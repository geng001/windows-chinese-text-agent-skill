# Windows 中文文本 Agent Skill

[English](README.md) · **简体中文**

这是一个给 AI 编码代理使用的 Windows 中文文本读取 skill / 规则集。它用于减少 agent 在通过 PowerShell、cmd、Git 或脚本读取中文文件时，因为终端编码、文件编码或 Git 路径显示不一致而误读内容的情况。

这个仓库包含一份可直接安装到 Codex 的 skill，也提供一份通用的 `AGENTS.md`，方便迁移到 Claude Code、Cursor、DeepSeek CLI 或其他支持项目指令的 AI 编码工具。

## 适合什么场景

当项目运行在 Windows 上，并且包含中文文件名、中文注释、中文 Markdown、中文配置说明或历史 GBK/ANSI 文件时，AI 编码代理可能会通过终端工具读到不可靠的输出。

常见表现包括：

- 中文内容在 PowerShell 或 cmd 中显示成 `���` 一类乱码
- Git 输出里的中文路径被转义成难读的字节序列
- 同一个文件在编辑器里正常，终端读取却异常
- UTF-8、ANSI/GBK、控制台代码页之间不匹配
- agent 基于异常输出继续总结、判断或修改文件

这个规则集的目的，是让 agent 在这些场景里先确认读取结果是否可信，再继续工作。

## 它做什么

它不是后台程序，也不是自动转码工具。安装后不会扫描文件，也不会自动修改你的系统配置或仓库内容。

它提供的是一组行为规则，让 agent 在 Windows 中文文本场景中更谨慎地处理读取链路：

- 优先考虑使用 PowerShell 7，而不是依赖旧版 Windows PowerShell 5.1 的默认编码行为
- 执行会读取、输出、diff 或管道传递中文文本的命令前，尽量让终端会话适合 UTF-8
- 读取结果出现乱码时，先换读取方式或显式指定编码，而不是直接相信异常输出
- 区分终端显示问题、文件编码问题和 Git 路径转义问题
- 需要修改 profile、Git 全局配置、PATH 或文件编码时，先征得用户确认

一句话：它不替你“修复所有乱码”，而是提醒 agent **不要把第一次读到的乱码当成真实内容**。

## 一个具体例子

![读取中文文件时的乱码前后对比](assets/mojibake-diagnosis-example.zh-CN.svg)

示例文件：[examples/gbk-chinese-sample.txt](examples/gbk-chinese-sample.txt)

这个文件故意保存为 GBK/ANSI 编码。直接按 UTF-8 读取时，中文会显示成乱码；换成合适的读取方式后，内容才是正常的。这个例子用于测试 agent 是否会在读取异常时停下来重新确认，而不是继续基于乱码内容回答。

可以请 agent 在不修改文件的前提下读出日志级别、缓存开关和最大连接数。正确结果为 `INFO`、开启、`20`。

## Codex 安装方式

将仓库内的 [windows-chinese-text-agent-skill](windows-chinese-text-agent-skill/) 文件夹连同 `agents` 子目录一起复制到 [Codex 技能目录](https://developers.openai.com/codex/skills/)。在 Windows 上，按安装范围检查以下入口文件。

| 范围 | 入口文件 |
| --- | --- |
| 当前用户 | `%USERPROFILE%\.agents\skills\windows-chinese-text-agent-skill\SKILL.md` |
| 单个项目 | `<项目根目录>\.agents\skills\windows-chinese-text-agent-skill\SKILL.md` |

在类 Unix 系统上，当前用户的技能目录是 `~/.agents/skills/`。如果技能列表没有刷新，请重启 Codex。

## 给其他 AI 编码代理使用

不是所有工具都支持 Codex 的 `SKILL.md` 格式，所以仓库里也提供了通用规则文件：

```text
AGENTS.md
```

你可以根据不同工具复制或改写其中的规则：

- Codex：安装 `windows-chinese-text-agent-skill/` 作为 skill，或者在项目中放置 `AGENTS.md`
- Claude Code：把 `AGENTS.md` 中的规则放进项目级 agent 指令
- Cursor：把规则放进项目 Rules 或团队规则
- DeepSeek CLI 或其他 agent：如果支持项目指令文件，就把这套规则放进去

简单说：`AGENTS.md` 是通用规则源文件，`windows-chinese-text-agent-skill/SKILL.md` 是 Codex 可安装包。

## 显式调用示例

Codex 通常可以根据任务内容自动选择这个 skill。也可以显式调用：

```text
Use $windows-chinese-text-agent-skill to read this Chinese Markdown file safely on Windows.
```

其他 agent 可以这样提示：

```text
请遵循 AGENTS.md 里的 Windows 中文文本读取规则处理这个仓库。
```

## 适用边界

这个项目不承诺自动识别所有编码，也不要求 agent 批量转换仓库文件。它关注的是读取与判断阶段的可靠性：先确认终端输出是否可信，再进行总结、修改或配置调整。

如果文件确实需要从 GBK/ANSI 转成 UTF-8，也应该在确认内容、风险和用户意图之后再做。

## 仓库结构

```text
windows-chinese-text-agent-skill/
|-- README.md              # 英文说明，GitHub 默认展示
|-- README.zh-CN.md        # 简体中文说明
|-- README.en.md           # 旧版英文链接入口
|-- LICENSE                # MIT 开源许可证
|-- AGENTS.md              # 通用 AI 编码代理规则
|-- .gitattributes         # 标记故意保留的 GBK 测试文件
|-- .gitignore
|-- assets/
|   |-- mojibake-diagnosis-example.svg
|   `-- mojibake-diagnosis-example.zh-CN.svg
|-- examples/
|   `-- gbk-chinese-sample.txt
`-- windows-chinese-text-agent-skill/
    |-- SKILL.md            # Codex skill 主文件
    `-- agents/
        `-- openai.yaml     # Codex 界面展示信息
```

## 许可证

MIT
