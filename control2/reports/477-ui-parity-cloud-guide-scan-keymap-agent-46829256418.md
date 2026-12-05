# 辰夕易达 · 490 / 477 区独立复验

**本区不通过。** 双端欢迎长句的气泡宽度和断行、引导与扫码结果的具名弹窗、键位编辑的整屏匿名按钮、组合键侧栏高度与底色均已复验。手机四步、桌面八步真实点完，留下登录选择；服务器码夹具也确实从预览点进了指纹核对。仍有 **5 项 UI 可独立调整的实差**（静帧 1、选中态语义源码 1、动效源码 3）、**5 项业务／平台协同差异**、**4 类关键缺证**。扫码原生链路、组合键保存及连续动效未验收。

## 版本与取证

- [Actions 46829256418 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46829256418/attempts/1)，正式 `8c5bfd2016cb7e2e577b431453ef59eb27e9542b`，构建根 `e3c7d883ea30aec3f007ead8bfa3321b3f582253`。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4`、`:650`、`:844` 和 `E/build/diagnostics/shared-source-before.json:2` 相符；对照 31 个本区共享源码 blob、8 个本地 guide/scan/keymap/motion 渲染文件的哈希，均一致。21 份比较 JSON／21 份正式元数据的提交、run、attempt 与共享摘要 `8e1883643ca4c95043224316e124bafdefcb77ae7019089570d22949caec8388` 相符；84 张 PNG 的文件头／尺寸和 42 份 ARIA 齐备。旧原稿只用于定位。
- 路径简称：`P` 为唯一基准 `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R` 为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` 为 `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`，`A` 为 `R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android`，`T` 为 `R/.github/ui-parity`，都只读固定 SHA。`E` 为 `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46829256418`，`Q` 为 `E/qa/test-results`。下表目录冠以 `Q/parity-states-`；场景名接 `-pair.png`、`-app.aria.yml`、`-reference.aria.yml` 等。
- `Q/results.json:4603`、`:4648`、`:4698`、`:4768`、`:4938`、`:5368` 的本区六个用例均 `passed`。全量唯一失败为另区的连接用例：两枚「连接」同时匹配，测试在定位阶段停下，不能证明重试已完成（`Q/results.json:124`、`:141`、`:5426`）；不计入本区。正式侧取图用 `motion=still`，参考图禁用动画；扫码是合成凭证，横屏是无媒体组件夹具，两者不替代相机或远端输入（`T/parity-evidence.mjs:25`、`T/parity-states.spec.mjs:33`、`:81`、`:178`、`T/ParityFixtures.kt:25`、`:39`）。

| 目录（单侧像素，均深色） | 实看 8 组：左原型／右正式 | 其余 13 组仅用同版 ARIA／元数据／日志 |
| --- | --- | --- |
| `desktop-first-launch-guide`（1440×900） | `desktop-guide-01`、`desktop-guide-05`、`desktop-guide-completed` | `desktop-guide-02/03/04/06/07/08` |
| `phone-first-launch-guide`（390×844） | `phone-guide-01`、`phone-guide-completed` | `phone-guide-02/03/04` |
| `phone-scan-finder`、`phone-scan-server`（390×844） | `phone-scan-server` | `phone-scan-finder`、`phone-scan-review-fingerprint` |
| `landscape-remote-operation`、`landscape-keymap-editing`（844×390） | `landscape-keymap-edit`、`landscape-keymap-combo-empty` | `landscape-remote-operation-base`、`landscape-remote-operation` |

## 本轮重点复验

| 项目 | 原型 ↔ 正式 | 同版证据与结论 |
| --- | --- | --- |
| 欢迎长句与断行 | `P/js/guide.js:37`、`:53`，`P/css/guide.css:51`、`:94` ↔ `F/guide/GuideRegistry.kt:129`、`:200`，`F/guide/GuideOverlay.kt:527`。正式的 `welcome-1`／`shell-1` 用 312 dp，分别在「就行，」「在线，」后断行；其他步骤仍按内容收宽，封顶 312 dp。 | **通过。** `phone-guide-01-pair.png`、`desktop-guide-05-pair.png` 都完整将「也可以都登录。」排到下一行，气泡恢复约 312 px，跳过、下一步不再挤向中央；正式 `interactions.jsonl` 两端分别 `:1`／`:9` 的具名气泡边界宽 312 px。`desktop-guide-01-pair.png` 两侧第二行均从「点一台」开始；设备组聚光下沿取各侧 `x=110` 为 `y=136–137`／`137–138`，维持对齐（`P/js/guide.js:259` ↔ `F/desktop/DesktopShell.kt:365`、`F/guide/GuideOverlay.kt:287`）。未取已登录多设备组。 |
| 引导具名 `dialog` | `P/js/guide.js:218`、`:243` ↔ `F/guide/GuideOverlay.kt:345`、`:486`、`:554`。聚光依旧接指针前进，去掉聚光本身的匿名按钮；具名气泡内才有步骤动作。 | **通过（云端 ARIA）。** 双侧 12 个步骤快照均有 `dialog "引导"`，无聚光匿名按钮。手机第 1 步 reference `:10`／app `:8`；桌面第 5 步 reference `:20`／app `:21`。中间步「上一步」具名，末步只有上一步和知道了。`T/parity-states.spec.mjs:61` 逐步查具名面板；聚光点击及焦点行为见缺证。 |
| 双端逐步完成 | `P/注意事项.md:35`、`:43`、`:50`、`:61`，`P/js/guide.js:312`、`:335` ↔ `F/guide/GuideRegistry.kt:151`，`F/guide/GuideOverlay.kt:164`、`:184`，`F/phone/PhoneGuide.kt:28`、`:52`，`F/desktop/DesktopGuide.kt:61`、`:96`。 | **通过（浏览器真实点击）。** `Q/results.json:4742`、`:4832` 双侧分别有 4／8 步；桌面先设备组、协助、线路、右上角，再接手机同一组「从登录开始 → 官方 → 自建 → Tailscale」。正式动作日志手机 `:7`、`:8` 真按「知道了 4/4」命中 Canvas `(288.5,628)`；桌面 `:15`、`:16` 按「知道了 8/8」命中 `(813.5,693)`。两张完成图都撤掉引导遮罩、聚光、气泡，留下登录及三种方式、「稍后再说」（完成态 ARIA 手机 reference `:10`／app `:8`，桌面 reference `:20`／app `:21`）。两侧测试均点击到结束（`T/parity-states.spec.mjs:64`）；正式两组 `demo-dto.json` 共 23／41 条，无 `connect` 或后端 `POST`。 |
| 扫码入口、取景与结果语义 | `P/注意事项.md:18`、`:22`，`P/js/pages.js:89`，`P/js/scan.js:47`、`:63`，`P/css/scan.css:118` ↔ `F/phone/PhoneMinePage.kt:69`，`F/scan/ScanScreen.kt:64`、`:81`，`F/scan/ScanViewfinder.kt:73`、`:107`，`F/scan/ScanResultSheet.kt:78`。 | **入口与结果分组通过（夹具）。** 两扫码目录 `interactions.jsonl:1`、`:4` 记录「我的 → 扫一扫」实点；取景 ARIA 双侧有「返回／手电筒／相册」（reference `:16`／app `:15` 起）。结果图两端都有绿勾、演示名址和双按钮，扫描线与工具不再显示。`phone-scan-server` reference `:18`／app `:17` 均为 `dialog "扫描结果"`，名址与「重新扫描／添加服务器」在其内、取景提示在外；`T/parity-states.spec.mjs:30` 有具名定位断言。取景和相机末帧见协同、缺证。 |
| 扫码主动确认 | `P/注意事项.md:21`、`:26`，`P/js/scan.js:30`、`:87` ↔ `F/scan/ScanResultSheet.kt:123`，`F/phone/PhoneScanPage.kt:31`、`:34`。 | **从预览到核对通过（合成服务器凭证）。** `phone-scan-server/interactions.jsonl:6`、`:7` 的「添加服务器」定位在结果 dialog 内，真点击命中 Canvas `(278.5,781)`；`phone-scan-review-fingerprint` 的 reference `:16`／app `:14` 到达同一主机、同一指纹的核对页。该组 15 条 DTO 无后端 `POST`／`connect`。没点击信任或登录；确认按钮的下一步差异见 C4。 |
| 映射默认关闭、编辑与画布语义 | `P/js/keymap.js:10`、`:26`、`:86`、`:132`、`:349`，`P/css/keymap.css:551`、`:588` ↔ `F/keymap/KeymapModels.kt:54`、`:77`，`F/keymap/KeymapLayer.kt:69`、`:76`、`:241`，`F/keymap/KeymapPanel.kt:204`、`:239`。 | **编辑入口与空选画布通过。** 默认 `landscape-remote-operation-app.aria.yml:14` 为未选中的「启用按键映射」。编辑夹具预置 `keymap=on`，真点「操作 → 编辑键位 → 组合键」（编辑目录 `interactions.jsonl:1`、`:4`、`:7`，其后各有可信 Canvas 命中）。编辑图两侧 13 键、WASD 外沿虚线和工具条齐备；正式编辑图 ARIA `:1`–`:10` 不再有整屏匿名按钮，组合页也无旧版首行匿名按钮。组合页两侧仍各有一个同位置的无名退格（reference `:37`／app `:35`，`P/js/keymap.js:159` ↔ `F/keymap/KeymapPicker.kt:432`），与画布按钮不同，不计本轮对齐实差。背景和统计来自不同演示载体（`P/js/phone-session.js:147` ↔ `T/ParityFixtures.kt:39`）。 |
| 组合键空槽与侧栏 | `P/js/keymap.js:159`、`:172`、`:187`，`P/css/keymap.css:804`、`:824`、`:936` ↔ `F/keymap/KeymapPicker.kt:98`、`:121`、`:144`、`:365`，`F/session/Controls.kt:218`。 | **0 键态与侧栏两项样式通过。** 同一对图两格「请添加」、首格蓝虚线、加号和暗化保存钮齐备；`landscape-keymap-combo-empty` 两侧 ARIA 有「返回」、禁用「保存」、两具名分类。静态像素按单侧坐标取 `x=665`，蓝底左 `y=144–178`、右 `y=149–183`，均 35 px；未选轨道 `(742,151)` 两侧均 `#242426`。高度、底色原问题消失，整体下移见 D1；数字键未实际切换。 |

## 已确认实差 · 可只改 UI（5）

| 项目 | 双侧源码、证据与用户影响 | 显著度 |
| --- | --- | --- |
| D1 · 组合键键盘上沿偏下 | `P/css/keymap.css:853`、`:863` 的标签行 32 px；`F/keymap/KeymapPicker.kt:211`、`:223` 为 36 dp。`landscape-keymap-combo-empty-pair.png` 标签区下边界由 `y=134` 移到 `138`，首排键及侧轨上缘由 `142` 移到 `146`；蓝底偏下 5 px，已同高同色。横屏键盘整体略低、纵向空间略少。 | 低 · 静帧布局 |
| D2 · 选中键的删除不具名 | `P/js/keymap.js:97` 明确 `aria-label="删除"`；`F/keymap/KeymapLayer.kt:139` 的 24 dp 红钮只有图标和 `clickable`，`F/session/Glyphs.kt:12` 仅把图标参数转绘。选中／拖动已有键或添加新键后，删除操作没有可读名称。空选截图未触发该分支，需补选中态 ARIA 验收。 | 中 · 无障碍源码，和已修的整屏按钮分开 |
| D3 · 欢迎全层淡入／退场 | `P/css/guide.css:3`、`:15`、`:63`，`P/js/guide.js:335` 定义 350 ms 全层淡入、240 ms 淡出，气泡 500 ms／延时 120 或 400 ms；`F/guide/GuideOverlay.kt:164`、`:282`、`:319`、`:370` 在锚点就绪后直接画遮罩、结束清空会话即卸载，气泡为 440 ms，延时相同。聚光仍有弹簧移动和 1.8 s 脉冲；全屏变暗、恢复的处理不同。 | 中 · 动效源码，完成图只证终态 |
| D4 · 扫码勾与结果升起 | `P/css/scan.css:95`、`:127`、`:173` 的扫线 2.2 s，勾与底板分别是 600／620 ms；`F/scan/ScanScreen.kt:48`、`F/scan/ScanViewfinder.kt:60`、`:89`、`F/scan/ScanResultSheet.kt:69` 保留 300 ms 入场、2.2 s 扫线及扫中停线，但勾和底板改用弹簧，两端扫线渐隐阈值也由 12% 改为 15%。曲线和节奏实现有差，尚无录帧可比。 | 低 · 动效源码 |
| D5 · 映射与分段节奏 | `P/css/keymap.css:502`、`:645`、`:649`、`:836`、`:849`，`P/js/motion.js:40` ↔ `F/keymap/KeymapLayer.kt:88`，`F/keymap/KeymapPanel.kt:169`，`F/keymap/KeymapPicker.kt:164`，`F/theme/PrototypeIndicator.kt:42`。原型键位 500 ms、按 0／40／80 ms 分组；正式 420 ms、逐键 20 ms 错开。编辑条原型入场 550 ms、收放位移 500 ms，正式用 260 ms；分段滑块 620 对 280 ms。候选槽都有 1.6 s 呼吸接线，正式调描边透明度。空槽静帧不能验证分段滑动或填槽反馈。 | 中 · 动效源码 |

共享转场按源码核到：原型有按方向换页、子项错峰、导航反馈、弹层升缩、背景慢推与扫光（`P/js/app.js:69`、`P/css/motion.css:100`、`:140`、`:310`、`:397`、`:453`、`:483`）；正式手机详情和桌面切页／列表、共享表层、背景和玻璃均有接线（`F/phone/PhoneShell.kt:157`、`F/desktop/DesktopShell.kt:127`、`:471`、`F/desktop/DesktopDevicesPage.kt:164`、`F/theme/PrototypeModal.kt:84`、`F/theme/PrototypeRouteBackground.kt:86`、`F/theme/PrototypeRouteGlass.kt:48`）。操作子页原型子项错峰，正式整页用 `Push/Back`（`F/session/RemoteOperationPanel.kt:68`、`:102`）；并入 D5 的转场差异，实际节奏待录帧。手机操控指南三步及「上一步」名称有固定接线，参见 E1；不把横屏编辑图算作操控指南证据。

## 业务／平台协同（5）

| 项目 | 双侧定位、实际影响与归属 |
| --- | --- |
| C1 · 引导文案的业务口径 | `P/注意事项.md:43`、`:63`、`:83`、`:95`、`:113`，`P/js/guide.js:38`、`:54` ↔ `F/guide/GuideRegistry.kt:137`、`:144`、`:207`、`:287`、`:348`、`:445`、`:458`。`phone-guide-02/03`、`desktop-guide-02/06/07` 双侧 ARIA 可见：原型讲公益免费只打洞、自建失败自动中转、设备 ID＋验证码；正式讲账号／设备／请求、实际线路能力、账号来源和对方明确批准。逐页源码也按可用线路、实际统计和下次重连讲解。中 · 服务承诺、连接协议与引导文案协同，不能只改文案宣称已有能力。 |
| C2 · 识别后取景末帧 | `P/js/scan.js:50`、`P/css/scan.css:118` 保留并暂停示意码；`F/phone/PhoneScanPage.kt:19` 在有结果时移除相机内容，`A/scan/AndroidScanTools.kt:160` 对有效凭证暂停识别，`A/scan/AndroidScanCamera.kt:90` 清掉预览。`phone-scan-server-pair.png` 可见左侧仍有示意码、右侧仅绿勾与底色；这张图只证夹具画面。中 · 要保留原生末帧需 Android 取景配合，待真机取证。 |
| C3 · 电脑快速登录码 | `P/注意事项.md:20`、`:27`、`:29`，`P/js/scan.js:41`、`:58` ↔ `F/scan/ScanScreen.kt:74`、`:91`、`F/phone/PhoneScanPage.kt:22`、`:41`、`F/scan/ScanResultSheet.kt:114`。原型同入口分别呈现已登录「确认登录」、未登录「去登录」；正式取景提示只写服务器码，正式入口只产生 `ScanResult.Server`，电脑码结果视图未连通授权。高 · 码类型及登录授权协同，服务器码演示不能替代。 |
| C4 · 扫码接入的信任动作 | `P/js/scan.js:87`、`P/js/modal-auth.js:78`、`:219` ↔ `F/phone/PhoneScanPage.kt:34`、`F/phone/business/PhoneServerModals.kt:72`、`:90`。同版核对 ARIA reference `:19` 是「信任并继续」，app `:17` 是「信任并保存」；原型直接到第 3 步，正式先显式保存配置，匹配指纹与地址的保存结果存在才进入第 3 步，再另行输入账号密码。中 · 这是配置写入边界和 UI 文案差别，不能只改按钮文字；本区没执行该步。 |
| C5 · 系统减少动态 | `P/css/tokens.css:134`、`P/js/motion.js:11`、`:40`、`P/css/motion.css:556` 区分系统减少动态和仅关闭装饰；`F/theme/OreachMotion.kt:44` 默认 `reduced=false, decorations=true`，固定 Android／桌面宿主（`F/phone/PhoneShell.kt:93`、`F/desktop/DesktopApp.kt:31`）未见把系统偏好显式传入该共享设置。中 · 平台设置与共享 UI 协同；没有开关前后同操作证据，不能拿 `motion=still` 代验系统偏好。 |

## 关键缺证（4 类）

1. **引导分支及原生焦点。** 有两端逐步前进和完成，无点击聚光、上一步离开自动打开的登录层、跳过／中断、重启已读、两端重看入口与焦点／按键动作。其余逐页引导（登录后主页、设备页门控、服务器、协助、「我的」、桌面会话）没有本区执行轨迹；浅色、手机横屏和桌面窄窗未验。手机操控三步的手势、热区和操作聚光也无同版 ARIA／轨迹；「上一步」本版源码已有名称。`P/注意事项.md:35`、`:68`、`:83`、`:95`、`:105`、`:113`、`:124`，`P/js/phone-session.js:372`、`:394` ↔ `F/guide/GuideOverlay.kt:239`、`:255`，`F/guide/GuideRegistry.kt:489`、`:536`，`F/session/RemoteOperationGuide.kt:77`、`:89`，`F/session/RemoteSessionScreen.kt:109`。高 · 缺 UI 动作和原生辅助技术证据。
2. **扫一扫实际输入与约束。** 补取景／结果返回、重扫、已登录入口、真实部署码与无效码、权限拒绝／恢复、相册选择或取消、手电筒、识别后末帧；信任与后续登录需另验。`P/注意事项.md:18`、`:29`、`P/js/scan.js:52`、`:83` ↔ `F/phone/PhoneScanPage.kt:19`、`:31`、`F/scan/ScanScreen.kt:81`、`A/MainActivity.kt:97`、`T/ParityFixtures.kt:25`。高 · 原生相机及授权均 0 组；合成凭证只验证预览至核对。
3. **键位实际编辑完成与远端输入。** 补启用开关、选中／拖动／空白取消选择／删除、收放工具栏、清空后取消恢复、数字键切换、滑块的读屏和实际调节；优先验证 1 键禁存、2–4 键可存、拒绝第 5 键，含鼠标键回画布，再保存整套并核会话内结果。`P/js/keymap.js:116`、`:243`、`:272`、`:304` ↔ `F/keymap/KeymapModels.kt:143`、`:163`、`:222`，`F/keymap/KeymapPicker.kt:101`、`:585`，`F/keymap/KeymapPanel.kt:213`、`:350`。高 · 现有编辑和操作夹具状态历史为空，DTO 仅 `preview.stream_configuration`，未录真实按下／释放、3D 捕获或授权输入（`F/keymap/KeymapLayer.kt:94`、`:149`，`F/session/RemoteSessionScreen.kt:390`，`T/ParityFixtures.kt:43`）。
4. **连续动效。** 0 组。两侧同视口、同操作、带帧时间补录欢迎入场／换步／退出、扫线往复／识别／重扫、映射启停／编辑条／分段／填槽、共享导航与弹层进退及减少动态前后。`P/css/guide.css:3`、`P/css/scan.css:86`、`P/css/keymap.css:502`、`P/css/motion.css:100` ↔ `F/guide/GuideOverlay.kt:319`、`F/scan/ScanViewfinder.kt:60`、`F/keymap/KeymapLayer.kt:88`、`F/theme/PrototypeModal.kt:84`；`T/parity-evidence.mjs:25` 及场景 URL 表明现有图是静态取证，日志的离散时间戳不是动画时长。高 · 关键时序缺证，和原生相机／远控实输分别验收。

FAIL
