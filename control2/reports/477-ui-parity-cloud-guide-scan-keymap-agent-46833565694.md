# 辰夕易达 · 494 / 477 区独立复验

**不通过。** 组合键标签区已按 32 px 对齐，选中键的「删除」已在正式源码中具名，但图包没有选中态语义或实际删除动作。双端气泡与 4／8 步完成流程、服务器登录码预览后主动确认进入指纹核对均维持。仍有 4 项可单改 UI 的动效实差、5 项协同差异及 4 类关键缺证；真实扫码与连续动效分开验收。

## 版本与证据

- 正式仅用 `git show f4a41157609744bd9c9de9cb4de98be5c5d5952e`。证据为 [Actions 46833565694 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46833565694/attempts/1)，构建根 `c4eb8ed9f6f5f45bc9a91526e82053b1113056c4`；`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4`、`:652`、`:840` 与 `E/build/diagnostics/shared-source-before.json:2`、`:189` 一致。复算 35 份本区共享 Kotlin blob、16 份本地原型渲染文件的 SHA-256；对应构建快照和参考文件清单一致。六个用例的 21 份 comparison／21 份 app 元数据均为该提交、run、attempt，且共享源码摘要均为 `b082a32a922681877f12e2f84cbb3bb0b73c4223df802606817dee358658245a`；84 份 PNG 文件头／尺寸及 42 份 ARIA 齐备。490 及上一轮原稿只供定位。
- 路径简称：`P` 为唯一原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R` 为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`F=R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`，`A=R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android`，`T=R/.github/ui-parity`，均取固定提交。`E=C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46833565694`，`Q=E/qa/test-results`；下表证据目录均在 `Q` 下，冠以 `parity-states-`。
- `Q/results.json:4608`、`:4653`、`:4703`、`:4773`、`:5123`、`:5553` 的六个本区用例均通过。双端引导取共享正式根 `PhoneApp`／`DesktopRoot`（各端首图 `-app.metadata.json:8`、`:13`）；取图 URL 带 `motion=still`，原型截图禁用动画（`T/parity-evidence.mjs:25`）。扫码由夹具传合成凭证；横屏键位是 `PhoneRemoteScreen` 无媒体夹具，输入回调为空（`T/ParityFixtures.kt:27`、`:47`、`:62`）。用例绿灯只代表各自断言通过。

| 目录简称（单侧视口） | 实看 8 组 `-pair.png`（左原型／右正式） | 其余 13 组仅用 ARIA／元数据／日志 |
| --- | --- | --- |
| `Gd` · `desktop-first-launch-guide`（1440×900） | `desktop-guide-01`、`desktop-guide-05`、`desktop-guide-completed` | `desktop-guide-02/03/04/06/07/08` |
| `Gm` · `phone-first-launch-guide`（390×844） | `phone-guide-01`、`phone-guide-completed` | `phone-guide-02/03/04` |
| `Sf` · `phone-scan-finder`；`Ss` · `phone-scan-server`（390×844） | `phone-scan-server` | `phone-scan-finder`、`phone-scan-review-fingerprint` |
| `O` · `landscape-remote-operation`；`K` · `landscape-keymap-editing`（844×390） | `landscape-keymap-edit`、`landscape-keymap-combo-empty` | `landscape-remote-operation-base`、`landscape-remote-operation` |

## 本轮重点

| 项目 | 原型 ↔ 正式源码 | 同版结果、用户影响及归属 |
| --- | --- | --- |
| A1 · 组合键标签区与侧栏 | `P/js/keymap.js:163`、`:172`、`P/css/keymap.css:808`、`:853`、`:863`、`:885`、`:936` ↔ `F/keymap/KeymapPicker.kt:145`、`:204`、`:214`、`:223`、`:365`、`F/session/Controls.kt:218`。外行与标签命中区都从 36 dp 改为 32 dp。 | **源码与静帧通过。** `K/landscape-keymap-combo-empty-pair.png` 单侧 `x=245` 标签区到 `y=133`，两侧都从 `y=134` 转为键盘底色，首排键和侧轨均始于 `y=142`。`x=665` 蓝底左 `y=144–178`、右 `145–179`，均 35 px；`(742,151)` 轨道均 `#242426`。双槽、加号、首槽蓝虚线与禁存齐备，ARIA reference `:2`／app `:2` 起可见；控制／数字键 reference `:85`／app `:83`。旧整体下移消失。低 · UI 布局；未点击切换标签或填槽。 |
| A2 · 选中键删除名称 | `P/js/keymap.js:88`、`:97`、`:299` ↔ `F/keymap/KeymapLayer.kt:125`、`:142`、`F/keymap/KeymapModels.kt:202`。仅在编辑且命中选中 ID 时渲染红色删除钮；正式已加 `contentDescription = "删除"`、`Role.Button`，回调删目标 ID 并清除其选择。 | **源码对齐，动作未验。** `K/interactions.jsonl:1`、`:4`、`:7` 只点「操作 → 编辑键位 → 组合键」；`T/parity-states.spec.mjs:234` 到空槽取证为止。编辑图两侧未选中，`K/landscape-keymap-edit-app.aria.yml:10` 的「删除」只出现在操作提示中，不是按钮。组合页 reference `:37`／app `:35` 的无名节点是双方都有的退格（`P/js/keymap.js:159` ↔ `F/keymap/KeymapPicker.kt:432`），并非删除或画布。中 · 无障碍 UI；实际选中、读屏定位和删除见 E3。 |
| A3 · 气泡断行与聚光 | `P/js/guide.js:37`、`:53`、`:243`、`:259`、`P/css/guide.css:51`、`:94` ↔ `F/guide/GuideRegistry.kt:129`、`:200`、`F/guide/GuideOverlay.kt:287`、`:345`、`:486`、`:527`、`F/desktop/DesktopShell.kt:365`。 | **静帧及 ARIA 维持。** `Gm/phone-guide-01-pair.png`、`Gd/desktop-guide-05-pair.png` 两侧均在「就行，」后断行，「也可以都登录。」完整留在次行；正式气泡宽 312 px（各 `interactions.jsonl:1`／`:9`）。`Gd/desktop-guide-01-pair.png` 次行两侧都从「点一台」起；`x=110` 聚光下边蓝线左 `y=136–137`／右 `137–138`，仅相差 1 px。两侧 12 个步骤各有具名 `dialog "引导"`，无聚光匿名按钮。中 · UI 布局和语义；实际聚光点击及辅助技术焦点见 E1。 |
| A4 · 双端逐步完成及弹窗寿命 | `P/注意事项.md:35`、`:43`、`:50`、`:61`、`P/js/guide.js:312`、`:335` ↔ `F/guide/GuideRegistry.kt:151`、`:199`、`F/guide/GuideOverlay.kt:164`、`:184`、`F/phone/PhoneGuide.kt:28`、`:52`、`F/desktop/DesktopGuide.kt:61`、`:96`。 | **云端浏览器双侧点击通过。** 手机「从登录开始 → 官方账号 → 自己的服务器 → Tailscale」四步；桌面先「我的设备 → 开始协助 → 线路与登录 → 右上角」，接同样四步。进官方步骤时自动打开登录，双方进度一致；中间步有具名「上一步」，末步无「跳过」。`Q/results.json:4733`、`:4823` 及 `T/parity-states.spec.mjs:61`、`:64`、`:68` 记录覆盖；`Gm/interactions.jsonl:7`／`:8`、`Gd/interactions.jsonl:15`／`:16` 真点末步命中 Canvas `(288.5,628)`／`(813.5,693)`。两张完成图撤掉引导遮罩与气泡，留三种登录及「稍后再说」（完成态 ARIA 手机 reference `:10`／app `:8`，桌面 reference `:20`／app `:21`）；23／44 条正式 DTO 均无 `connect`／后端 `POST`。高 · 首进主流程；业务文案差见 C1。 |
| A5 · 扫一扫入口、取景与结果 | `P/注意事项.md:18`、`:22`、`P/js/pages.js:89`、`P/js/scan.js:47`、`:63`、`P/css/scan.css:118` ↔ `F/phone/PhoneMinePage.kt:69`、`F/scan/ScanScreen.kt:64`、`:81`、`F/scan/ScanViewfinder.kt:73`、`F/scan/ScanResultSheet.kt:78`。 | **入口动作、结果语义及静帧结构维持。** `Sf`、`Ss` 的 `interactions.jsonl:1`、`:3` 是正式侧「我的 → 扫一扫」，`:2`、`:4` 为可信 Canvas 命中。`Sf/phone-scan-finder` ARIA reference `:16`／app `:15` 起均有返回、手电筒、相册；`Q/parity-matrix-phone-Dark-success-mine/phone-Dark-success-mine` ARIA reference `:3`／app `:2` 也有登录后入口。`Ss/phone-scan-server-pair.png` 双侧有绿勾、演示名址与双按钮，扫描线和底部工具隐藏；结果 ARIA reference `:18`／app `:17` 为具名 `dialog "扫描结果"`，提示在组外，重新扫描／添加服务器在组内。中 · UI 结构；提示支持的码型、取景末帧另见 C2、C3。 |
| A6 · 服务器码主动确认 | `P/注意事项.md:21`、`:26`、`P/js/scan.js:30`、`:87` ↔ `F/scan/ScanResultSheet.kt:123`、`F/phone/PhoneScanPage.kt:31`、`:34`。 | **合成凭证的预览至指纹核对通过。** `Ss/interactions.jsonl:6`、`:7` 记录结果 dialog 内点击「添加服务器」，可信 Canvas 命中 `(278.5,781)`；原型侧也点击确认（`T/parity-states.spec.mjs:35`）。`Ss/phone-scan-review-fingerprint` ARIA reference `:16`／app `:14` 显示同一主机和同一指纹；16 条 DTO 无 `connect`／后端 `POST`。高 · 确认边界；未点信任或登录，后续写配置差见 C4。 |
| A7 · 映射默认状态与空选编辑 | `P/js/keymap.js:10`、`:26`、`:86`、`:105`、`:132`、`:243`、`P/css/keymap.css:551`、`:588` ↔ `F/keymap/KeymapModels.kt:54`、`:77`、`:143`、`F/keymap/KeymapLayer.kt:73`、`:79`、`F/keymap/KeymapPanel.kt:204`、`:524`。 | **静态默认态与编辑入口维持。** `O/landscape-remote-operation-app.aria.yml:14` 是未选中的具名「启用按键映射」；编辑例预设 `keymap=on`，不是实际开启开关。`K/interactions.jsonl:2`、`:5`、`:8` 依次核到可信点击后进入编辑和组合键；`K/landscape-keymap-edit-pair.png` 两侧 13 键、WASD 虚线和工具条齐备。编辑 ARIA 双侧 `:1`–`:10` 无整屏匿名按钮。中 · UI 与无障碍；远端背景／统计来自不同演示载体，见 `P/js/phone-session.js:147` ↔ `T/ParityFixtures.kt:62`、`:70`。 |

## 已确认实差 · 可单改 UI（4）

| 项目 | 双侧源码与用户影响 | 显著度／类型 |
| --- | --- | --- |
| D1 · 引导遮罩及气泡时序 | `P/css/guide.css:3`、`:15`、`:27`、`:63`、`P/js/guide.js:335` ↔ `F/guide/GuideOverlay.kt:164`、`:282`、`:301`、`:319`、`:370`。原型全层 350 ms 渐暗、240 ms 渐退；正式锚点就绪后直接画遮罩、结束清会话即卸载。气泡 500 → 440 ms，保留 120／400 ms 延时；聚光仍有弹簧移动和 1.8 s 脉冲。入场变暗及退出还原的节奏不同。 | 中 · 动效源码；完成图只证终态。 |
| D2 · 扫码识别反馈 | `P/css/scan.css:86`、`:127`、`:173` ↔ `F/scan/ScanScreen.kt:48`、`F/scan/ScanViewfinder.kt:60`、`:89`、`F/scan/ScanResultSheet.kt:69`。保留 300 ms 入场、2.2 s 扫线及识别后停线；原型扫线 12%／88% 达到／离开全亮，正式为 15%／85%。原型绿勾 600 ms 和底板 620 ms，正式两者按弹簧推进。识别反馈的曲线和节奏不同。 | 低 · 动效源码；单张绿勾图不证时长。 |
| D3 · 键位入场、编辑条及分段滑块 | `P/css/keymap.css:502`、`:645`、`:649`、`:836`、`:849`、`P/js/motion.js:40` ↔ `F/keymap/KeymapLayer.kt:91`、`F/keymap/KeymapPanel.kt:169`、`F/keymap/KeymapPicker.kt:164`、`:241`、`F/session/Controls.kt:240`、`F/theme/PrototypeIndicator.kt:42`。启用时的键位由 500 ms、0／40／80 ms 分组变为 420 ms、逐键 20 ms 错开；编辑条原型入场 550 ms、收放位移 500 ms，正式用 260 ms。顶部标签与侧栏的滑块均由 620 ms 弹簧曲线改为 280 ms；候选槽均有 1.6 s 接线，正式呼吸只调描边透明度。展开、切类及填槽反馈节奏不同。 | 中 · 动效源码；空槽只证布局。 |
| D4 · 共享切页与循环装饰 | `P/js/app.js:69`、`P/js/phone-session.js:406`、`P/css/motion.css:100`、`:310`、`:397`、`:453`、`:483` ↔ `F/phone/PhoneShell.kt:157`、`:247`、`F/desktop/DesktopShell.kt:127`、`:471`、`F/desktop/DesktopDevicesPage.kt:164`、`:219`、`F/session/RemoteOperationPanel.kt:68`、`F/theme/PrototypeTransitions.kt:29`、`F/theme/PrototypeRouteGlass.kt:48`、`:114`。原型手机详情 600 ms 按子项错峰；正式主容器 380 ms 整页左右进退，普通换页也从子项 620 ms 错峰改为主容器 320 ms 竖移，页内可另有动画。远控「操作」子页是整页 `Push/Back`，未复刻原型子项 25／50／75 ms 错峰。桌面换页／列表仍有错峰，导航有选中反馈；空页慢推单程 26 s 对 12 s，玻璃扫光周期 7 s 对 6.2 s。共享普通弹层手机 620 ms／桌面 500 ms 入场、240 ms 退场同档（`P/css/motion.css:138` ↔ `F/theme/PrototypeModal.kt:84`、`F/theme/OreachMotion.kt:26`），与扫码底板另算。 | 中 · 共享动效源码；实际节奏、装饰与弹层进退均待录帧。 |

## 已确认差异 · 需协同（5）

| 项目 | 两侧定位、证据与影响 | 显著度／归属 |
| --- | --- | --- |
| C1 · 引导文案的业务口径 | `P/注意事项.md:43`、`:63`、`:83`、`:95`、`:113`、`P/js/guide.js:38`、`:54` ↔ `F/guide/GuideRegistry.kt:137`、`:144`、`:207`、`:287`、`:348`、`:438`。`Gm/phone-guide-02/03`、`Gd/desktop-guide-02/06/07` 的双侧 ARIA 显示：原型讲永久免费且只打洞、自建默认中继及 ID＋验证码；正式引导强调账号／设备／请求、公开的线路能力、账号来源及对方明确批准。登录选择仍保留原型短副题。两者给用户的承诺及操作说明不同，不能只改引导文案宣称业务能力。 | 中 · 产品口径、服务能力、引导 UI。 |
| C2 · 识别后取景末帧 | `P/js/scan.js:50`、`P/css/scan.css:118` ↔ `F/phone/PhoneScanPage.kt:19`、`A/scan/AndroidScanTools.kt:160`、`A/scan/AndroidScanCamera.kt:90`。`Ss/phone-scan-server-pair.png` 原型保留并停住示意码，正式分支移除取景内容，图上只留底色与绿勾；原生暂停路径也移除预览视图。用户不能在结果中继续看取景末帧；图上只证夹具表现。 | 中 · 扫码 UI 与 Android 取景生命周期。 |
| C3 · 电脑端快速登录码未接通 | `P/注意事项.md:20`、`:27`、`:29`、`P/js/scan.js:41`、`:58` ↔ `F/scan/ScanScreen.kt:74`、`:91`、`F/phone/PhoneScanPage.kt:22`、`:41`、`F/scan/ScanResultSheet.kt:114`。原型从同一入口演示已登录「确认登录」和未登录「去登录」；正式提示只支持服务器码，实际解析只产生 `ScanResult.Server`，桌面结果 UI 分支存在但授权未接通。原型未承诺电脑端出码页面。 | 高 · 码类型、账号授权、扫码链路。 |
| C4 · 指纹核对后的信任动作 | `P/js/scan.js:87`、`P/js/modal-auth.js:78`、`:219` ↔ `F/phone/PhoneScanPage.kt:34`、`F/phone/business/PhoneServerModals.kt:72`、`:90`。`Ss/phone-scan-review-fingerprint` ARIA reference `:19`「信任并继续」，app `:17`「信任并保存」。原型直接进入第 3 步；正式先显式保存服务器配置并核对返回的地址和指纹，取得匹配项后才进入第 3 步，随后另行输账号密码。实际写入发生在不同边界，云端用例止于核对。 | 中 · 配置持久化、信任与 UI 文案。 |
| C5 · 系统减少动态 | `P/css/tokens.css:134`、`P/js/motion.js:11`、`:40`、`P/css/motion.css:556` ↔ `F/theme/OreachMotion.kt:44`、`F/phone/PhoneShell.kt:96`、`F/desktop/DesktopApp.kt:31`。原型系统偏好统一压缩动画，并与「动态背景」装饰开关分开；正式共享参数默认 `reduced=false, decorations=true`，固定 Android／桌面宿主中未见显式把系统偏好传给该参数。共享扫光、脉冲和气泡等分支读取这个参数；系统实际响应不能用 `motion=still` 验收。 | 中 · 系统设置与共享 UI 接线。 |

## 关键缺证（4 类）

| 项目 | 已有范围、尚需的证据及双侧位置 | 显著度／归属 |
| --- | --- | --- |
| E1 · 引导分支、已读和原生焦点 | 只有双端前进和完成。补聚光推进、上一步离开自动弹窗、跳过／Esc／中断、重启已读、双端重看入口的实动作及原生焦点；登录后各页和手机首次操控指南三步（手势、热区、操作聚光）没有同版执行轨迹；浅色、手机横屏和桌面窄窗的首次引导未验。`P/注意事项.md:35`、`:68`、`:83`、`:95`、`:105`、`:113`、`:124`、`P/js/guide.js:383`、`P/js/phone-session.js:372` ↔ `F/guide/GuideOverlay.kt:239`、`:255`、`:352`、`F/guide/GuideRegistry.kt:536`、`F/desktop/DesktopShell.kt:99`、`F/session/RemoteOperationGuide.kt:77`、`:89`、`F/session/RemoteSessionScreen.kt:112`、`:257`。 | 高 · 引导动作、持久化及原生辅助技术。 |
| E2 · 真实扫一扫（0 组） | 服务器凭证为合成输入；已登录入口只有 ARIA。补真机权限拒绝／恢复、真实部署码及无效码、相册选择／取消、手电筒、取景与结果返回、重新扫描、识别后末帧，以及明确核对后的信任和登录动作。`P/注意事项.md:18`、`:29`、`P/js/scan.js:52`、`:83` ↔ `F/phone/PhoneScanPage.kt:19`、`:31`、`F/scan/ScanScreen.kt:81`、`A/MainActivity.kt:97`、`:112`、`A/scan/AndroidQrCamera.kt:51`、`A/scan/AndroidScanTools.kt:88`、`T/ParityFixtures.kt:27`。 | 高 · 原生相机／系统工具与账号授权。 |
| E3 · 选中键删除、实际编辑和输入 | 首先补「点选指定键 → ARIA 中 `button "删除"` 具名 → 真点 → 仅目标键消失」；再补拖放／点击空白取消选择、工具栏收放、清空后取消恢复、滑块与数字键切换，及组合键 1 键禁存、2–4 键可存、第 5 键拒绝、含鼠标键回画布、整套保存与重进后的结果。`P/js/keymap.js:97`、`:116`、`:243`、`:272`、`:299` ↔ `F/keymap/KeymapLayer.kt:79`、`:125`、`:142`、`F/keymap/KeymapModels.kt:143`、`:163`、`:222`、`F/keymap/KeymapPicker.kt:101`、`:585`、`F/keymap/KeymapPanel.kt:350`。`K`、`O` 的状态历史为空、DTO 各只有 `preview.stream_configuration`；`F/session/RemoteSessionScreen.kt:398` 的输入接线不能由空回调夹具验收，未录远端按下／释放与 3D 捕获。 | 中 · 删除无障碍动作；高 · 编辑保存与真实输入。 |
| E4 · 连续动效（0 组） | 本区只有静帧、离散点击和断言；未见连续录帧。按同视口同动作补带帧时间的欢迎入场／换步／退出，扫线／识别／重扫，映射开关／编辑条／分段／填槽，及共享导航、普通弹层、背景装饰、系统减少动态前后。`P/css/guide.css:3`、`P/css/scan.css:86`、`P/css/keymap.css:502`、`P/css/motion.css:100` ↔ `F/guide/GuideOverlay.kt:319`、`F/scan/ScanViewfinder.kt:60`、`F/keymap/KeymapLayer.kt:91`、`F/theme/PrototypeModal.kt:84`、`T/parity-evidence.mjs:25`、`T/parity-states.spec.mjs:81`。浏览器事件间隔包含截图与等待，不能当动画时长。 | 高 · 连续时序验收；与真实扫码独立。 |

FAIL
