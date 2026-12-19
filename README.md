> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<div align="center">
  <img src="assets/logo.png" width="86" alt="BinTimer icon" />

  <h1>BinTimer · Scheduled Recycle Bin Cleaner</h1>

  <b>Empties the Recycle Bin automatically once your conditions are met.</b>

  <p>
    <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Windows-000000?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" /></a>
    <a href="docs/使用说明.md"><img src="https://img.shields.io/badge/Docs-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E-1E90FF?style=for-the-badge" alt="User guide" /></a>
    <a href="https://zaowuhub.com"><img src="https://img.shields.io/badge/Website-zaowuhub.com-1E90FF?style=for-the-badge" alt="Official site zaowuhub.com" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge" alt="License MIT" /></a>
  </p>

  <p><b>简体中文</b>·<a href="README.en.md">English</a>·<a href="README.ja.md">日本語</a>·<a href="README.ko.md">한국어</a>·<a href="README.pt.md">Português</a>·<a href="README.es.md">Español</a>·<a href="README.fr.md">Français</a>·<a href="README.it.md">Italiano</a>·<a href="README.ru.md">Русский</a></p>

  <sub>Made by <a href="https://zaowuhub.com">造物hub</a> · From the same author as <a href="https://zaowuhub.com">桌面整理面板</a></sub>
</div>

---

## Introduction

**BinTimer (Scheduled Recycle Bin Cleaner)** is a small, lightweight tool that sits in the Windows system tray. It empties the Recycle Bin for you according to the rules you set: when the moment comes, it cleans — and afterwards it records when it ran and how much space it freed. The rest of the time it stays quietly in the tray. No ads, no full-disk scans, no background services.

It tackles two everyday annoyances. The first is a Recycle Bin that never gets emptied, so temp files, installers and abandoned documents pile up and quietly eat into your C: drive. The second is not wanting to install a heavyweight cleaning suite — one that runs in the background, pushes notifications and offers "deep optimization" — just to deal with something as small as the Recycle Bin. BinTimer keeps its eye on the Recycle Bin and nothing else. You make the rules, and every cleanup can be traced.

## Why BinTimer

The Windows Recycle Bin only gets emptied when you click "Empty" yourself. So C: is slowly devoured by hundreds of thousands of temp files — and by the time you notice, it's too late.

Most cleaning utilities on the market take a different road: install a service, sit in the background, scan the whole disk, show ads, and toss in a "deep optimization" while they're at it. All you wanted was to stop the Recycle Bin from piling up, and you ended up with something harder to look after than the problem itself.

BinTimer does one thing: **watch the Recycle Bin, clean when a threshold is crossed, log the cleanup, then go back to sitting quietly in the tray.**

- **Three rules, each with its own switch**: size ≥ X MB, item count ≥ Y, or time since last cleanup ≥ Z hours — any one of them triggers a cleanup
- **Protection against accidental deletion**: files deleted within the last N hours are skipped automatically; before cleaning, each item's real deletion time is read, and anything inside the protection window is kept
- **Every cleanup leaves a trace**: how much space was freed, how many items were removed, and which rule fired are all written to the log, and you can review the last cleanup list
- **Portable**: a single exe — double-click to run, delete to uninstall; nothing is written to the program folder, no service is installed, and config and logs live in `%APPDATA%\BinTimer`
- **Almost no memory when idle**: it hands back its working set after each check, measured to fall back to 0.2 MB
- **Offline by default**: no network requests apart from "Check for updates", which you can verify yourself with `grep -r "Http\|Socket"`; it never reads file contents, only the Recycle Bin's own metadata
- **Nine UI languages**: Chinese / English / Japanese / Korean / Portuguese / Spanish
1. 到 [Releases](../../releases/latest) 下载 `BinTimer_v1.6.1.0.zip`，解压到任意目录（[zip 直链](https://github.com/zaowuhub/BinTimer/releases/download/v1.6.1/BinTimer_v1.6.1.0.zip)；或 [单文件 exe](https://github.com/zaowuhub/BinTimer/releases/download/v1.6.1/BinTimer.exe)）
2. 双击 `BinTimer.exe`，托盘出现青色垃圾桶图标即已运行
3. **单击**托盘图标（或右键 → **设置…**）打开设置面板 → 调整规则 → **保存**

以后有新版本时，右键托盘图标 → **检查更新…** 就能一键升级，不需要再手动下载。

系统要求：Windows 10 / 11（Win8.1 亦可；Win7 需先安装 .NET Framework 4.x）。**不需要 .NET SDK、不需要安装程序、主功能不写注册表**（仅"开机自动启动"可选写入 `Run` 键，或在开启"以管理员身份清理"时改用计划任务 `BinTimerStartup`）。

> jsDelivr 镜像有几分钟到几小时的缓存延迟，版本以 [Releases](../../releases/latest) 页面为准。

## 从源码编译

只要系统里有 .NET Framework 4.x（`csc.exe` 随系统自带）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

脚本会先调用 `make-icons.ps1` 生成图标（图形逻辑在 `tools\LogoGen.cs`），再编译出 `BinTimer.exe`。

## 命令行参数

| 参数 | 作用 |
| --- | --- |
| （无） | 正常启动，常驻托盘；单实例（Mutex），重复启动会直接退出 |
| `--dry-run [小时]` | 试运行：只列出会被清理的条目，不删除任何文件 |
| `--sysclean [小时]` | 管理员中间层：注册并运行一次 SYSTEM 计划任务 |
| `--sysclean-worker [小时]` | SYSTEM 侧实际执行删除（由计划任务调用，不建议手动运行） |
| `--update-check` | 只查新版本、不弹任何窗口，结果写到 `%APPDATA%\BinTimer\update-check.txt` |
| `--update-apply` | 静默更新：查到新版就下载 → 校验 → 替换 → 重启，适合放进计划任务批量升级 |
| `--diag` | 导出诊断包到桌面（路径写入 debug.log 与 diagnostics-path.txt），不弹窗口 |

## 配置说明

`%APPDATA%\BinTimer\config.ini`，纯文本，可手工编辑，保存后下一轮巡检生效：

```ini
[General]
Enabled=1          ; 自动清理总开关
Interval=60        ; 巡检间隔（秒）
Notify=1           ; 清理后气泡提示
SystemMode=0       ; 1 = 以管理员身份清理（每次弹一次授权）
Auto_Update=1      ; 1 = 启动后每天静默检查一次新版本（0 = 完全不联网）
Language=zh        ; 界面语言：zh / en / ja / ko / pt / es / fr / it / ru（首次运行按系统语言自动选，之后记住你的选择）

[Rules]
Rule_Size=1        ; 容量规则开关
Size_MB=1024       ; 阈值（MB）
Rule_Count=1       ; 数量规则开关
Count=1000         ; 阈值（项）
Rule_Time=1        ; 时间规则开关
Hours=168          ; 阈值（小时）

[Safety]
Keep_Recent=1      ; 保护最近删除
Keep_Hours=2       ; 保护时长（小时）

[State]
Last_Clean=...     ; 上次清理时间（程序自动写入）
Last_Update_Check=... ; 上次检查更新的时间（程序自动写入）
```

## 在线更新是怎么做的

没有服务器、没有安装器，靠两样东西：仓库里的一份 `version.json`，和一个会写字的小 `.cmd`。

<details>
<summary>展开：检查 → 下载 → 校验 → 自替换的完整流程</summary>

1. **查清单**：按顺序请求三个地址，第一个通的就是本次清单来源
   - `https://raw.githubusercontent.com/zaowuhub/BinTimer/main/version.json`（GitHub 源站，最权威）
   - `https://cdn.jsdelivr.net/gh/zaowuhub/BinTimer@main/version.json`（jsDelivr）
   - `https://fastly.jsdelivr.net/gh/zaowuhub/BinTimer@main/version.json`（jsDelivr 备用节点）
2. **比版本**：清单里的 `version` 比 `AssemblyVersion` 大才算有新版本，否则一次网络请求就结束
3. **下载**：清单 `urls` 里同样是一个个试，任何一个成功即停止
4. **校验**：算下载文件的 SHA256，和清单里的 `sha256` 比对，不一致直接丢弃（防劫持、防下了一半）
5. **自替换**：把新 exe 写到 `%TEMP%`，生成一段 `.cmd`：等 4 秒 → `move /y` 覆盖旧 exe（失败最多重试 10 次）→ 重新启动 → 自删。单文件程序没有安装器，这是最稳的「自己换自己」
6. **失败不打扰**：网络不通、地址 404、校验失败，都只留一条日志，不改任何文件

`version.json` 长这样（由 `release.ps1` 自动生成，不用手写）：

```json
{
  "version": "1.6.0",
  "date": "2026-12-11",
  "size": 285184,
  "sha256": "10545716…",
  "notes": "本次更新说明（老客户端只读这一条），会显示在弹窗里",
  "notes_i18n": {
    "zh": "新增 8 种界面语言，托盘菜单可一键切换",
    "en": "Added 8 UI languages, switchable from the tray menu",
    "ja": "8 言語の UI を追加、トレイメニューから切り替え可能",
    "ko": "UI 언어 8 종 추가, 트레이 메뉴에서 전환 가능",
    "pt": "8 novos idiomas de interface, com troca pelo menu da bandeja",
    "es": "8 idiomas nuevos de interfaz, con cambio desde el menú de bandeja",
    "fr": "8 nouvelles langues d'interface, changeables depuis le menu",
    "it": "8 nuove lingue dell'interfaccia, selezionabili dal menu",
    "ru": "8 новых языков интерфейса, переключение из меню в трее"
  },
  "urls": [
    "https://cdn.jsdelivr.net/gh/zaowuhub/BinTimer@v1.6.1/dist/BinTimer.bin",
    "https://raw.githubusercontent.com/zaowuhub/BinTimer/v1.6.1/dist/BinTimer.bin"
  ]
}
```

`notes_i18n` 按程序当前界面语言取说明，找不到就用 `en`，再退到 `zh`，最后才用单条 `notes`——所以你只填 `notes` 的老清单照样能用；九个键都是可选的，但建议至少写 `zh` 和 `en`（`verify.ps1` 会卡这一条）。

> 镜像里放的是 `BinTimer.bin`：jsDelivr 拒收 `.exe`，同一个二进制只换个后缀，下载后按 SHA256 校验，内容一样。

不想让它联网？`config.ini` 里 `Auto_Update=0`，或直接把 `BinTimer.exe` 放进防火墙黑名单——检查更新永远静默进行，失败无提示，不影响清理功能。

</details>

## 为什么需要管理员权限通道

<details>
<summary>展开：安全软件拦截回收站删除的原理与对策</summary>

部分安全软件（实测 360 的主动防御 + 文件过滤驱动）会按**进程信任度**拦截对 `$Recycle.Bin` 的删除：普通进程、管理员进程，甚至 Windows 自己的 `SHEmptyRecycleBin` 都会拿到「拒绝访问」。

**这条通道不是万能的。** 2026 年 12 月在同一台机器上的实测表明：SYSTEM 身份删除同样被 360 拒绝（结果文件里 `Denied=3`、拦截者记为「360 安全卫士」），说明它的判定随版本和规则更新变化——有的版本放行 SYSTEM，有的版本不放行。遇到后者，把 `BinTimer.exe` 加进信任区或关掉「回收站保护」是唯一出路，程序这边无能为力，只能把「被谁拦的」如实报出来。

本项目的做法（`src\SystemClean.cs`）：

1. 普通进程用 `runas` 拉起 `BinTimer.exe --sysclean`
2. 管理员进程用 `schtasks` 注册**一次性** SYSTEM 任务，动作为 `"BinTimer.exe" --sysclean-worker <小时>`
3. SYSTEM worker 调用同一份 `RecycleBin.EmptySilent()` 真正删除，结果写临时文件回传
4. 结束后立即注销计划任务，不留脚本、不留任务

代价是提权：从普通权限启动时，每次清理要确认一次 UAC；若「开机自动启动」已经升级成最高权限计划任务，登录拉起的进程本身就是管理员，清理不再弹 UAC。取消授权会记一条失败并退避 30 分钟，不会反复弹。

</details>

## 目录结构

<details>
<summary>展开：仓库结构（C#，单文件单职责）</summary>

```
BinTimer/
├─ src/                    # 全部源码，一个文件一个职责
│  ├─ Program.cs           # 入口 + 命令行分发 + 单实例
│  ├─ TrayContext.cs       # 托盘、巡检定时器、触发判定、清理流程编排
│  ├─ RecycleBin.cs        # 回收站查询 / 删除 / 保护期 / 清单
│  ├─ SystemClean.cs       # SYSTEM 权限通道（runas → schtasks → worker）
│  ├─ Update.cs            # 在线更新（清单、多镜像、SHA256、自替换）
│  ├─ SettingsForm.cs      # 设置面板（288px）
│  ├─ HistoryForm.cs       # 清理记录窗口
│  ├─ Ui.cs                # PS 风格配色与全部自绘控件
│  ├─ Config.cs            # config.ini 读写
│  ├─ History.cs           # history.log 读写
│  ├─ AutoStart.cs         # 开机启动（HKCU Run）
│  ├─ Lang.cs              # 九种界面语言文案表
│  ├─ AssemblyInfo.cs      # 版本号 / 程序集信息
│  ├─ app.manifest         # DPI 感知 / 请求管理员权限
│  ├─ Policy.cs            # 触发判定纯函数（可单测）
│  ├─ Log.cs               # debug.log：BOM / 写锁 / 256KB 滚动
│  ├─ Json.cs / Manifest.cs / InfoHeader.cs   # 清单与 $I 头解析（可单测的纯函数）
│  ├─ Diagnostics.cs       # 诊断包导出（zip，桌面失败回落 %TEMP%）
│  └─ app.config           # 运行时配置（工作站 GC、非并发 GC）
├─ tools/LogoGen.cs        # 图标生成器（多尺寸 ICO + 对比图）
├─ assets/                 # 仓库内引用的静态资源
├─ docs/
│  ├─ README.md            # 文档索引（9 种语言入口）
│  └─ 使用说明.md           # 详细使用文档（含失败排查）
├─ build.ps1               # 一键编译（src → BinTimer.exe）
├─ release.ps1             # 一键发版（改版本号 → 编译 → dist/zip → version.json）
├─ make-icons.ps1          # 生成图标（调用 tools/LogoGen.cs）
├─ version.json            # 更新清单（release.ps1 自动生成，勿手改）
├─ build/                  # 构建中间件（图标、ICO）—— 不入库
├─ dist/                   # BinTimer.exe/.bin 入库做更新镜像，zip 与便携目录只在 Releases
├─ tests/BinTimer.Tests/   # 纯逻辑单测（dotnet test：解析 / 配置 / 历史 / 语言）
├─ release-notes/<版本>/   # 每版九语更新说明（release.ps1 写进 notes_i18n）
├─ verify.ps1              # 发版一致性自检（清单 · 镜像 · 语言键 · README 链接）
├─ CONTRIBUTING.md         # 贡献与发版说明
├─ .github/workflows/      # CI：push 构建/测试/自检，打 tag 自动发 Release
└─ LICENSE
```

`promo/`（推广用的图文卡片与文案）只在本机，不进仓库，已在 `.gitignore` 里排除。

</details>

## 常见问题

**会不会误删还要用的文件？**
不会自动删「刚删掉的」。默认保护最近 2 小时内删除的条目，保护期可调；清理前逐条读 `$I` 元数据里的真实删除时间，落在保护期内的整条跳过。

**会不会偷偷联网、上传数据？**
不会上传任何东西：只有「查更新」这一个动作会联网（取一个几百字节的 `version.json`，再按需下载新 exe），不发遥测、不带任何用户数据。把它理解成「浏览器打开一个网页」就行，`config.ini` 里 `Auto_Update=0` 可以彻底关掉。

**它读我的文件内容吗？**
不读。只读回收站目录里的元数据（删除时间、原路径、大小、文件名），不打开文件本体。

**为什么有时清理失败？**
常见三类：权限被拒、文件仍被占用、被安全软件拦截。程序会写明是哪种，并给出对策（见上文管理员权限通道）。一直没进展会自动暂停，不会空转刷日志。

**移动了 exe 位置要重新配置吗？**
配置存在 `%APPDATA%\BinTimer`，跟着用户走，移动 exe 不受影响。「开机自动启动」也不会丢，两种落地方式：默认写注册表 `Run` 键；如果勾了「以管理员身份清理」，则改用登录触发的计划任务（`BinTimerStartup`，最高权限运行），这样开机拉起来的就是管理员进程，自动清理不会每次弹 UAC 确认。无论哪种，下次启动时发现记的路径还是旧的都会自动改指当前 exe（`debug.log` 里留一行 `autostart path repaired` 或 `autostart migrated to scheduled task`）。

**运行提示「未知发布者」/ 被 SmartScreen 拦住，是不安全吗？**
不是。这是单个开源项目，没有买代码签名证书（一年几千块，个人项目没必要摊到使用者身上），Windows 对任何未签名 exe 都会这么提示。想稳妥一点可以自己校验：到 [Releases](../../releases/latest) 页面或仓库根的 [`version.json`](version.json) 取 `sha256`，然后

```powershell
(Get-FileHash .\BinTimer.exe -Algorithm SHA256).Hash.ToLower()
```

两者一致就说明文件在传输中没被改动过。点「更多信息 → 仍要运行」即可正常使用。

## 已知限制

- 只处理本机可访问驱动器上的 `$Recycle.Bin`；被独占占用的文件会跳过，重启后一般可清
- 需要更高权限才能删除的条目会被跳过而不是提权（除非开启管理员模式）
- 保护期依赖回收站自身的 `$I` 元数据；缺少 `$I` 配对的「半删」残留读不到删除时间，按可清理处理
- 界面是固定像素自绘，未做 Per-Monitor 缩放：在 125%/150% 显示缩放下排版不会错位，但整体尺寸仍按 100% 绘制，看起来偏小

## 更新日志

- **v1.6.1** — 修复：被安全软件拦截时误报清理成功、自动更新检查因时间戳漂移永久停摆、9 种语言界面文字被硬切；适配高 DPI 缩放；管理员模式的「开机自动启动」改用最高权限计划任务，自动清理不再每次弹 UAC；回收站元数据缺失的条目改为保护而非删除
- **v1.6.0** — 新增 8 种界面语言（日 / 韩 / 葡 / 西 / 法 / 意 / 俄），标题栏语言菜单一键切换；README 按语言拆分为独立文档
- **v1.5.1** — 设置面板微调：检查间隔标签与上方文字左对齐；隐藏「需 UAC」小字与底部状态栏；「以 SYSTEM 权限清理」更名为「以管理员身份清理」；保存后底部轻提示「保存成功」，不再关闭/最小化窗口
- **v1.5.0** — 交互与语言：托盘图标单击即打开面板；标题栏新增最小化按钮（收进托盘、输入不丢）；新增中英双语界面（标题栏一键切换，清理记录按当前语言重绘，旧记录自动识别）
- **v1.4.0** — 在线更新：多镜像清单、SHA256 校验、`.cmd` 自替换重启；新增 `--update-check` / `--update-apply`
- **v1.3.0** — 首个开源版本：三条规则、保护期、清理清单、`--dry-run`、管理员通道、自绘界面

## 关于作者

BinTimer 是 **[造物hub](https://zaowuhub.com)** 出品的小工具之一。

造物hub 是一款 Windows 桌面整理面板：把散落的桌面图标收进分组、贴边自动隐藏、需要时碰一下屏幕边缘就呼出，还带一个会自动校验 SHA256 的应用市场。同样不装服务、不加载驱动、数据只留本机。

- 🌐 官网：**[zaowuhub.com](https://zaowuhub.com)**
- 🧰 如果你也受够了乱糟糟的桌面：**[去看看造物hub](https://zaowuhub.com)**
- 💬 用着有问题、想要新功能：提 [Issue](../../issues) 就行

## 免责声明

清理回收站是**不可恢复**的操作。程序默认开启 2 小时保护期、首次运行不会清空既有回收站，但请自行评估风险，重要数据请先备份。使用本软件造成的任何数据丢失，作者不承担责任。

## License

[MIT](LICENSE) © 2026 [zaowuhub](https://zaowuhub.com)


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
