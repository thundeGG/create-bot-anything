# create-bot-anything

一个 [Claude Code](https://claude.com/claude-code) **技能（skill）**：在本机**任意** bot
harness 中创建 Bot，并让同一个 Bot 的身份 / 技能 / 记忆在多个 harness 间保持一致。

> English: [README.md](README.md)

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

