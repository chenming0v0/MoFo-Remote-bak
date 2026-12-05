# 476 · 手机与桌面远控会话复验

固定提交 `daa4971fc3a1ee72a09606286aa45a89dbe6a6d6`，GitHub Actions `46878562186` attempt `1`。浏览器中两次窗口按钮命中、动作名称和图标切换成立。手机输入法键排比例和操作首屏修订通过。整区仍有手机侧板材质实差，退出、工具栏收展等会话状态缺动作后的取证。

- `P/` 为原型根 `C:/Users/HEI/Desktop/MoFo-Remote(3)`，以 `注意事项.md` 和渲染 JS/CSS 为准。
- `R/` 为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，`F/` 为其 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`。正式及夹具行号均取自 `git show daa4971fc3a1ee72a09606286aa45a89dbe6a6d6:<文件>`。
- `Q/` 为此图包 `qa/test-results/`。范围为远控会话的窗口、控制中心、手机工具轨、操作及键盘面板。按键映射编辑和首次教学归 477。

## 证据校验

`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 确认提交、gitlink、run 和 attempt，`BUILD-INFO.json:652` 的共享快照与 `build/diagnostics/shared-source-before.json:1` 一致。静态散列核对了 29 个相关共享源码 Git 对象、已构建夹具源码和 36 个原型渲染依赖。

实看 22 组双侧 PNG 和 6 张组件状态单图。逐组核对 `*-comparison.json` 和正式 `*.metadata.json` 的提交、运行号、attempt、共享散列及视口，检查双方 ARIA 文件、差异图尺寸，以及并排图左、右半与原型、正式单图逐像素一致。手机 14 组 `844×390`，含两次基础工具轨，操作首屏及 `line/display/periph/more/pipset/hidebar/sys`，键盘首屏及 `pc-page-2/ime/keys`。桌面 8 组 `1440×900`，为 `desktop-remote`、`desktop-remote-center` 及 `route/image/window/volume/shield/cube`。单图另含桌面最大化、还原后两态，手机仅鼠标键、仅滚轮、文本接受、文本拒绝四态。

`Q/results.json` 中本区 15 个浏览器用例均为首次通过。对照图范围为 `remote-ui-no-media`，夹具直接挂载共享组件，背景为渐变，普通输入与停止为空回调，文本通过合成回执分支。`R/.github/ui-parity/parity-states.spec.mjs:79`、`R/.github/ui-parity/ParityFixtures.kt:63`、`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:949`。

## 桌面标题栏与控制中心

**E16 · 共享最大化／还原通过。** 原型 `desktop-remote-reference.png` 的 42 px 标题栏采用静态单方框，中间图标所在元素未绑定窗口动作。正式在同一枚 `44×42` 控件上以 `windowMaximized` 同步动作名称和图标，浮动态为 `max` 单方框，最大化态为 `copy` 两枚叠框。`P/js/session.js:88`、`P/js/icons.js:30`、`P/css/desktop.css:1124`、`F/desktop/DesktopRemoteWindow.kt:97`、`F/theme/PrototypeGlyphData.kt:56`、`F/theme/PrototypeGlyphData.kt:155`。

下表的轨迹、ARIA、PNG 均在 `Q/parity-states-desktop-remo-684e0-tions-for-the-current-state/`。轨迹原件和附件逐字节一致。两次记录的按钮可见框均为 `x=1352,y=0,w=44,h=42`，`canvasHit:true`。

| 动作 | 可信命中 | 落图和语义回执 |
| --- | --- | --- |
| 最大化 | `interactions.jsonl:1` 目标名「最大化远控窗口」，第 2 行记录 `(1374,21)` 的 `pointerdown`，`trusted:true` | `desktop-remote-window-maximized.png` 实见叠窗，`desktop-remote-window-maximized.aria.yml:8` 为可用按钮「还原远控窗口」，原名称消失 |
| 还原 | `interactions.jsonl:3` 目标名「还原远控窗口」，第 4 行再次记录 `(1374,21)` 的可信 `pointerdown` | `desktop-remote-window-floating.png` 实见单方框，`desktop-remote-window-floating.aria.yml:8` 回到可用按钮「最大化远控窗口」，还原名称消失 |

初态名称可用由首点前断言及第 1 行命中对象确认。`floating` 图取于第二次点击之后。两态全图均为 `1440×900`，逐像素变化只落在 `x=[1369,1380),y=[16,27)` 的图标区域。该用例的状态源为夹具本地布尔值，两次操作的结果均在同一次挂载中检查。`R/.github/ui-parity/parity-states.spec.mjs:90`、`R/.github/ui-parity/ParityFixtures.kt:67`、`R/.github/ui-parity/ParityFixtures.kt:89`、`Q/results.json:5515`。

**E14/E20 · 控制中心回归。** `desktop-remote` 对图实见设备标签、信号/计时、右下统计和窗口控件。`desktop-remote-center` 显示一级菜单锚在标题栏按钮下，六个子页都在左侧靠对应行打开。`Q/parity-states-desktop-remote-components-and-control-center/interactions.jsonl:1` 点击 `(1260,21)` 打开，第 5、8、11、14、17、20 行分别在 `x=1193` 的六行记录可信按下，与六组子菜单图对应。第 21–26 行记录 `Esc`、重开和真点空白 `(20,450)`，用例分别断言菜单消失，并在打开一级菜单时检查无名按钮数量与初态相同。原型六个子页沿悬停路径取图，正式这组记录了点击目标及结果。`P/js/session.js:79`、`P/js/session.js:194`、`P/css/desktop.css:984`、`P/css/desktop.css:1037`、`F/desktop/DesktopRemoteWindow.kt:70`、`F/session/RemoteControlCenter.kt:94`、`F/session/RemoteControlCenter.kt:147`、`R/.github/ui-parity/parity-states.spec.mjs:152`。

## 手机键盘与操作首屏

像素坐标均取自单侧原尺寸 PNG，区间左闭右开。

| 复验项 | 原型 | 固定实现及同版证据 |
| --- | --- | --- |
| 输入法末排 | 权重为 `3.4 / 1.4 / 1.4`。空格 `[308,536)` 宽 228 px，「中/英」`[616,710)` 和「回车」`[716,810)` 各 94 px。`P/js/phone-session.js:325`、`P/css/remote.css:1011` | 同权重，空格 `[308,537)` 宽 229 px，两枚功能键边界与原型一致。空格相对任一功能键的宽度比为 2.44，原型为 2.43。`landscape-remote-keyboard-ime` 两侧单图取 `y=345` 的键帽填色，双方 ARIA 均有三键。`F/session/RemoteKeyboardPanel.kt:264` |
| 输入法第二排 | `a` 到 `l` 两端 `[69,775)`，总宽 706 px。其余三排两端 `[34,810)`，总宽 776 px。`P/js/phone-session.js:328`、`P/css/remote.css:989` | 同外缘和中心，第二排为全宽排的 90.98%，9 键均宽 73–74 px，6 px 间隙。`landscape-remote-keyboard-ime` 单图分别取 `y=214/263/318/345`。`F/session/RemoteKeyboardPanel.kt:247`、`F/session/RemoteKeyboardPanel.kt:280` |
| 「操作」线路摘要 | `x=682` 的卡片 `y=[90,147)`，高 57 px。线路名、单行「官方 · 打洞直连」、信号格和箭头可见。`P/js/phone-session.js:190`、`P/css/remote.css:603` | `y=[88,145)`，高 57 px。信号格和「待测速」进入标题行，完整单行「官方服务器 · 等待实际路径」可读，保留箭头。`landscape-remote-operation` 对图，正式 ARIA 第 12 行、原型第 18 行。线路卡另有 `(622,116.5)` 可信命中和线路子页图。`F/session/RemoteOperationPanel.kt:181`、`F/session/RemoteOperationPanel.kt:641`、`F/session/RemoteSessionModels.kt:48`、`Q/parity-states-landscape-operation-line/interactions.jsonl:4` |
| 首屏的「显示」 | `x=600` 上卡片从 `y=356` 起，标题亮色字形 `y=[375,388)`。`P/js/phone-session.js:205`、`P/css/remote.css:544` | 卡片从 `y=355` 起，标题字形同在 `y=[375,388)`，首屏完整可读。`landscape-remote-operation` 两侧单图。`F/session/RemoteOperationPanel.kt:110`、`F/session/RemoteOperationPanel.kt:269` |

- **「显示」路径通过。** `Q/parity-states-landscape-operation-display/interactions.jsonl:1` 开操作 `(808,68.5)`，第 3–4 行在 `(639,254)` 记录可信滚轮 `deltaY=260`。第 5–7 行显示侧板祖先 `scrollTop=195`，整行可见框 `x=484,y=160,w=276,h=50`，可信按下 `(622,185)` 在行中。随后 `landscape-remote-operation-display-pair.png` 双侧进入显示页，正式 ARIA 第 6–7 行回执「返回」「显示」及帧率区。`P/js/phone-session.js:228`、`P/js/phone-session.js:483`、`F/session/RemoteOperationPanel.kt:129`、`F/session/RemoteOperationPanel.kt:376`、`R/.github/ui-parity/parity-states.spec.mjs:228`。
- **工具轨和子页回归。** 两张 `landscape-remote-*-base` 对图可见「操作」「键盘」「显示桌面」「展示所有窗口」。操作侧板里「外设」「更多」「系统快捷操作」在 `(622,236/330/347)` 可信命中，经「更多」可点进「小窗模式」`(622,221)` 和「自动隐藏工具栏」`(622,272)`，分别有对应图和 ARIA。`Q/parity-states-landscape-operation-{periph,more,sys,pipset,hidebar}/interactions.jsonl`、`P/js/phone-session.js:168`、`P/js/phone-session.js:205`、`P/js/phone-session.js:259`、`F/session/RemoteSessionScreen.kt:162`、`F/session/RemoteOperationPanel.kt:129`。
- **E38/E39 · 键盘页和文本回执。** `Q/parity-states-landscape-remote-keyboard/interactions.jsonl:1` 显示从工具条真点进入，随后 `(439,372)` 翻第 2 页并落图 `F1`，`(311,121)` 和 `(415,121)` 进入「输入法」「快捷键」。两组 `parity-states-landscape-synthetic-receipt-*` 的轨迹第 6–10 行各有真实指针命中、可信 `beforeinput` 与发送落点。接受图清稿、发送灰色禁用，拒绝图保留「演示草稿」、发送蓝色可重试。仅鼠标键和仅滚轮两张合成图及 ARIA 各出现对应控件。`P/js/phone-session.js:321`、`P/js/phone-session.js:551`、`F/session/RemoteKeyboardPanel.kt:193`、`F/session/RemoteSessionModels.kt:222`、`F/session/RemoteSessionScreen.kt:407`、`R/.github/ui-parity/parity-states.spec.mjs:114`。

## 共享界面实差

| 位置 | 原型表现 | 固定实现 | 图组 | 类型 | 显著度 | 归口 |
| --- | --- | --- | --- | --- | --- | --- |
| E30 · 手机操作侧板材质 | 半透明深底叠 `blur(26px) saturate(150%)`，侧板内保留柔化、饱和的背景变化。`P/css/remote.css:499` | 用半透明纵向灰色渐变加边框，缺背景取样模糊及饱和处理。图上面板底近于均匀深灰。`F/session/RemoteOperationPanel.kt:74`、`F/session/RemoteSessionModels.kt:307` | `landscape-remote-operation`、`landscape-remote-operation-line`、`landscape-remote-operation-more`。两侧示例底图不同，原生实画面下的对比度仍待验 | 颜色与样式 | 细看 | 界面材质 |

## 关键缺证

- **手机退出和返回（E08/E22）。** 图包有「退出远控」砖的起始图，缺从点击到确认框、取消后继续、确认后停止／失败重试的连续证据。系统返回从子页、键盘逐层关闭也缺 Android 动作回执。实现已有退出确认和返回拦截，正式停止走断连及媒体资源释放。`P/js/phone-session.js:515`、`P/js/session.js:182`、`F/session/RemoteSessionScreen.kt:86`、`F/session/Controls.kt:463`、`F/integration/UiActions.kt:141`。
- **手机工具栏可操作状态（E26/E27/E30/E39）。** 隐藏设置页已有可信入口，缺选择「全局隐藏」后小圆钮出现并真点恢复、左热区按住和松开、键盘收起后重开保留上次页的状态序列。工具轨只留「显示桌面」「展示所有窗口」入口图，送出 `Win+D`／`Win+Tab` 后的远端画面仍待验。`P/js/phone-session.js:291`、`P/js/phone-session.js:470`、`P/js/phone-session.js:587`、`F/session/RemoteSessionScreen.kt:123`、`F/session/RemoteSessionScreen.kt:171`、`F/session/RemoteSessionScreen.kt:372`。
- **桌面控制中心的选择（E14）。** 六个子菜单有命中与展开图，`Esc` 和空白外点有关闭断言。缺正式侧单独悬停到子菜单、跨入后点一个可用选项的回执。现有图中画质、声音、窗口等为无回调态。`P/css/desktop.css:1020`、`P/js/session.js:201`、`F/session/RemoteControlCenter.kt:117`、`F/session/RemoteControlCenter.kt:227`、`R/.github/ui-parity/parity-states.spec.mjs:164`。

## Windows 原生动作待验

`WindowState.placement` 在原生回调中切换 `Maximized`／`Floating`，并投影 `windowMaximized` 给共享标题栏。图包中对应原生窗口大小、图标及语义的动作证据为 0 组。原型是全页内模拟窗口，单方框取自原型初态。需同版原生采集主窗最大化和还原，核对恢复尺寸、控件回执和独立画面窗的状态。`P/js/session.js:79`、`P/css/desktop.css:1042`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:111`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:16`、`F/integration/UiFormalRemoteMount.kt:193`。

**E10/E13/E15 · 窗口模型实差。** 原型画面、标题栏、统计同窗，最小化回设备页后可点设备画面恢复。正式 Windows 主窗有「显示画面窗口」，远程画面由独立窗口呈现。最小化回调设置控制宿主 `isMinimized`，共享层的还原也操作该宿主。缺最小化至后台、恢复同一会话、全屏进退以及关闭／停止结果的原生图与动作。`P/js/session.js:91`、`P/js/session.js:243`、`P/js/desktop-pages.js:60`、`P/注意事项.md:120`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsMediaContent.kt:19`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:16`、`F/desktop/DesktopRemoteWindow.kt:113`。功能模型不同，一眼可见，属窗体与媒体协同。

## 业务与平台实差

| 位置 | 原型表现 | 固定实现与证据 | 类型、显著度、归口 |
| --- | --- | --- | --- |
| E01/E05/E31 · 两端会话内换线 | 选线后更新当前路径，支持的自建线路可在手机「改走中转」，规则要求换线不断画。`P/js/session.js:259`、`P/js/phone-session.js:210`、`P/js/phone-session.js:259`、`P/注意事项.md:118`、`P/注意事项.md:239` | 正式仅保存下次线路，显示「当前在用」「下次已选」。手机「改走中转」固定禁用。`landscape-remote-operation-line`、`desktop-remote-center-route` 为候选空态，`landscape-remote-operation-more` 为官方禁中转。缺非空候选的当前／下次状态及实际路径迁移回执。`F/session/RemoteOperationPanel.kt:317`、`F/session/RemoteOperationPanel.kt:528`、`F/session/RemoteControlCenter.kt:296`、`F/session/RemoteSessionModels.kt:82`、`F/integration/UiActions.kt:68` | 功能模型，一眼，线路、授权与媒体协同 |
| E04 · 两端实时统计 | 统计含传输、帧率、码率、时延、丢包和分辨率，手机另有网络类型。`P/js/session.js:53`、`P/注意事项.md:113` | 正式统计投影只提供已呈现 FPS，其余显示「待采集」「待测速」或省略网络类型。桌面信号和手机摘要也依赖 RTT，摘要的直连／中转文字另从当前授权路径投影。`desktop-remote` 和手机基础对图均为演示态，缺同一会话活帧、非空 RTT 及路径来源取证。`F/integration/UiRemoteProjection.kt:17`、`F/integration/UiRemoteProjection.kt:55`、`F/session/RemoteSessionContract.kt:85`、`F/desktop/DesktopRemoteWindow.kt:65`、`F/session/RemoteOperationPanel.kt:205` | 状态缺失，一眼，媒体统计与线路协同 |
| E02/E03/E06/E07/E33/E36 · 画质和显示 | 自定义码率 `2–500 Mbps` 对数刻度，中位约 `32 Mbps`。手机还有多显示屏、缩放和防遮挡。`P/注意事项.md:16`、`P/js/session.js:28`、`P/js/session.js:208`、`P/js/phone-session.js:228` | 正式自定义按双方能力与 `2–20 Mbps` 策略取交集，完整策略区间中位约 `6.3 Mbps`，30 Mbps 原画超过上限。保存下次与应用当前流分开。手机显示屏信息未提供，缩放和防遮挡禁用。`landscape-remote-operation-display`、`desktop-remote-center-image` 只覆盖无配置回调的界面，缺启用态拖动、保存和当前流结果。`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/StreamConfigurationPolicy.kt:8`、`F/session/RemoteNextStreamControls.kt:67`、`F/session/RemoteCurrentStreamControls.kt:17`、`F/session/RemoteOperationPanel.kt:376`、`F/session/RemoteControlCenter.kt:366` | 功能模型，一眼，配置预算、媒体与双方设备协同 |
| E21/E23/E24 · Android 方向与小窗 | 原型进会话横屏，「小窗」回设备页，点画面恢复。`P/注意事项.md:130`、`P/js/phone-session.js:514`、`P/js/phone-session.js:516` | 「旋转屏幕」固定禁用，手动小窗由系统 PiP 承载，后台自动进小窗固定禁用。`landscape-remote-operation-pipset` 覆盖小窗设置和快捷砖开关的初始图。缺竖持进入与返回、PiP 进入／恢复／关闭和同一会话连续性。`F/session/RemoteOperationPanel.kt:168`、`F/session/RemoteOperationPanel.kt:577`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidRemotePlatform.kt:37`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidPipWindow.kt:32` | 功能模型，一眼，Activity 与媒体呈现协同 |
| E16/E17/E18/E32/E34/E35 · 预留能力 | 桌面窗口菜单有自适应、1:1、小窗，安全菜单有三项切换。手机外设页有连接状态和麦克风，系统操作页有重启／关机。`P/js/session.js:218`、`P/js/phone-session.js:251`、`P/js/phone-session.js:303` | 正式挂载无 Windows 比例和小窗回调，安全项固定禁用。手机外设状态为「状态未提供」，麦克风和电源操作未接。见 `desktop-remote-center-{window,shield}`、`landscape-remote-operation-{periph,sys}`。`F/session/RemoteControlCenter.kt:389`、`F/session/RemoteControlCenter.kt:427`、`F/session/RemoteOperationPanel.kt:481`、`F/session/RemoteOperationPanel.kt:630`、`F/integration/UiFormalRemoteMount.kt:103` | 状态缺失，一眼，平台或被控端能力协同 |

**真实输入、观看和声音的关键缺证。** 两端图中可以定位观看、声音和全屏。真实能力分别走控制许可、播放能力和平台回调。现有组支持浏览器组件及合成回执，缺同一授权会话的观看切换和输入阻断、按键释放与接收、系统 IME 组字后对端收字及实际音量反馈。`P/js/session.js:219`、`P/js/session.js:231`、`P/js/phone-session.js:489`、`P/js/phone-session.js:551`、`F/session/RemoteControlCenter.kt:401`、`F/session/RemoteControlCenter.kt:439`、`F/integration/UiFormalRemoteMount.kt:75`、`F/integration/UiFormalRemoteMount.kt:103`、`F/integration/UiRemoteInputBridge.kt:36`、`F/integration/UiRemoteInputBridge.kt:86`。

FAIL
