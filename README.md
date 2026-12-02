# Antigravity Custom Theme Mod — Tawa Rust Edition

适用于 **Antigravity** 的自定义动态主题引擎，支持动态壁纸、中文科技感启动渲染页面（Boot HUD）以及预烘焙毛玻璃效果，且**不修改任何 Antigravity 原生安装文件（`app.asar`）**。**Tawa Rust Edition** 使用两个原生可执行文件（`agy-theme.exe` 和 `agy-theme-daemon.exe`）彻底取代了原有的 Node.js 守护进程、Python 打包脚本和 VBS 启动脚本，内存占用极低，并支持按需加载媒体资源（**Lazy HTTP**）。

![Antigravity Custom Theme 界面演示](docs/demo.webp)

> 本项目基于开源项目 [antigravity-custom-theme-skill](https://github.com/giakiet22102006/antigravity-custom-theme-skill)（MIT 协议）进行扩展与重构，并完成了界面汉化及浅色宿主下的对比度适配。

---

## 架构介绍

系统采用双层解耦架构，确保在 Antigravity 版本更新时依然保持稳定：

1. **Rust 后台守护进程与本地 HTTP 媒体服务器（`src/daemon.rs`、`src/media.rs`、`agy-theme-daemon.exe`）：**
   - 使用 `windows_subsystem = "windows"` 编译，后台静默运行无控制台窗口，运行期无需 `Node.js`、`Python` 或 `wscript.exe`。
   - 自动探测 Antigravity 的 `DevToolsActivePort`，仅附加到合法界面页面（`https://127.0.0.1:*`、`workbench`、`launchpad`），完全忽略本地开发服务器（`http://127.0.0.1:*`）。
   - 启用 `Page.setBypassCSP({ enabled: true })`，移除 `Runtime.enable` 以降低 V8 堆内存引用，并在重载前清理旧的 `Page.removeScriptToEvaluateOnNewDocument`。
   - 基于 `std::net::TcpListener` 在 `127.0.0.1:47821`（或 `AGY_MEDIA_PORT`）启动本地 HTTP 媒体服务器，以 64 KiB 流式传输 `/assets/*` 与 `/user_media/*`，支持视频 `Range 206` 分片加载、`Cache-Control: public, max-age=86400`、`/user_media_list`、`POST /upload`（64 KiB 流式 MD5 去重）以及 `POST /delete_media`。
   - 按 `(modified, len)` 监听 `dist/theme_payload.js` 变更实现自动热更新；通过 `Runtime.addBinding`（`agySaveThemeConfig`）将配置原子写入 `theme_config.json`，并在多窗口间同步增量状态（`skipSave: true`）。

2. **运行时界面引擎（`engine/core.js`、`engine/boot.js`、`engine/studio.js`、`engine/reveal.js`）与 Lazy HTTP 打包器（`src/builder.rs`）：**
   - `agy-theme.exe build` 将 `themes/themes.json` 与 `engine/*.js` 编译打包为轻量级 `dist/theme_payload.js`（约 **100 KB**）：仅内联小型 SVG 与 3 个 Mali WOFF2 字体子集，其余壁纸图片、MP4 视频、星空背景、图标和语音均保留相对路径，通过本地 HTTP 媒体服务器按需懒加载。
   - `engine/core.js` 全局保持 **0 个 `:has()`** 与 **0 个实时 `backdrop-filter: blur(...)`**，使用 `ResizeObserver` 替代轮询，使用 `blob:` URL 配合 LRU 回收，在页面隐藏时自动暂停 `<video>`，并通过离屏 Canvas 预烘焙毛玻璃纹理（`syncPrebakedGlass`）。

---

## 核心功能

- **静态图片与动态视频双模式：** 独立管理已上传的静态图片与动态视频历史列表；自动记录每次选择，支持实时预览与直接从磁盘删除。
- **内置预设主题：** 包含 `Gemini-chan Live`（`themes/assets/wallpapergeminichan.mp4`）、`Furina Live`（`themes/assets/furina-bg.mp4`）、`WLOP Cosmic` 与 `Midnight Obsidian`。
- **线条描边与色彩晕染（Sketch Reveal）：** 基于多通道边缘检测与曲线平滑算法，直接从当前视频帧或壁纸提取线条并渐进晕染显现。
- **中文启动渲染页面（Boot HUD）：** 全屏星空矢量 HUD 启动流程，配合 4 段 Arisu-Tawa 语音，可在设置面板中开关或点击重播。
- **自定义问候语（Custom Greeting）：** 支持自定义多条随机问候语，在空白对话界面展示。
- **任务完成提示音（Task Voice）：** 支持导入多个音频文件（`.mp3`、`.wav`、`.ogg`、`.m4a`、`.aac`、`.flac`），任务完成时随机播放并在播放结束后立即释放音频对象（空闲时 0 MB 内存占用）。
- **聊天气泡、输入框与头像定制：** 支持切换输入框样式、消息气泡框、User/Agent 头像（自动压缩为 WebP）、背景暗度及预烘焙毛玻璃模糊度，并针对浅色宿主模式下的代码与按钮对比度做了增强适配。

---

## 系统要求

- **Antigravity** 需开启 CDP 调试端口运行（`install` 命令会自动为快捷方式补全 `--remote-debugging-port=0` 参数）。
- **直接运行（Windows / macOS / Linux）：** 仅需 `target/release/` 下的二进制文件（`agy-theme.exe` + `agy-theme-daemon.exe`），**运行期无需 Node.js 或 Python**。
- **从源码自行编译：** 需安装 Rust 工具链（`cargo` / `rustc`）。

---

## 安装与使用指南

### Windows 最快方式：一键启动器

在项目根目录直接运行 **`agy-theme.bat`**（或在 PowerShell 中调用）：

```powershell
.\agy-theme.bat install
```

如果 `target/release/` 中尚未编译出可执行文件，`agy-theme.bat` 会在首次运行时自动执行 `cargo build --release`。

### 通过命令行 / 脚本手动安装

1. **编译 Release 版本（从源码构建时）：**

```powershell
cargo build --release
```

2. **打包 `dist/theme_payload.js`（Lazy HTTP）：**

```powershell
.\target\release\agy-theme.exe build
```

3. **注册开机自启并启动后台守护进程：**

- **Windows（PowerShell）：**

```powershell
powershell -ExecutionPolicy Bypass -File ".\scripts\install-win.ps1"
```

该脚本会调用 `agy-theme.exe install`：为 Antigravity 快捷方式自动添加 `--remote-debugging-port=0` 参数，注册 Windows 计划任务 `AntigravityCustomTheme`（登录时静默启动 `agy-theme-daemon.exe`，权限不足时自动回退到 Startup `.lnk`）。

- **macOS / Linux（Bash）：**

```bash
bash scripts/install-unix.sh
```

支持 `install`（macOS 使用 LaunchAgent / Linux 使用 `systemd --user`）、`--foreground`、`stop`、`status` 和 `uninstall`。

4. **检查守护进程状态、内存占用与实时 CDP 注入：**

```powershell
.\target\release\agy-theme.exe status
.\target\release\agy-theme.exe verify
.\target\release\agy-theme.exe themes
```

`verify` 正常通过时会输出 `PASS`，并确认 `themeActive: true`、`hasSelectorCount: 0`、`hasLiveBlurRule: false`、`settingsTriggerPresent: true` 及 `composerPresent: true`。在 Antigravity 左侧边栏点击 **Open Custom Theme Studio** 即可打开主题设置面板。

---

## 卸载与恢复默认

如需停止后台守护进程、移除自启任务并在当前打开的 Antigravity 窗口恢复原生默认界面：

```powershell
.\target\release\agy-theme.exe uninstall
```

---

## 性能对比（旧版 Node/Python vs Tawa Rust Edition）

以下为同一台 Windows 机器与真实 Antigravity 窗口上的实测数据：

| 测量项 | 升级前（Node/Python） | 升级后（Tawa Rust Edition） | 优化幅度 |
| :--- | :--- | :--- | :--- |
| **守护进程 Working Set 内存** | `63.06 MB` | **`0.48 – 1.64 MB`** | 降低 **~38.5× – 120×** |
| **守护进程 Private 内存** | `86.42 MB` | **`0.94 – 1.45 MB`** | 降低 **~60× – 90×** |
| **`dist/theme_payload.js` 体积** | `1,786,039 bytes` (`1,744.2 KB`) | **`~102 KB`** | 缩减 **~17×** |
| **Payload 构建耗时** | Python + Pillow | **`~2 – 26 ms`**（`agy-theme.exe build`） | 毫秒级 |
| **全局 CSS `:has()` 规则** | `7` 条 | **`0`**（`hasSelectorCount: 0`） | 清除 **100%** |
| **实时 `backdrop-filter: blur()`** | `1` 条（弹窗 `blur(10px)`） | **`0`**（`hasLiveBlurRule: false`） | 清除 **100%** |

---

## 目录结构

```text
.
├── src/
│   ├── lib.rs                 # agy_theme 核心库与 UTC 时间戳工具
│   ├── main.rs                # agy-theme CLI（build, daemon, start, stop, status, install, uninstall, verify, themes）
│   ├── bin/daemon.rs          # 无控制台后台守护进程 agy-theme-daemon
│   ├── builder.rs             # Lazy HTTP payload 打包器（themes.json + engine/*.js -> dist/）
│   ├── media.rs               # 纯 std::net HTTP 媒体服务器（Range 206、64 KiB MD5 去重上传、delete_media）
│   ├── daemon.rs              # CDP 会话管理循环、文件变更监听（mtime/size）、增量同步
│   ├── cdp.rs                 # HTTP /json 探测、Antigravity 目标过滤、evaluate_once、verify_live
│   ├── ws.rs                  # 纯 Rust RFC 6455 WebSocket 客户端
│   ├── config.rs              # theme_config.json 原子读写与 daemon.log 轮转
│   ├── installer.rs           # 安装/卸载 Task Scheduler、快捷方式 CDP 参数、LaunchAgent / systemd
│   ├── md5.rs                 # 纯 Rust RFC 1321 MD5（64 KiB 流式读取）
│   ├── paths.rs               # 自动探测仓库根目录、DevToolsActivePort 与同级可执行文件
│   └── sys.rs                 # Win32 / Unix 进程 PID、内存统计、工作集裁剪与后台启动
├── tests/
│   └── integration_tests.rs   # CLI、Lazy HTTP 打包、HTTP Range/上传/删除、CDP、配置/MD5 集成测试
├── engine/
│   ├── core.js                # 运行时主引擎（0 :has()、0 实时模糊、预烘焙毛玻璃、对比度适配）
│   ├── boot.js                # 中文启动渲染页面（Boot HUD，懒加载）
│   ├── reveal.js              # 线条描边与色彩晕染动画（Sketch Reveal，懒加载）
│   └── studio.js              # 主题设置弹窗 UI（懒加载）
├── scripts/
│   ├── install-win.ps1        # Windows PowerShell 安装包装脚本
│   └── install-unix.sh        # macOS / Linux Bash 安装包装脚本
├── themes/
│   ├── themes.json            # 4 套内置默认主题预设
│   ├── assets/                # 默认视频、封面图、Mali WOFF2 字体与语音资源
│   └── user_media/            # 用户自定义上传媒体目录
├── docs/
│   └── demo.webp              # README 界面演示动图
├── references/
│   └── theme-schema.md        # themes.json 字段说明文档
├── agy-theme.bat              # Windows 交互式快捷启动菜单
├── Cargo.toml                 # Cargo 包配置与 Release LTO 优化选项
├── SKILL.md                   # Skill 规范说明
└── LICENSE                    # MIT 开源许可证
```

---

## 开源协议

基于 **MIT** 协议发布 — 详情请查看 [LICENSE](LICENSE)。
