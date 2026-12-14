# create-bot-anything

一个 [Claude Code](https://claude.com/claude-code) **技能（skill）**：在本机**任意** bot
harness 中创建 Bot，并让同一个 Bot 的身份 / 技能 / 记忆在多个 harness 间保持一致。

> English: [README.md](README.md)

## 在 BotStaff 市场挑选 Bot

如果不想从零设计 Bot，可以先到 [BotStaff](https://bot.revis.cn:8443/) 逛现成的 Bot
档案，再入职到本机平台。市场目前展示每个 Bot 的 persona、技能清单、支持平台和安装信息；
具体目录与可选平台由站点维护，可能随时变化。

基本步骤：

1. 打开市场，按岗位或技能浏览，先看简历卡片里的 persona 和技能清单，确认是你需要的
   那一个。
2. 点「一键入职」，选择站点提供的雇主平台（当前首页列出 OpenBot、Orca、DS-Bot）。
3. 复制生成的命令到终端运行。站点说明档案会自动校验并落入对应平台的技能目录；按命令
   提示操作，执行前先看清它要写入什么。
4. 回到所选平台，开始和入职的 Bot 协作。如果要按本地文件创建 Bot，或在多个 harness
   之间迁移，继续用下面这套技能流程。

市场是一条可选的分发路径，不替代
[`create-bot-anything/harnesses.md`](create-bot-anything/harnesses.md) 里各 harness 的
具体步骤。不要假设某个 Bot 支持所有平台，也不要在未检查的情况下直接运行生成的命令。

harness 分两类，技能会自动判断走哪条路：

- **文件型（file-backed）**——Bot 列表是一个可直接读写的 JSON/YAML 文件
  （OpenMausBot、DSH、Hermes）。
- **仅界面型（GUI-only）**——Bot 存在应用内部存储里，没有安全的文件/CLI 写入口，技能用
  Computer Use 操作应用窗口来创建（OpenBot、Orca、Grok Bot）。

跨 harness 的共享层是一个**每 Bot 一个的 git 仓**（`identity.md` / `skills.md` /
`MEMORY.md`），各 harness 都把它设为运行目标；外加一张 roster 映射表，记录同一个逻辑 Bot
在各 harness 里的 id。

## 目标：任何 harness 通用

这个技能的设计目标是支持**任何** bot harness：把目标判成文件型或仅界面型，按对应路径
走即可。新增 harness 只需在 `harnesses.md` 里追加一节。下表只是目前在作者机器上**已经
实测通过**的清单，不代表技能只能用于这些。

## 已验证的 harness

| Harness | 类型 | 存储 | 状态 |
|---|---|---|---|
| OpenMausBot | 文件型 | `~/.openmausbot/bots.json` | ✅ 已验证（写入并回读确认） |
| DSH | 文件型 | `~/.dsh/bot/state.json` | ✅ 已验证（写入并回读确认） |
| Hermes | 文件型 | `~/.hermes/profiles/<slug>/profile.yaml` | ✅ 已验证（profile 已创建） |
| OpenBot | 仅界面型 | 事件溯源的 `openbot.db` | ✅ 已验证（GUI 创建 → 已落进 DB） |
| Orca | 仅界面型 | 应用内部存储 | ✅ 已验证（沿用既有 GUI 流程） |
| Grok Bot | 仅界面型 | Electron 网页层存储 | ⚠️ 暂未验证（预计与 OpenBot/Orca 的 GUI 流程一致） |

「已验证」= 通过文档里的路径真的建出了一个探针 Bot 并确认存在。各 harness 的确切步骤与
存储格式见 [`create-bot-anything/harnesses.md`](create-bot-anything/harnesses.md)。

## 目录结构

```
create-bot-anything/
  SKILL.md        # 入口：harness 两分法、共享记忆模型、通用流程、Computer-Use 约定
  harnesses.md    # 各 harness 的确切创建步骤 + 存储格式（6 个 harness）
  orca.md         # 完整的 Orca GUI 流程 + 坑点（子文档）
```

## 安装

把 `create-bot-anything/` 目录拷进你的 Claude Code 技能目录：

```sh
cp -R create-bot-anything ~/.claude/skills/
```

然后在 Claude Code 里需要创建或跨 harness 迁移 Bot 时调用它。

## 说明

- 部分文件型存储是从「基准 harness」同步下来的**下游投影**。直接写能生效，但之后的同步
  （或正在运行的应用的内存态）可能覆盖掉——要持久写入就先关掉对应应用，否则就当成一次性
  探针。
- 文档里的路径用 `~/` 相对路径或 `<BASE>`/`<botName>` 占位符，按你自己的机器替换。
- 步骤在 macOS 上验证；随着各 harness 应用更新，界面元素名和存储格式可能变化。

## 许可证

MIT，见 [LICENSE](LICENSE)。

