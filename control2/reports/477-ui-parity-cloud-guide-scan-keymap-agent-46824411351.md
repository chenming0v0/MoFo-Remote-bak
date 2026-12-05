# 辰夕易达 · 477 区云端独立复验

桌面欢迎第 1 步的聚光下沿已对齐，双端「从登录开始」已在逗号后换行，手机四步、桌面八步的完成态均保留登录选择。双端首句气泡仍明显窄于原型，引导及扫码结果仍缺具名分组，组合键侧栏仍偏矮、偏黑。逐页引导、键位填槽保存、连续动效及原生相机仍缺对应证据，本区不通过。

## 固定版本与证据

- 正式提交 `0dd46d98de7f4d3bf05fc26deea8a1810b1ed028`，[Actions 46824411351 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46824411351/attempts/1)，构建根 `26f8ed5e1b755590396419755c06aa63ce54fc5a`。本次正式源码一律取 `git show <SHA>:<路径>`；上一轮终稿只用于定位复验点。
- 路径：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`（原型及 `注意事项.md`）；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46824411351`；`Q` = `E/qa/test-results`。表内组目录以 `Q/parity-states-` 为前缀，场景名后接 `-pair.png`、`-app.aria.yml` 等后缀。
- `E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4`、`:650`、`:844` 和 `E/build/diagnostics/shared-source-before.json:188` 与本区 21 份比较 JSON、21 份正式元数据的 SHA、run、attempt、共享源码摘要相符。重算 183 份提交内 `commonMain` blob 和 36 份本地原型资源，均与清单相符；共享摘要 `464b47277efd23cefc942c197de77e249cbde1521a9a4ac5747dd62beee8acbc`。`注意事项.md` 不在渲染清单内，按本地原文验收。核了 84 个 PNG 文件头和尺寸，42 份双侧 ARIA 齐备。
- `E/build/diagnostics/build.log:113` 和 `E/build/diagnostics/shared-tests.log:91` 记录云端构建成功；`Q/results.json` 本区 6 个 Playwright 用例均为 `passed`（全运行 `109 expected / 0 unexpected`）。本区 Welcome、扫码四个目录有共享应用状态和 DTO；横屏两个目录是组件夹具，`final_state: null`、状态历史为空，DTO 均只有 `preview.stream_configuration`。正式截图请求 `motion=still`，原型截图禁用动画；扫描输入为合成凭证，横屏为无媒体会话夹具。接线见 `R/.github/ui-parity/parity-evidence.mjs:20`、`R/.github/ui-parity/parity-states.spec.mjs:16`、`:43`、`:77`、`:176`、`R/.github/ui-parity/ParityFixtures.kt:25`、`:38`。

| 组目录与尺寸（单侧 → 并排） | 实看并排图，左原型／右正式（8 张） | 其余同版证据（13 组，不作视觉结论） |
| --- | --- | --- |
| `desktop-first-launch-guide` · 未登录、深色，1440×900 → 2880×900 | `desktop-guide-01`、`desktop-guide-05`、`desktop-guide-completed` | `desktop-guide-02/03/04/06/07/08` 的双侧 ARIA、比较 JSON 与 `interactions.jsonl` |
| `phone-first-launch-guide` · 未登录、深色，390×844 → 780×844 | `phone-guide-01`、`phone-guide-completed` | `phone-guide-02/03/04` 的双侧 ARIA、比较 JSON 与 `interactions.jsonl` |
| `phone-scan-finder`、`phone-scan-server` · 未登录、深色，390×844 → 780×844 | `phone-scan-server` | `phone-scan-finder`、`phone-scan-review-fingerprint` 的双侧 ARIA、比较 JSON 与对应目录的 `interactions.jsonl`、`demo-dto.json` |
| `landscape-remote-operation`、`landscape-keymap-editing` · 深色横屏，844×390 → 1688×390 | `landscape-keymap-edit`、`landscape-keymap-combo-empty` | `landscape-remote-operation-base`、`landscape-remote-operation` 的双侧 ARIA、比较 JSON 与操作组 `interactions.jsonl`、`demo-dto.json` |

## 欢迎与首次引导

| 复验项 | 原型和固定实现 | 本轮结果、显著度与归属 |
| --- | --- | --- |
| 桌面第 1 步设备组聚光 | 原型聚光圈住 `.side-group`，不含组外底部 `margin`，外扩 6 px：`P/js/desktop-shell.js:60`、`P/js/guide.js:53`、`:259`、`P/css/desktop.css:132`。正式把 `guide()` 移到 `padding(bottom = 6.dp)` 内侧，保留外扩及圆角：`F/desktop/DesktopShell.kt:286`、`:365`、`F/guide/GuideOverlay.kt:285`、`:303`。 | **下沿通过。** 未登录且只显示「全部设备」时，`desktop-guide-01-pair.png` 逐侧取 `x=110`（各从左上起算），蓝色 `#3482FF` 下沿为原型 `y=136–137`、正式 `y=137–138`，相差 1 px，原有多圈一截留白已消失。已登录多设备组未拍。 |
| 双端「从登录开始」 | 原型正文按标点换行，最多 312 px：`P/js/guide.js:37`、`P/css/guide.css:51`、`:94`。正式给 `welcome-1` 在「就行，」后强制换行，`IntrinsicSize.Max` 随较长一行收宽：`F/guide/GuideRegistry.kt:129`、`F/guide/GuideOverlay.kt:479`、`:525`、`:533`。 | **断句通过，宽度有实差。** `phone-guide-01-pair.png`、`desktop-guide-05-pair.png` 均整行显示「也可以都登录。」；但两端原型约 312 px，正式约 221 px，气泡左右各缩约 45 px，跳过与下一步向内移。布局 · 一眼 · 只改 UI，短句按内容收宽与这一条长句分开处理。 |
| 桌面第 1 步气泡断句 | 同一句「你名下的设备都在这里，绿点表示在线，点一台看它的画面。」：`P/js/guide.js:53`、`P/css/guide.css:94`；`F/guide/GuideRegistry.kt:199`、`F/guide/GuideOverlay.kt:533`。 | `desktop-guide-01-pair.png` 左侧在「在线，」后换行，右侧把「点一台」分到两行。第 5 步的特例不覆盖这一段。排版 · 细看 · 只改 UI。 |
| 4／8 步与完成态 | 规则要求介绍登录选项并把选择窗留下：`P/注意事项.md:35`、`:43`、`:50`、`:61`、`P/js/guide.js:312`、`:335`。正式末步 `keep=true`，结束后解除引导对弹窗的所有权：`F/guide/GuideRegistry.kt:151`、`F/guide/GuideOverlay.kt:163`、`:183`、`F/phone/PhoneGuide.kt:28`、`:52`、`F/desktop/DesktopGuide.kt:61`、`:96`。 | **顺序、动作和完成态通过。** `Q/results.json` 的 `guide-coverage` 双侧逐步为真，桌面先设备组／协助／线路／右上角，再接手机同样的「去登录 → 官方 → 自建 → Tailscale」。正式动作日志手机 `:7`、`:8` 点「知道了 4/4」命中 Canvas `(288.5,628)`，桌面 `:15`、`:16` 点「知道了 8/8」命中 `(813.5,693)`；两张完成图均无引导遮罩／聚光／气泡，留下「官方账号／自己的服务器／Tailscale／稍后再说」（完成态 ARIA 手机正式 `:10`、桌面正式 `:24`）。两组 `demo-dto.json` 共 23／41 条调用，均无 `connect` 或后端 `POST`。 |
| 引导分组及聚光命中 | 原型 `dialog "引导"` 分组，聚光由普通节点接指针点击：`P/js/guide.js:218`、`:243`。正式聚光 `Role.Button` 无名，气泡是未分组的 `Box`；「上一步」单独具名：`F/guide/GuideOverlay.kt:344`、`:479`、`:549`。 | **ARIA 实差。** `phone-guide-01` 原型 `:10`、正式 `:7`，`desktop-guide-05` 原型 `:20`、正式 `:21`；读屏树多一枚无名按钮，正文与本步动作缺具名入口，双端中间步「上一步」仍具名。无障碍 · 一眼（读屏导航）· 只改 UI，原生焦点与按键动作未取证。 |

未实看的欢迎步骤按 ARIA 核对：`desktop-guide-03` 两侧「默认线路和三种账号的登录都在这里。」，`desktop-guide-04` 两侧「手机作副屏、通知、账号和菜单都在这里。」，`phone-guide-04`／`desktop-guide-08` 两侧 Tailscale 文案及「知道了」一致；首次步无「上一步」，中间步有「跳过」，末步只留下「上一步／知道了」。标题栏是否裁边、短句气泡的宽度及三张登录卡的精确锚点未实看；其绑定分别见 `P/js/guide.js:38`、`:55`、`F/guide/GuideRegistry.kt:137`、`:214`、`F/guide/GuideOverlay.kt:285`、`:375`。官方、自建及协助步骤的实质文案差异见协同项。

## 扫码与键位编辑

| 复验项 | 原型和固定实现 | 本轮结果、显著度与归属 |
| --- | --- | --- |
| 扫码入口、取景与返回 | 手机「我的」始终有入口，取景有「返回／手电筒／相册」：`P/注意事项.md:18`、`P/js/pages.js:89`、`P/js/scan.js:47`、`P/css/scan.css:46`。正式入口与头部动作见 `F/phone/PhoneMinePage.kt:69`、`F/scan/ScanScreen.kt:64`、`:81`；返回出栈、重扫重建识别见 `F/phone/PhoneScanPage.kt:31`、`F/phone/PhoneShell.kt:135`。 | 未登录「我的 → 扫一扫」实际点击命中 Canvas（两扫码目录 `interactions.jsonl:2`、`:4`）；取景双侧 ARIA 的返回和工具齐备，结果两侧返回仍具名。取景图未实看；返回、系统返回、重扫和工具均无动作记录。 |
| 扫码结果与主动确认 | 原型扫中停线、打勾，显示名称和主机，点「添加服务器」才进指纹核对：`P/注意事项.md:21`、`:26`、`P/js/scan.js:30`、`:87`、`P/css/scan.css:118`、`:173`；正式见 `F/scan/ScanViewfinder.kt:73`、`:107`、`F/scan/ScanResultSheet.kt:104`、`:119`、`:173`、`F/phone/PhoneScanPage.kt:34`。 | **服务器码的静态预览及确认链路对齐。** `phone-scan-server-pair.png` 两侧绿勾及外圈、结果标题、演示名称／主机和双按钮齐备，工具隐藏且画面不再画扫描线。`phone-scan-server/interactions.jsonl:6`、`:7` 点「添加服务器」命中 Canvas `(278.5,781)`；`phone-scan-review-fingerprint` 两侧 ARIA 出现同一示例主机及「核对证书指纹」，图未实看。该组 15 条 `demo-dto.json` 无 `POST` 或 `connect`。没有点击「信任并保存」或登录；真实相机末帧另列。 |
| 流入扫码结果的读屏结构 | 原型 `dialog "扫描结果"` 内含名址和两枚操作：`P/js/scan.js:63`。正式结果 `Column` 无具名语义，取景提示仍在外层：`F/scan/ScanScreen.kt:74`、`:91`、`F/scan/ScanResultSheet.kt:75`。 | **ARIA 实差。** `phone-scan-server` 原型 `:18`、正式 `:16`；正式把取景提示、结果标题及名址合并成一段，两枚按钮可读但不归入具名结果区域。无障碍 · 细看（读屏导航）· 只改 UI。 |
| 映射默认状态、编辑条与方向盘 | 原型默认关、13 键及编辑虚线：`P/js/keymap.js:10`、`:26`、`:105`、`:132`、`P/css/keymap.css:551`、`:588`。正式见 `F/keymap/KeymapModels.kt:54`、`:77`、`F/keymap/KeymapPanel.kt:71`、`:204`、`:239`、`F/keymap/KeymapLayer.kt:241`、`:260`、`:380`、`F/session/RemoteOperationPanel.kt:217`。 | `landscape-remote-operation-app.aria.yml:14` 的具名 `switch "启用按键映射"` 未选中，原型为「开关」按钮；没有真实打开开关。编辑组 `keymap=on` 预置，仅实际点击「操作 → 编辑键位 → 组合键」（该组 `interactions.jsonl:2`、`:5`、`:8`）。编辑图对齐 13 键布局、工具条和 WASD 外缘虚线；正式保留内摇杆实线、不再叠外圈白实线。不同演示背景及任务栏来自桌面画面夹具（`P/js/phone-session.js:147`、`R/.github/ui-parity/ParityFixtures.kt:38`），不算键位层差异。 |
| 组合键空槽及保存门槛 | 原型两空槽、首格蓝虚线，少于 2 键禁用保存：`P/js/keymap.js:172`、`:187`、`:272`、`P/css/keymap.css:804`、`:824`。正式 `F/keymap/KeymapPicker.kt:70`、`:98`、`:121`、`:144`、`:583`、`F/keymap/KeymapModels.kt:222`。 | **0 键态对齐。** `landscape-keymap-combo-empty-pair.png` 两格「请添加」、`+` 和首格蓝虚线齐备，保存整钮暗化；双侧 ARIA 有「返回」及 `button "保存" [disabled]`（原型 `:7`、正式 `:6`）。1 键禁用、2–4 键可存、第五键被拦及鼠标混组仅有源码接线，未实际填槽。 |
| 组合键侧栏分段 | 原型「控制键／数字键」轨道按键盘行高分配、浅灰色：`P/js/keymap.js:159`、`P/css/keymap.css:893`、`:936`。正式仍使用通用 `mini`，选中高度 28 dp、黑色叠底：`F/keymap/KeymapPicker.kt:361`、`F/session/Controls.kt:218`、`:229`。 | **视觉实差。** 同一空组合图默认「控制键」，蓝底约 35 px 对 28 px，轨道在逐侧 `(742,147)` 取样为 `#242426` 对 `#0D0D0E`；左轨与首行键高接近，右轨更矮、更暗。尺寸、颜色 · 细看 · 只改 UI。数字键切换无记录。 |
| 键位编辑画布的无名控件 | 原型编辑画布不增加匿名按钮，拖拽和选择由指针事件处理：`P/js/keymap.js:86`、`:349`。正式编辑时整屏 `clickable { state.select(null) }`，无选中项或组合页覆盖时仍挂载：`F/keymap/KeymapLayer.kt:69`、`:75`、`F/session/RemoteSessionScreen.kt:250`、`:398`。 | **ARIA 实差。** 编辑图与空组合图的正式 ARIA 首行多一个无名 `button`，与「收起编辑工具栏／返回／保存」的具名动作分开。无障碍 · 细看（读屏导航）· 只改 UI。 |

本提交实际改动是桌面设备组锚点顺序、`welcome-1` 换行，以及从 `F/keymap/KeymapPanel.kt:350`、`:368` 给共享滑块传标签。`F/session/Controls.kt:127`、`:143` 现在提供数值范围、可设置进度、键盘焦点和方向键；键位透明度、按键放大、镜头灵敏度及 3D 双轴可复用。原型是具名 `input[type=range]`（`P/js/keymap.js:116`、`:202`）；本包无设置页的 ARIA 或输入记录，不能据代码改动判定滑块读屏已通过。`GuideRegistry`、扫码组件、`KeymapLayer`、`KeymapPicker` 及本区 `parity-states.spec.mjs` 场景在该提交未改；共享 `OreachChoiceRow` 的单选语义改动不涉及这里的 `OreachSegmented`。

## 共享动效与操控指南

**连续时序：0 组。** 本包是静帧、语义树和离散交互日志；动作时间包含等待和截图，不能读作入场、扫线或切页时长。以下为静态接线和源码差异。

| 范围 | 原型 | 固定实现与判定 |
| --- | --- | --- |
| 欢迎入场／换步／退出 | 全层 350 ms 淡入、挖孔移动与 1.8 s 呼吸，气泡延后 120／400 ms，结束全层淡退 240 ms；`P/css/guide.css:3`、`:15`、`:20`、`:63`、`P/js/guide.js:335`。 | 正式聚光移动用弹簧、有 1.8 s 脉冲和两档气泡延迟；遮罩在目标就绪时直接画，结束置空会话即移除，全层淡入退场未实现。`F/guide/GuideOverlay.kt:163`、`:281`、`:319`、`:365`。只改 UI · 细看，完成图验证的是终态。 |
| 扫描与结果 | 300 ms 入场、2.2 s 扫线，扫中勾弹入，结果 620 ms 底升；`P/css/scan.css:3`、`:86`、`:118`、`:173`。 | 正式同为 300 ms 入场、2.2 s 扫线且两端渐隐，勾与结果各用弹簧。`F/scan/ScanScreen.kt:48`、`F/scan/ScanViewfinder.kt:60`、`:84`、`F/scan/ScanResultSheet.kt:66`。界面 · 细看，未取证实际次序、节奏及重扫。 |
| 映射层、编辑条和组合槽位 | 键位 500 ms／0、40、80 ms 分组，条入场 550 ms 并可折起，分段滑块 620 ms，候选槽 1.6 s 呼吸、填槽弹入；`P/css/keymap.css:502`、`:628`、`:747`、`:836`、`:849`、`P/js/motion.js:40`。 | 正式键位 420 ms／逐键 20 ms，编辑条 260 ms，分段滑块 280 ms；候选槽 1.6 s 调描边透明度，填槽接 `Pop`。`F/keymap/KeymapLayer.kt:87`、`F/keymap/KeymapPanel.kt:169`、`F/keymap/KeymapPicker.kt:61`、`:164`、`F/theme/PrototypeIndicator.kt:42`。参数实差 · 细看 · 只改 UI，空槽图不验证呼吸或填槽。 |
| 共享转场与装饰 | 按方向换页、子项错峰、导航选中反馈、弹层升缩、背景慢推及玻璃扫光；操作面板子页分项进退。`P/js/app.js:39`、`:69`、`:88`、`P/css/motion.css:100`、`:310`、`:397`、`:453`、`:483`。 | 已接手机详情方向、桌面换页与列表错峰、导航反馈、共享弹层和装饰；映射设置为整块转场。该提交重画线路背景的底图／玻璃，保留同一慢推动画相位，不构成动效取证。`F/phone/PhoneShell.kt:158`、`:243`、`F/desktop/DesktopShell.kt:127`、`F/desktop/DesktopDevicesPage.kt:164`、`F/theme/PrototypeModal.kt:66`、`F/theme/PrototypeRouteBackground.kt:86`、`F/theme/PrototypeRouteGlass.kt:42`、`F/session/RemoteOperationPanel.kt:68`、`:102`。界面 · 细看，进退、展开与关闭均待时序证据。 |
| 手机操控指南三步 | 手势示意、三热区及「操作」聚光；原型「上一步」有名字。`P/注意事项.md:124`、`P/js/phone-session.js:372`、`:394`、`P/css/keymap.css:111`。 | 正式有手势动画、错峰引线和聚光脉冲；首进在可播放流、非观看且无遮挡时挂载。「上一步」只画箭头，源码没有对应名称（不同于通用欢迎气泡）。`F/session/RemoteOperationGuide.kt:75`、`:87`、`:154`、`:273`、`:325`、`F/session/RemoteSessionScreen.kt:109`、`:216`、`:256`、`F/integration/UiFormalRemoteMount.kt:178`。动效待验；返回命名可单改 UI，需补三步及其 ARIA。 |
| 系统减少动态 | CSS 全局缩短动画，JS 指示器读 `prefers-reduced-motion`；评审里的关闭动态背景只管装饰。`P/css/tokens.css:134`、`P/js/motion.js:11`、`:40`、`P/css/motion.css:556`。 | `LocalPrototypeMotion` 默认 `reduced=false, decorations=true`；正式 Android／Windows 共享根未接系统偏好，一些控件还有各自弹簧。`F/theme/OreachMotion.kt:44`、`F/phone/PhoneShell.kt:93`、`F/desktop/DesktopApp.kt:31`、`F/session/Controls.kt:79`。系统偏好接线缺口 · 一眼（启用后）· 平台与共享 UI；缺开关前后同操作对照。 |

## 业务及平台协同

| 位置 | 对照及证据 | 归属与影响 |
| --- | --- | --- |
| 欢迎账号及协助说明 | 原型官方「永久免费、只打洞、不转发」，自建「打洞失败自动中转」，协助「设备 ID 和验证码」。正式说明官方提供账号／设备／请求且不中继，自建按能力和实际线路，协助选账号来源并由对方明确批准。`P/注意事项.md:43`、`:63`、`P/js/guide.js:38`、`:54`；`F/guide/GuideRegistry.kt:137`、`:144`、`:207`；`phone-guide-02/03`、`desktop-guide-02/06/07` 双侧 ARIA。 | 文案及能力 · 细看 · 服务承诺、中继与协助协议；不可仅改文案宣称旧流程可用。 |
| 逐页说明的业务口径 | 原型按默认线路、最低延迟自动选、跨服验证码、实时统计、不间断换线及设备页恢复讲解；正式按可用候选和显式确认讲，协助要来源和批准，切换只影响下次且窗口从任务栏恢复。服务器页已记录单句，`P/注意事项.md:68`、`:83`、`:95`、`:113`、`P/js/guide.js:66`、`:75`、`:87`、`:104`；`F/guide/GuideRegistry.kt:237`、`:287`、`:348`、`:445`、`:458`。 | 文案及能力 · 细看 · 线路、协助、统计与会话；固定源码可对照，首次打开真实页面的气泡尚无图。 |
| 扫码识别后的取景末帧 | 原型 `.found` 暂停示意码并保留在绿勾后（`P/js/scan.js:50`、`P/css/scan.css:118`）；结果对图右侧为页面底色。正式 `F/phone/PhoneScanPage.kt:19` 在有结果时卸载相机内容，`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:160` 对有效凭证暂停识别，`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanCamera.kt:90` 移除预览 View。 | 状态 · 一眼 · Android 取景，保留末帧需平台提供；对图没有真实摄像头帧。 |
| 电脑快速登录码 | 原型同一入口展示已登录「确认登录」和未登录「去登录」，原型没做电脑出码页。`P/注意事项.md:20`、`:27`、`:29`、`P/js/scan.js:41`。正式取景只写服务器码；相机与相册都走服务器凭证解析，`ScanResult.Desktop` 有预览视图，但正式入口不产生该结果，确认只提示授权未提供。`F/scan/ScanScreen.kt:74`、`F/phone/PhoneScanPage.kt:22`、`:41`、`F/scan/ScanResultSheet.kt:110`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:149`。 | 能力缺失 · 一眼 · 码类型及登录授权，两种手机登录态均无结果链路，不能拿服务器码替代。 |
| 手机手势及键位真实输入 | 原型操控指南写拖拽、双指缩放和滚动；映射有全屏／右半屏、锁鼠相关的隐藏与禁点。`P/js/phone-session.js:376`、`P/js/keymap.js:197`。正式默认指针受能力门控，触屏指针拖拽有长按阈值，双指缩放默认关；Android 触屏路径未见双指滑动转滚轮。3D 实际依赖本机指针捕获、已授权输入，热区限制的是映射手势。`F/integration/UiFormalRemoteMount.kt:154`、`:178`、`F/keymap/KeymapLayer.kt:69`、`:148`、`F/session/RemoteSessionScreen.kt:390`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/ClientInputMapper.kt:125`、`:186`。 | 输入及说明 · 一眼（按指引操作）· Android／引擎；真实按下、释放、震动及切换捕获均无证。正式手机方案 `sessionOnly`，与原型本次会话保存范围一致。 |

## 缺证与补拍顺序

1. **欢迎与逐页引导。** 先补点聚光推进、上一步退出引导自开的登录窗、跳过／离开中断、重启已读、两端重看入口，再补浅色、手机横屏和桌面窄窗。后续场景 0 组：手机登录后主页 6 步、桌面设备首行、双端设备详情 6 步及不可控门控、服务器未登录 3 步／已登录最多 7 步、协助含纯 Tailscale、手机「我的」3／5 步、手机操控 3 步、电脑远控 6 步。核真实弹层归属、滚动和跳步。`P/注意事项.md:35`、`:52`、`:68`、`:83`、`:95`、`:105`、`:113`；`F/guide/GuideOverlay.kt:216`、`:254`、`:269`、`F/guide/GuideRegistry.kt:488`、`:536`。包内 `GuideLifecycleTest.xml` 覆盖部分状态逻辑，未提供这些的 UI 轨迹。
2. **扫码。** 两个现有夹具中没有返回或重扫动作。分别从取景／结果点返回并核不进入添加，再录重扫及已登录入口。原生相机、相册、权限拒绝／恢复、无效码、手电筒、相册取消与真实部署码确认均为 0 组；另录扫中停识别后的末帧。解析用例 `ScanPayloadTest.xml` 只证凭证格式。`P/注意事项.md:18`、`P/js/scan.js:52`、`:83`；`F/phone/PhoneScanPage.kt:19`、`:31`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:97`、`:112`。
3. **键位编辑。** 补实际开关、开启后的键位层和工具条、工具条折叠、选中／拖动／删除、清空后取消恢复、选键分类、组合 1–4 槽及第五键提示。优先录两键（含鼠标键）从禁存变可存、回画布、完成整套保存；另补设置滑块的 ARIA 和实际调整、3D 与授权会话输入。当前 `KeymapPersistenceTest.xml` 的模型用例不替代 UI 操作。`P/js/keymap.js:116`、`:243`、`:272`、`:304`；`F/keymap/KeymapPanel.kt:204`、`:350`、`F/keymap/KeymapModels.kt:143`、`:222`、`F/keymap/KeymapPicker.kt:583`。
4. **连续动效。** 同视口、同输入录到稳定并保留帧时间：欢迎首进／换步／退出，扫码两周期后识别／重扫，映射开启／收放工具条／分段切换／填槽，共享换页与弹层，以及系统减少动态前后。与原生相机、远控输入分别验收。

FAIL
