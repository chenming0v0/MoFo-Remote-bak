# 477 · 引导、扫码、按键映射及动效独立复验

**判定依据：** 未登录首启 4／8 步、服务器扫码的明确确认、组合键空态及正式端选中删除有同版证据。电脑登录码未接通；原型删除按钮被编辑条遮挡；手机重看／跳过、扫码／重扫及正式编辑条收展均缺关键取证，原型编辑条的时间帧也没有捕到过渡。

## 版本与定位

- 固定 `3ec11ab5f4b1baa1cf15e7665ca8da2adfff1188`、[Actions 46840470007](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46840470007) attempt 1。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:5` 与前置快照 `build/diagnostics/shared-source-before.json:2` 一致；重算 184 项清单汇总散列为 `232f8dc40f7810315a5d89d4321278010aa3dca3235eeae9f47315d4054fd097`，抽核本区 19 个固定源码 blob 一致。20 组静态对图及唯一动效 JSON 版本字段一致；参考清单的 36 项文件与唯一原型逐项 SHA-256 一致。对图逐像素确认左参考、右正式。
- `P/`＝`C:/Users/HEI/Desktop/MoFo-Remote(3)/`；`K/`＝`C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/`，只从固定 SHA `git show`；`U/`＝`K/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`；`Q/`＝`K/.github/ui-parity/`。`H/`＝`C:/Users/HEI/Desktop/MoFo-Remote(2)/design-preview/` 的固定预览基座 `4e97b20dea7edca5799431a733cb6201f9bbd423`，只用于定位取证器。`E/`＝本报告所在目录的 `qa/test-results/`。
- 实看 8 组：手机引导 01／02、桌面引导 01、取景／结果预览／核对指纹、组合键空态与删除前选中态。其他状态用同版 PNG、ARIA、动作和 DTO 静态复核。**静帧**核画面或语义；**可信动作**核浏览器指针及前后状态；**连续帧**要求目标区域实际经过中间状态；**缺证**不以静帧、源码或别版补齐。会话窗口和操作页不在本区。

| 路径简称 | `E/` 下的目录 |
| --- | --- |
| `GP` / `GD` | `parity-states-phone-first-launch-guide` / `parity-states-desktop-first-launch-guide` |
| `SF` / `SS` | `parity-states-phone-scan-finder` / `parity-states-phone-scan-server` |
| `KE` / `KD` | `parity-states-landscape-keymap-editing` / `parity-states-landscape-ke-b32a5-eletes-only-the-pressed-key` |
| `MG` / `MS` | `parity-motion-phone-replay-a649a-d-live-frames-on-both-sides` / `parity-motion-phone-scans--14007-tic-code-with-live-feedback` |
| `MK` | `parity-motion-landscape-co-449e7-ap-toolbar-with-live-frames` |

## 首次引导

| 项目 | 观察与定位 | 显著度／归属 |
| --- | --- | --- |
| 手机首启 · 静帧＋可信动作 | `GP/phone-guide-01-pair.png`、`GP/phone-guide-02-pair.png` 实见聚光、压暗、气泡箭头和按钮；双侧共 4 步：从登录开始 → 官方账号 → 自己的服务器 → Tailscale。第二步已由引导打开登录方式，结束仍保留登录窗、无引导（`GP/phone-guide-completed-app.aria.yml:8`、`GP/phone-guide-completed-reference.aria.yml:11`）。正式端 4 次 `CANVAS` 可信指针见 `GP/interactions.jsonl:2`、`:4`、`:6`、`:8`；参考端通过 locator 真点，双侧 `guide-coverage` 见 `E/results.json:5102`、`Q/parity-states.spec.mjs:62`。规则和渲染：`P/注意事项.md:35`、`P/js/guide.js:36`、`:314`、`P/css/guide.css:21` 对 `U/guide/GuideRegistry.kt:128`、`:490`、`U/phone/PhoneGuide.kt:28`、`U/guide/GuideOverlay.kt:177`、`:441`。 | 无阻断／UI 首次流程已证 |
| 桌面首启 · 静帧＋可信动作 | 实见 `GD/desktop-guide-01-pair.png` 的侧栏聚光和右侧气泡。双侧 8 步：我的设备、开始协助、线路与登录、右上角，接手机同样的 4 步；完成后仍有登录窗、无引导。`GD/interactions.jsonl:2` 至 `:16` 的偶数行是 8 个可信指针，`GD/desktop-guide-08-app.aria.yml:30` 为「知道了 8/8」，`GD/desktop-guide-completed-app.aria.yml:21` 与参考完成 ARIA 均保留登录；覆盖见 `E/results.json:5172`。`P/js/guide.js:52`、`:119` 对 `U/guide/GuideRegistry.kt:200`、`:492` 及 `U/desktop/DesktopGuide.kt:61`。两组首启 DTO 均无连接或后端 POST。 | 无阻断／UI 首次流程已证 |
| 引导文案 · 静帧实差 | 双端「官方账号」「自己的服务器」把原型的永久免费／默认有中继说法改成当前正式服务能力与实际线路说明；桌面「开始协助」从「设备 ID 和验证码」改为选择来源、输入设备 ID 并由对方批准。见 `GP/phone-guide-02-app.aria.yml:15`、`GP/phone-guide-03-app.aria.yml:15`、`GD/desktop-guide-02-app.aria.yml:22`，对应参考文件与 `P/js/guide.js:38`、`:54`，正式 `U/guide/GuideRegistry.kt:141`、`:148`、`:211`。步骤成立；措辞涉及实际服务能力及授权，不能照搬。 | 中／需与业务确认口径 |
| 聚光／退出 · 源码与静态 | 深色首帧聚光外样本亮度：手机 ROI `(12,150,12,24)` 为参考 6.04／正式 6.53，桌面 ROI `(20,240,12,24)` 为 9.22／10.15。参考 `P/css/guide.css:3`、`:15`、`:27` 和正式 `U/guide/GuideOverlay.kt:326`、`:338`、`:346` 均有 350 ms 入场／240 ms 淡出、退出时撤销交互的源码；参考另有 `P/css/motion.css:48` 的聚光从 2.4 倍缩入，正式直接以目标框绘制并在步骤间用 spring 移框（`U/guide/GuideOverlay.kt:344`）。这是代码差异，本轮未测播放细节。 | 中／聚光可 UI 单改；连续取证见下 |
| 回退、点圈、持久化 · 缺证 | `P/js/guide.js:128`、`:244`、`:334` 与 `U/guide/GuideOverlay.kt:379`、`:427`、`U/guide/GuideRegistry.kt:534` 有对应路径；首启只点「下一步／知道了」，没有回点、圈内点击、已阅重启或登录后各页的同版闭环。桌面菜单重看只核源码：`P/js/desktop-shell.js:160` 对 `U/desktop/DesktopPopovers.kt:253`、`U/desktop/DesktopModel.kt:519`。 | 中／缺证 |

## 手机扫一扫

| 项目 | 观察与定位 | 显著度／归属 |
| --- | --- | --- |
| 取景 · 静帧＋可信动作 | `SF/phone-scan-finder-pair.png`：四角框、扫线、返回、手电筒、相册可见。`SF/interactions.jsonl:3` 对应 `:4` 可信点击「扫一扫」；正式右图取景是合成底色，参考左图是假码和示意漂移（`P/js/scan.js:17`、`:48`、`P/css/scan.css:45`，`U/scan/ScanScreen.kt:63`、`U/scan/ScanViewfinder.kt:60`、`Q/ParityFixtures.kt:27`）。扫线高度是静帧相位，不能据此判速度。 | 无阻断／UI 取景结构已证 |
| 服务器码 · 静帧＋可信确认 | `SS/phone-scan-server-pair.png` 两侧显示「扫到服务器登录码」「演示服务器」、`new.preview.example.invalid`、「重新扫描／添加服务器」及绿勾。`SS/interactions.jsonl:3`、`:4` 为扫码入口，`:6`、`:7` 为点击「添加服务器」命中 `CANVAS`（`278.5,781`）。之后 `SS/phone-scan-review-fingerprint-pair.png` 和双侧 ARIA 显示第 2 步、分段指纹和主机；`SS/demo-dto.json:1` 无后端 POST 或拨号。`P/注意事项.md:21`、`P/js/scan.js:36`、`:87` 对 `U/scan/ScanResultSheet.kt:108`、`:123`、`U/phone/PhoneScanPage.kt:34`，参考确认动作见 `Q/parity-states.spec.mjs:34`。正式「信任并保存」与参考「信任并继续」不同：正式先显式保存配置，成功后才到账号密码，参考直接去第 3 步。`P/js/modal-auth.js:82`、`:219` 对 `U/phone/business/PhoneServerModals.kt:73`、`:91`、`:99`；这次扫码取证止于核对页，未按下信任或登录。 | 确认链无阻断／按钮差属业务，不单改文案 |
| 电脑端登录码 · 实差 | 取景提示参考「服务器登录码、电脑上的登录码都能扫」，正式「将服务器登录码放入框内」；`SF/phone-scan-finder-reference.aria.yml:17` 与 `SF/phone-scan-finder-app.aria.yml:16` 可复核。参考有手机侧预览和明确确认（`P/注意事项.md:24`、`P/js/scan.js:41`）。正式虽保留桌面预览布局（`U/scan/ScanResultSheet.kt:115`、`:134`），宿主只解析服务器码且无电脑授权提交（`U/phone/PhoneScanPage.kt:20`、`:41`）。这一类码的预览／确认在本版没有运行证据。 | 高／需扫码解析、账号授权与 UI 协同 |
| 真机取景 · 缺证 | `P/注意事项.md:29` 为模拟，原型识别后暂停示意码（`P/css/scan.css:118`）；正式宿主只在未识别时挂入摄像头内容（`U/phone/PhoneScanPage.kt:20`），合成图核到的是绿勾＋预览。真机摄像头、末帧、手电筒、相册及权限未取证；平台入口见 `K/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:100`，正式工具分发见 `U/scan/ScanScreen.kt:81`。 | 高／缺证，需原生设备协同 |

## 横屏按键映射

| 项目 | 观察与定位 | 显著度／归属 |
| --- | --- | --- |
| 组合键空态 · 静帧＋可信动作 | `KE/landscape-keymap-combo-empty-pair.png`：两空槽含蓝色虚线待填、两个页签和禁用保存；两侧 `x=10` 上的顶栏 `y=0–43`、槽＋页签 `y=44–133`、键盘起始 `y=134` 一致；禁用语义见 `KE/landscape-keymap-combo-empty-app.aria.yml:5` 及参考 `:7`。`KE/interactions.jsonl:7`、`:8` 证实真点「组合键」并进空态，参考真点见 `Q/parity-states.spec.mjs:243`。`P/js/keymap.js:172`、`P/css/keymap.css:808`、`:853` 对 `U/keymap/KeymapPicker.kt:102`、`:148`、`:215`。 | 无阻断／UI 空态已证 |
| 选中与删除 · 静帧＋单侧可信动作 | `KD/landscape-keymap-selected-pair.png` 中两边点选 Esc 后有蓝色选框和红色删除钮；同名双方 ARIA `:2` 均具名「删除」。参考红钮右侧被编辑条压住，`E/results.json:6056` 明确反复报告 `.km-bar` 拦截，360 秒超时（`Q/parity-states.spec.mjs:269`）；与 `P/js/keymap.js:97`、`P/css/keymap.css:479`、`:607`、`:628` 的位置和层级一致。正式按钮命中框 `(116,9,20,20)`，`KD/interactions.jsonl:6`、`:7` 点选，`:8`、`:9` 真点删除 `(126,19)`。`KD/failure.aria.yml:1` 证实 Esc 与删除钮已消失，Alt／Ctrl／Enter 等保留；`U/keymap/KeymapLayer.kt:145`、`U/keymap/KeymapModels.kt:202` 对 `P/js/keymap.js:299`。未走到 `Q/parity-states.spec.mjs:277` 的取图：本包无 `landscape-keymap-deleted-*`，无删后对图可看，参考侧没有完成删除。 | 高／参考端 UI 遮挡；双侧删后缺证，正式当前删除已证 |
| 组合键建成／保存／远端输入 · 缺证 | 2–4 键约束、拼接和保存有源码：`P/js/keymap.js:272`、`:291`、`:317` 对 `U/keymap/KeymapPicker.kt:105`、`:598`、`U/keymap/KeymapModels.kt:163`、`:222` 和 `U/keymap/KeymapInput.kt:7`。本包没有填键、切页、提交组合键、拖动保存或远端收发的闭环；`KE/demo-dto.json:1` 只有 `preview.stream_configuration`，会话夹具使用空输入回调、仅会话内方案（`Q/ParityFixtures.kt:47`、`:62`）。 | 中（编辑）／高（远端）；缺证，输入需平台协同 |

## 499 动效取证

| 项目 | 本轮证据与定位 | 显著度／归属 |
| --- | --- | --- |
| 手机重看／跳过 · 缺双侧动作和帧 | `MG/interactions.jsonl:2` 只真点「我的」，`:3` 只定位「新手引导」。`Q/parity-motion.spec.mjs:111` 打开参考动态时调用 `P/js/app.js:295`，评审面板读空 `MF.DEVICES[0].name`（`:219`）报错（`E/results.json:3357`），发生在 `motionEvidence` 及 `try` 前。双侧均无入场、跳过及跳过后稳定无遮挡的动作／PNG／时间序列。`P/js/guide.js:384`、`:402` 对 `U/phone/PhoneShell.kt:102`、`U/guide/GuideOverlay.kt:264`：回主页并找锚点的时间与遮罩渐显／消退分开；源码中的首次 700 ms 等待不是一次实测重看渐变。 | 高／参考取证前置异常，缺证；不判正式重看损坏 |
| 手机扫码／重扫 · 缺双侧动作和帧 | `MS/interactions.jsonl:2`、`:3` 只真点「我的」及定位扫一扫；`Q/parity-motion.spec.mjs:145` 在同一参考前置步骤报错（`E/results.json:3425`）。本轮 live 无扫码／重扫点击及时间帧。`P/css/scan.css:86`、`:127`、`:173` 对 `U/scan/ScanViewfinder.kt:62`、`:83`、`U/scan/ScanResultSheet.kt:73`：源码有 2.2 s 扫线、12%／88% 透明度节点、600 ms 徽标、620 ms／46 dp 底板；重扫会递增 epoch 并清预览（`U/phone/PhoneScanPage.kt:32`，参考 `P/js/scan.js:83`）。视觉比较以各自识别反馈首现为 `t=0`；参考 1600 ms 定时与合成夹具 800 ms 等待（`P/js/scan.js:67`、`Q/ParityFixtures.kt:31`）不是反馈动效时长，本版无可归一的连续序列。 | 高／参考取证前置异常，缺证 |
| 编辑条收起 · 仅参考时间帧 | `MK/motion-evidence.json:59`：844×390，可信 `BUTTON/km-fold` 命中 `(422,67)`。只有 `reference-collapse-before.png`、`reference-collapse-after.png` 与 `reference-collapse-frame-00/01.png`，分别为 +23／+135 ms；取样区 `(395,18,54,24)` 亮度从 20.38 到 5.52，两帧均为 5.52。逐 PNG 核 `(105,0)–(739,82)`（右下不含，覆盖条和柄），两帧与 after 在该区域像素相同；只能证实收起触发与结果。 | 高／参考无可用条内过渡，正式无帧 |
| 编辑条展开 · 仅参考时间帧 | `MK/motion-evidence.json:89`：可信 `BUTTON/km-fold` 命中 `(422,11)`；`reference-expand-frame-00` 至 `08` 的时间是 +27／68／103／143／193／243／286／330／766 ms。before 亮度 5.52，所有采样及 after 均 57.86，扩大到上一行的条／柄区域仍逐像素相等；变动在区域外，且 `06`／`07` 整帧相同。`P/js/keymap.js:252` 触发整体重绘（`P/js/phone-session.js:428`），与条／柄未出现保留节点的过渡一致；CSS 声明见 `P/css/keymap.css:645`、`:698`。时间戳不等同中间帧。 | 高／参考 UI 与取证需协同，正式无帧 |
| 编辑条正式侧 · 无动作、无帧 | `MK/interactions.jsonl:5` 真点进入编辑，`:6` 只有收起柄定位。柄 `44×22`，中心 `(422,67)` 在 Canvas 内；取证器要求交互控件至少 24 px 可见高（`H/qa/geometry.mjs:89`），`ready=false` 且滚动方向 0，`H/qa/interactions.mjs:73` 报错。见 `E/results.json:3509`、`Q/parity-motion.spec.mjs:202`；停在第一次 `captureMotion` 前，`MK` 无 `app_collapse`／`app_expand` 或对照帧，不能判按钮实际不响应。正式 `U/keymap/KeymapPanel.kt:174`、`:250` 有 550 ms 编辑条入场、500 ms 位移／300 ms 淡变及 44×22 收展柄。 | 高／先修取证器可见点规则或单列该柄；缺正式收展证据 |
| 键层入场／删除／组合键指示 · 仅源码与静帧 | `P/css/keymap.css:502`、`:607`、`:836`、`:849`、`P/js/motion.js:40` 对 `U/keymap/KeymapLayer.kt:92`、`:147`、`U/keymap/KeymapPicker.kt:169`、`:252`、`:377`：核到 500 ms 三段 0／40／80 ms、删除钮 400 ms、整块空槽 1600 ms 呼吸、入槽 450 ms、两处指示器 620 ms；本版没有这些动画的连续采样。 | 中／缺连续证据；对应样式可 UI 单改 |
| 系统减少动态 · 缺独立证据 | `P/css/tokens.css:134`、`P/js/motion.js:11` 对 `U/theme/OreachMotion.kt:44` 定义的动效设置，以及 `U/guide/GuideOverlay.kt:297`、`U/scan/ScanViewfinder.kt:61`、`U/keymap/KeymapPanel.kt:174` 的分支。固定预览基座 `H/src/wasmJsMain/kotlin/io/github/chenming0v0/oreach/preview/Main.kt:59` 按 `motion=still` 注入，普通静态捕获也禁动画（`Q/parity-evidence.mjs:25`）。本版没有系统偏好切换及正式平台对照。 | 中／缺证，需平台单列验证 |

复验优先项：让参考取证避开空设备评审面板异常；用可达的参考删除钮完成双侧删后对图，保留遮挡记录；对 22 px 编辑条柄走真实命中后，补拍能区分目标移动／淡变的双侧帧。另验真机扫码与电脑码授权、系统减少动态及实际远端按键回执。

FAIL
