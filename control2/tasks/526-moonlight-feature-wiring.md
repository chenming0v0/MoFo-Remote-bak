# 526：月光（Moonlight）功能接线盘点——键盘、鼠标、触摸、手柄等

本任务书是唯一指令来源。上下文被压缩后先重读本文件。只读盘点加一份报告，不改源码。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`（Git Bash 下同 `/c/Users/HEI/Desktop/MoFo-Remote(2)`，路径带括号必须加引号），Oreach 主工作区 O=`R/Chenova-Oreach`（分支 `dev`，`5dbe0b27dd926f6bf9572b95912b453fd0acdb67`）。只读 O，不改、不切分支。
- 产品是把上游 Moonlight（控制端）和 Sunshine（被控端）接进自己的应用：Windows 客户端基于 moonlight-qt 加 moonlight-common-c，Android 客户端基于 moonlight-android。原则是直接接上游实现，只写接线。固定的上游快照在 `R/.temp/media-plan36/`（moonlight-android `b48494cb`、moonlight-qt `a85f933e`、moonlight-common-c `b618ef`），可用来对照上游原本有哪些功能。
- 首版范围：安卓控 Windows、Windows 控 Windows。辰林问的是：键盘这类月光自带的功能，接线有没有都正常接过来。
- 界面侧相关代码在 `app/src/commonMain/kotlin/.../ui/session/`（如 `RemoteKeyboardPanel.kt`）、`ui/keymap/`（如 `KeymapPanel.kt`），平台侧在 `androidApp/`、`desktopApp/`，引擎与原生在 `engine/`。

## 要做的事

对照上游 Moonlight 的输入与会话功能，逐项查在我们两个客户端（Windows、Android）里**是否从界面一路接到了上游的发送函数**（moonlight-common-c 的 `LiSend*` 系列或对应的上游封装），并在 Windows 被控端由 Sunshine 正常接收。至少覆盖：

- 键盘：普通按键、修饰键和组合键（Ctrl／Alt／Win／Shift）、系统快捷键（Alt+Tab、Win 键、Ctrl+Alt+Del 等上游的特殊处理）、文字输入（UTF-8 文本／输入法上屏）、Android 软键盘与应用内自绘键盘、实体键盘和蓝牙键盘。
- 鼠标：相对与绝对移动、左右中键、侧键、滚轮（含横向与高精度）、指针捕获与释放、本地与远端光标显示。
- 触摸：Android 触屏的触控板模式与直接触摸模式、多点触控、手势（双指滚动、捏合缩放、长按右键）、触控笔。
- 手柄：按键、摇杆、扳机、震动回传、多手柄。
- 自定义键位映射（`keymap`）：屏幕虚拟按键和组合键最终是否调用真实发送。
- 会话功能：音频播放与音量、麦克风（如果上游有）、剪贴板（上游是否支持、我们是否接）、分辨率／帧率／码率／编码格式选择、HDR、全屏与窗口切换、性能统计浮层、断线重连、退出会话与结束远端应用。

每一项给出结论，四选一：**已接通**（给出从界面事件到上游发送函数的调用链，文件和行号）／**部分接通**（缺哪段）／**未接线**（界面有入口但没有调用到上游，或上游有而我们没有入口）／**上游本身不支持**。同时指出哪里绕开上游用了自研实现。再标出每一项有没有云端测试真实覆盖（哪个 job、哪个用例），没有就写「无云端覆盖」。

## 交付

- 报告 `R/control2/reports/526-moonlight-feature-wiring.md`：结论先行（几项已通、几项有缺口），两张表（Windows 客户端、Android 客户端），然后按「对首版两条方向影响大小」排序列出缺口，每条写清缺在哪个文件哪一段、接通它大致要改什么。
- 不改任何源码、工作流或其它文件，不提交、不推送、不触发云端运行。
- 最终回复只给：已接通与有缺口的数量、影响首版的前五条缺口、报告路径。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机不编译、不跑测试、不启动应用。
- 结论必须基于读到的源码调用链；看不出是否接通就写「未能确认」并说明卡在哪，不要推断为已接通。
- 文件 UTF-8、LF。不要再派生子代理。
