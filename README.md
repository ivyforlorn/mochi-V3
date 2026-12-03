<div align="center">
  <img src="web/pets/kitten-wake.png" width="140" alt="Mochi Island">
  <h1>Mochi Island</h1>

  <b>A desktop kitten that watches your coding agents.</b><br>
  一只趴在桌面上、替你看守 coding agent 的小猫。

  <br><br>
  <sub>macOS 26+ · Windows 11 22H2+ · Swift 6.2 · .NET 8</sub>
</div>

---

Mochi shows what each agent conversation is doing, opens a card when one needs a decision, explains the request in plain words, and keeps your answer on your machine. The macOS app is native Swift; the Windows app is WinUI 3. Neither ships a local web server, and nothing is sent to a cloud.

Mochi 显示每个 agent 会话正在做什么；需要你决定时弹出一张卡片，用一句人话说明它在请求什么，并把选择留在这台电脑上。macOS 版是原生 Swift，Windows 版是 WinUI 3；两端都没有本地网页服务，也不上传云端。

> **Status / 状态：早期测试版。**
> macOS 用 [`v1.0-build4`](https://github.com/AlbertQiu-design/mochi-V3/releases/tag/v1.0-build4)；
> Windows 用本仓库的 [`v2.0-windows`](https://github.com/ivyforlorn/mochi-V3/releases/tag/v2.0-windows)。
> 安装前请先读[已知限制](#known-limitations--已知限制)。

## Install / 安装

### macOS 26+

Requires macOS 26 on Apple silicon or Intel.
需要 macOS 26，Apple 芯片或 Intel 均可。

1. Download `MochiIsland-1.0-b4.zip` from the
   [`v1.0-build4` release](https://github.com/AlbertQiu-design/mochi-V3/releases/tag/v1.0-build4)
   and unzip it.
2. Double-click **Mochi Island**.
3. If macOS says the app cannot be opened, click **Done**, not **Move to Trash**.
   Then open it again from Finder and confirm. The build is ad-hoc signed, not
   notarized yet.
4. When the kitten appears, open Settings → **Agents** and click **Connect** for
   Cursor, Codex, or Grok Bot.

Connect writes the hook configuration for you. Nothing is hand-edited, and
connecting only affects this Mac.

1. 从 [`v1.0-build4` Release](https://github.com/AlbertQiu-design/mochi-V3/releases/tag/v1.0-build4)
   下载 `MochiIsland-1.0-b4.zip` 并解压。
2. 双击 **Mochi Island**。
3. 系统提示「无法打开」时点 **完成**，不要点「移到废纸篓」；再从访达重新打开
   并确认。这一版是 ad-hoc 签名，尚未公证。
4. 小猫出现后，打开设置 → **Agents**，给 Cursor、Codex 或 Grok Bot 点
   **Connect**。

Connect 会自动写好 hook 配置，不需要手改文件；连接只影响这台 Mac。

### Windows 11 22H2+

Requires Windows 11 22H2 (build 22621) or later, x64. The zip is
self-contained — no separate runtime install.
需要 Windows 11 22H2（22621）或更新，x64。压缩包自带运行库，不用另外安装。

1. Download `MochiIsland-Windows-2.0.zip` from the
   [`v2.0-windows` release](https://github.com/ivyforlorn/mochi-V3/releases/tag/v2.0-windows)
   and unzip it into its own folder. Do not pull only the exe out of the folder.
2. Double-click `MochiIsland.exe`.
3. If Windows says it cannot verify the publisher, click **More info**, then
   **Run anyway**.
4. When the kitten appears, click the gear → **Agents** and click **Connect**
   once for each of Claude Code, Cursor, Codex, and Grok Bot.

`MochiHookCLI.exe` must stay in the same folder as `MochiIsland.exe`.
Connections are written only on this PC.

1. 从 [`v2.0-windows` Release](https://github.com/ivyforlorn/mochi-V3/releases/tag/v2.0-windows)
   下载 `MochiIsland-Windows-2.0.zip`，解压到一个单独的文件夹。不要只把 exe 拖出来。
2. 双击 `MochiIsland.exe`。
3. 如果系统提示无法验证发布者，点「更多信息」，再点「仍要运行」。
4. 小猫出现后，点齿轮打开设置，在 Agents 里给 Claude Code / Cursor / Codex /
   Grok Bot 各点一次 Connect。

`MochiHookCLI.exe` 必须和 `MochiIsland.exe` 留在同一个文件夹。连接只写在这一台电脑上。

## What works today / 目前可用

| Area | macOS (`v1.0-build4`) | Windows (`v2.0-windows`) |
|-|-|-|
| Desktop kitten | Frameless, draggable, remembers its position; four-direction drag frames | Transparent, click-through, always on top; 28-frame drag loop; pet scale 0.5–2 |
| Capsule | Click to expand a Liquid Glass capsule with the kitten, one icon per conversation, plus, and settings | Same capsule shape; agent icons, plus, and gear scale with the pet |
| Task cards | Agent name, status, relative time, `Q：` and `A：` two lines each, expand, choice buttons | Same `Q：`/`A：` card with running, done, waiting, and failed states |
| Status | Seven states: idle, working, done, interrupted, needs-check, needs-input, needs-permission; success ring | Ring effects: blue running dots, green done ring with a check, red waiting cross |
| Agent connections | Cursor, Codex, and Grok Bot connect from Settings; Claude, Gemini, Copilot, and OpenCode use the legacy installers | Claude Code, Cursor, Codex, and Grok Bot connect from Settings |
| Permission copy | Short labels such as "Shell needs Allow", "MCP needs Allow", "Needs Allow or Deny" | Same short labels |
| Sound | Click sounds plus submit, done, and stuck cues; a muted Mac stays quiet | Same cue set |
| Feeding | One feed per finished task; hunger, energy, and happiness decay; the pet sleeps and wakes | Same pet rules |

| 模块 | macOS（`v1.0-build4`） | Windows（`v2.0-windows`） |
|-|-|-|
| 桌面小猫 | 无框、可拖动、记住位置；拖动时播放四方向帧 | 透明、点击穿透、始终置顶；28 帧拖拽循环；尺寸 0.5–2 |
| 胶囊 | 点击展开液态玻璃胶囊，含小猫、每个会话一个图标、加号、设置 | 同样的胶囊形态；图标、加号、齿轮随宠物尺寸缩放 |
| 任务卡片 | agent 名、状态、相对时间、`Q：` 与 `A：` 各两行、展开、选择按钮 | 同样的 `Q：`/`A：` 卡片，含运行 / 完成 / 等待 / 失败状态 |
| 状态形象 | 七态：idle、working、done、interrupted、needs-check、needs-input、needs-permission；成功环 | 状态环：运行蓝点、完成绿环加勾、等待红叉 |
| Agent 连接 | Cursor、Codex、Grok Bot 在设置页一键连接；Claude、Gemini、Copilot、OpenCode 走旧安装器 | Claude Code、Cursor、Codex、Grok Bot 在设置页一键连接 |
| 授权文案 | 短标签："Shell needs Allow"、"MCP needs Allow"、"Needs Allow or Deny" | 同样的短标签 |
| 声音 | 点击音，以及提交 / 完成 / 卡住三组提示音；系统静音时不出声 | 同一组提示音；系统静音时不出声 |
| 喂食 | 每个完成任务喂一次；饥饿、精力、心情衰减；会睡会醒 | 同一套宠物规则 |

## Known limitations / 已知限制

- **Allow / Deny does not unblock the agent.** Your choice is written to
  `~/.cursor/mochi-island-reply.json` and shown on the card, but nothing reads it
  back yet. For Cursor and Codex, shell and MCP permission hooks return allow
  immediately, so the card does not hold the agent. Treat Mochi as a reader and
  a place to record your decision, not as an approval gate.
- **Two platforms only.** macOS 26+ and Windows 11 22H2+ x64. There is no Linux,
  phone, or standalone web build; the page in `web/` is a bridge for the native
  app, not a demo.
- **The pet only knows about this machine.** There is no phone notification and
  no cross-device sync yet; if you walk away from the computer, Mochi cannot
  reach you.
- **macOS build 4 does not include the new pet artwork.** The newer state images
  and drag frames are in the `feat/pet-status-artwork` branch; build 4 still
  shows the older kitten. The Windows 2.0 release includes the new art.
- **The look picker is a placeholder.** Looks A–F are one drawing with a color
  tint and a letter badge, not six different pets.
- **Growth is not implemented.** There are no tiers, seniority, journal, or
  achievements yet; only the feeding stats and hover lines exist.
- **Neither build is code-signed.** macOS is ad-hoc signed and not notarized;
  Windows will show a SmartScreen warning. There is no notarized DMG.

- **Allow / Deny 不会放行 agent。** 你的选择会写入
  `~/.cursor/mochi-island-reply.json` 并显示在卡片上，但目前没有任何代码把它
  读回给 agent。Cursor 与 Codex 的 shell 和 MCP 权限 hook 会立即返回 allow，
  卡片不会拦住 agent。现阶段 Mochi 是「读状态 + 记录决定」，不是审批闸门。
- **只有两个平台。** macOS 26+ 与 Windows 11 22H2+ x64；没有 Linux、手机或独立
  网页版，`web/` 是原生应用的桥接页，不能单独演示。
- **宠物只知道这台电脑上的事。** 目前没有手机通知和跨设备同步；人离开电脑后，
  Mochi 还叫不到你。
- **macOS build 4 不含新形象。** 新的状态图与拖拽帧在
  `feat/pet-status-artwork` 分支；build 4 里仍是旧小猫。Windows 2.0 已包含新素材。
- **外观选择是占位方案。** A–F 是同一张图换色加字母角标，不是六个不同形象。
- **养成未实现。** 没有档位、资历、日记、成就；只有喂食数值和悬浮文案。
- **两端都未正式签名。** macOS 是 ad-hoc 签名、未公证；Windows 会弹
  SmartScreen 提示。没有公证过的 DMG。

## Repository layout / 仓库结构

`main` carries the macOS app and the Windows 1.0 sources. The Windows 2.0 work
(Claude Code connector, status effects, drag poses, bilingual Settings) lives on
`feat/windows-v2` and ships as the `v2.0-windows` release.

`main` 上是 macOS 应用和 Windows 1.0 的源码。Windows 2.0 的工作（Claude Code
连接器、状态动效、拖拽帧、中英文设置）在 `feat/windows-v2` 分支，对应
`v2.0-windows` Release。

```
Sources/MochiCore        macOS rules: pet, save files, hook install, event interpretation
Sources/MochiIsland      macOS shell: kitten, glass capsule, settings, sound
Sources/MochiHookCLI     the program agent hooks run on macOS
Tests/MochiCoreChecks    the macOS check suite
web/                     WebView bridge page, agent icons, pet and status art
island/                  Info.plist and the built .app
Scripts/                 build, notarize, diagnostics, mock task injection
windows/Mochi.Core       Windows rules: pet, saves, hooks, events, Grok Bot sessions
windows/MochiIsland      WinUI 3 shell: kitten, capsule, bubble, settings
windows/Mochi.HookCLI    the program agent hooks run on Windows
windows/Mochi.Core.Tests Windows rule, hook, installer, and prompt tests
docs/                    product summary and architecture notes
```

## Build from source / 从源码构建

### macOS

You need macOS 26, Xcode command line tools, and Swift 6.2 or later.
需要 macOS 26、Xcode 命令行工具、Swift 6.2 及以上。

```sh
Scripts/build-app.sh
open island/MochiIsland.app
```

`island/build.sh` is a wrapper for the same script. The build copies `web/` into
the app bundle, so edit assets in `web/`, never inside
`island/MochiIsland.app/Contents/Resources/`.

### Windows

You need Windows 11 22H2+ and the .NET 8 SDK.
需要 Windows 11 22H2+ 和 .NET 8 SDK。

```powershell
dotnet test windows/Mochi.sln -c Release

dotnet publish windows/MochiIsland/MochiIsland.csproj -c Release -r win-x64 `
  -p:Platform=x64 --self-contained true -p:WindowsPackageType=None `
  -p:WindowsAppSDKSelfContained=true -o artifacts/MochiIsland

dotnet publish windows/Mochi.HookCLI/Mochi.HookCLI.csproj -c Release -r win-x64 `
  --self-contained true -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true -o artifacts/hook

Copy-Item artifacts/hook/MochiHookCLI.exe artifacts/MochiIsland/ -Force
```

`.github/workflows/windows-package.yml` runs the same steps on `windows-latest`
and attaches the zip to a release.

## Checks / 自检

```sh
swift run -c debug MochiCoreChecks
```

The macOS suite is a small custom harness, not XCTest: 46 named checks and about
900 assertions covering pet rules, hook installation and retargeting, task
parsing, privacy scrubbing, reply writing, icon rules, launch fallbacks,
geometry, and sound cues. CI also rejects localhost servers, `fetch(`,
`python3`, `osascript`, and `killall` in the source.

```powershell
dotnet test windows/Mochi.sln -c Release
```

The Windows suite covers the same rule surface: pet rules, hook CLI and hook
rules, installer behaviour, and prompt rules.

macOS 的自检是小型自研 harness，不是 XCTest：46 个命名检查、约 900 条断言。
Windows 用 `dotnet test` 跑对应规则测试。两端 CI 都会在各自平台上构建并跑完这些检查。

## Connect agents / 连接 agent

All connections are configured in Settings → Agents with one click. Each product
is an `AgentConnector` that owns its hook file, its permission contract, and
connect / disconnect / retarget.

所有连接都在设置 → Agents 里一键配置。每个产品是一个 `AgentConnector`，自己管理
hook 文件、权限契约和 connect / disconnect / retarget。

| Agent | Hook / config file |
|-|-|
| Cursor | `~/.cursor/hooks.json` |
| Codex | `~/.codex/hooks.json` (also enables `features.hooks` and stores the trust hash) |
| Grok Bot | `~/.grok/hooks/mochi-island.json` |
| Claude Code | `~/.claude/settings.json` |
| Gemini | `~/.gemini/settings.json` |
| Copilot | `~/.copilot/hooks/mochi-island.json` |
| OpenCode | `~/.config/opencode/plugins/mochi-island.js` |

On macOS the legacy installers also cover Gemini, Copilot, and OpenCode. On Windows the 2.0 build ships one-click connectors for Claude Code, Cursor, Codex, and Grok Bot.

Every agent writes into the same local task file,
`~/.cursor/mochi-island-tasks.json`. On launch the app retargets installed hooks
to the current copy of the app.

所有 agent 都写进同一个本机任务文件 `~/.cursor/mochi-island-tasks.json`。
每次启动时，应用会把已安装的 hook 重新指向当前这份 app。

## Privacy / 隐私

- Everything runs locally. Task state never leaves this machine.
- Prompt text and command bodies are not stored. The card keeps a clipped
  question blurb and a clipped answer blurb.
- The optional local-file notice is off by default and records names and times,
  not chat text.
- Nothing drives Cursor through Accessibility or AppleScript.

- 全部本地运行，任务状态不出这台电脑。
- 不存提示词和命令正文；卡片只保留截断的问题摘要与回答摘要。
- 可选的本机文件扫描默认关闭，只记文件名和时间，不记聊天正文。
- 不通过辅助功能或 AppleScript 驱动 Cursor。

## Docs / 文档

- [`docs/PRODUCT-SUMMARY.md`](docs/PRODUCT-SUMMARY.md) — what the product does, screen by screen / 逐屏说明
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — the hook → task file → app pipeline / hook 到任务文件再到 app 的链路
- [`AGENTS.md`](AGENTS.md) — rules for working on this codebase / 开发规则

---

<sub>Mochi Island started as a six-person HKUST course project. 最初是香港科技大学的六人课程项目。</sub>
