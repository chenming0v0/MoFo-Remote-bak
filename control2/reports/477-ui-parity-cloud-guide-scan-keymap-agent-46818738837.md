# 辰夕易达 · 477 区修订后云端复验

双端欢迎引导完成态、标题栏聚光边、短句气泡收宽、扫码返回命名、映射开关语义、轮盘虚线和组合键禁用反馈均有本轮证据。桌面设备组聚光下沿仍偏大，双端首句仍拆开「登录」，引导／扫码预览仍有语义残差，组合选键的侧栏分段样式仍不同。其他逐页引导、真实扫码／输入及连续动效缺关键证据，本区不通过。

## 固定版本与图组

- 正式提交 `b9bc5a80045848d0aa89fffc05d9034f24b511e8`，[Actions 46818738837 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46818738837/attempts/1)，构建根 `8199b15bd3c216c0f4d940c9cacaf635c3b908e4`。包内 `build/diagnostics/build.log:113` 为 `BUILD SUCCESSFUL`；`qa/test-results/results.json` 中本区对应的 6 个用例均为 `passed`，全套另有 3 个区外 `unexpected`（服务器重测及双端自建详情）。用例结果只作为走到指定状态的佐证。
- `P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`。`R`、`F` 引用一律取固定提交的 `git show`。`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46818738837`，以下图组在 `E/qa/test-results/parity-states-*` 下。
- `build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4`、`:650`、`:844`、`build/diagnostics/shared-source-before.json:188` 与 21 组比较 JSON、21 份正式元数据的版本、run、attempt 和共享源码摘要一致。逐字节复核 36 份原型依赖、183 份固定提交 `commonMain` 文件，均与清单吻合；共享摘要为 `1847445e79b007699183eb58a98e84161c36220afd5c95daed9f2985e06468f1`。`P/注意事项.md` 不在渲染依赖清单内，验收仍按其原文。84 个原型／正式／差异／并排 PNG 的头部尺寸正确，42 份双侧 ARIA 快照齐备。
- 实看 **21 张并排图**（左原型、右正式）。正式侧 `motion=still`，原型侧截图禁用动画。引导走正式共享应用根的 Wasm 演示；扫码走手机根，扫描输入为夹具；横屏走 `PhoneRemoteScreen`，画面、路由及输入回调均为演示条件。不同演示桌面、虚构地址／指纹和渲染器引起的小幅字体差不计实差。取证接线见 `R/.github/ui-parity/parity-evidence.mjs:25`、`R/.github/ui-parity/parity-states.spec.mjs:16`、`:43`、`:77`、`:176`、`R/.github/ui-parity/ParityFixtures.kt:25`、`:38`。

| 范围 | 实看图组 | 单侧 → 并排 | 状态 |
| --- | --- | --- | --- |
| 手机欢迎 · 5 | `phone-guide-01`、`phone-guide-02`、`phone-guide-03`、`phone-guide-04`、`phone-guide-completed` | 390×844 → 780×844 | 深色、未登录、`PhoneApp` |
| 电脑欢迎 · 9 | `desktop-guide-01`、`desktop-guide-02`、`desktop-guide-03`、`desktop-guide-04`、`desktop-guide-05`、`desktop-guide-06`、`desktop-guide-07`、`desktop-guide-08`、`desktop-guide-completed` | 1440×900 → 2880×900 | 深色、未登录、`DesktopRoot` |
| 手机扫码 · 3 | `phone-scan-finder`、`phone-scan-server`、`phone-scan-review-fingerprint` | 390×844 → 780×844 | 深色、未登录；取景、合成服务器码、确认后进入指纹核对 |
| 手机映射 · 4 | `landscape-remote-operation-base`、`landscape-remote-operation`、`landscape-keymap-edit`、`landscape-keymap-combo-empty` | 844×390 → 1688×390 | 深色横屏、无媒体；入口两态默认关闭，编辑链路预设开启 |

## 已确认对齐

**欢迎步骤与完成态。** `guide-coverage` 附件逐项确认手机 4/4、电脑 8/8 双侧都有对应步骤。首步无「上一步」，中间步有「跳过」，末步为「知道了」；官方账号步自动打开登录选择。两端 `interactions.jsonl` 中最后一次点击均命中 Canvas：手机 `(288.5, 628)`、电脑 `(813.5, 693)`。两张完成图及快照都移除聚光和气泡、保留三种登录方式及「稍后再说」；用例断言没有 `connect` 或后端 `POST`。原型 `P/注意事项.md:35`、`:50`、`:61`、`P/js/guide.js:312`、`:335`；正式 `F/guide/GuideOverlay.kt:163`、`:183`、`F/phone/PhoneGuide.kt:28`、`:52`、`F/desktop/DesktopGuide.kt:61`、`:96`、`R/.github/ui-parity/parity-states.spec.mjs:59`。

| 手机／电脑 | 焦点 | 当步正文核对（`P/js/guide.js:36`、`:52`；`F/guide/GuideRegistry.kt:128`、`:199`） |
| --- | --- | --- |
| —／1/8 | 「我的设备」下的设备组，未登录仅「全部设备」 | 均为「你名下的设备都在这里，绿点表示在线，点一台看它的画面。」 |
| —／2/8 | 侧栏「开始协助」 | 原型「帮别人或让别人帮你时来这里，用设备 ID 和验证码连接。」；正式「帮别人或让别人帮你时来这里，选择账号来源、输入设备 ID，再由对方明确批准。」 |
| —／3/8 | 侧栏「线路与登录」 | 均为「默认线路和三种账号的登录都在这里。」正式短句气泡已按内容收宽，不再撑满 312 dp。 |
| —／4/8 | 标题栏四个业务图标 | 均为「手机作副屏、通知、账号和菜单都在这里。」聚光不含系统窗口按钮。 |
| 1/4／5/8 | 「去登录」 | 均为「有三种登录方式，用一种就行，也可以都登录。」圆角挖孔对齐，断句仍不同。 |
| 2/4／6/8 | 登录选择「官方账号」 | 原型「永久免费的公益服务，只负责打洞，打不通时不会中转。」；正式「公益服务提供账号、设备和连接请求；连接使用实际可用的线路，官方不提供中继。」 |
| 3/4／7/8 | 登录选择「自己的服务器」 | 原型「自己部署的服务器自带中继，打洞失败会自动改走中转。」；正式「使用自己部署的服务器，直连和中继以服务器公布的能力及实际线路为准。」 |
| 4/4／8/8 | 登录选择「Tailscale」 | 均为「在应用里直接接入你的 Tailnet，不用另装 Tailscale 客户端。」 |

- **聚光与气泡。** 两个桌面组已用直角锚点加 6 dp，标题栏第 4 步上边的两行蓝像素在正式侧 `y=1–2`、原型侧 `y=2–3`，已没有 `y=0` 裁边；1 px 不单报。手机第 2–4 步上边从原型 `506/586/666` 到正式 `507/587/667` px，原先的大幅纵移消失。三条登录卡外扩留边、手机气泡下／下／上、桌面各卡下方均对上。蓝色按钮和进度已垂直居中，正式「上一步」在双端 ARIA 中有名。`P/js/guide.js:227`、`:251`、`P/css/guide.css:51`、`:139`；`F/guide/GuideOverlay.kt:283`、`:303`、`:418`、`:525`、`:549`、`:561`、`F/phone/business/PhoneModalParts.kt:39`。
- **扫码取景、返回与结果。** 「我的」右上角入口与登录状态无关，未登录入口有实际点击。取景框四角、扫描线、手电筒和相册位置对上；结果静帧停止画线、显示绿勾和外圈、隐藏工具。取景与结果两侧快照都显示名为「返回」的按钮，固定源码点击后关闭当前扫码栈；系统返回也有弹栈接线。本包的点击是「我的 → 扫一扫」，没有返回动作记录。`P/js/pages.js:89`、`P/js/scan.js:47`、`:52`、`P/css/scan.css:46`、`:118`；`F/phone/PhoneMinePage.kt:69`、`F/scan/ScanScreen.kt:64`、`:81`、`F/scan/ScanViewfinder.kt:73`、`:107`、`F/phone/PhoneScanPage.kt:31`、`F/phone/PhoneModel.kt:385`、`F/phone/PhoneShell.kt:135`。
- **服务器码主动确认。** 预览名称和主机一致，两个 50 px 按钮「重新扫描／添加服务器」居中。用例断言预览阶段没有后端 `POST`，点击「添加服务器」命中 Canvas 后，两侧才回到「我的」上方的第 2 步「核对证书指纹」。正式接线是先退出扫码再带入地址、指纹及名称，没有替用户信任或登录；后续认证弹窗细节由认证区验收。`P/注意事项.md:21`、`:26`、`P/js/scan.js:30`、`:83`、`:87`、`P/css/scan.css:174`；`F/phone/PhoneScanPage.kt:22`、`:34`、`F/scan/ScanResultSheet.kt:104`、`:119`、`:173`、`R/.github/ui-parity/parity-states.spec.mjs:29`。
- **映射开关与编辑。** 操作面板两侧均初始关闭；原型 ARIA 是通用 `button "开关"`，正式快照 `landscape-remote-operation-app.aria.yml:14` 已是可操作、未选中的 `switch "启用按键映射"`，`checked` 接实际状态。开启后按隐藏策略自动收面板及提示、关闭后收键位、开启时显示方案和数量均见正式接线；两张编辑图由 `keymap=on` 预置，只实际点击了「操作 → 编辑键位 → 组合键」。编辑态 13 键位置、编辑条及按钮居中对上，WASD 与普通键、鼠标键、滚轮一样使用外缘虚线；轮盘 glyph 在编辑态不再叠白实线，内摇杆实线保留。编辑条已有「收起编辑工具栏」名称。`P/js/keymap.js:10`、`:105`、`:132`、`:230`、`P/css/keymap.css:551`、`:588`；`F/keymap/KeymapModels.kt:54`、`:77`、`:132`、`F/keymap/KeymapPanel.kt:71`、`:224`、`:234`、`F/session/Controls.kt:76`、`F/session/RemoteOperationPanel.kt:212`、`F/keymap/KeymapLayer.kt:207`、`:241`、`:260`、`:380`。
- **组合空槽与禁用保存。** 「返回」在两侧语义树有名；标题居中、两格「请添加」及 `+` 完整，首格蓝虚线、次格低对比。`保存` 两侧都是 `[disabled]`，正式将整钮降到 35%（同图底色取样原型 `#193462`／正式 `#193561`），不再像可用按钮。0 键有图；1 键禁用及 2–4 键可保存是固定源码判断。`P/js/keymap.js:172`、`:187`、`P/css/keymap.css:804`、`:824`；`F/keymap/KeymapPicker.kt:70`、`:98`、`:121`、`:144`、`:190`、`:583`、`F/keymap/KeymapModels.kt:222`。
- **服务器引导措辞已收为一句（仅源码）。** 已登录时写「选择设备后可在这里看到可用线路和测量值，连接前会核对目标和线路有效期。」未登录也只一条说明。上轮「已登录无目标」两句话不再成立；两种线路口径及该页的实际配对仍待逐页图。`P/注意事项.md:7`、`:85`、`:93`、`P/js/guide.js:75`；`F/guide/GuideRegistry.kt:287`。

## 可单改界面的残差

| 位置 | 原型 | 固定提交 | 状态／复现 | 类型 · 显著度 |
| --- | --- | --- | --- | --- |
| 桌面欢迎第 1 步聚光下沿 | 只包设备组且在其边缘外扩，未登录下蓝线最下两行为 `y=136–137`。`P/js/guide.js:53`、`:259`、`P/css/desktop.css:132` | 半径已修，仍把组容器底部 6 dp 留白计入目标（锚点挂在 padding 外），底线落在 `y=143–144`；同一行下方多圈约 7 px。`F/desktop/DesktopShell.kt:286`、`:360`、`F/guide/GuideOverlay.kt:285`、`:303` | 图证，未登录打开桌面 `desktop-guide-01`；只调目标区域 | 定位 · 细看 |
| 双端「从登录开始」断句 | 正文在「就行，」后折行，第二行完整保留「也可以都登录。」。`P/js/guide.js:37`、`P/css/guide.css:51`、`:94` | 同一句在第 1 行挤进「也可以都登」，第 2 行只剩「录。」；`LineBreak.Paragraph` 在此 Wasm 画面没有实现原型的停顿分行。`F/guide/GuideRegistry.kt:129`、`F/guide/GuideOverlay.kt:525`、`:533` | 图证，`phone-guide-01`、`desktop-guide-05`；排版缺口，与短句容器和按钮居中分开 | 排版 · 一眼 |
| 引导气泡及聚光命中语义 | 气泡是 `dialog "引导"`；聚光是指针快捷入口，不多一个无名按钮。`P/js/guide.js:218`、`:243` | 「上一步」已正名，但气泡正文和操作没有具名分组；聚光区域另暴露匿名 `button`，点击会推进。`F/guide/GuideOverlay.kt:344`、`:479`、`:549` | ARIA，`phone-guide-02` 原型 `:16`、正式 `:14`；`desktop-guide-03` 同样可见。原生焦点／读屏未跑 | 无障碍 · 一眼（读屏导航） |
| 扫码预览结果的语义分组 | 有 `dialog "扫描结果"`，名址和确认按钮在其中。`P/js/scan.js:63` | 「返回」和两枚结果按钮都可区分，但结果 `Column` 缺具名区域，快照中取景提示、标题及名址连成一段。`F/scan/ScanScreen.kt:74`、`:91`、`F/scan/ScanResultSheet.kt:75` | ARIA，`phone-scan-server` 原型 `:18`、正式 `:16`；与返回是否执行分开 | 无障碍 · 细看（读屏导航） |
| 键位画布的消选语义 | 编辑背景用于指针取消选中，不进入无名按钮序列。`P/js/keymap.js:98`、`:342` | 全屏 `clickable { state.select(null) }` 在没有选中项时也占一个无名 `button`；组合页叠上后同样存在。返回／收起／保存这三个具名控件不受影响。`F/keymap/KeymapLayer.kt:71`、`F/session/RemoteSessionScreen.kt:391`、`:244` | ARIA，`landscape-keymap-edit`、`landscape-keymap-combo-empty` 正式快照 `:1` | 无障碍 · 细看（读屏导航） |
| 组合选键侧栏「控制键／数字键」 | 浅灰轨道按左侧键盘行高分配，高亮约 35 px。`P/js/keymap.js:159`、`P/css/keymap.css:893`、`:936` | 使用固定 `mini`，蓝色高亮 28 dp，轨道更黑；同图采样轨道原型约 `#242426`、正式 `#0D0D0E`，看得出侧栏首行比并排原型更矮。`F/keymap/KeymapPicker.kt:361`、`F/session/Controls.kt:176`、`:187` | 图证，`landscape-keymap-combo-empty` 默认「控制键」；不是禁用保存或空槽的回归 | 颜色、尺寸 · 细看 |

## 功能与平台协同

| 位置 | 原型 | 固定提交 | 状态／复现 | 类型 · 显著度 · 归属 |
| --- | --- | --- | --- | --- |
| 欢迎的官方／自建及协助（F10/F11） | 官方永久免费且只打洞、自建宣称失败自动中转；协助指引设备 ID 和验证码。`P/注意事项.md:43`、`:57`、`:63`、`P/js/guide.js:38`、`:47`、`:54` | 可见正文如步骤表。官方不提供中继一致，但是否承诺永久免费及自建自动回退不能从 UI 判；正式要求选来源和明确批准，不能将验证码示例当已实现。`F/guide/GuideRegistry.kt:137`、`:144`、`:180`、`:207` | `phone-guide-02/03`、`desktop-guide-02/06/07`；已登录手机主页步仅源码 | 文案、能力 · 细看 · 服务承诺、中继与协助协议 |
| 逐页引导业务口径（F16/F19/F21–22/F26） | 按默认选线、打洞、最低延迟自动选、跨服验证码、实时数值、不间断换线与设备页恢复来讲。`P/注意事项.md:70`、`:85`、`:97`、`:115`、`P/js/guide.js:66`、`:75`、`:87`、`:104` | 按实际候选、测量口径及明确确认说话；服务器选择不改已建会话；协助通过来源与批准，关闭只止新请求；桌面统计缺项标待采集、换线用于下一次、画质按能力、最小化走会话恢复入口。`F/guide/GuideRegistry.kt:237`、`:287`、`:349`、`:445`、`:458` | 0 对图；各真实页面首次进入 | 文案、能力 · 细看 · 候选、批准、统计、线路与窗口 |
| 扫中后是否保留取景（F48） | 原型在出勾／预览时暂停示意码、保留背景。`P/js/scan.js:50`、`P/css/scan.css:118` | 夹具色块在结果图消失，绿勾后是页面底；原生源码中解析有效就暂停相机并移除预览 View，通用页也不再安装相机内容，没有末帧接线。保留停止识别，末帧交接需原生提供。`F/phone/PhoneScanPage.kt:19`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:160`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanCamera.kt:90` | `phone-scan-finder` → `phone-scan-server` 是夹具状态对照；从真实有效码进入预览仍需补验 | 状态、取景 · 一眼 · Android 相机 |
| 电脑快速登录码（F27） | 同一手机入口还可扫电脑码；已登录预览电脑名／账号并确认，未登录可去登录；原型未做电脑出码页。`P/注意事项.md:18`、`:27`、`:29`、`P/js/scan.js:41` | 取景只承诺服务器登录码，「我的」引导也正确说明先预览名址再核指纹。相机与相册都进服务器凭证解析；`ScanResult.Desktop` 有视图但无正式入口能产出，正式确认仅提示未提供授权。`F/scan/ScanScreen.kt:74`、`F/phone/PhoneScanPage.kt:22`、`:41`、`F/scan/ScanResultSheet.kt:110`、`F/guide/GuideRegistry.kt:425`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:149` | 取景提示有图；电脑码 0/2 个登录态，手机结果不可达；不另算电脑出码视觉缺页 | 能力缺失 · 一眼 · 码类型及登录授权 |
| 操控指南的三种手势（F06） | 默认指针，步骤讲按住拖拽、双指缩放和双指滚动。`P/注意事项.md:124`、`P/js/phone-session.js:21`、`:376` | 正式默认依赖相对指针及鼠标键能力并尊重主动选择。说明仍使用原三句；长按约 350 ms，双指缩放默认关闭，原生触屏路径未见双指滑动转滚轮。`F/integration/UiFormalRemoteMount.kt:154`、`:160`、`F/session/RemoteSessionModels.kt:189`、`F/keymap/KeymapModels.kt:90`、`F/session/RemoteOperationGuide.kt:145`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/ClientInputMapper.kt:125`、`:186`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/AndroidMediaView.kt:135` | 0 组；首次操控、开关缩放与有／无指针能力 | 文案、输入 · 一眼（按说明操作） · 文案可单调，手势需原生协同 |
| 映射设置与 3D（F34/F36/F50） | 有「全屏／右半屏」、游戏锁鼠时的自动隐藏和禁点；震动只改演示状态，方案只在本次会话保存。`P/js/keymap.js:116`、`:197`、`:317`、`P/js/phone-session.js:45` | 正式 3D 依赖本机指针捕获、授权及可用输入；右半屏限制该层手势，不能理解为对端游戏锁鼠时统一屏蔽点击。Android 已接本机触觉反馈，正式方案同为 `sessionOnly`。`F/keymap/KeymapLayer.kt:69`、`:148`、`F/session/RemoteSessionScreen.kt:384`、`F/integration/UiFormalRemoteMount.kt:107`、`:178` | 0 组设置／3D／真输入；真会话切换捕获与控制区 | 功能模型 · 一眼（实际操作） · Android 输入、能力及触觉反馈 |

## 动效：静态源码比较

**0 组连续时序证据。** 以下是静态可确认的挂载和参数；点击日志包含采集等待，不能用来量帧或判缓动。

| 位置 | 原型 | 固定提交 | 取证状态／类型 · 显著度 · 归属 |
| --- | --- | --- | --- |
| 欢迎引导入场、换步、退出 | 全层 350 ms 淡入、聚光几何过渡及呼吸；气泡延后 120/400 ms；全层 240 ms 退场。`P/css/guide.css:3`、`:15`、`:20`、`:63`、`P/js/guide.js:335` | 圆角挖孔有移动弹簧、描边脉冲、气泡双档延迟和淡升；遮罩在目标就绪时直接画，`stop()` 置空会话即移除，没有原型的全层入退场。普通登录层有自己的动效。`F/guide/GuideOverlay.kt:163`、`:281`、`:319`、`:365`、`F/theme/PrototypeModal.kt:51` | 源码差异，首进／点「知道了」；交互与动效 · 细看 · 界面 |
| 手机操控三步 | 拖动轨迹、双指及滚动示意；三热区错峰、引线及「操作」聚光呼吸。`P/js/phone-session.js:376`、`P/css/keymap.css:201`、`:232`、`:327`、`:349`、`:383` | 可见源码接了指点位移、交错入场、动态线和第三步脉冲。正式非观看会话在流已开始且无遮挡时可触发，第一步出现就写共同已读。`F/session/RemoteOperationGuide.kt:154`、`:190`、`:273`、`:325`、`F/session/RemoteSessionScreen.kt:250`、`F/integration/UiFormalRemoteMount.kt:178` | 0 组；首次可控流和手动重看缺证 · 细看 · 界面与真实画面接线 |
| 扫码入场、扫描和结果 | 300 ms 进场、2.2 s 扫线首尾渐隐、扫中停线、绿勾弹入、结果 620 ms 升起。`P/css/scan.css:3`、`:86`、`:118`、`:173` | 300 ms 入场，同周期扫描使用缓动和首尾透明度；有结果停线，勾和结果层各用弹簧。是否按原型次序和体感过渡无连续证据。`F/scan/ScanScreen.kt:48`、`F/scan/ScanViewfinder.kt:60`、`:84`、`F/scan/ScanResultSheet.kt:66` | 0 组；识别、结果、重扫 · 细看 · 界面，原生取景交接另列 |
| 映射层、编辑条、选键和槽位 | 键位 500 ms 弹入及 0/40/80 ms 分组；编辑条弹簧、选页底升及滑块 620 ms，候选槽 1.6 s 呼吸、新槽弹入。`P/css/keymap.css:502`、`:628`、`:747`、`:836`、`:849`、`P/js/motion.js:35` | 键位 420 ms／逐键 20 ms，编辑条 260 ms；选页底升、滑块 280 ms，候选槽现为 1.6 s 但只调描边 alpha，已填槽接 `Pop`。`F/keymap/KeymapLayer.kt:87`、`F/keymap/KeymapPanel.kt:169`、`F/keymap/KeymapPicker.kt:61`、`:164`、`F/theme/PrototypeIndicator.kt:34` | 源码参数差异；开关、收放、切页、填槽都缺连续证据 · 细看 · 界面 |
| 共享转场和装饰 | 分方向换页、子项错峰、Tab／侧栏选中反馈、普通弹层升缩、背景慢推、玻璃扫光。操作面板子页分项动。`P/js/app.js:38`、`:69`、`:87`、`P/css/motion.css:100`、`:310`、`:397`、`:453`、`:483` | 有手机详情进／退方向、桌面入场及列表错峰、侧栏选中、共享弹层、背景及扫光；映射设置从操作面板进入／退出时整块过渡，和原型分项错峰不同。`F/phone/PhoneShell.kt:155`、`F/desktop/DesktopShell.kt:127`、`:468`、`F/desktop/DesktopDevicesPage.kt:164`、`F/theme/PrototypeModal.kt:66`、`F/theme/PrototypeRouteBackground.kt:78`、`F/theme/PrototypeRouteGlass.kt:42`、`F/session/RemoteOperationPanel.kt:68`、`:96` | 0 组；进退、切页、展开／关闭 · 细看 · 界面 |
| 系统减少动态（F37） | `prefers-reduced-motion` 全局缩短动画，JS 指示器也读取；评审「动态背景」只管装饰。`P/css/tokens.css:134`、`P/js/motion.js:11`、`:40`、`P/css/motion.css:556` | 共享组件有 `LocalPrototypeMotion`，正式 Android／Windows 根没有传入系统偏好，默认 `reduced=false, decorations=true`；局部弹簧如开关也有独立路径。各平台自身能缩短哪些仍须真机取证。`F/theme/OreachMotion.kt:44`、`F/phone/PhoneShell.kt:93`、`F/desktop/DesktopApp.kt:31`、`F/session/Controls.kt:66`、`F/session/Motion.kt:43` | 应用接线缺口；系统开关前后 0 组 · 一眼（开启后） · 平台与共享动效 |

## 缺证与复拍顺序

| 范围 | 缺证及复拍建议 |
| --- | --- |
| 欢迎其他操作 | 完成态双端已拍。点聚光、后退到「去登录」并关闭引导拥有的登录层、跳过、离开中断、重启已读、手动重看均 0 组；双端已读和返回分支仅有源码。先录双端退出／重看，再补浅色、手机横屏、桌面窄窗／缩放。`P/注意事项.md:35`、`:39`、`P/js/guide.js:335`、`:384`；`F/guide/GuideOverlay.kt:163`、`:254`、`F/guide/GuideRegistry.kt:536`、`F/phone/PhoneShell.kt:88`、`F/desktop/DesktopApp.kt:23`。 |
| 其他逐页引导 | 0 组。按手机已登录主页 6 步、电脑设备首行、双端设备页 6 步及等待／无候选／不可控、服务器 3/最多 7 步、协助未登录／控制面／纯 Tailscale、手机「我的」3/5 步、手机操控 3 步、电脑远控 6 步补证。重点核真实弹层开合、缺目标跳步、滚动定位；正式源码已经接了设备首行、协助输入／批准目标及真实桌面控制中心，不能用这些接线代替实拍。`P/注意事项.md:52`、`:68`、`:83`、`:95`、`:105`、`:113`；`F/guide/GuideOverlay.kt:216`、`:269`、`F/desktop/DesktopDevicesPage.kt:94`、`F/phone/PhoneAssistPage.kt:138`、`F/desktop/DesktopAssistPage.kt:111`、`F/desktop/DesktopGuide.kt:74`、`F/desktop/DesktopRemoteWindow.kt:100`。 |
| 扫码 | 0 组原生取景／相册，0 次扫码返回或重扫记录。先从取景、服务器预览分别点返回并核没有进入添加；补重扫、已登录入口、授权拒绝及恢复、无摄像头、无效码、相册取消、手电筒和真实部署码的主动确认。设备码链路接通后再拍两种登录态。`P/注意事项.md:18`、`:29`、`P/js/scan.js:52`、`:83`；`F/phone/PhoneScanPage.kt:19`、`:31`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:100`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidQrCamera.kt:31`。 |
| 按键映射 | 已有关闭开关及预设开启后的编辑／空组合图。实际切换后的键位层、工具条与提示、折叠、选中／拖动／删除、清空及取消恢复、单键分类、组合 1–4 键及第五键限制、设置即时回退、3D 与震动均 0 组；真实按下／释放亦 0 组。先补关闭／开启快照和一次鼠标键混组保存，再补真会话与旋转。`P/js/keymap.js:116`、`:230`、`:243`、`:304`；`F/session/RemoteOperationPanel.kt:96`、`:212`、`F/keymap/KeymapModels.kt:143`、`:222`、`F/keymap/KeymapPicker.kt:583`、`F/keymap/KeymapLayer.kt:93`。 |
| 连续动效 | 0 组。按同视口同输入录到稳定并保留帧时间：首进及换步／退场、扫码至少两周期后识别／重扫、映射进入及填槽、共享换页／弹层；另录系统减少动态前后。时间基准见 `P/css/guide.css:15`、`P/css/scan.css:86`、`P/css/keymap.css:502`、`P/css/tokens.css:134`；正式入口见 `F/guide/GuideOverlay.kt:319`、`F/scan/ScanViewfinder.kt:60`、`F/keymap/KeymapLayer.kt:87`、`F/theme/OreachMotion.kt:44`。 |

桌面设备组的聚光下沿与双端首句断行仍有界面实差，连续动效和逐页引导关键路径没有有效证据；现有完成态、合成扫码和无媒体键位夹具不覆盖这些缺口。

FAIL
