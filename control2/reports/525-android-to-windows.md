# 525 · 安卓手机控制 Windows 电脑：链路核对、修复与云端验证

- 分支：`codex/android-to-windows`（从 `origin/dev` @ `5dbe0b27dd926f6bf9572b95912b453fd0acdb67` 起）
- 工作树：`.temp/agent-worktrees/oreach-525-android-to-windows`
- 本地限制：只做源码/文档编辑、静态解析、Python 文件校验；未在本地编译、跑测试、启动模拟器或应用。

## 0. 结论（TL;DR）

1. 这条方向的协议接线是完整的：Android 客户端与 Windows 被控端共用 `oreach_media_api` 的 `MediaOffer/HostPrepared/ClientStartRequest/StreamOptions/InputEvent`，六个通道使用同一 base（http=base、https=base-5、rtsp=base+21、video=base+9、control=base+10、audio=base+11），配对走 upstream `moonlight-common-c` 的挑战/校验，客户端启动校验要求的字段与 Windows host 实际发布的一致。
2. 从源码确认并修复了 5 个真实缺陷（全部在应用侧接线，不改上游实现）：
   - 实体/蓝牙键盘按键完全没有入口；
   - 系统输入法直连（`onCheckIsTextEditor`/`InputConnection`）在生产路径从未启用；
   - Windows host `touch:false` 时两指操作退化，第二根手指被丢弃；
   - 双指滚动未实现；
   - 指针捕获期间本机光标未隐藏。
3. 新增一条同提交的云端验证：真实 Windows 被控端在 `windows-2022` 重新执行生命周期与 OS 协议输入，冻结对外 offer；同一提交的正式 Android APK 在 KVM AVD 上把该 offer 送入正式启动配置/能力校验/输入映射，并走正式 `InputConnection` 提交文本。
4. **未覆盖（必须明说）**：AVD 与 Windows 之间的实时视频、音频、输入传输没有在云端跑通；没有真实 Tailscale 账号或新 secret；没有真机触摸注入到 Windows（Sunshine 需要虚拟 HID 触摸设备才会发布 pen/touch 能力，当前 Windows host 配置为 `native_pen_touch = disabled`，客户端能力 `touch:false` 与此一致）。因此本报告不把“合同一致”说成“真实安卓连 Windows 全链路通过”。

## 1. 用户路径逐步核对（文件与行号）

调用链缩写：Android UI → `MediaCoordinator` → `AndroidMediaPort` → `engine/ffi` 的 Android assembly → `engine/media-client`（upstream `moonlight-common-c` C ABI）→ QUIC/Tailnet `GameStreamProxy` 六通道 → Windows host（upstream Sunshine）。

### 1.1 手机登录
- 账号与登录：`app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:181`（`login`），控制面请求在 `AccountControl.kt`。
- 登录本身不涉及媒体通道；媒体授权由控制面 `media_authorized` 下发。

### 1.2 看到 Windows 设备并连接
- 设备列表：`domain/DeviceLibrary.kt` / Phone UI。
- 发起连接与等待对方批准：`domain/ConnectionStore.kt:176`（`connectTarget`），`ConnectionStore.kt:110`（`awaiting_approval` 状态），批准后 `ConnectionStore.kt:381` 读取 `media_authorized` 的授权对象。
- 结论：真实控制面接线，非占位。

### 1.3 Windows 端批准与配对
- 授权对象进入媒体层：`androidApp/.../media/MediaCoordinator.kt:129`（`begin`），`AndroidMediaPort.kt`（`start`）等待引擎返回 offer。
- 配对（客户端）：`engine/media-client/src/session.rs:286-324`：`revalidate_pairing` → `pairing::arm`（等待 `pair.armed`，30s）→ `client.pair(&pair_request)` → `completed`。
- 配对（Windows 被控端）：`engine/host/windows/src/pairing.rs:23`（`arm`）、`:56`（`check_pin`）；PIN 由 host 生成并经控制面弹窗展示。
- 结论：使用 upstream 挑战/校验实现；PIN 不进入命令行或日志。

### 1.4 视频
- Android 端 Surface 与启动：`AndroidMediaContent.kt`（`AndroidView` 挂载 `AndroidMediaView`）→ `MediaCoordinator` 取 offer、`MoonlightCapabilities.modeEvidence()`（真实 MediaCodec 查询）→ `StreamConfigurationPolicy` 生成 start 配置 → 引擎 `media.start`。
- 编码/解码：upstream `moonlight-common-c` 协商 + 平台 MediaCodec（`engine/client/android/java/...` 与 vendored moonlight-android 渲染）。
- Windows 被控端：`engine/host/windows/src/worker.rs:477`（`finish_ready`）发布 `HostPrepared`，`worker.rs:214` 填入 `input_capabilities(true)`；编码为 H.264 8-bit SDR，上限 1280x720，帧率取实际编码器探测值。
- 结论：真实接线；云端合同验证见第 3 节。

### 1.5 输入回传
- 触摸/鼠标：`AndroidMediaView.onTouchEvent` → `ClientInputMapper.motion` → `MediaCoordinator.enqueueInput` → `media.input` → `engine/media-client/native/client_bridge.c`（校验）→ `input.c` → `LiSendMousePositionEvent` / `LiSendMouseMoveEvent` / `LiSendMouseButtonEvent` / `LiSendHighRes*ScrollEvent`。
- 实体键盘：本次修复前 `AndroidMediaView` 没有任何按键入口；`ClientInputMapper.key()` 只能被 IME 的 `sendKeyEvent` 调到。修复后 `dispatchKeyEvent` 直接送入正式输入通道。
- 文字：自绘键盘面板的“输入法”页（`RemoteKeyboardPanel.kt` 的 `ImeKeyboard`）经 `RemoteInputController.text` → `UiInputSender` → `media.input` 的 `utf8_text`；本次同时把系统输入法直连接到 `AndroidMediaView` 的 `InputConnection`。
- 键位映射/组合键：`RemoteKeyboardPanel` 的电脑键盘/快捷键页 → `UiInputSender`。
- 结论：鼠标、按键、文字均真实接线；触摸在 Windows 上受 host 能力限制（见 2.3）。

### 1.6 声音
- Windows host：`engine/host/windows/src/audio.rs` 探测 WASAPI；有可用端点时发布 stereo/48000，否则只发布 `muted`。
- Android 播放：`engine/client/android/java/io/github/chenming0v0/oreach/media/client/AudioOutput.java` / `SessionAudioOutput.java`（AudioTrack）。
- 结论：真实接线；本次云端验证只覆盖 host 侧音频能力发布（实际为 `muted`），未播放真实音频。

### 1.7 断开
- Android：`AndroidMediaPort.release`（`:103`）→ `coordinator.stopAndAwait()`；引擎发送 `media.stop`，`input.c` 的 `release_inputs` 释放所有按键/按钮/触摸并 `LiStopConnection`。
- Windows host：`worker` 停止 Sunshine 子进程并清理端口。
- 结论：真实接线；云端 lifecycle 用例覆盖 stop/cleanup 与父进程崩溃清理。

## 2. 修复的真实缺陷

| # | 缺陷（来源） | 位置 | 修复 | 验证 |
|---|---|---|---|---|
| 1 | 实体/蓝牙键盘没有入口，按键永远到不了 host（526 表 2 #3） | `androidApp/.../media/client/AndroidMediaView.kt` | 覆写 `dispatchKeyEvent`，DOWN/UP 都送 `input.key(event)`；host 未声明的 BACK/HOME 仍交回系统 | `AndroidMediaViewPointerCaptureTest.physicalKeyEventsReachProductionInputChannel`（云端 AVD） |
| 2 | 系统输入法未直连：`onCheckIsTextEditor` 依赖 `textMode && capabilities.text`，正式路径从不设置 `textMode`（526 表 2 #4） | `AndroidMediaView.kt`、`AndroidMediaContent.kt`、`RemoteMediaSlot.kt`、`RemoteSessionContract.kt` | 新增 `RemoteSurfaceOptions.textInput`：输入法页打开且可控制时设为 true；`AndroidMediaView.setDirectTextInput` 设置 `textMode`、请求焦点并 `showSoftInput`，IME 的 `commitText` 走正式 `input.text`；输入法页打开时只放行文本/按键，指针仍被 `nativePointerEnabled=false` 关闭 | `AndroidMediaViewPointerCaptureTest.directTextInputConnectsImeAndSendsCommittedText`；`MediaClientUserPathTest` 改走真实 `InputConnection.commitText` |
| 3 | host `touch:false` 时直接触摸退化为单指鼠标，第二根手指被丢弃（526 表 2 #8/#9） | `ClientInputMapper.kt` | 两指按下时撤销单指已按的左键并进入滚动；双指中点位移按上游 `RelativeTouchContext` 的阈值 25px、倍率 5 发 `wheel`；滚动结束后剩余触点不再移动/点击，直到全部抬起 | `ClientInputMapperTest.twoFingerScrollOnDirectTouchUsesWheelAndSuppressesTap` |
| 4 | 双指滚动未实现（526 表 2 #10） | `ClientInputMapper.kt` | 同上；触控板模式同样生效 | `ClientInputMapperTest.twoFingerScrollOnTrackpadUsesWheelWithoutClick` |
| 5 | 指针捕获期间本机光标未隐藏（526 表 2 #16） | `AndroidMediaView.kt` | 捕获确认时 `pointerIcon = TYPE_NULL`，退出捕获/分离时恢复 `TYPE_DEFAULT` | `AndroidMediaViewPointerCaptureTest.pointerCaptureHidesLocalCursor` |

补充说明：
- 没有改 `engine/media-client/native/input.c` 的 touch 分支（527 号方向由另一代理处理）；本次只改 Android 手势层，因此不存在与该分支的冲突。
- 真多点触摸/触控笔仍不可用：Sunshine Windows 只有在 `native_pen_touch` 打开且虚拟 HID 报告触摸屏/笔板能力时才发布 `LI_FF_PEN_TOUCH_EVENTS`；当前 Windows host 明确 `native_pen_touch = disabled` 且 offer `touch:false`。把 offer 的 `touch` 改成 true 会与 upstream 实际能力不符，属于谎报，未做。当前行为是“单指鼠标 + 双指滚轮”，与 host 声明一致。
- 同 526 表 2 #5：文字输入原本经自绘面板整段发送，已接通；本次让系统 IME 可直连，但面板方式仍保留为回退。

## 3. 云端验证

### 3.1 为什么不做真正的 AVD ↔ Windows 互通

- 两个 GitHub-hosted runner（Linux KVM AVD 与 Windows）不在同一 UDP 路径，也没有共同的 tailnet/rendezvous；把两端放进同一个 QUIC/Tailnet 会话需要真实 Tailscale 账号、可部署的 relay 或新的长期 secret，均违反本次任务约束。
- tsnet 的 `testcontrol` 只能在同一进程/同一 run 内使用，不能跨 runner。
- 因此采用任务书允许的务实方案：**同提交**的真实 Windows 被控端与真实 Android APK，对同一份 host 对外合同做逐项校验；并明确标注不覆盖实时媒体传输。

### 3.2 验证结构

1. **Producer**：在 `codex/android-to-windows` 上手动运行现有 `media-control2.yml`（`interactive=false`，不跑 90 分钟的交互媒体作业）。它构建同提交的：
   - `media-native-clients-<run>-<attempt>`（客户端 DLL/exe，含三通道输入编码）；
   - `media-windows-sunshine-<run>-<attempt>`（固定 Sunshine 738edb6 的 Windows 包）；
   - `media-host-tools-<run>-<attempt>`（`windows-host-harness.exe`、`oreach-host-os-window.exe`）；
   - `media-android-client-<run>-<attempt>`（正式 debug APK 与 androidTest APK）。
2. **Consumer**：新 workflow `.github/workflows/android-windows-control2.yml`（手动，输入 producer run id）：
   - `windows-host-contract`（`windows-2022`）：按显式 producer SHA/run/attempt 下载并校验产物（`producer_bundle.py`），在真实交互桌面跑 `run_lifecycle.py`（真实 Sunshine 启动、`unicode_ready` 的 `HostPrepared`、stop/cleanup、端口占用、父进程崩溃清理）和 `run_protocol_os.py`（真实 host + 公共 client ABI + OS 窗口，至少 30 秒的输入/协议检查），然后用 `windows_host_offer.py` 冻结对外 offer 并交叉校验 lifecycle 与 protocol-os 两次 `HostPrepared` 的对外合同逐项一致（证书指纹除外）。
   - `android-offer-conformance`（KVM AVD）：安装 producer 的同提交 APK，用 `-e offerBase64` 把真实 offer 送进 `WindowsHostOfferConformanceTest`，在设备上执行正式启动配置与输入映射。
3. **Gate**：汇总结果并在 summary 里写明覆盖/未覆盖。

### 3.3 逐项校验内容（真实 offer → Android 正式代码）

`windows_host_offer.py` 对真实证据检查：
- `protocol=gamestream`、`role=host`、loopback 端点、六通道与同一 base 的偏移；
- 64 位小写十六进制证书指纹；
- H.264 8-bit 能力覆盖 1280x720@30，且 `implementation` 非空、8-bit 不带 HDR；
- 输入能力：相对/绝对鼠标、按键、滚轮、原始键盘、文本、拖拽为 true；touch/tap/global_back/global_home/requires_accessibility 为 false；
- 音频模式集合合法（当前真实云 host 为 `muted`）；
- 同一 host 的 lifecycle 与 protocol-os 两次 `HostPrepared` 去除证书后逐项相等。

`WindowsHostOfferConformanceTest` 在 AVD 上：
- 用真实 offer 构造 `StreamStartAttempt`，调用正式 `AndroidStreamConfiguration.capability` + `StreamConfigurationPolicy.validateForStart`，要求 1280x720@30 可用（本机解码证据来自真实 MediaCodec 查询）；
- 校验 `StreamConfigurationPolicy.options` 生成的正式启动参数：1280x720、30fps、8000kbps、h264、8-bit、非 HDR、packet 1024、音频模式与 host 一致；
- 校验 display 尺寸、codec 上限与实现名；
- 把真实输入能力装进正式 `ClientInputMapper`，验证按键批次进入 `media.input` 的 JSON 形状；
- 不启动媒体会话，不冒充实时 A/V。

`MediaClientUserPathTest`（producer 的 `android-client` 作业）改为使用视图的真实 `InputConnection.commitText`，因此正式 IME 通道也进入真实端到端（本机假 host 夹具）链路。

### 3.4 运行与结果

- Producer run：<!-- PRODUCER_RUN -->
- Consumer run：<!-- CONSUMER_RUN -->
- 结果：<!-- RESULTS -->

### 3.5 明确未覆盖

- AVD 与 Windows 之间的实时视频/音频/输入传输（视频帧、AudioTrack 播放、输入实际注入 Windows 桌面）没有在同一云端会话内跑通；`windows-host-contract` 只跑 host 本机 loopback（真实 Sunshine），`android-offer-conformance` 只跑合同与输入编码。
- 真实 Tailscale/QUIC 网络路径、跨网络 NAT、延迟/丢包/带宽。
- 真机（ARM 手机、蓝牙键盘、真实触摸屏）与真实 Windows 桌面；需要在辰林的局域网按第 4 节自测。
- Windows 真多点触摸/触控笔：host 未发布 `LI_FF_PEN_TOUCH_EVENTS`，当前映射为单指鼠标 + 双指滚轮。
- 音频播放：host 在云端只发布 `muted`，未验证真实声音输出。
- 本次未启动媒体互连的替代对端来伪造通过；上述未覆盖项不得解读为已验证。

## 4. 真机自测清单（辰林，家庭局域网）

前置：
- 手机与 Windows 在同一局域网；Windows 防火墙允许应用/端口；两端使用本次分支构建的包。
- Windows 端先启动 Oreach 并保持“允许控制”；准备好 `%LOCALAPPDATA%` 下 host 私有状态目录的日志。
- 手机安装 debug APK；打开 `adb logcat`（过滤 `oreach`/`AndroidRuntime`/`MediaCodec`）或应用内日志。

步骤与预期：
1. 手机登录同一账号，进入设备列表 → 能看到该 Windows 设备在线。
2. 点连接 → Windows 端出现批准弹窗；拒绝一次应回到未连接；再次连接并批准。
3. 配对：首次连接出现 PIN；在手机输入 Windows 显示的 PIN → 成功；错误 PIN 应失败并允许重试。
4. 出画面：3–10 秒内出现 Windows 桌面；画面比例正确、无黑边拉伸；旋转手机/缩放窗口后画面仍居中。
5. 鼠标：单指直接触摸 = 绝对移动 + 点击；触控板模式 = 相对移动；右键模式点击 = 右键；双指上下滑 = 滚轮（本次修复项）。
6. 实体键盘：连接蓝牙键盘，输入字母/数字/回车/退格 → Windows 记事本出现相同字符；Ctrl/Alt/Win 组合键按预期（Win 键可能被系统占用，记录现象）。
7. 系统输入法：打开会话“键盘”→“输入法”页 → 系统软键盘应弹出并直接输入到远端；中文候选上屏后远端出现中文；关闭该页后软键盘收起，触摸恢复鼠标。
8. 声音：播放 Windows 上的音乐/视频 → 手机出声；调节手机音量应生效；静音后恢复。
9. 断开：手机点停止 → Windows 桌面立即停止接收输入，Sunshine 进程退出，端口释放；再次连接能重新出画面。
10. 异常：连接中锁屏/切后台/断 Wi-Fi → 应用应释放按键（不会在 Windows 留下按住的键），恢复后能重连。

失败时要抓的日志：
- 手机：`adb logcat -d > phone.log`（含 `oreach`, `AndroidRuntime`, `MediaCodec`, `AudioTrack`）；应用证据目录 `build/media-evidence/android-windows-offer/`（若用云端包）。
- Windows：Sunshine 私有日志（host 状态目录下 `sunshine-private.log`）、`oreach` 应用日志；`netstat -ano | findstr 48989` 查看端口占用。
- 记录时间点、手机型号/Android 版本、Windows 版本、是否蓝牙键盘、失败步骤编号。

## 5. 合入

- 真实修复：`<!-- FIX_SHA -->`
- 新增云端验证：`<!-- TEST_SHA -->`
- 报告：本文件所在提交
- 临时分支门禁提交（`<!-- TEMP_SHAS -->`）只用于本分支云端运行，最终提交已恢复为 `dev`/`main`；合入时以最终分支 tip 为准。

<!-- FINAL_TIP -->
