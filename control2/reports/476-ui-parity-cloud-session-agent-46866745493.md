# 476 · 双端远控会话复验

正式提交 `41ab0a76f890284e7281dba07aa6411c3575a1cb`，[Actions 46866745493 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866745493/attempts/1)。手机输入法第二排已对齐，空稿与有稿发送状态、横屏滚动进入「显示」、桌面控制中心各子菜单及两种关闭路径均有同版浏览器证据。手机键盘末排和操作面板仍有可见差异。Windows 最大化后的动作名称与实际还原行为不符，原生窗口动作及双端真实会话的关键证据仍缺。

`P/` 指唯一原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)`，含 `注意事项.md`。`R/` 指 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 中该 SHA 的 Git 对象，`F/` 指其中的 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`。正式源码引用均由 `git show` 读取。证据路径相对此原稿。

## 证据校验

- `BUILD-INFO.json` 的 `oreach_commit`、`oreach_gitlink`、运行号和 attempt 均匹配。构建根提交为 `081087d2b48b5093780b540a8c4c5d9cd3a86bca`，共享源码快照 SHA-256 为 `51f1608784949170744f3d3c00257025673090decc44b4e48e5937df40a86efb`，与下载的构建前快照及 22 份比较元数据一致。按 Git blob 校验了 11 个相关共享源码文件，原型清单 36 个本地文件逐字节散列均匹配。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4`、`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:847`、`build/diagnostics/shared-source-before.json:1`。
- 实看 22 组对图，逐组核对比较元数据、单侧图、差图与并排图。手机 14 组每侧 `844×390`，含两份同状态基础图，桌面 8 组每侧 `1440×900`。并排图左右裁块和对应的原型、正式单侧图逐像素一致。另实看 4 张同版手机合成状态图。对照图均为深色 `success`，范围为 `remote-ui-no-media`。
- `qa/test-results/results.json` 中本区 14 个浏览器用例均首次通过。`BUILD-INFO.json:949` 与场景 `demo-dto.json:1` 明记 `real_media_evidence:false`。组件夹具的普通输入和停止是空回调，文本在 900 ms 后返回指定结果，媒体槽为渐变。以下真点以 `trusted:true` 浏览器事件和可见结果相互印证。`R/.github/ui-parity/ParityFixtures.kt:41`。

## 手机横屏

### 输入法排布与发送

对 `landscape-remote-keyboard-ime-{reference,app}.png` 的原尺寸单侧图横扫键帽实色，取首键左边到末键右边，区间为左闭右开。

| 键排 | 取样 y | 原型横向范围 | 正式横向范围 | 两侧宽度 |
| --- | ---: | --- | --- | ---: |
| 第一排 | 214 | `[34,810)` | `[34,810)` | 776 px |
| 第二排 | 265 | `[69,775)` | `[69,775)` | 706 px |
| 第三排 | 318 | `[34,810)` | `[34,810)` | 776 px |
| 末排 | 347 | `[34,810)` | `[34,810)` | 776 px |

- 第二排左右各内缩 **35 px**，与全宽排同中心，相对全宽 `706/776 = 90.98%`，两侧相同。全宽排占视口 `776/844 = 91.94%`。原型使用每侧 `4.5%` 内距，固定实现使用 `.fillMaxWidth(0.91f)` 并居中。第二排修订通过。`P/js/phone-session.js:325`、`P/css/remote.css:989`、`F/session/RemoteKeyboardPanel.kt:246`、`F/session/RemoteKeyboardPanel.kt:280`、`qa/test-results/parity-states-landscape-remote-keyboard/landscape-remote-keyboard-ime-pair.png`。
- 空稿的「发送」灰色且 ARIA 为 `[disabled]`，成功分支末帧回到同一状态。有稿时蓝色且 ARIA 可用，拒收末帧保留「演示草稿」，可重试。按钮区域 `[360,385)×[153,170)` 除底色外的最高频字形像素，空稿及成功后均为 `RGB(120,120,120)`，拒收有稿为 `RGB(48,115,222)`。原型用键帽和短回显演示输入，正式新增文本草稿框和发送动作。`P/js/phone-session.js:322`、`P/js/phone-session.js:551`、`F/session/RemoteKeyboardPanel.kt:193`、`F/session/RemoteKeyboardPanel.kt:228`、`F/session/RemoteSessionModels.kt:222`。
- 两个合成回执用例均真点输入框 `(197,161)`，记录 `compose-backing-field` 的可信 `beforeinput`、`insertText` 和 4 字符，随后真点发送 `(372.5,161.5)`。拒收支路的「发送中…」禁用、恢复可发、草稿保留由通过的断言证实，留档 PNG 是回执末帧。空稿以 PNG、ARIA 与源码守卫复核。`qa/test-results/parity-states-landscape-synthetic-receipt-text-accepted/interactions.jsonl:6`、`qa/test-results/parity-states-landscape-synthetic-receipt-text-rejected/interactions.jsonl:6`、同两目录的 `landscape-component-text-*.png` 和 `*.aria.yml`、`R/.github/ui-parity/parity-states.spec.mjs:98`。
- 另看基础工具轨、电脑键盘两页和快捷键对图。真点「第 2 页」`(439,372)` 后出现 `F1`，真点 `(311,121)` 和 `(415,121)` 分别进入输入法、快捷键。仅鼠标键和仅滚轮两份合成图及 ARIA 各只出现对应控件，覆盖能力分档的显示。`qa/test-results/parity-states-landscape-remote-keyboard/interactions.jsonl:1`、`qa/test-results/parity-states-landscape-sy-020d5-pability-mouse-buttons-only/landscape-component-mouse-buttons-only.aria.yml:1`、`qa/test-results/parity-states-landscape-synthetic-capability-wheel-only/landscape-component-wheel-only.aria.yml:1`。

### 操作与显示

- 基础工具轨依次为「操作」「键盘」「显示桌面」「展示所有窗口」。主卡的「演示线路」「官方服务器 · 等待实际路径」「待测速」在图和 ARIA 中可读，第二行「路径」完整。原型的「官方 · 打洞直连」是示例路径，正式传输事实由授权线路投影。更多页「自动隐藏工具栏」「按键映射启用时」均完整。`P/js/phone-session.js:168`、`P/js/phone-session.js:190`、`P/css/remote.css:617`、`F/session/RemoteOperationPanel.kt:182`、`F/session/RemoteSessionModels.kt:41`、`F/integration/UiRemoteProjection.kt:17`、`qa/test-results/parity-states-landscape-remote-operation/landscape-remote-operation-pair.png`。
- 「显示」的完整序列为真点「操作」`(808,68.5)`，在 `(639,254)` 可信滚轮 `deltaY=260`，侧板到 `scrollTop=212 / scrollHeight=602 / clientHeight=390`，再真点完全可见的「显示」行 `(622,185)`。命中范围 `x=484,y=160,w=276,h=50`。子页两侧截图同见「显示」页头，正式 ARIA 有「返回」、帧率、预设画质、自定义码率和多显示屏。图中配置门槛说明及禁用项来自无配置夹具，多显示屏的下半段在折线以下，部分只见于 ARIA。`qa/test-results/parity-states-landscape-operation-display/interactions.jsonl:1`、同目录 `landscape-remote-operation-display-pair.png` 和 `landscape-remote-operation-display-app.aria.yml:6`、`P/js/phone-session.js:205`、`P/js/phone-session.js:228`、`P/css/remote.css:544`、`F/session/RemoteOperationPanel.kt:110`、`F/session/RemoteOperationPanel.kt:269`、`F/session/RemoteOperationPanel.kt:373`。
- 另外六个子页均有可信点击及相应对图。线路 `(622,125)`、外设 `(622,236)`、更多 `(622,347)`，经更多进入小窗 `(622,221)` 与自动隐藏工具栏 `(622,272)`，系统快捷操作 `(622,364)`。证据为 `qa/test-results/parity-states-landscape-operation-{line,periph,more,pipset,hidebar,sys}/` 各自的 `interactions.jsonl` 和 `landscape-remote-operation-*-pair.png`。原型侧由浏览器点对应 DOM 后确认子页可见。`R/.github/ui-parity/parity-states.spec.mjs:202`。

## 桌面远控窗口

- 实看 `desktop-remote-pair.png`、`desktop-remote-center-pair.png` 与 `desktop-remote-center-{route,image,window,volume,shield,cube}-pair.png`。标题栏的信号、计时、窗口控件及右下统计位置可辨。控制中心一级为线路、画质、窗口、声音、安全、工具，接全屏、最小化到后台和退出。正式真点 `(1260,21)` 打开，六项在 `x=1193`、`y=67/105/143/181/219/257` 各有可信 `pointerdown` 和子菜单落图。原型子菜单由悬停展开，正式源码同时接悬停和点击。`qa/test-results/parity-states-desktop-remote-components-and-control-center/interactions.jsonl:1`、`P/js/session.js:194`、`P/css/desktop.css:984`、`F/session/RemoteControlCenter.kt:106`、`F/session/RemoteControlCenter.kt:147`、`F/session/RemoteControlCenter.kt:227`。
- `interactions.jsonl:21` 记录 `Escape`，第 22 条有可信 `keyup`。重新真点打开后，记录画面外点 `(20,450)` 的可信 `pointerdown`。两次关闭均通过「画质」项消失的断言，中间重开断言存在。打开前、一级和六个子菜单的正式 ARIA 都只有原有两个无名按钮，遮罩没有增加按钮。`R/.github/ui-parity/parity-states.spec.mjs:139`、`R/.github/ui-parity/parity-states.spec.mjs:157`、`F/session/RemoteControlCenter.kt:94`。
- 窗口基础和展开后均有「最小化远控窗口」「最大化远控窗口」「关闭远控窗口」，标签内的叉另叫「退出远控」。前两项与中心的「最小化到后台」在此无平台回调的夹具中明确禁用，关闭具名但没有落点。原型最小化有回主窗的演示动作，最大化图标是静态的。`qa/test-results/parity-states-desktop-remote-components-and-control-center/desktop-remote-app.aria.yml:2`、同目录 `desktop-remote-center-app.aria.yml:7`、`P/js/session.js:82`、`P/js/session.js:243`、`P/css/desktop.css:1120`、`F/desktop/DesktopRemoteWindow.kt:91`、`F/session/RemoteControlCenter.kt:185`。

## UI 实差

| 位置 | 原型 | 固定实现与证据 | 类型、显著度、归属 |
| --- | --- | --- | --- |
| 手机输入法末排 | 空格宽 228 px，「中/英」「回车」各 94 px。`P/js/phone-session.js:330`、`P/css/remote.css:1011` | 同一 `y=347`，空格 217 px，两枚右键各 108 px。整排仍为 776 px。正式为右侧功能键分配 `1.7f`，原型同组功能键为 `1.4`。见 `landscape-remote-keyboard-ime-pair.png` 和两张单侧原图。`F/session/RemoteKeyboardPanel.kt:264` | 布局，细看，UI 单改。 |
| 手机「操作」首屏 | 线路卡在 `x=510` 的平直段高 57 px，「显示」图标和标题已露在底缘。`P/js/phone-session.js:190`、`P/js/phone-session.js:205`、`P/css/remote.css:603` | 同一竖线的线路卡高 74 px，较长的真实路径副标题占两行。连同面板行距，首屏底缘只露下方卡边，「显示」标题要滚动才看见。`landscape-remote-operation-pair.png` 与滚动后坐标互证。`F/session/RemoteOperationPanel.kt:190`、`F/session/RemoteOperationPanel.kt:269` | 布局，细看，UI 单改。滚动进入已通过，完整传输副标题应保留。 |
| 手机操作侧板材料（E30） | 半透明底有 `blur(26px) saturate(150%)`，面板内能看到柔化的底色。`P/css/remote.css:499` | 对图可见正式侧为近实色底，源码以半透明纵向渐变及描边作底，未对背景取样模糊。两侧底图不同，色差幅度不能直接外推到真实画面。`landscape-remote-operation-{line,more}-pair.png`、`F/session/RemoteOperationPanel.kt:74` | 颜色与样式，细看，UI 材料差。真实媒体合成另验。 |
| Windows 顶栏最大化后的按钮（E16） | 44×42 的最大化图标仅示意。`P/js/session.js:88`、`P/css/desktop.css:1124` | 共享顶栏的名称和图标固定为最大化，Windows 宿主在 `Maximized` 时同一动作会改成 `Floating`。该状态下按钮实际还原，仍读成「最大化远控窗口」。浏览器图确认固定名称，最大化状态由 Git 逻辑确认。`desktop-remote-app.aria.yml:8`、`F/desktop/DesktopRemoteWindow.kt:96`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:16` | 动作语义，一眼。需把已有窗体状态投影到 UI，窗口命中需原生取证。 |

## 关键缺证

- **Windows 窗口动作及实际窗口归属。** 本包有中心导航、关闭浮层和三个标题栏名称，0 条顶栏最小化、最大化或关闭的直接点击结果。缺从标题栏或中心最小化后同一会话仍在、恢复同一画面、最大化及还原、退出和停止结果，也缺实际渲染窗口的对应变化。自适应／1:1／小窗是另一个子菜单，仅有无回调的禁用图。`P/注意事项.md:113`、`P/js/session.js:218`、`F/desktop/DesktopRemoteWindow.kt:61`、`F/session/RemoteControlCenter.kt:389`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:10`。
- **手机真实操作。** `844×390` 的滚轮、点击和子页定态已验，缺 Android 真机触摸滚动、系统返回和「退出远控」取消／确认后的连续状态、仅观看开启／退出的输入抑制、手动进出 PiP 的同会话恢复。当前源码的返回路径先收键盘或面板，必要时进入退出确认。`P/js/phone-session.js:489`、`P/js/phone-session.js:515`、`F/phone/PhoneSessionBack.kt:11`、`F/session/RemoteSessionScreen.kt:86`、`F/session/RemoteSessionScreen.kt:214`。
- **输入真机链路。** 缺 Android 系统 IME 组字后在当前授权代次入队、拒收与对端实际收字的同版证据。浏览器空稿禁用可见，未留空稿点击或发送中间帧。现有合成回执覆盖组件分支。正式桥匹配会话、代次与目标，确认到媒体队列接收。`F/integration/UiFormalRemoteMount.kt:103`、`F/integration/UiRemoteInputBridge.kt:36`、`F/integration/UiRemoteInputBridge.kt:86`、`F/integration/UiInputSender.kt:70`。
- **真实连接和启用态配置。** 双端线路图是空候选，画质图未提供可执行配置。也未留本区启用态码率拖动、当前流应用回执、实际信号与活帧、声音及观看态调整的同版证据。`P/js/session.js:53`、`F/integration/UiRemoteProjection.kt:47`、`F/integration/UiFormalRemoteMount.kt:115`、`qa/test-results/parity-states-landscape-operation-display/demo-dto.json:1`。

## 平台与业务协同

| 台账 | 现状及归属 |
| --- | --- |
| E01、E05、E31 · 换线与中转 | 原型规则要求会话中换线不断画。固定实现对非空候选标「当前在用」「下次已选」「下次候选已失效」，真实动作只保存下次线路。手机改走中转固定关闭，官方场景禁用理由与原型一致。用不中断的方式迁移当前流需要路由、授权与媒体协同。`P/注意事项.md:118`、`P/注意事项.md:239`、`P/js/session.js:259`、`F/session/RemoteSessionModels.kt:82`、`F/session/RemoteOperationPanel.kt:314`、`F/session/RemoteOperationPanel.kt:525`、`F/session/RemoteControlCenter.kt:296`、`F/integration/UiActions.kt:68`。 |
| E02、E03、E06、E07、E37 · 画质与码率 | 原型是 `2–500 Mbps` 对数刻度，半程约 `32 Mbps`，直接改演示会话。正式配置分支也走对数刻度，取双方能力与 `2–20 Mbps` 策略交集，完整区间半程约 `6.3 Mbps`。帧率候选含 120 帧并受双方能力门控，30 Mbps 原画超预算。正式拖动用草稿、结束保存，手机配置分支已有 MB/分钟估算。另有「将此配置应用到当前流」与实际回执路径。扩大预算或验证应用到当前流需要双方平台及引擎协同，浏览器旧配置分支未覆盖这些启用态。`P/注意事项.md:16`、`P/js/session.js:28`、`P/js/phone-session.js:228`、`F/session/RemoteNextStreamControls.kt:27`、`F/session/RemoteNextStreamControls.kt:67`、`F/session/RemoteCurrentStreamControls.kt:17`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/StreamConfigurationPolicy.kt:8`、`R/engine/core/src/media_manager/stream_change.rs:351`。 |
| E04 · 双端统计 | 浏览器图上有演示线路和 8 行统计位置。正式侧的传输、帧率、码率、丢包、分辨率为待采集，RTT 为待测速，桌面信号为无 RTT 灰档，手机原型另有 Wi-Fi 行。原生投影用单调计时、授权线路和实际呈现 FPS，需补同一目标下其余实测源。`P/js/session.js:53`、`P/js/phone-session.js:144`、`F/desktop/DesktopRemoteWindow.kt:64`、`F/integration/UiFormalRemoteMount.kt:90`、`F/integration/UiRemoteProjection.kt:55`。 |
| E10、E13、E15、E16 · Windows 原生呈现 | 原型标题栏与示例画面同窗。原生 Windows 挂载在 Compose 槽提供「显示画面窗口」并以独立窗口呈现远程画面。共享 UI 最小化／恢复／最大化绑定宿主 `WindowState`。1:1 及自适应比例的 `setViewMode` 没有正式回调，全屏另走媒体平台。画面窗和控制窗的联动需要窗口与媒体协同。`P/js/session.js:79`、`P/js/session.js:218`、`P/js/session.js:242`、`F/integration/UiFormalRemoteMount.kt:117`、`F/integration/UiFormalRemoteMount.kt:150`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsMediaContent.kt:19`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:10`。 |
| E11、E12、E17、E18、E26、E28 · 输入、声音与安全 | 两端观看和本地音量各走自己的权限回调。正式挂载以控制许可及输入能力处理观看切换，以 `canPresent` 和平台能力独立处理本机音量、全屏。桌面三项安全策略和文件传输禁用，原型文件传输和观看按钮本身是演示占位。手机的鼠标与滚轮分档有合成可见证据，真实观看、键鼠和音轨需同一媒体目标验证。被控端锁屏、静音与防窥需独立的对端能力。`P/js/session.js:219`、`P/js/phone-session.js:138`、`P/js/phone-session.js:181`、`F/integration/UiFormalRemoteMount.kt:93`、`F/session/RemoteControlCenter.kt:401`、`F/session/RemoteControlCenter.kt:427`、`F/session/RemoteOperationPanel.kt:168`。 |
| E21、E23–E25、E32–E36 · Android 平台能力 | 旋转屏幕固定禁用。手动 PiP 有原生入口及能力检查，自动 PiP 和防遮挡固定禁用。外设三行显示「状态未提供」，麦克风和快捷开关禁用。多显示屏的信息、缩放、平板触控、重启／关机仍依赖平台或对端能力，锁定和任务管理器按真实键盘能力放行。对应状态见 `display`、`periph`、`pipset`、`sys` 对图及 ARIA。`P/js/phone-session.js:228`、`P/js/phone-session.js:251`、`P/js/phone-session.js:280`、`P/js/phone-session.js:303`、`F/session/RemoteOperationPanel.kt:373`、`F/session/RemoteOperationPanel.kt:478`、`F/session/RemoteOperationPanel.kt:574`、`F/session/RemoteOperationPanel.kt:616`、`F/integration/UiFormalRemoteMount.kt:161`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidPipWindow.kt:32`。 |

E14 的中心导航、外点、Esc 和遮罩语义已验。E20 的标题栏主体及新建占位可见，主要间距、控件顺序和菜单锚点可辨。E38 的文本／物理键分档已在共享面板接入，发送组件状态已验，真实输入待验。E39 的键盘标签和第 2 页已验，重开记忆、修饰键释放及组合键送达仍待同一序列。E08、E09、E22、E27、E40 的停止错误、提示、退出返回、热区及真实回显，包内缺动作后的完整状态。E41 两侧均为快捷键编辑占位。E19、E29 归 477 的引导、键位编辑范围。

FAIL
