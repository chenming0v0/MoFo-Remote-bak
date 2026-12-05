# 476 · 双端远控会话与控制／键盘面板独立复验

**结论：FAIL。** 手机操作侧栏的线路副标题在本轮画面完整，输入法空稿灰／可用蓝有像素证据，桌面窗口三动作具名、控制中心 Esc／外点收起均有同版证据。横屏「显示」取证在点击前失败，没有进入图或子页滚动证据；发送待态禁用有断言、灰色无待态实帧。另有输入法键排缩进及 Windows 最大化后动作名称的差异。

## 版本与证据

- 只用 [Actions 46840470007 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46840470007/attempts/1) 和固定提交 `3ec11ab5f4b1baa1cf15e7665ca8da2adfff1188`。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json`、21 份对照记录、25 份截图元数据的提交、运行号和 attempt 一致。固定提交的 184 个 `commonMain` 文件逐项匹配 `build/diagnostics/shared-source-before.json`，汇总 SHA-256 为 `232f8dc40f7810315a5d89d4321278010aa3dca3235eeae9f47315d4054fd097`；原型 36 个 HTML 依赖的 SHA-256 全部匹配对照清单。
- `P/` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R/` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，正式源码行号来自固定提交的 `git show`；`F/` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`；`E/` = 本原稿所在目录下的 `qa/test-results`。规则参见 `P/注意事项.md:16`、`:113`、`:133`、`:239`。本区覆盖会话、操作、键盘与窗口，不含连接前的设备选线、键位编辑及首次引导。
- 21 组对图逐像素核实为左原型、右正式，都是 `remote-ui-no-media`：手机 13 组，单侧 `844×390`；桌面 8 组，单侧 `1440×900`。另有 4 张合成能力／回执单图。`E/results.json` 分区相关用例 13 成功、1 失败（`landscape operation display`，retry 0）。上述 14 组 `demo-dto.json` 各只有一次 `preview.stream_configuration/snapshot`，没有真实媒体或输入 DTO。
- 目视 8 组：`landscape-remote-operation-pair.png`、`landscape-remote-operation-line-pair.png`、`landscape-remote-keyboard-ime-pair.png`、`landscape-component-text-accepted.png`、`landscape-component-text-rejected.png`、`desktop-remote-pair.png`、`desktop-remote-center-pair.png`、`desktop-remote-center-image-pair.png`。其余状态用对应 ARIA、截图元数据、指针／滚轮日志和云端断言核验。

## 手机：会话与操作面板

| 页面／状态 | 原型与固定实现 | 本轮取证与判定 |
| --- | --- | --- |
| 横屏会话／工具条 | `P/js/phone-session.js:135`、`:168`、`P/css/remote.css:232`、`:449`；`F/session/RemoteSessionScreen.kt:124`、`:163`、`:329`，`F/session/RemoteToolbar.kt:218`。 | 左侧统计、右侧 72 宽工具条、操作／键盘／显示桌面／展示所有窗口四入口、16:9 画面槽均有对应；`landscape-remote-operation-base` 和 `landscape-remote-keyboard-base` 留图／ARIA。操作和键盘以可信点击打开。显示桌面、展示窗口走 `Win+D`、`Win+Tab`，本轮没有远端执行证据。原型壁纸和任务栏是示意。 |
| 操作主面板／线路副标题 | `P/js/phone-session.js:176`、`:190`，`P/css/remote.css:592`、`:610`；`F/session/RemoteOperationPanel.kt:162`、`:183`、`:203`，`F/session/RemoteSessionModels.kt:48`。 | `landscape-remote-operation-pair.png` 右侧卡片完整显示「官方服务器 · 等待实际路径」，末尾「路径」换行可读，未出现省略，右侧信号与「待测速」可辨。`E/parity-states-landscape-operation-line/interactions.jsonl:3` 的卡片为 `(484,88,276,74)`，第 4–5 行命中 `(622,125)` 打开线路页。此项通过未知传输态；直连／中转分支见 `F/integration/UiRemoteProjection.kt:17`，这次未拍真实分支。`landscape-remote-operation-app.aria.yml:12`、`:18` 核到完整卡片和具名「显示鼠标按键」开关。 |
| 线路（已在会话内） | `P/js/phone-session.js:210`、`P/注意事项.md:239`；`F/session/RemoteOperationPanel.kt:314`、`F/session/RemoteSessionModels.kt:253`。 | `landscape-remote-operation-line-pair.png` 和该组 ARIA 确认可进入、有「返回」及空线路说明；正式件明确「暂无可选线路」。非空列表、已确认传输和选择后的回填缺本轮证据；功能模型差异见 M2。 |
| 显示 | `P/js/phone-session.js:228`、`P/css/remote.css:544`；`F/session/RemoteOperationPanel.kt:110`、`:269`、`:373`、`:410`。 | **关键缺证 G1。** 源码有 `verticalScroll` 与路由，不能替代进入画面、页内滚动和控件取证。 |
| 外设 | `P/js/phone-session.js:251`；`F/session/RemoteOperationPanel.kt:478`。 | `landscape-remote-operation-periph` 有对图；日志第 3–7 行为可信正向滚轮 `+260` 后命中「外设」`(622,236)`。ARIA 显示手柄／键盘／鼠标「状态未提供」，麦克风和快捷栏开关具名、禁用。原型画的是示例未连接与本地开关。 |
| 更多 | `P/js/phone-session.js:259`；`F/session/RemoteOperationPanel.kt:510`。 | `landscape-remote-operation-more` 有对图、可信进入。ARIA 核到网络状态「待测速」，「改走中转」禁用并给出官方不中转说明；下级入口含「小窗模式」「自动隐藏工具栏」和高级选项。没有经自建或 Tailscale 实际切换的录证。 |
| 小窗模式／自动隐藏工具栏 | `P/js/phone-session.js:280`、`:291`、`:423`；`F/session/RemoteOperationPanel.kt:574`、`:598`，`F/session/RemoteSessionScreen.kt:149`。 | `landscape-remote-operation-pipset` 和 `-hidebar` 两组均有可信点击 `更多 → 子页`、对图及具名「返回」。小窗入口、后台自动 PiP 分别标明不可用，快捷栏显示开关为选中；自动隐藏有三种选项，父页摘要「按键映射启用时」完整。本轮仅覆盖页面和默认状态，未点三档或恢复小窗。 |
| 系统快捷操作／返回退出 | `P/js/phone-session.js:303`、`:313`、`:515`、`:573`；`F/session/RemoteOperationPanel.kt:616`，`F/session/RemoteSessionScreen.kt:86`、`:206`、`:266`，`F/session/Controls.kt:463`。 | `landscape-remote-operation-sys` 正向滚轮后可信进入，ARIA 见锁定、任务管理器及禁用的重启／关机。二级页返回目标、系统返回先关键盘／面板、退出确认「取消／退出」及停止等待／重试入口可从源码核到；未取可信的退出、停止中、失败重试和确认弹窗帧。 |

**G1 · 横屏显示缺证（阻塞，取证脚本可单改）。** `E/parity-states-landscape-operation-display/interactions.jsonl:3`–`:12` 中目标行 `y=372，高 50`，视口到 `y=390`，仅露 18 px。可滚的是 `(472,0,300,390)` 面板（`scrollHeight=602`），脚本把可见卡片「显示外设更多」选为区域，在 `(622,381)` 收到三次可信 `deltaY=-76`；实际容器从 `scrollTop=0` 未移动，目标坐标不变，未发出对「显示」的点击。`E/results.json` 的失败栈为 `interactions.mjs:76 → parity-states.spec.mjs:226`；`failure.aria.yml:19` 仍是主面板，目录无显示页 PNG、对照记录或子页滚动日志。同版 `parity-states-landscape-operation-more/interactions.jsonl:3`–`:11` 在同一主面板以 `+76` 滚到 `0→76→152`、命中「更多」，外设用例也正向滚到目标。已定位本次证据中断在列表揭示方向，不能据此判正式页面滚不动。补证应在真实滚动容器内正向滚到「显示」后点击，录下子页上下滚动位置与首尾帧，再核预设／自定义码率。

## 手机：键盘与输入状态

- **三页与翻页。** `P/js/phone-session.js:320`、`:339`、`:357` 与 `P/css/remote.css:758` 对应 `F/session/RemoteKeyboardPanel.kt:106`、`:182`、`:465`；同版四组键盘帧／ARIA 有输入法、快捷键、电脑键盘两页及收起入口。`E/parity-states-landscape-remote-keyboard/interactions.jsonl:1`–`:10` 记录开键盘、点第二页 `(439,372)`、切输入法及快捷键，固定 `R/.github/ui-parity/parity-states.spec.mjs:178`、`:190` 同时核第二页 `F1`。组合键模式及非组合键按完清修饰键可静态核；真实发送、切页释放、收起后输入状态未由该组验证。
- **初始／成功后空稿灰与有稿可用蓝已证。** 原型 `P/js/phone-session.js:322`、`:551` 的输入法是按键回显示意（`P/css/remote.css:965`），未提供草稿「发送」控件。正式 `F/session/RemoteKeyboardPanel.kt:193`、`:218`、`:228` 增加系统输入字段和发送，只有具备文本能力、有稿且不在等待才使用蓝色／可点。以未缩放正式 PNG 的 `x=358..386, y=150..172` 取发送字样亮端 RGB：默认 IME 空稿和 `text-accepted` 清稿为 `(135,135,135)`，`text-rejected` 保稿可重发为 `(52,129,253)`。对应 ARIA 第 6–7 行分别为灰态「发送」禁用和蓝态「发送」可用；颜色区分可见。
- **发送中语义已证，灰色缺实帧（G2）。** 两个 `E/parity-states-landscape-synthetic-receipt-text-*` 的日志第 6–10 行显示真实指针聚焦、可信 `beforeinput`（4 字）、命中发送 `(372.5,161.5)`。固定 `R/.github/ui-parity/ParityFixtures.kt:47` 延迟 900 ms 返合成结果；`parity-states.spec.mjs:109`–`:120` 在拒绝用例断言「发送中…」禁用，再核拒绝保稿／恢复按钮，接受用例核清稿／禁用。抓图都在回执后。固定 `F/session/RemoteKeyboardPanel.kt:197`、`:228` 确认待态与空稿同用 `Color.Gray`，`RemoteSessionModels.kt:216`、`:222` 确认回执前禁重复提交且成功只清同一稿代次；没有待态 PNG，宜在回执前补一帧与 ARIA 配对。合成回执不代表引擎收件或对端落字。
- **虚拟鼠标按能力拆分。** 对照 `P/js/phone-session.js:135`、`:152`、`:587`，固定 `F/session/RemoteSessionScreen.kt:407`、`:428`、`:443`、`:494` 按能力拆出左右键与滚轮、观看态抑制鼠标。两张合成能力单图的 ARIA 第 1–2 行分别只见「鼠标左键／鼠标右键」和「向上滚动／向下滚动」，另一组按钮不存在（固定 `parity-states.spec.mjs:124`–`:132`）。两用例只断言控件，未点击向远端发送；触屏／指针、左侧第一热区切右键与松手恢复另缺真实动作。

## 桌面：窗口与控制中心

- **窗口三动作具名通过。** `P/js/session.js:79`、`:88`、`P/css/desktop.css:1052`、`:1120` 对应 `F/desktop/DesktopRemoteWindow.kt:69`、`:92`、`:96`、`:100`，有标题、信号／计时、右下统计、控制中心。`E/parity-states-desktop-remote-components-and-control-center/desktop-remote-app.aria.yml:7`–`:9` 与打开版均有「最小化远控窗口」「最大化远控窗口」「关闭远控窗口」；前两项在夹具禁用。这验证名称，不证明 Windows 放大、最小化或恢复的动作。固定源码还存在最大化后名称不随动作变更，见 UI2。
- **外点与 Esc 通过，遮罩无新增按钮。** `P/js/desktop-shell.js:178`、`:190`、`P/js/app.js:319`、`:330` 用非按钮遮罩和 Esc 关闭；`F/session/RemoteControlCenter.kt:92`–`:105` 用焦点容器处理 Esc、非语义按钮的 `pointerInput` 处理外点，`DesktopRemoteWindow.kt:61`、`:105` 在菜单打开时约束输入。开关前后 ARIA 的裸 `button` 均只在第 3、5 行，固定用例 `parity-states.spec.mjs:140`–`:147` 断言数量不增，两个是标题栏原有的加号／语音占位（`DesktopRemoteWindow.kt:77`、`:83`），不是遮罩。桌面组 `interactions.jsonl:21`–`:26` 有 `Escape` 调用、可信 Canvas `keyup`，重开后从菜单区域之外 `(20,450)` 实点且记录可信 Canvas `pointerdown`；固定用例第 157–165 行两次均断言「画质」节点消失，中间断言重开成功。

| 控制中心状态 | 原型与固定实现 | 本轮证据／判断 |
| --- | --- | --- |
| 一级与子菜单展开 | `P/js/session.js:192`、`P/css/desktop.css:983`；`F/session/RemoteControlCenter.kt:106`、`:138`、`:230`。 | `desktop-remote-center-pair.png` 一级九项及画质左展布局可对；`interactions.jsonl:3`–`:20` 有六个具名入口命中的坐标及可信指针，每一项有对图／ARIA。原型用悬停取图，正式用例用指针点击（会移动指针）；未单独隔离纯悬停路径。 |
| 线路／画质 | `P/js/session.js:204`、`:209`、`P/注意事项.md:16`；`F/session/RemoteControlCenter.kt:296`、`:326`、`:366`。 | `-route` 是暂无可选线路；`-image` 可见自动／原画／超清／高清、自定义码率和四档帧率，夹具未提供配置，调整禁用。`RemoteOperationPanel.kt:671` 的基础对数映射仍为 2–500 Mbps，中位 32；接通能力后 `F/session/RemoteNextStreamControls.kt:67` 以双方能力收窄，并区分下次配置与 `RemoteCurrentStreamControls.kt:17` 的显式应用。双方边界、拖动和实际流回执未录。 |
| 窗口／声音 | `P/js/session.js:218`、`:219`；`F/session/RemoteControlCenter.kt:389`、`:401`。 | `-window-app.aria.yml:20`–`:22` 核到自适应／实际大小 1:1／小窗模式三项禁用；`-volume-app.aria.yml:20`–`:22` 核到当前平台无音量能力、无实测值。最小化、全屏和恢复没有原生窗状态证据。 |
| 安全／工具／退出 | `P/js/session.js:220`、`:231`、`:241`；`F/session/RemoteControlCenter.kt:178`、`:426`、`:439`，`F/desktop/DesktopRemoteWindow.kt:110`、`:119`。 | `-shield-app.aria.yml:20`–`:22` 三个安全项明确禁用；`-cube-app.aria.yml:20`–`:21` 文件传输／观看禁用。退出入口、停止等待和重试入口在源码；云端只打开菜单，没有执行这些会话动作。 |

## 实差与剩余缺证

| 编号／位置 | 两侧表现与证据 | 类型／显著度／处理 |
| --- | --- | --- |
| UI1 · 手机输入法第二排 | `P/js/phone-session.js:328`、`P/css/remote.css:989` 对第二排使用 `4.5%` 内缩；`F/session/RemoteKeyboardPanel.kt:247`、`:280` 固定为 `20.dp`。IME 对图用各自单侧原尺寸，在 `y=255` 取同色键底 `(58,58,63)`，首键左边缘从原型 `x=69` 移至正式 `x=54`，整排比原型更宽。 | 布局／细看／仅 UI。保留新增输入字段和发送。 |
| UI2 · Windows 最大化后还原 | 原型 `P/js/session.js:88`、`P/css/desktop.css:1124` 的最大化是固定示意图标。正式 `F/desktop/DesktopRemoteWindow.kt:96` 一直读作「最大化远控窗口」并绘同一图标；`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:17`–`:19` 再点实际会切回浮动窗，`F/integration/UiRemotePlatform.kt:21` 的展示状态未投影最大化。浏览器 ARIA 确认为固定名；还原动作不符可从已绑定的 Windows 回调静态确认，最大化实帧未取。 | 状态语义／读屏有感、视觉细看／UI 与 Windows 窗口宿主联动，无需引擎。 |

另有两处可用性建议不计作原型回归：桌面新建标签／语音占位在原型也没有无障碍名；输入法图标退格两侧也裸露为无名按钮（`P/js/phone-session.js:329`；`F/session/RemoteKeyboardPanel.kt:262`、`:359`，`landscape-remote-keyboard-ime-app.aria.yml:36`）。若保留这些可聚焦项，建议具名或将纯占位改成不可交互。

验收缺证单列：G1 为显示页关键状态；G2 为发送等待的颜色实帧；两端非空会话线路、确认传输态、真实配置可用态、观看／恢复控制、退出确认／等待／重试，以及原生窗口最小化／还原／全屏和手机小窗进入／返回未取同版动作。手机侧栏 `P/css/remote.css:499` 的底图模糊／饱和与 `F/session/RemoteOperationPanel.kt:75` 的半透明渐变实现不同；本包两侧底图不同，待用同一背景验证合成差异，不把原型壁纸与占位画面的全图差分计为局部色差。

## 媒体、引擎与平台协同

| 编号 | 差异、证据边界及所需协同 |
| --- | --- |
| M1 · 真实画面、声音与统计 | `P/js/session.js:53`、`:91` 为固定壁纸、计时和示例码率；云端 `ParityFixtures.kt:64`–`:71` 为注入的梯度，不含帧、音频或真实连接。`F/integration/UiFormalRemoteMount.kt:33`、`:173` 以授权会话挂载平台内容，`UiRemoteProjection.kt:55`–`:56` 目前只投影真实呈现 FPS，`F/session/RemoteSessionContract.kt:85` 对缺项报「待采集／待测速」。RTT、实际传输、码率、丢包、分辨率要接真实同一媒体目标的统计；窗口信号或配置读数不能代替它们。 |
| M2 · 当前会话换线及画质 | 原型 `P/js/session.js:259`、`P/js/phone-session.js:223`、`:508` 宣称会话内换线或改走中转；正式 `F/session/RemoteSessionModels.kt:253`、`F/integration/UiFormalRemoteMount.kt:118` 只绑定下次线路，会话内手动中转在 `RemoteOperationPanel.kt:525` 明确禁用。实时迁移需引擎／协议能力；不要把保存下次当换线。画质另有已挂钩的当前流应用分支（`UiFormalRemoteMount.kt:132`；`RemoteCurrentStreamControls.kt:33`），需要实际协商、等待、确认帧与故障取证。 |
| M3 · 原生输入、回执及授权 | 原型 `P/js/phone-session.js:455`、`:551` 只回显。正式 `F/integration/UiFormalRemoteMount.kt:94`、`:103` 使用能力／授权闸；`UiRemoteInputBridge.kt:34`、`:47`、`:93` 核对会话、目标与输入代次，`UiInputSender.kt:31`、`:109` 要求媒体队列完整接收。夹具的 `input = {}` 和定时回执不能证实远端落键／落字；观看、退出、小窗或切流时释放与屏蔽旧输入也未跑到真实媒体。 |
| M4 · 操作能力及生命周期 | 原型小窗与后台恢复是应用内示意（`P/js/phone-session.js:516`、`P/css/remote.css:1026`、`P/js/session.js:243`）。固定 Android PiP 取决于窗口焦点、系统支持、授权及 Surface 尺寸／所有权（`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidPipOwner.kt:91`）；固定 Windows 最小化／恢复由 `WindowsRemotePlatform.kt:17` 操作宿主窗口。音量、观看、全屏取决于 `F/integration/UiFormalRemoteMount.kt:115` 的能力；麦克风、后台自动 PiP、自适应防遮挡、文件传输与安全开关在本版相应面板禁用（`RemoteOperationPanel.kt:398`、`:490`、`:579`；`RemoteControlCenter.kt:426`、`:438`）。这些差异需平台／引擎或产品能力验收。 |

FAIL
