# 527：Windows 控 Windows——把输入与键盘接线补齐

本任务书是唯一指令来源。上下文被压缩后先重读本文件。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`（Git Bash 下同 `/c/Users/HEI/Desktop/MoFo-Remote(2)`，路径带括号必须加引号），Oreach 主工作区 O=`R/Chenova-Oreach`（分支 `dev`，`5dbe0b27dd926f6bf9572b95912b453fd0acdb67`）。**不要在 O 里改任何东西。**
- 辰林 2026-12-02 决定：首版必须先做好「Windows 控 Windows」和「安卓控 Windows」。它特别问到键盘这类月光自带功能的接线是否正常接过来了。
- 只读盘点报告 `R/control2/reports/526-moonlight-feature-wiring.md` 结论：Windows 客户端 30 项里已通 18 项。**本任务负责其中 Windows 客户端侧的输入缺口**，Android 客户端侧由任务 525 负责；手柄、HDR、HEVC、分辨率、断线重连等不在本任务。
- 原则：直接接上游 Moonlight（moonlight-qt 为对照）的实现，只写接线；不恢复、不新增自研的输入/解码逻辑。上游快照在 `R/.temp/media-plan36/`，其中 moonlight-qt `a85f933e`。

## 要修的缺口（按 526 表 1 的编号）

1. **#5 文字输入（UTF-8／输入法上屏）不可达**：`DesktopInputMapper.kt:62-66,188-203` 只有在 `textMode=true` 时处理，而唯一设置它的 `MediaPanel.kt:66-78` 挂在从不启用的 `MediaWindow`（`DesktopWindow.kt:76-82`，`showMedia` 从未置 true）。修法：把文本模式接进真正在用的远控根（`DesktopRemoteWindow`／`RemoteControlCenter`），让 IME 提交文本走 `LiSendUtf8TextEvent`（对照 moonlight-qt `keyboard.cpp:126`）；或在会话中始终转发 `keyTyped`/IME committed 文本。注意别让实体按键被重复发送。
2. **#7/#12/#13 相对鼠标、指针捕获、光标显示未接线**：`DesktopInputMapper.kt:56-61` 的 `setRelativeMouse` 与相对模式代码只在不可达的 `MediaPanel` 里调用；`WindowsSharedSurface.kt:89-102` 从不启用；无捕获/隐藏/边缘回中。修法：在控制中心加相对鼠标开关（或用会话内快捷键切换），开启时抓取指针、隐藏本地光标、把 `WindowsMediaPlatformPort.kt:291-302` 的 `input(true)` 判定并入相对模式；关闭时恢复绝对鼠标。
3. **#4 系统快捷键收不到**：目前只有 AWT 监听，Alt+Tab、Win、Alt+F4 会被本机 shell 吃掉。上游 moonlight-qt 用 SDL 键盘抓取（`input.cpp:60-67,315-320`）。修法：按上游思路加键盘抓取/低级键盘钩子（`SetWindowsHookEx(WH_KEYBOARD_LL)` 或等效），在获得控制时启用、退出控制或失焦时移除；明确 Ctrl+Alt+Del 是 SAS 无法注入，不承诺。必须保证钩子不会把本机锁死：任何异常路径都要解挂。
4. **#6/#16 Windows 端没有应用内键盘与自定义键位**：`RemoteKeyboardPanel.kt`、`KeymapLayer`/`KeymapProfile` 只在手机根用（`RemoteSessionScreen.kt:188,345`），`DesktopRemoteWindow.kt` 没有。修法：把这两套复用到 Windows 远控根，走同一个 `RemoteInputController`。若时间与风险不允许，先做自绘键盘面板（给没有实体键盘的场景），keymap 复用留在报告里说明。

不在本任务：#14 触摸/触控笔、#15 手柄、#24/#25 编码与 HDR、#30 结束远端应用、剪贴板、性能统计（这些按 526 报告另排）。

## 做法

1. 新建独立工作树：`git -C O worktree add R/.temp/agent-worktrees/oreach-527-windows-input -b codex/windows-input origin/dev`。只在这棵树和这个分支上工作。
2. 先读 526 报告对应条目和上游 moonlight-qt 的实现，再改。改 Windows 客户端时注意 `DesktopInputMapper` 的既有单元测试（`DesktopInputMapperTest`）和 `InputQueue` 的合并行为。
3. 云端验证：对应工作流是 `Desktop input Kotlin control2` 和 `Media Native Control2` 的 `interactive`（Windows 真实 Sunshine 回环，含 `tests/media/windows-host/protocol_input.py` 的真实按键/鼠标用例）。可以扩展这些真实用例来覆盖相对鼠标、文本事件、系统键钩子的启停（钩子行为在托管 runner 上能测到多少写多少）。分支门禁只在临时提交里放开，可复用已有 run 的原生产物缩短迭代。
4. Rust/C++ 格式：本机不能跑格式器，手写按默认风格；云端报告差异时按 diff 回填。Kotlin 遵循现有风格。

## 交付

- 真实修复与临时验证提交分开，全部推到 `codex/windows-input`。
- 报告 `R/control2/reports/527-windows-input-wiring.md`：每条缺口的根因、修法（文件和行号）、云端验证结果（run 链接）、没有云端覆盖或只能真机确认的部分、要合入 dev 的提交 SHA、不合入的临时提交、给辰林的 Windows 控 Windows 键盘/鼠标自测清单。
- 最终回复只给：几条缺口已修、要合入的 SHA、云端验证程度、报告路径。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机禁止编译、跑测试、启动应用或媒体。本机只读写源码、git、Python 静态脚本、`gh` 编排、下载日志和产物。
- 媒体与输入只接上游 Moonlight／Sunshine 的实现，不恢复旧自研；上游文件保持原样，必要时走现有补丁机制并说明。
- 键盘钩子、指针捕获这类会接管本机输入的代码，必须有可靠的退出/异常释放路径，并在报告里写清失败时会怎样。
- 禁止 `rm -rf`、`git clean`、`git reset --hard`，不删分支和标签，不强推。
- 只动自己的工作树和分支。不推 `dev`，不改 PR，不取消别人的云端运行。其他人：`codex/ui-parity-fix`（界面与原型对齐，远控界面的视觉不要动）、`codex/ci-slim-safe`、`codex/windows-s1-runtime-dev`（521）、`codex/preview-packages`（523）、`codex/lan-120fps`（524）、`codex/android-to-windows`（525，负责 Android 客户端输入与 `input.c` 的 touch/pen 分支）。不要改它们的文件；你需要动 `engine/media-client/native/input.c` 时只碰键盘/鼠标/文本相关分支，touch/pen 留给 525。
- 文件 UTF-8、LF，提交前 `git diff --check`。提交信息：英文前缀 + 简体中文标题。注释用简体中文。
- 不要再派生子代理。
