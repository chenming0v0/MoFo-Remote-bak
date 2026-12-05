# 526 · 月光（Moonlight）功能接线盘点

只读盘点。审查对象：`Chenova-Oreach`，分支 `dev`，`5dbe0b27dd926f6bf9572b95912b453fd0acdb67`。上游对照：`.temp/media-plan36/` 的 moonlight-qt `a85f933e`、moonlight-android `b48494cb`、moonlight-common-c `b618ef`。本机未编译、未运行、未触发云端任务；所有结论只来自源码调用链，运行期行为无法确认处已写「未能确认」。

下文路径均相对 `Chenova-Oreach/`。

## 结论先行

共核对 **61 项**（Windows 客户端 30 项、Android 客户端 31 项）：

| 结论 | Windows | Android | 合计 |
| --- | ---: | ---: | ---: |
| 已接通 | 13 | 15 | **28** |
| 部分接通 | 2 | 5 | 7 |
| 未接线 | 13 | 9 | 22 |
| 上游本身不支持 | 2 | 2 | 4 |
| **有缺口（部分 + 未接线）** | **15** | **14** | **29** |

一句话：**键盘/鼠标的“普通事件”主链路是通的**——两端都汇入 `media.input` JSON，经 `oreach_media_client_input_v1` 进入 `engine/media-client/native/input.c`，最终调用 `LiSendKeyboardEvent2` / `LiSendMousePositionEvent` / `LiSendMouseButtonEvent` / `LiSendHighRes*ScrollEvent` / `LiSendUtf8TextEvent` / `LiSendTouchEvent`。但**文字输入、Windows 相对鼠标、系统级按键、实体键盘（Android）、触摸/触控笔、手柄、键位映射（Windows）、HDR/HEVC、结束远端应用**都没有接完，其中前五项直接决定首版两条方向好不好用。

### 跨切面事实（影响下面所有条目）

1. **唯一发送出口**：`engine/media-client/native/input.c:47-71` 的 `om::send` 是全部客户端输入的汇聚点；`client_bridge.c:147-155` 的 `oreach_media_client_input_v1` 校验并排队，`input.c:72-86` 的工作线程出队调用上游 `LiSend*`。
2. **Windows 客户端已弃用 SDL 原生输入路径**：`engine/ffi/src/assembly/windows.rs:64-66` 固定 `native_input: false`；因此 `engine/client/windows/native/window_input.cpp`（SDL 键盘/鼠标→JSON）是死代码，真正生效的是 AWT `DesktopInputMapper`。
3. **Windows 被控端主动关闭了触摸与手柄**：`engine/host/windows/src/lib.rs:28-42` 中 `touch: false`；`engine/host/windows/src/config.rs:155` 写入 `controller = disabled`、`native_pen_touch = disabled`。所以“安卓控 Windows”的真多点触摸/触控笔/手柄在目标端没有落点。
4. **编码固定 H.264 8-bit SDR**：Windows sink 直接 `require(f.codec==H264 && bit_depth==8 && hdr==0)`（`engine/client/windows/native/moonlight_video.cpp:15`），能力也只公布这一条（`capabilities.cpp:60-67`）；Android 侧同样只接受 h264/8bit（`engine/client/android/src/sink.rs:82`、`app/src/commonMain/.../domain/StreamConfigurationPolicy.kt:36` 与 `androidApp/.../AndroidStreamConfiguration.kt:29-34`）。
5. **输入总闸门**：`MediaPlatformState.inputEnabled` 默认 `false`（`app/src/commonMain/.../domain/MediaPlatformPort.kt:34`）。Windows 客户端必须先在控制中心点“恢复控制”才会安装 `DesktopInputMapper`（`WindowsMediaPlatformPort.kt:295-302, 318-325`、`RemoteControlCenter.kt:372-377`）；Android 的 `AndroidProductionInput` 默认允许（`AndroidProductionInput.kt:25-32`），进入 streaming 后自动可控制（`AndroidMediaPort.kt:62`）。这是两端行为不对称，不是发送链路缺失，但会让 Windows 客户端第一次连接时看起来“键鼠没反应”。

## 表 1 · Windows 客户端（Windows 控 Windows）

调用链缩写：AWT → `DesktopInputMapper` → `DesktopInputQueue` → `WindowsMediaPlatformPort` 的 `send` → `media.input` → `client_bridge.c` → `input.c` → `LiSend*`。

| # | 功能 | 结论 | 依据（调用链 / 文件:行） | 云端真实覆盖 | 缺口与改法 |
| ---: | --- | --- | --- | --- | --- |
| 1 | 普通按键（实体键盘） | 已接通 | `desktopApp/.../media/client/DesktopInputMapper.kt:123-164`（KeyAdapter→`key()`→`enqueue`）→ `DesktopInputQueue.kt:32-49, 50-84` → `WindowsMediaPlatformPort.kt:127-137` → `client_bridge.c:147-155` → `input.c:53-55` `LiSendKeyboardEvent2` | 仅云端 JVM：`windows-control2` `:desktopApp:test`；`desktop-input-kotlin` 的 `DesktopInputMapperTest` 2 例 | 需先“恢复控制”（见跨切面 5）。无 |
| 2 | 修饰键（左右 Ctrl/Alt/Shift/Win） | 已接通 | `DesktopInputMapper.kt:152-170`（`e.isShiftDown` 等拼 modifiers；左右键映射 0xa0/0xa1、0xa2/0xa3、0xa4/0xa5、0x5b/0x5c）→ `input.c:55` | 同上（JVM） | 无 |
| 3 | 组合键（Ctrl+C、Ctrl+Shift+Esc 等） | 已接通 | 同 #2；修饰键状态随每个键事件下发 | 仅 `media-control2/interactive` 的 Shift down/up（`tests/media/windows-host/protocol_input.py:95-101`，非本客户端） | 受 #4 系统键限制 |
| 4 | 系统快捷键（Alt+Tab、Win 键、Alt+F4、Ctrl+Alt+Del） | 部分接通 | 仅 AWT 监听（`DesktopInputMapper.kt:123-146`）；全仓无 `SetWindowsHookEx`/`WH_KEYBOARD_LL`/`RawInput`/`SetWindowKeyboardGrab` 等实现（`git grep` 为空）。上游靠 SDL 抓取：`.temp/.../moonlight-qt.../app/streaming/input/input.cpp:60-67, 315-320` | 无云端覆盖 | Alt+Tab/Win/Alt+F4 会先被本机 shell 消费，Canvas 收不到；Ctrl+Alt+Del 是 SAS，用户态无法注入。需要低级键盘钩子或 SDL 键盘抓取；至少给“快捷键面板”（Android 已有）补一个桌面入口。**未能确认** AWT 在 Canvas 聚焦时实际能收到哪些系统键（未运行） |
| 5 | 文字输入（UTF-8 / 输入法上屏） | 未接线（代码存在但入口不可达） | `DesktopInputMapper.kt:62-66, 188-203` 只在 `textMode=true` 时处理 IME/`keyTyped`；唯一的 `setTextMode` 调用在 `desktopApp/.../media/app/MediaPanel.kt:66-78`，而 `MediaPanel` 只被 `MediaWindow` 使用，`MediaWindow` 只在 `showMedia==true` 时挂载（`DesktopWindow.kt:76-82`），该变量从未被置 true | 无云端覆盖 | 把“文本/输入法模式”接进 `RemoteControlCenter` 或始终转发 `keyTyped`/IME committed 文本；上游做法见 moonlight-qt `keyboard.cpp:126`（`LiSendUtf8TextEvent`）。这是 Windows 控 Windows 中文输入的直接阻塞 |
| 6 | 应用内自绘键盘 | 未接线 | `RemoteKeyboardPanel.kt` 只在手机根 `RemoteSessionScreen.kt:188` 使用；Windows 根 `DesktopRemoteWindow.kt` 没有键盘面板 / `KeymapLayer` | 无云端覆盖 | 复用 `RemoteKeyboardPanel` 到 Windows 控制中心，或明确 PC 只走实体键盘 |
| 7 | 相对鼠标 | 未接线（入口不可达） | `DesktopInputMapper.kt:56-61` `setRelativeMouse`，默认 `relative=false`；唯一调用在不可达的 `MediaPanel.kt:74-78`；`WindowsSharedSurface.kt:89-102` 只传 `DesktopInputMapper(...)`，从不启用相对模式 | 无云端覆盖 | 在控制中心加相对鼠标开关；`WindowsMediaPlatformPort.kt:291-302` 需要把开关并入 `input(true)` 的判定 |
| 8 | 绝对鼠标 | 已接通 | `DesktopInputMapper.kt:67-96`（`mouse_absolute`，含 letterbox 逆变换）→ `DesktopInputQueue.kt:39-40` 合并 → `input.c:50` `LiSendMousePositionEvent` | 仅 `media-control2/interactive`（`protocol_input.py` 的绝对点击，真实 Sunshine；非本客户端） | 无 |
| 9 | 左/右/中键 | 已接通 | `DesktopInputMapper.kt:111-122`（AWT button 1/2/3）→ `input.c:51` `LiSendMouseButtonEvent` | 同上（协议级） | 无 |
| 10 | 侧键 X1/X2 | 已接通 | `DesktopInputMapper.kt:113-118`（AWT 4/5 → `x1`/`x2`）→ `input.c:51` | 无云端覆盖 | 无 |
| 11 | 滚轮（纵向、横向、高精度） | 已接通 | `DesktopInputMapper.kt:104-109`（`preciseWheelRotation*120`，Shift 转横向）→ `input.c:52` `LiSendHighResHScrollEvent` + `LiSendHighResScrollEvent` | 仅 `media-control2/interactive`（横/纵滚轮，真实 Sunshine） | 每次总会同时发横向 0（`input.c:52`），上游可接受；无 |
| 12 | 指针捕获 / 释放 | 未接线 | 无鼠标捕获/裁剪代码；只有失焦 `release_all`（`DesktopInputMapper.kt:221-245`）。上游 `SDL_SetRelativeMouseMode` 见 moonlight-qt `input.cpp:357-396` | 无云端覆盖 | 与 #7 一起做：捕获 + 光标隐藏 + 边缘回中（`Robot` 代码已有，但只在不可达的相对模式里） |
| 13 | 本地 / 远端光标显示 | 未接线 | 无 `SDL_ShowCursor`/`ShowCursor`/指针图标隐藏；本地光标始终可见 | 无云端覆盖 | 相对模式开启时隐藏本地光标；远端光标由主机画面呈现，无需另做 |
| 14 | 触摸 / 触控笔 | 未接线 | `DesktopInputMapper` 只有 Mouse/Key/IME 监听（`DesktopInputMapper.kt:224-236`），无 `TouchEvent`；Windows 被控端 `touch:false`（`engine/host/windows/src/lib.rs:36`） | 无云端覆盖 | 需要在 Windows 端接 `LiSendTouchEvent` 的 UI/手势层，并打开 host 的 touch 能力；首版可不做 |
| 15 | 手柄（按键/摇杆/扳机/震动/多手柄） | 未接线 | 输入协议只有 mouse/key/text/touch/wheel（`engine/media-api/src/input.rs:35-78`），无 controller 事件；Windows host `controller = disabled`（`config.rs:155`）。上游见 moonlight-qt `gamepad.cpp:105`（`LiSendMultiControllerEvent`）、`852`（rumble） | 无云端覆盖 | 需要扩展 `media.input` 事件、native 适配 `LiSendMultiControllerEvent` 系列、host 打开 controller；工作量最大的一类 |
| 16 | 自定义键位映射（keymap） | 未接线 | `KeymapLayer`/`KeymapPanel` 只出现在手机根（`UiFormalRemoteMount.kt:147-159`、`RemoteSessionScreen.kt:345`）；Windows 根 `DesktopRemoteWindow.kt` 无 keymap，`ui/desktop` 目录内无任何 keymap 引用 | 无云端覆盖（JVM 仅有 `KeymapPersistenceTest`，在 `shared-ui-control2`） | Windows 复用 `KeymapLayer` + `KeymapProfile`，把 `RemoteSessionActions.input` 接到 `RemoteInputController` |
| 17 | 音频播放 | 已接通 | 上游回调 `callbacks.c:24-37, 73-82` → sink `audio_opus.cpp:57-65`（入队）、`66-79`（设备回调）、`80-112`（Opus 解码）；需本机探测到音频设备（`capabilities.cpp:66-67` 的 `audio.playback`） | `media-control2` 的 WASAPI/音频 job（`media-control2.yml:137-224`）覆盖 Windows 音频渲染；非本客户端 UI | 无 |
| 18 | 音量 | 已接通 | `RemoteControlCenter.kt:337-358` → `MediaStore.kt:178-186` → `WindowsMediaPlatformPort.kt:306-316` → `NativeSharedMediaBackend.kt:27-29` → `engine/client/windows/src/sink.rs:49-55` → `media_windows.cpp:77-87` `oreach_windows_sinks_set_volume_v1` | `media-control2` 音频 job；`windows-control2` 平台测试 | 无 |
| 19 | 麦克风 | 上游本身不支持 | moonlight-common-c `Limelight.h` 无麦克风 API；moonlight-qt 也无采集。UI 的“语音当前不可用”只是占位（`DesktopRemoteWindow.kt:67`） | — | 若产品需要，属新增协议，不是“接线” |
| 20 | 剪贴板 | 未接线 | 会话内无剪贴板读取/发送；上游只有“把本机剪贴板文本作为一次文本事件粘贴”的组合键（moonlight-qt `keyboard.cpp:104-133`） | 无云端覆盖 | 加一个“粘贴本机文本”按钮，复用现成 `utf8_text`；双向同步上游也没有 |
| 21 | 分辨率 | 未接线 | `StreamConfigurationPolicy.kt:9-13` 只生成 1280×720 候选，UI 只列帧率/预设/码率（`PreconnectStreamConfiguration.kt:45-55`） | `media-control2` 的 stream_suite 覆盖 720p 切换，不覆盖其它分辨率 | 扩 `modes` 并打通 host 能力校验；当前 host 也只公布 720p（`engine/host/windows/src/lib.rs:47-58`） |
| 22 | 帧率 | 已接通 | `StreamConfigurationPolicy.kt:9`（30/60/90/120/144）→ `RemoteControlCenter.kt:294-300` / `CurrentStreamControls.kt` → `ChangeCurrentStreamConfiguration` → `stream_restart.rs` → `LiStartConnection` 重启（`client_bridge.c:133-145`） | `media-control2` 的 `stream_suite.py` 当前流四轮 | 无 |
| 23 | 码率 | 已接通 | `StreamConfigurationPolicy.kt:11-13, 32-39`（2–20 Mbps，h264/8bit/hdr=false）→ 同上重启链 | 同上 | 上限 20 Mbps 是产品预算，不是接线缺口 |
| 24 | 编码格式（HEVC/AV1） | 未接线 | 选项固定 `codec:"h264"`（`StreamConfigurationPolicy.kt:36`）；Windows sink 硬性拒绝其它格式（`moonlight_video.cpp:15`），能力也不公布（`capabilities.cpp:60-67`） | 无 | 需要解码器与 sink 同时放开，属于较大改造 |
| 25 | HDR | 未接线 | 同上 `hdr:false`；sink 要求 8-bit SDR；`engine/client/windows/native/moonlight_bridge.cpp:201-204` 还明确不提供 HDR 元数据 | 无 | 同 #24 |
| 26 | 全屏 / 窗口切换 | 已接通 | `RemoteControlCenter.kt:132-138` → `MediaStore` → `WindowsMediaPlatformPort.kt:327-331` → `SharedMediaSurface.kt:103` → `DesktopMediaFullscreen.kt:17-39`（HWND 无边框全屏） | `windows-control2` 平台测试；`NativeMediaWindowCloudTest` 需 `OREACH_MEDIA_APP_CLOUD=true`，当前未计为通过 | 无 |
| 27 | 性能统计浮层 | 部分接通 | `RemoteToolbar.kt:194-221` 显示 FPS/码率/RTT/丢包/分辨率，但 `UiRemoteProjection.kt:51` 只填 `framesPerSecond`，其余为 null；`moonlight_bridge.cpp:203` 的 `LiGetEstimatedRttInfo` 直接 `return false`，`callbacks.c:38-43` 的统计帧也只有收包数 | 无云端覆盖 | 需要补 host 统计回传/本地估算；否则浮层长期显示“待测速/待采集” |
| 28 | 断线重连 | 上游本身不支持（自动重连） | 连接终结即发 `STOP_REQUESTED`（`callbacks.c:97-100`），UI 退出会话；全仓无会话级自动重连（`stream_restart.rs` 只服务同会话改配置） | — | 上游 moonlight-qt 也是退出回列表；我们保留了设备页手动重连 |
| 29 | 退出会话 | 已接通 | `DesktopRemoteWindow.kt:44-58, 74-78` → `UiAction.Stop` → `media.stop` → `engine/media-client/native/client_bridge.c:160-174` → `LiStopConnection` + `stop_inputs`（`input.c:88-91`） | `windows-control2`；`media-control2` 停止/回收用例 | 无 |
| 30 | 结束远端应用 | 未接线 | 全仓无 `gs_quit_app`/`quitApp`/`/cancel`；`stop_v1` 只停流（`client_bridge.c:160-174`）。上游支持 `quitAppAfter`（moonlight-qt `session.cpp:1272-1299`，默认 false 于 `streamingpreferences.cpp:137`） | 无云端覆盖 | 在 `client_bridge.c` 停流前调用 GameStream quit；UI 加“退出时结束远端应用”开关 |

## 表 2 · Android 客户端（安卓控 Windows）

调用链缩写：原生 View / Compose 面板 → `ClientInputMapper`（原生指针/触摸）或 `RemoteInputController`+`UiInputSender`（自绘键位/键盘）→ `MediaCoordinator.enqueueInput` → `native.request("media.input")` → `client_bridge.c` → `input.c` → `LiSend*`。

| # | 功能 | 结论 | 依据（调用链 / 文件:行） | 云端真实覆盖 | 缺口与改法 |
| ---: | --- | --- | --- | --- | --- |
| 1 | 自绘键盘普通键 | 已接通 | `RemoteKeyboardPanel.kt:437-585`（`PcKeyboard`）→ `RemoteInput.kt:144-155` `press` → `UiRemoteInputBridge.kt:10-19` → `UiInputSender.kt:95-118` → `engine.request("media.input")`（`UiInputSender.kt:85-93`）→ `input.c:53-55` | 仅云端 JVM：`shared-ui-control2` `:app:desktopTest`（`RemoteMountInputTest`/`UiInputSenderTest`） | 无 |
| 2 | 组合键 / 快捷键面板 | 已接通 | `RemoteKeyboardPanel.kt:55-70`（Alt+Space、Ctrl+Shift+Esc、Win+D、Win+L…）→ `RemoteInput.kt:129-171` `remoteChord`/`tap` → 同 #1 | 同上（JVM） | 缺 Ctrl+Alt+Del 预置；可用 Ctrl/Alt/Del 三键手动按出。无 |
| 3 | 实体键盘 / 蓝牙键盘 | 未接线 | `AndroidMediaView.kt` 全文无 `onKeyDown`/`onKeyUp`/`dispatchKeyEvent`；`ClientInputMapper.key`（`ClientInputMapper.kt:207-220`）只能由 `onCreateInputConnection` 的 `sendKeyEvent` 调到（`AndroidMediaView.kt:328-333`），而后者要求 `textMode && capabilities.text`（`303-305`） | 无云端覆盖 | 在 `AndroidMediaView` 覆写 `onKeyDown/onKeyUp`（或 `dispatchKeyEvent`）→ `input.key(event)`；上游入口见 moonlight-android `Game.java:1323-1324` |
| 4 | 系统软键盘 / 输入法直连 | 未接线 | `onCheckIsTextEditor = input.textMode && input.capabilities.text`（`AndroidMediaView.kt:303`）；全仓 `textMode = true` 只出现在测试（`ClientInputMapperTest.kt:92`、`MediaClientUserPathTest.kt:65`），正式路径 `AndroidMediaContent.kt:55-65` 从不设置 | 无云端覆盖 | 打开键盘面板时设 `textMode=true` 并 `requestFocus`/`showSoftInput`，让系统 IME 走 `InputConnection`；否则只能用自绘发送框 |
| 5 | 文字输入（UTF-8） | 已接通 | `RemoteKeyboardPanel.kt:198-213`（本地 `BasicTextField`，系统 IME 先在本地组成，再“发送”）→ `RemoteInput.kt:172` `text` → `UiInputSender.kt:117, 124-139`（512 字节分块，保 UTF-8 边界）→ `input.c:56-59` `LiSendUtf8TextEvent` | 仅 JVM（`UiInputSenderTest` 的 unicode 分块） | 不是逐键/组合串上屏，是整段发送；对远端中文输入足够，但与上游系统 IME 行为不同 |
| 6 | 自定义键位映射（keymap） | 已接通 | `KeymapLayer.kt:28-65`（按键 press/release）、`84-104`（3D 指针）→ `RemoteInput.kt:144-178` → `UiRemoteInputBridge.kt` → `UiInputSender.kt` → `input.c`；面板/编辑入口见 `RemoteOperationPanel.kt:206`、`RemoteSessionScreen.kt:345-352` | 仅 JVM：`shared-ui-control2` 的 `KeymapPersistenceTest`、`RemoteKeymapStorageTest`；无真机 | 无（自研实现，非上游 VirtualController） |
| 7 | 触控板模式 | 已接通 | `AndroidMediaContent.kt:58-59`（`TouchMode.TRACKPAD`）→ `ClientInputMapper.kt:124-153`（相对位移 + 350ms 长按拖拽）→ `MediaCoordinator.kt:65-80, 86-98` → `input.c:49` `LiSendMouseMoveEvent` | `media-control2/android-client` 的 `ClientInputMapperTest`（模拟 MotionEvent） | 无 |
| 8 | 直接触摸 | 部分接通 | `ClientInputMapper.kt:112-123`（host 声明 `touch` 时发 `kind:"touch"`）→ `input.c:60-69`；但 Windows host `touch:false`（`engine/host/windows/src/lib.rs:36`），实际走 `input.c:64-69` 的“单指鼠标”回退 | `media-control2/android-client`（mapper 单测，host 为假 sink） | Windows 目标上没有真触摸，只剩单击/拖拽。需要 host 打开 pen/touch 支持并接 `LiSendTouchEvent` |
| 9 | 多点触控 | 部分接通 | `ClientInputMapper.kt:112-123` 支持多 pointer 的 down/move/up；但 Windows host 回退路径 `input.c:65` 只跟踪单一 `fallback_pointer`，其余触点丢弃 | 无真机云端覆盖 | 同上；打开 host touch 后才会真正生效 |
| 10 | 手势（双指滚动、捏合缩放、长按右键） | 部分接通 | 捏合只做本地画面缩放（`AndroidMediaView.kt:141-198`、`VideoViewportTransform`），不发远端；双指滚动未实现；长按是左键拖拽（`ClientInputMapper.kt:138-140`），右键靠 `rightButtonMode` 开关（`ClientInputMapper.kt:31-32`）。上游相对触摸有双指滚动（moonlight-android `touch/RelativeTouchContext.java:237-271`） | 无云端覆盖 | 在 `motion()` 增加双指垂直滚动→`wheel`；可选长按右键 |
| 11 | 触控笔 | 部分接通 | 触摸事件只带压力/接触面积，`rotation_degrees` 恒 null（`ClientInputMapper.kt:94-100`）；无 `LiSendPenEvent`/tool type。上游有 `LiSendPenEvent`（moonlight-android `simplejni.c:61`） | 无云端覆盖 | 需要扩展协议与 `input.c` 的 touch 分支，改发 pen 事件 |
| 12 | 物理鼠标绝对移动 | 已接通 | `AndroidMediaView.kt:208-211` `onGenericMotionEvent` → `ClientInputMapper.kt:102-107, 192-206`（`SOURCE_MOUSE`）→ `input.c:50` | `media-control2/android-client` 的 `ClientInputMapperTest` | 无 |
| 13 | 物理鼠标相对移动 / 指针捕获 | 已接通（仅 3D 键位/捕获时） | `AndroidMediaView.kt:28-34, 90-95, 213-231`（系统 pointer capture）→ `ClientInputMapper.kt:160-191`（相对轴/触摸板轴，含历史采样）→ `input.c:49` | `media-control2/android-client` 的 `AndroidMediaViewPointerCaptureTest` | 只由 `options.pointerCaptureRequested` 触发（`AndroidMediaContent.kt:70`），即 keymap 3D 模式；普通模式不捕获 |
| 14 | 鼠标按键（含侧键） | 已接通 | `ClientInputMapper.kt:178-185, 195-201`（PRIMARY/TERTIARY/SECONDARY/BACK/FORWARD → left/middle/right/x1/x2）→ `input.c:51` | `ClientInputMapperTest` | UI 虚拟鼠标只有左/右（`RemoteSessionScreen.kt:360-363`），侧键靠物理鼠标 |
| 15 | 滚轮（含横向） | 已接通 | `ClientInputMapper.kt:186-188, 202-204`（`AXIS_HSCROLL`/`AXIS_VSCROLL`×120）→ `input.c:52`；UI 上下键见 `RemoteSessionScreen.kt:381-412` | `ClientInputMapperTest`（滚轮用例） | UI 只有纵向，横向靠物理鼠标 |
| 16 | 本地光标显示 | 未接线 | 无 pointer icon 隐藏/更换；随系统指针显示（上游有 `InputCaptureProvider`/指针图标） | 无云端覆盖 | 捕获时隐藏系统指针，用自绘光标 |
| 17 | 手柄 | 未接线 | 无 controller 事件类型（`engine/media-api/src/input.rs:35-78`），Kotlin 侧无 `onGenericMotionEvent` 的 joystick 分支；Windows host `controller = disabled`。上游见 moonlight-android `Game.java:489` `ControllerHandler`、`simplejni.c:41` `LiSendMultiControllerEvent` | 无云端覆盖 | 同 Windows #15；两端需一起做 |
| 18 | 音频播放 | 已接通 | `MediaCoordinator.kt:327` 注册 → `ClientPlaybackVolume.kt:28-46` → `SessionAudioOutput`（`engine/client/android/java/.../AudioOutput.java:17-45`，AudioTrack）→ 上游回调 `callbacks.c:73-82` | `media-control2/android-client` 的 `AudioOutputVolumeTest`、`SessionVolumeNativeSinkTest`；`android-host-pair` 的真实音频用例 | 无 |
| 19 | 音量 | 已接通 | `RemoteControlCenter.kt:337-358` → `AndroidMediaPort.kt:244-250` → `ClientPlaybackVolume.kt:67-73` → `AudioOutput.setVolume`（`AudioOutput.java:35-45`） | `media-control2` 的 `ClientPlaybackVolumeTest`、`realSessionVolumeControl`（android-host-pair） | 无 |
| 20 | 麦克风 | 上游本身不支持 | 同 Windows #19 | — | 新增能力，不是接线 |
| 21 | 剪贴板 | 未接线 | 会话内无剪贴板同步；仅管理页复制设备 ID/证书（`ui/phone/PhoneAssistPage.kt` 等） | 无云端覆盖 | 加“粘贴本机文本”按钮 → `utf8_text`；上游同样只有粘贴文本 |
| 22 | 分辨率 | 未接线 | 同 Windows #21；`AndroidStreamConfiguration.kt:27-34` 只评估 1280×720 | stream_suite（720p） | 同 Windows #21 |
| 23 | 帧率 | 已接通 | `StreamConfigurationPolicy.kt:9` → `RemoteControlCenter.kt:294-300` / `CurrentStreamControls` → `MediaCoordinator` 的当前流切换 → `LiStartConnection` 重启 | `media-control2` `stream_suite.py` | 无 |
| 24 | 码率 | 已接通 | `StreamConfigurationPolicy.kt:11-13, 32-39` → 同上 | 同上 | 无 |
| 25 | 编码格式 | 未接线 | `AndroidStreamConfiguration.kt:29-34` 只匹配 `codec=="h264"`；`engine/client/android/src/sink.rs:82` 拒绝其它 | 无 | 需放开 MediaCodec 选择与 sink 校验 |
| 26 | HDR | 未接线 | 同上；sink 要求 `!options.hdr`（`sink.rs:82`），能力公布 `hdr:false`（`MoonlightCapabilities.java:14-16`） | 无 | 同 #25 |
| 27 | 全屏 / PiP | 已接通 | `RemoteSessionScreen.kt:110` / `RemoteOperationPanel` → `MediaStore` → `AndroidMediaPort.kt:252-258, 154-166`；PiP 由 `AndroidPipOwner`/`AndroidPipWindow` 承担（`AndroidMediaContent.kt:31-40, 66-70`） | `media-control2` 的 `realSystemPipControl`/`realSystemPipWatch`；`AndroidPip*Test` | 无 |
| 28 | 性能统计浮层 | 部分接通 | 同 Windows #27：`RemoteToolbar.kt:194-221`，仅 `UiRemoteProjection.kt:51` 提供 FPS | 无云端覆盖 | 同 Windows #27 |
| 29 | 断线重连 | 上游本身不支持（自动重连） | 同 Windows #28（`callbacks.c:97-100`） | — | 与 Windows 一致 |
| 30 | 退出会话 | 已接通 | `RemoteSessionActions.stop` → `UiAction.Stop` → `MediaCoordinator` → `native.request("media.stop")` → `client_bridge.c:160-174` | `media-control2` 的停止/回收用例 | 无 |
| 31 | 结束远端应用 | 未接线 | 同 Windows #30，无 `gs_quit_app` | 无云端覆盖 | 同 Windows #30 |

## 缺口排序（按对首版两条方向的影响）

### 前五条（必须优先处理）

1. **Windows 客户端的文字输入（IME / UTF-8）完全不可达**
   - 位置：`desktopApp/.../media/client/DesktopInputMapper.kt:62-66, 188-203`；唯一入口 `desktopApp/.../media/app/MediaPanel.kt:66-78` 挂在不可达的 `MediaWindow`（`DesktopWindow.kt:76-82`，`showMedia` 从未置 true）。
   - 影响：Windows 控 Windows 时无法向远端中文输入法/编辑器输入文字，只能发虚拟键码。
   - 接通：在 `RemoteControlCenter` 加“文本模式”开关并调用 `DesktopInputMapper.setTextMode(true)`；或去掉 `textMode` 条件，始终把 `keyTyped`/IME committed 文本作为 `utf8_text` 发送（参考 moonlight-qt `keyboard.cpp:107-128`）。

2. **Android 实体键盘 / 蓝牙键盘完全没有入口**
   - 位置：`androidApp/.../media/client/AndroidMediaView.kt` 全文无 `onKeyDown/onKeyUp/dispatchKeyEvent`；`ClientInputMapper.kt:207-220` 的 `key()` 只能由 IME 的 `sendKeyEvent` 调用（`AndroidMediaView.kt:328-333`）。
   - 影响：安卓平板/手机外接键盘时，除软键盘外所有按键失效；这是“安卓控 Windows”最常见的生产力场景。
   - 接通：在 `AndroidMediaView` 覆写 `onKeyDown/onKeyUp`（或让 Compose 根 `onPreviewKeyEvent` 转发）并调用 `input.key(event)`；同时处理 `KEYCODE_BACK/HOME` 的 `globalBack/globalHome` 门禁（`ClientInputMapper.kt:211-212`）。

3. **Windows 客户端相对鼠标与指针捕获不可达**
   - 位置：`DesktopInputMapper.kt:56-61, 71-84`（相对模式 + Robot 回中）；唯一开关 `MediaPanel.kt:74-78` 不可达；`WindowsSharedSurface.kt:89-102` 安装 mapper 时从不启用相对模式，也没有捕获。
   - 影响：Windows 控 Windows 只能绝对定位，FPS/3D/拖拽视角类应用基本不可用。
   - 接通：控制中心加“相对鼠标”开关；在 `WindowsMediaPlatformPort.kt:291-302` 的 `input(true)` 判定里加入该开关；捕获可用低级鼠标钩子或把 `SDL` 输入路径重新启用（`native_input` 目前固定 false，`engine/ffi/src/assembly/windows.rs:64-66`）。

4. **Windows 客户端收不到系统级按键（Alt+Tab、Win、Alt+F4）**
   - 位置：`DesktopInputMapper.kt:123-146` 仅 AWT 监听；全仓无键盘抓取/低级钩子（`git grep SetWindowsHookEx/WH_KEYBOARD_LL/RawInput/SetWindowKeyboardGrab` 为空）。上游靠 SDL：`moonlight-qt .../input/input.cpp:60-67, 315-320`。
   - 影响：Windows 控 Windows 无法用 Alt+Tab/Win 操作远端桌面，且这些键会在本机触发。
   - 接通：优先复用 SDL 键盘抓取（把 `native_input` 打开并把 `window_input.cpp` 接回），或在 `WindowsSharedSurface` 上装 `WH_KEYBOARD_LL` 并把按键转成 `media.input`。

5. **Android 直接触摸在 Windows 被控端退化为单指鼠标**
   - 位置：`ClientInputMapper.kt:112-123` 发 `touch`，但 `input.c:62-69` 因 `input_caps.touch=false` 回退到 `LiSendMousePositionEvent` + 左键；Windows host 的 `touch:false` 在 `engine/host/windows/src/lib.rs:36`，Sunshine 配置还写了 `native_pen_touch = disabled`（`config.rs:155`）。
   - 影响：安卓控 Windows 时没有真多点触摸、双指滚动、触控笔，长按/拖拽语义也变成鼠标。
   - 接通：host 侧打开 pen/touch 并按需注入（`LiSendTouchEvent` 已有客户端分支）；同时在 Android 手势层补双指滚动/长按右键。

### 其余缺口（按影响由大到小）

| 排名 | 缺口 | 方向 | 位置 | 接通大致要改什么 |
| ---: | --- | --- | --- | --- |
| 6 | 手柄两端全缺 | 双端 | `engine/media-api/src/input.rs:35-78`；`engine/host/windows/src/config.rs:155` | 新事件类型 + `LiSendMultiControllerEvent` 系列 + host controller 打开；工作量最大 |
| 7 | Windows 无自定义键位 | Win→Win | `DesktopRemoteWindow.kt`（无 Keymap）；`UiFormalRemoteMount.kt:147-159` 仅手机 | 把 `KeymapLayer`/`KeymapProfile` 挂到 Windows 根，复用 `RemoteInputController` |
| 8 | Android 系统输入法未直连 | Android→Win | `AndroidMediaView.kt:303-305`；`AndroidMediaContent.kt:55-65` 不设 `textMode` | 键盘面板打开时 `textMode=true` + 请求焦点/软键盘 |
| 9 | Android 本地光标未隐藏 | Android→Win | `AndroidMediaView.kt:84-95` 只有捕获，无图标隐藏 | 捕获时隐藏系统指针 |
| 10 | Windows 无自绘键盘 | Win→Win | `RemoteKeyboardPanel.kt` 仅 `RemoteSessionScreen.kt:188` 使用 | 复用面板到控制中心（优先级低于 #1） |
| 11 | 双端剪贴板未接 | 双端 | 无会话内剪贴板代码 | 加“粘贴本机文本”→`utf8_text` |
| 12 | 双端结束远端应用未接 | 双端 | `client_bridge.c:160-174`；无 `gs_quit_app` | 停流前调用 GameStream quit，UI 加开关 |
| 13 | Android 手势缺失（双指滚动/捏合远端） | Android→Win | `AndroidMediaView.kt:141-198` 捏合只本地缩放；`ClientInputMapper.kt` 无双指滚轮 | `motion()` 加双指→`wheel`；可选长按右键 |
| 14 | 双端编码格式仅 H264 | 双端 | `StreamConfigurationPolicy.kt:36`；`moonlight_video.cpp:15`；`android .../sink.rs:82` | 解码器 + sink + 能力同时放开 |
| 15 | 双端 HDR 未接 | 双端 | 同上；`moonlight_bridge.cpp:201-204` | 需要 HDR 元数据与 10-bit 管线 |
| 16 | 双端性能统计只有 FPS | 双端 | `UiRemoteProjection.kt:51`；`moonlight_bridge.cpp:203` | 补 RTT/码率/丢包统计来源 |
| 17 | 双端分辨率仅 720p | 双端 | `StreamConfigurationPolicy.kt:9-10`；`engine/host/windows/src/lib.rs:47-58` | 扩候选与 host 能力 |
| 18 | Windows 指针捕获/释放 | Win→Win | `DesktopInputMapper.kt:221-245` 只有失焦释放 | 与 #3 合并做 |
| 19 | Windows 触摸/触控笔无入口 | Win→Win | `DesktopInputMapper.kt:224-236` 无 Touch 监听 | 接 `LiSendTouchEvent`（首版可不做） |
| 20 | Windows 本地光标未隐藏 | Win→Win | 无 `ShowCursor` | 与 #3 合并 |
| 21 | Android 触控笔只当触摸 | Android→Win | `ClientInputMapper.kt:94-100`（rotation 恒 null） | 扩 pen 事件 |
| 22 | Android 多点触控受 host 限制 | Android→Win | `input.c:64-69` 单 pointer 回退 | 同 #5 |
| 23 | Windows 默认仅观看，需手动“恢复控制” | Win→Win | `MediaPlatformPort.kt:34`；`WindowsMediaPlatformPort.kt:295-302` | 客户端连接成功后自动置 `inputEnabled`（或首帧后提示一键开启） |

（#18–#23 为同一批根因的分项，实际修复与 #3/#5 一起做。）

## 绕开上游的自研实现

| 位置 | 自研内容 | 上游对应 | 后果 |
| --- | --- | --- | --- |
| `desktopApp/.../media/client/DesktopInputMapper.kt` | AWT 键鼠监听 + `java.awt.Robot` 回中 | moonlight-qt `app/streaming/input/{keyboard,mouse,input}.cpp`（SDL） | 没有键盘抓取、相对鼠标、光标隐藏；系统键收不到 |
| `engine/client/windows/native/window_input.cpp` | 一套 SDL 事件→JSON 的输入实现 | 同上 | 被 `native_input:false` 关闭（`engine/ffi/src/assembly/windows.rs:64-66`），目前是死代码 |
| `androidApp/.../media/client/ClientInputMapper.kt` | 自写触摸/鼠标/键盘映射 | moonlight-android `binding/input/`（TouchContext、KeyboardTranslator、ControllerHandler） | 缺实体键盘入口、双指手势、手柄、pen |
| `ui/keymap/*` + `RemoteKeyboardPanel.kt` | 自绘键位层、自绘输入法键盘与快捷键面板 | moonlight-android `VirtualController`、系统 IME | 只在手机根生效；Windows 无入口 |
| `ui/session/RemoteToolbar.kt` 统计层 | 自建 FPS 浮层 | moonlight-qt 性能浮层 | 只有 FPS，RTT/码率/丢包为空 |
| `StreamConfigurationPolicy` | 自建 720p/h264/8bit 策略 | moonlight-qt 分辨率/编码/HDR 选项 | 选项被产品收窄 |

## 云端测试覆盖说明

**真实链路覆盖（真 Sunshine + 真 OS 窗口）**：`media-control2` 的 `interactive` job（`media-control2.yml:1664`）运行 `scripts/media/cloud_interactive.py:149-176` → `tests/media/windows-host/run_protocol_os.py` → `protocol_input.py:50-95`。覆盖：相对鼠标、绝对点击、横向+纵向滚轮、Shift 按下/抬起、UTF-8 中文文本，并读取真实窗口的 `key_down/key_up/shift_pressed/text` 证据。注意：这是**协议级原生客户端**，不经过两端的 Kotlin/Compose UI，因此只能证明“`media.input` 到 Sunshine”这段通，不证明 UI 接线。

**Android 真机云端**：`media-control2` 的 `android-client` job（`media-control2.yml:909-915`）运行 `tests/media/android-client/cloud_instrumentation.sh`，类清单见 `tests/media/android-client/instrumentation_contract.py:18-25`，含 `ClientInputMapperTest`、`AndroidMediaViewPointerCaptureTest`、`ClientPlaybackVolumeTest`、`AudioOutputVolumeTest`、`SessionVolumeNativeSinkTest`。覆盖 mapper 的触摸/相对轴/按键/滚轮编码，但 host 是测试桩，不是 Windows。

**JVM/单测（云端 runner，但不是真实输入）**：
- `desktop-input-kotlin-control2` job（`desktop-input-kotlin-control2.yml:45-47`）：`DesktopInputQueueTest` 8 例 + `DesktopInputMapperTest` 2 例（`tests/media/windows-client/kotlin/input_evidence.py:14-25`）。
- `windows-control2` job（`windows-control2.yml:181-188`）：`:desktopApp:test`，平台门禁要求上述输入 mapper/queue 方法（`scripts/release_media/windows_platform_tests.py:55-71`）。
- `shared-ui-control2` job（`shared-ui-control2.yml:56-57`）：`:app:desktopTest`，含 `UiInputSenderTest`、`RemoteMountInputTest`、`RemoteInputContractTest`、`KeymapPersistenceTest` 等，覆盖 UI→`media.input` JSON 的映射。
- `android-control2` 的 `emulator-smoke`（`android-control2.yml:250-260`）只跑 `ReleaseNativeLoadTest`（`scripts/android-release-smoke.py:18-20`），**不覆盖输入**。

**没有任何云端用例覆盖的项**：Windows 相对鼠标/捕获、Windows 文字输入、Android 实体键盘、Android 系统 IME、手柄、键位映射的真机效果、剪贴板、结束远端应用、HDR/HEVC、性能统计。报告中标“无云端覆盖”的条目均属此类。

## 未能确认

1. **Windows 客户端在没有键盘抓取时，AWT 实际能收到哪些系统键**（Win、Alt+Tab、Alt+F4）：只能从源码确认没有钩子/抓取；未运行，无法给出实际事件序列。
2. **Ctrl+Alt+Del**：两端都没有特殊处理；Windows 用户态无法注入 SAS，Sunshine 侧是否另有通道未在本仓源码中看到（`Sunshine-*.tar.gz` 未解包核对），标为“部分/未能确认”。
3. **Windows 被控端输入注入的最终效果**：本机禁止运行，只确认客户端会调用标准 `LiSend*`、host 是固定版本的 Sunshine（`engine/host/windows`），未做端到端验证。
4. **Android 实体键盘在 Activity 层是否会被 Compose 根拦截**：代码上 `AndroidMediaView` 无按键入口是确定的；但系统是否把按键送到其它 Compose 组件并产生副作用，未运行确认。

## 附：主要上游依据

- moonlight-qt `app/streaming/input/input.cpp:60-67, 315-320`（键盘抓取、Alt+Tab 提示）；`keyboard.cpp:107-128`（剪贴板文本粘贴→`LiSendUtf8TextEvent`）、`514-532`（`LiSendKeyboardEvent2`）；`mouse.cpp:177`（`LiSendMouseMoveEvent`）；`abstouch.cpp:130-136`（`LiSendPenEvent`/`LiSendTouchEvent`）；`gamepad.cpp:105, 852`（多手柄、震动）；`session.cpp:1272-1299`（退出时结束远端应用）。
- moonlight-android `Game.java:1323-1324`（`onKeyDown`）、`489`（ControllerHandler）；`binding/input/touch/RelativeTouchContext.java:237-271`（双指滚动）；`app/src/main/jni/moonlight-core/simplejni.c:15-118`（全部 `LiSend*`，含 pen/controller/battery）。
- moonlight-common-c `src/Limelight.h:661-729`（touch/pen/keyboard 语义与 `MODIFIER_EXTENDED`）。
- Sunshine（本仓集成）`engine/host/windows/src/config.rs:155`（`controller = disabled`、`native_pen_touch = disabled`）；`engine/host/windows/src/lib.rs:28-42`（host 输入能力）。
