# 476 · 远控会话云端复验

正式提交 `e5f490122b56011a79d12943fbe6a6659926ddca`，Actions `46874934212` attempt `1`。范围为手机远控工具条、「操作」及子页、「键盘」，以及桌面远控窗口和控制中心。键位编辑及首次操控教学由 477 验收。

- `P` 为唯一原型根 `C:/Users/HEI/Desktop/MoFo-Remote(3)`，依据渲染源码及 `P/注意事项.md`。
- `R` 为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，`F` 为其中的 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`。正式文件和行号均由该工作树的 `git show e5f490122b56011a79d12943fbe6a6659926ddca:<文件>` 读取。
- `Q` 为本图包的 `qa/test-results`。核对 `build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 与 22 组对照清单及正式元数据的提交、运行、attempt 和共享源码散列。36 个原型依赖散列与本地原型一致。14 组手机图为 844×390，8 组桌面图为 1440×900，逐组核对单图与拼图两半、差异图尺寸及双方 ARIA。另核对 4 组同版合成输入单图。主对照使用 `remote-ui-no-media`，夹具直接挂载共享组件，包含渐变画面、空输入和停止回调。`R/.github/ui-parity/parity-states.spec.mjs:79`、`R/.github/ui-parity/ParityFixtures.kt:60`。

## 手机键盘与操作首屏

| 复验项 | 原型 | 固定提交 | 同版证据 |
| --- | --- | --- | --- |
| 输入法末排 | 空格 `[308,536)` 228 px，「中/英」`[616,710)` 与「回车」`[716,810)` 各 94 px。键重分别为 3.4、1.4、1.4。`P/js/phone-session.js:322`、`P/css/remote.css:1011` | 空格 `[308,537)` 229 px，两功能键边界及宽度相同。空格与任一功能键的宽度比从 2.43 到 2.44，权重已对齐。`F/session/RemoteKeyboardPanel.kt:264` | `landscape-remote-keyboard-ime` 两张原始 PNG，按 `y=345` 量键帽平直填色，坐标为左闭右开。 |
| 输入法第二排 | `a` 至 `l` 的外缘 `[69,775)`，跨度 706 px，占 776 px 外排的约 91%，键帽 73–74 px。`P/js/phone-session.js:328`、`P/css/remote.css:989` | 外缘、跨度、键帽宽度范围及 6 px 间隙均一致，最大单边偏差 1 px。`F/session/RemoteKeyboardPanel.kt:247`、`F/session/RemoteKeyboardPanel.kt:280` | 同组原始 PNG 在 `y=263` 量填色，外排参照 `[34,810)`。 |
| 操作线路摘要 | 卡片 `y=[90,147)`，高 57 px。「官方 · 打洞直连」完整一行，信号与延迟位居右侧。`P/js/phone-session.js:190`、`P/css/remote.css:603` | 卡片 `y=[88,145)`，高 57 px。「官方服务器 · 等待实际路径」完整一行，「待测速」与信号格在标题行右侧，保留箭头。`F/session/RemoteOperationPanel.kt:181`、`F/session/RemoteOperationPanel.kt:641`、`F/session/RemoteSessionModels.kt:41` | `landscape-remote-operation` 双图 `x=682` 的卡片上下缘、正文及正式 ARIA 第 12 行、原型 ARIA 第 18 行的线路按钮。 |
| 「显示」在首屏 | 所在卡片从 `y=356` 开始，「显示」字形完整落在 `y=375–387`。`P/js/phone-session.js:205`、`P/css/remote.css:544` | 所在卡片从 `y=355` 开始，首屏露出 35 px，标题同样完整。`F/session/RemoteOperationPanel.kt:110`、`F/session/RemoteOperationPanel.kt:269` | 同组双图 390 px 高，滚动与点击见「显示」轨迹。 |

**「显示」真点成立。** `Q/parity-states-landscape-operation-display/interactions.jsonl:1` 打开操作，可信按下在 `(808,68.5)`。第 3–4 行于 `(639,254)` 发出可信滚轮 `deltaY=260`。第 5–7 行显示侧板 `scrollTop=195`，目标「显示」边界 `x=484,y=160,w=276,h=50`，可信按下 `(622,185)` 落在行中。轨迹附件与 `interactions.jsonl` 字节一致。随后同用例双图和 ARIA 显示子页标题、返回、帧率及画质区，原型也沿实际行点击进入。`P/js/phone-session.js:228`、`P/js/phone-session.js:483`、`F/session/RemoteOperationPanel.kt:129`、`F/session/RemoteOperationPanel.kt:376`、`R/.github/ui-parity/parity-states.spec.mjs:212`。

**键盘可达与发送。** `landscape-remote-keyboard`、`-pc-page-2`、`-ime`、`-keys` 覆盖三个标签及电脑键盘两页。`Q/parity-states-landscape-remote-keyboard/interactions.jsonl:3` 记录第 2 页 `(439,372)` 可信按下，后帧出现 `F1` 和第二页指示。两组 `landscape-component-text-*` 都有可信文本输入及发送按下；接受后清空且「发送」变灰禁用，拒绝后「演示草稿」仍在且「发送」蓝色可重试。片段支持合成回执下的状态，正式桥以本地接受回执判定清稿。原型输入法是键帽回显示意。`P/js/phone-session.js:321`、`P/js/phone-session.js:551`、`F/session/RemoteKeyboardPanel.kt:193`、`F/session/RemoteSessionModels.kt:226`、`F/integration/UiRemoteInputBridge.kt:50`。

## 桌面窗口与控制中心

- `desktop-remote` 双图均有 42 px 顶栏、设备标签、信号/计时、右下统计和窗体操作区。正式基础 ARIA 第 7–9 行具名「最小化远控窗口」「最大化远控窗口」「关闭远控窗口」，前两项在夹具禁用。原型最小化及退出有动作，最大化图标为静态。`P/js/session.js:69`、`P/css/desktop.css:1052`、`F/desktop/DesktopRemoteWindow.kt:67`。
- `desktop-remote-center` 两侧主菜单宽约 230 px，顶部 `y=42`，锚在按钮右缘下方。实际检查 `route/image/window/volume/shield/cube` 六组子图及 ARIA，确认六项均打开对应左侧子菜单，「全屏」「最小化到后台」「退出远控」是直接动作。主图未出现因遮罩新增的无名按钮。`P/js/desktop-shell.js:178`、`P/css/desktop.css:983`、`F/session/RemoteControlCenter.kt:96`、`F/session/RemoteControlCenter.kt:148`、`F/session/RemoteControlCenter.kt:270`。
- `Q/parity-states-desktop-remote-components-and-control-center/interactions.jsonl:1` 记录 `(1260,21)` 真点及六项 `(1193,67/105/143/181/219/257)` 可信按下。第 21–26 行给出 `Esc`、重开和 `(20,450)` 真点空白，云端断言两次关闭均移除菜单。「悬停也能展开」有正式源码与原型 CSS，正式这组六个子页的取证路径为点击。`P/js/app.js:319`、`P/css/desktop.css:1037`、`F/session/RemoteControlCenter.kt:85`、`F/session/RemoteControlCenter.kt:227`、`F/session/RemoteSessionModels.kt:297`、`R/.github/ui-parity/parity-states.spec.mjs:136`。

## 实差与协同

| 位置 | 原型表现 | 固定提交与用户影响 | 类型与归口 |
| --- | --- | --- | --- |
| E16 · Windows 远控标题栏还原 | 远控顶栏只画静态最大化符号。`P/js/session.js:88` | 正式原生回调在 `Maximized` 与 `Floating` 间切换，已最大化时再按会还原。共享按钮始终把图标画成 `max`，读屏仍念「最大化远控窗口」。读屏用户无法从名称判断点击会还原。`desktop-remote-app.aria.yml:8` 证实初态名称，最大化态误标由固定源码确认。`F/desktop/DesktopRemoteWindow.kt:96`、`F/integration/UiFormalRemoteMount.kt:150`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:16` | 状态缺失，直接影响读屏。需把窗口状态投影到按钮名称和图标。 |
| E10/E13 · Windows 会话窗口与后台恢复 | 画面、控制中心、统计在同一窗口。最小化回设备页，点设备画面恢复。`P/js/session.js:79`、`P/js/session.js:243`、`P/js/desktop-pages.js:60` | 正式控制层内显示「显示画面窗口」，媒体由独立窗承载。最小化操作设置控制宿主的系统最小化状态，源码没有该动作回设备页的导航。用户操作画面和操作控制层依赖两个窗口。`F/desktop/DesktopShell.kt:147`、`F/desktop/DesktopRemoteWindow.kt:104`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:111`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsMediaContent.kt:19`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:16` | 功能模型不同，一眼可见。需窗体与媒体呈现协同。两窗在最小化时的同步表现缺证。 |
| E01/E31 · 两端会话内线路 | 原型模拟当前会话换线，手机自建线路支持点「改走中转」。`P/js/session.js:204`、`P/js/session.js:259`、`P/js/phone-session.js:210`、`P/js/phone-session.js:259`、`P/注意事项.md:239` | 正式候选只给下次连接保存，可标「当前在用」「下次已选」，当前视频路径保持原样。「改走中转」固定禁用，连接抖动时无法在会话内手动切换。图包只覆盖 `landscape-remote-operation-line`、`desktop-remote-center-route` 的空列表及 `-more` 的官方线路禁用。`F/session/RemoteOperationPanel.kt:317`、`F/session/RemoteOperationPanel.kt:528`、`F/session/RemoteControlCenter.kt:296`、`F/session/RemoteSessionModels.kt:82`、`F/integration/UiFormalRemoteMount.kt:118` | 功能模型不同，一眼可见。会话内换线需要传输迁移和对端回执。 |
| E04 · 两端诊断统计与线路 RTT | 原型渲染传输、帧率、码率、延迟、丢包和分辨率，手机另有网络类型。`P/js/session.js:53`、`P/注意事项.md:113` | 正式统计挂载只供实际呈现 FPS，其余列显示待采集/待测速，手机缺网络类型。桌面信号和手机线路卡也读该空 RTT，用户不能据它们判断实时延迟。授权路径匹配时操作卡副标题可显示「打洞直连」或「中转」。`F/integration/UiRemoteProjection.kt:17`、`F/integration/UiRemoteProjection.kt:55`、`F/session/RemoteSessionContract.kt:85`、`F/desktop/DesktopRemoteWindow.kt:64`、`F/session/RemoteOperationPanel.kt:205` | 状态缺失，一眼可见。需接当前媒体目标的统计；原型样例数值及两侧占位背景不计。 |
| E02/E03/E33 · 手机显示、桌面画质 | 两端自定义码率 2–500 Mbps，对数中点约 32 Mbps。手机还呈现多显示屏、缩放与防遮挡。`P/注意事项.md:16`、`P/js/session.js:28`、`P/js/session.js:208`、`P/js/phone-session.js:228` | 正式已区分保存下次、按下次值估算和有能力时应用当前流。实际滑块按双端能力及 2–20 Mbps 策略限幅，原画 30 Mbps 无法启用；手机显示屏信息未提供，缩放和防遮挡禁用。`-operation-display` 与 `-center-image` 是无回调的配置外壳；实际能力路径由源码确认。`F/session/RemoteOperationPanel.kt:376`、`F/session/RemoteNextStreamControls.kt:27`、`F/session/RemoteNextStreamControls.kt:67`、`F/session/RemoteCurrentStreamControls.kt:17`、`F/session/RemoteControlCenter.kt:366`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/StreamConfigurationPolicy.kt:8` | 功能模型不同，一眼可见。需配置预算、平台和对端协同；保留真实能力门槛。 |
| E21/E23/E24 · Android 方向与小窗 | 原型进入远控即切横屏，可切到应用内小窗后点回画面。`P/注意事项.md:130`、`P/js/phone-session.js:400`、`P/js/phone-session.js:514` | 「旋转屏幕」固定禁用，当前 Android 挂载未接远控专用方向切换。小窗走系统 PiP，设置页「后台运行自动进入小窗」固定禁用。`-operation-pipset` 可达并显示快捷砖开关，进出系统 PiP 待验。`F/session/RemoteOperationPanel.kt:168`、`F/session/RemoteOperationPanel.kt:577`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:93`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidRemotePlatform.kt:37`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidPipWindow.kt:32` | 功能模型不同，一眼可见。需 Activity 方向及小窗呈现协同。 |
| E16/E17/E18/E34/E35 · 其他控制能力 | 原型有自适应、1:1、小窗及三项安全切换，手机有外设状态与麦克风。`P/js/session.js:218`、`P/js/phone-session.js:251` | Windows 共享挂载未提供 1:1/窗口小窗和安全策略，Android 外设状态未提供、麦克风禁用。`-center-window`、`-center-shield`、`-operation-periph` 与固定源码一致。桌面声音和观看在原生实时链按各自能力开启，本次中心图仅有不可用态。`F/session/RemoteControlCenter.kt:389`、`F/session/RemoteControlCenter.kt:427`、`F/session/RemoteOperationPanel.kt:481`、`F/integration/UiFormalRemoteMount.kt:103` | 状态缺失，一眼可见。需平台或被控端能力、实际授权及回填。 |
| E30 · 手机操作侧板材质 | 侧板底色随背后画面做模糊和饱和处理。`P/css/remote.css:499` | 正式为半透明深灰渐变，缺随背后画面模糊的效果。`landscape-remote-operation` 及子页可见面板自身色差；真实画面下的对比度缺证。`F/session/RemoteOperationPanel.kt:74`、`F/session/RemoteSessionModels.kt:307` | 颜色与样式，细看可见，属界面。 |

## 关键缺证

- **手机状态闭环。** 已看 `landscape-remote-operation-{line,display,periph,more,pipset,hidebar,sys}` 及两张工具轨底图。工具轨四个控件同屏，真点可达「操作」「键盘」和所列子页。图包仍缺「显示桌面」与「展示所有窗口」的执行结果，「退出远控」确认、取消及断开后的状态，Android 系统返回逐层收起、竖屏进入/返回、观看及恢复、全屏返回、左侧热区按住/释放、全局隐藏后真点小圆钮、PiP 进入/恢复/关闭、断线/重新选线后的状态。退控确认与返回优先收层已接，重连准备先等待旧会话释放。`P/js/phone-session.js:410`、`P/js/phone-session.js:515`、`P/js/phone-session.js:587`、`F/session/RemoteSessionScreen.kt:83`、`F/session/RemoteSessionScreen.kt:147`、`F/session/RemoteSessionScreen.kt:267`、`F/session/Controls.kt:463`、`F/phone/PhoneSessionBack.kt:11`、`F/integration/UiActions.kt:141`。
- **正式输入、显示和线路。** `landscape-component-{mouse-buttons-only,wheel-only}` 证明独立的鼠标键/滚轮门控能投影到界面。缺真实对端键鼠、文本和组合键接收、停止后释放、观看隔离、帧率与可听音量回执。缺非空当前/下次候选、实际直连或中转与非空 RTT，以及两端自定义滑块连续拖动、保存、应用当前流和错误回执。`F/integration/UiRemoteInputBridge.kt:10`、`F/integration/UiRemoteInputBridge.kt:70`、`F/session/RemoteNextStreamControls.kt:79`、`F/integration/UiFormalRemoteMount.kt:132`。
- **Windows 原生窗体。** 本轮桌面 8 组均为深色共享组件，缺主窗最大化→还原的真实名称及图标、最小化→恢复同一会话、全屏进/退、真实声音/观看、标题栏/控制中心关闭与停止失败后的原生动作证据。控制中心 `Esc` 与外点已在浏览器覆盖。`F/desktop/DesktopRemoteWindow.kt:92`、`F/desktop/DesktopRemoteWindow.kt:110`、`F/session/RemoteControlCenter.kt:178`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:16`。

两处手机布局修订及「显示」路径通过本轮复验。Windows 最大化态的还原语义仍有实差，且关键会话状态缺同版动态证据，476 整区未通过。

FAIL
