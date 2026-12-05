# 477 · 引导、扫一扫、键位编辑与动效独立复验

## 版本和证据

- 按 519、514、477、466 与 465 的范围复核。正式固定 `daa4971fc3a1ee72a09606286aa45a89dbe6a6d6`，[Actions 46878562186 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46878562186/attempts/1)。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 的根提交为 `b1fba8347b454c058064bb23179722decf9d3180`，正式提交与 gitlink 相同。3 份 `motion-evidence.json`、22 份分区对照和 2 份扫码入口对照的提交、运行号、共享源码摘要及参考清单一致。24 张对照图左右半幅逐像素等于各自单图。22 份分区对照的差异图尺寸、双侧 ARIA 和正式元数据齐全。
- 原型 `P/` 为 `C:/Users/HEI/Desktop/MoFo-Remote(3)`。参考清单的 36 个依赖文件均与本地 SHA-256 匹配，含 31 个 JS/CSS。`P/注意事项.md` 同为规则基准。正式仓库 `R/` 为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，`F/` 为其 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`。固定源码均用 `git show daa4971fc3a1ee72a09606286aa45a89dbe6a6d6:<路径>` 读取。抽核的 21 个 Kotlin 文件与构建清单散列一致。
- 图组路径相对本包 `qa/test-results/`。实看 PNG、差异图与逐帧局部，核对 ARIA、`interactions.jsonl`、`preview-state-history.json` 和 `demo-dto.json`。273 张带时标 PNG 全部与轨迹的文件名、尺寸及区域亮度相符。各侧可信 `pointerup` 为零点，合成帧用 `Page.screencastFrame` 时标，`afterMs` 在末态 PNG 截完后读取。像素以各自单图左上为原点。`results.json` 的九项用例均首遍通过。视觉裁决按实际画面及动作。`R/.github/ui-parity/parity-motion.spec.mjs:28`。

## 首次引导和重看

`parity-states-phone-first-launch-guide/` 为 390×844，`parity-states-desktop-first-launch-guide/` 为 1440×900。实看 `phone-guide-01` 至 `04`、`desktop-guide-01` 至 `08` 及双端 `*-guide-completed`。正式走深色未登录的 `PhoneApp`／`DesktopRoot` 和 `guide=fresh`，对照侧重置原型已读后起播。`results.json` 的 `guide-coverage` 确认双侧分别都有 4、8 步。

| 步骤 | PNG 中的焦点和状态 | ARIA 完整文案核对 |
| --- | --- | --- |
| 桌面 1、3、4 | 侧栏设备组、线路与登录、标题栏右侧。顺序及 `1/8`、`3/8`、`4/8` 一致。 | 都说明在线绿点、默认线路与三种账号，以及手机作副屏、通知、账号和菜单。`P/js/guide.js:52`、`F/guide/GuideRegistry.kt:199`。 |
| 桌面 2 | 圈「开始协助」，显示 `2/8`。 | 原型讲设备 ID 和验证码，正式讲选择账号来源、输入设备 ID、由对方明确批准。属协助协议文案（F11）。`P/js/guide.js:54`、`F/guide/GuideRegistry.kt:208`。 |
| 手机 1、桌面 5 | 圈「去登录」，显示「从登录开始」，点下一步后由引导打开「登录」。 | 相同。「有三种登录方式，用一种就行，也可以都登录。」`P/注意事项.md:43`、`F/guide/GuideRegistry.kt:128`。 |
| 手机 2–3、桌面 6–7 | 依次圈官方账号、自有服务器，窗体保留，计数顺序一致。 | 原型官方为永久免费、仅打洞、失败不提供中转，正式说明公益账号、设备和连接请求及实际可用线路，保留官方无中继。原型自建为自带中继、打洞失败自动中转，正式按公布能力与实际线路说明。属服务承诺文案（F10）。`P/js/guide.js:38`、`F/guide/GuideRegistry.kt:137`。 |
| 手机 4、桌面 8 | 圈 Tailscale，「知道了」显示 `4/4`／`8/8`。完成图保留登录窗与三种方式，圈和气泡退出。 | 相同。「在应用里直接接入你的 Tailnet，不用另装 Tailscale 客户端。」`P/js/guide.js:40`、`F/guide/GuideRegistry.kt:151`。 |

正式两组 `interactions.jsonl` 分别有 4、8 次语义定点及可信 Canvas 按下。第二步起有「上一步」，结束步收起「跳过」。原型步骤由 Playwright 点击，保留每步图证。正式两端该段 DTO 只有配置和状态查询，无拨号、登录或保存请求。窗体寿命和保存已读见 `P/js/guide.js:302`、`P/js/guide.js:334`、`F/phone/PhoneGuide.kt:28`、`F/desktop/DesktopGuide.kt:61`、`F/guide/GuideOverlay.kt:177`、`R/.github/ui-parity/parity-states.spec.mjs:44`。

### 手机浅色首圈

`parity-motion-phone-replay-a649a-d-live-frames-on-both-sides/`，390×844。双侧从「我的」真点「新手引导」`(195,359)`。原型 `motion-evidence.json:59` 为可信 `BUTTON/guide-replay`，正式 `motion-evidence.json:326` 为可信 `CANVAS`，`interactions.jsonl:3` 至第 5 行有语义、命中和按下。双侧均回设备首页，外围遮罩从刚点击时的 `251.60` 降到稳定的 `50.15`／`50.52`。入场原型 22 帧（+25 至 +1017 ms），正式 28 帧（+2 至 +1559 ms）。`P/js/guide.js:401`、`P/css/guide.css:3`、`F/phone/PhoneShell.kt:102`、`F/guide/GuideOverlay.kt:328`。

- **实时纵向跟随得到回证。** 正式 `app-enter-frame-03.png`（+262 ms）、`-04`（+380 ms）、`-06`（+481 ms）的按钮主体顶边依次为 `y=478、468、466`。沿按钮取 `x=130`，顶边下 3 px 和底边上 3 px 同色，依次为 `RGB(253,253,254)`、`RGB(255,255,255)`、`RGB(255,255,255)`。`-04` 的旧上缘压暗现象未复现。正式用 `boundsInRoot()` 更新布局位置，首圈入场直接以当前锚点绘制。原型用布局坐标算聚光中心。`P/js/guide.js:180`、`P/js/guide.js:250`、`F/guide/GuideTargets.kt:37`、`F/guide/GuideOverlay.kt:344`。
- **首圈全程围住整钮的条件未满足。** 正式 `-05`（+425 ms）在按钮中线 `y=489` 的 `x=49…57`、`332…340` 两段各有 9 px 被压为 `RGB(121,124,131)`，中部仍白。`-06`、`-07`（+481、+572 ms）两侧仍有灰边，`-08`（+626 ms）恢复。原型 `reference-enter-frame-10.png`（+486 ms）也见两端压暗，`y=486` 的 `x=50、340` 为 `RGB(120,123,131)`，`x=130` 仍白。双侧用允许过冲的弹簧从 `2.4` 倍收至 `1` 倍，回弹阶段的绘孔小于稳态。这项是两侧共有的回弹收窄，正式取样中尤以 `-05` 明显。`P/css/guide.css:21`、`P/css/motion.css:14`、`P/css/motion.css:48`、`F/guide/GuideOverlay.kt:364`、`F/theme/OreachMotion.kt:15`。
- **跳过已证实。** 原型 `(73,638.1875)` 命中可信 `coach-skip`，正式 `(72.5,639)` 命中可信 Canvas。`motion-evidence.json:190`、`:486` 与正式 `interactions.jsonl:6`、`:7` 对证。原型 23 帧，`reference-exit-frame-01/02/05.png` 在 +65/+103/+250 ms 的外围亮度为 `70.18/81.65/89.78`。正式 24 帧，`app-exit-frame-02/03/05.png` 在 +102/+149/+290 ms 为 `71.10/85.06/89.82`。两张末图均回到未登录设备页，圈和气泡消失，正式轨迹无 `connect`。双侧定义 240 ms 淡出。`P/css/guide.css:15`、`P/js/guide.js:334`、`F/guide/GuideOverlay.kt:328`、`F/guide/GuideOverlay.kt:441`。

## 扫一扫

- **入口和取景。** `parity-matrix-phone-Dark-signed-out-mine/` 及 `parity-matrix-phone-Dark-success-mine/` 的 PNG／ARIA 均见「我的」右上扫码钮。未登录真点 `(357,47)`，`parity-states-phone-scan-finder/interactions.jsonl:3` 和第 4 行有 Canvas 命中、可信按下。`phone-scan-finder-pair.png` 两侧都有返回、四角、手电筒和相册。`P/注意事项.md:18`、`P/js/pages.js:89`、`F/phone/PhoneMinePage.kt:69`、`F/scan/ScanScreen.kt:63`。
- **服务器码预览到指纹。** `parity-states-phone-scan-server/phone-scan-server-pair.png` 双侧含「演示服务器」、`new.preview.example.invalid`、「重新扫描」与「添加服务器」。正式 `interactions.jsonl:5` 至第 7 行真点「添加服务器」`(278.5,781)`，原型以 Playwright 点对应按钮。紧接的 `phone-scan-review-fingerprint-pair.png` 及双侧 ARIA 有相同主机、同一组 16 段指纹和第 2 步（F28 回证）。正式「信任并保存」对应先保存配置再按回执进登录步，原型为「信任并继续」。该组止于指纹核对，DTO 只有配置和状态查询。`P/js/scan.js:36`、`P/js/scan.js:87`、`P/js/modal-auth.js:77`、`F/phone/PhoneScanPage.kt:34`、`F/scan/ScanResultSheet.kt:108`、`F/phone/business/PhoneServerModals.kt:73`、`R/.github/ui-parity/parity-states.spec.mjs:16`。

### 初扫与重扫时间

`parity-motion-phone-scans--14007-tic-code-with-live-feedback/`，390×844。原型初扫和重扫 `motion-evidence.json:59`、`:325` 分别记录可信 `scan`、`scan-again`。正式 `motion-evidence.json:611`、`:776` 记录 `(357,47)`、`(111.5,781)` 的可信 Canvas 抬起，`interactions.jsonl:3` 至第 6 行有同点命中及按下。以下帧号对应各侧 `*-frame-NN.png`。

| 动作 | 原型帧与状态 | 正式帧与状态 |
| --- | --- | --- |
| 初扫 | 49 帧。扫线中心从 `-06`（+274 ms，`y=145`）到 `-33`（+1624 ms，`y=338`）。`-35`（+1712 ms）见绿勾，`-36` 至 `-39` 见预览升起。 | 29 帧。`-02`（+302 ms）仍是「我的」，`-03`（+357 ms）已见扫码页。扫线由 `-03` 的 `y=146` 下移到 `-12`（+828 ms）的 `y=181`。`-15`（+966 ms）见绿勾，`-16` 至 `-19`（+1003 至 +1129 ms）结果卡在 `x=25` 的上边缘由 `y=631` 升至 `608`，稳定为 `612`。 |
| 重扫 | 53 帧。`-01`（+39 ms）旧结果和勾撤下，取景工具回来。`-06` 至 `-37` 见线位移动，`-39`（+1708 ms）见新勾，之后结果卡再次升起。 | 33 帧。`-01`（+60 ms）清掉旧勾和结果卡，工具重新可见。`-04` 至 `-16`（+208 至 +808 ms）扫线由 `y=144` 移到 `179`，`-19`（+941 ms）见新勾，`-20` 至 `-23`（+975 至 +1125 ms）见结果卡上移。 |

双侧设定 2200 ms 扫线、600 ms 绿勾和 620 ms 结果卡入场。正式重扫 `-03`／`-06` 的中心蓝线由 `RGB(62,79,109)` 升到 `RGB(155,193,255)`，识别后停线（F29 部分回证）。整屏淡入在正式源码为 300 ms，本次初扫开头能定位两页切换，欠缺淡入全过程的独立取样。原型定时 1600 ms 构造样例，云夹具在取景挂载后 800 ms 注入凭证。见勾时间是各自演示的点击至采样时间。`P/js/scan.js:69`、`P/css/scan.css:3`、`P/css/scan.css:86`、`P/css/scan.css:127`、`P/css/scan.css:174`、`F/scan/ScanScreen.kt:48`、`F/scan/ScanViewfinder.kt:60`、`F/scan/ScanResultSheet.kt:70`、`R/.github/ui-parity/ParityFixtures.kt:50`。

## 横屏键位

实看 844×390 的 `parity-states-landscape-keymap-editing/landscape-keymap-edit-pair.png`、`landscape-keymap-combo-empty-pair.png`，以及收展和删键组。键位模板有方向盘、滚轮、鼠标左右键及预置键，编辑条有方案名、单键、组合键、3D、清空、取消和保存。正式运行共享 `PhoneRemoteScreen` 夹具，预置映射开启并采用 `HideBarMode.NEVER`。`P/js/keymap.js:10`、`P/js/keymap.js:131`、`F/keymap/KeymapPanel.kt:60`、`F/keymap/KeymapPanel.kt:161`、`R/.github/ui-parity/ParityFixtures.kt:64`。

### 收起、重开、组合键的同一序列

`parity-motion-landscape-co-449e7-ap-toolbar-with-live-frames/`。双侧收起 `(422,67)`、展开 `(422,11)`，把手顶边 `y=56 → 0 → 56`，箭头翻向，工具条消失后回来。原型 `motion-evidence.json:59`、`:110` 为可信 `km-fold`，正式 `:146`、`:176` 为可信 Canvas。正式 `interactions.jsonl:6` 至第 9 行对应两次命中和按下，第 10 至第 12 行接着真点「组合键」`(373.5,32)`。原型对应组合键由 Playwright `.click()` 完成，该次无单独 `isTrusted` 记录。紧接保存的 `landscape-keymap-combo-reopened-pair.png` 双侧都有两个「请添加」、中间加号、首槽虚线和禁用的「保存」。双侧 ARIA 印证，正式用例还检查重开后可点、启动遮层已撤且无页面异常。DTO 只有 `preview.stream_configuration`。`P/js/keymap.js:138`、`P/js/keymap.js:252`、`F/keymap/KeymapPanel.kt:209`、`F/keymap/KeymapPicker.kt:102`、`R/.github/ui-parity/parity-motion.spec.mjs:209`。

| 阶段 | `(395,18,54,24)` 区域亮度 | 合成帧和末态截图 |
| --- | --- | --- |
| 原型收起 | `57.86 → 5.52` | 6 帧，从 +23 到 +715 ms，区域均逐像素等于末态。末图标记 +1313 ms。 |
| 原型展开 | `5.52 → 57.86` | +3 ms 为前态，+37 和 +183 ms 为后态。末图标记 +1276 ms。 |
| 正式收起 | `63.16 → 29.49` | `app-collapse-frame-00.png` 为 −2 ms 前态，`-01` 为 +74 ms 后态。末图标记 +1121 ms。 |
| 正式展开 | `29.49 → 63.16` | `app-expand-frame-00.png` 为 +22 ms 前态，展开由 `app-expand-after.png` 确认，标记 +1107 ms。 |

工具条区域的合成帧只出现两端状态。原型 CSS 有过渡声明，收展时 `host.innerHTML` 重建条和把手。正式按 `barUp` 切换显示及把手偏移，550 ms 动画挂在进入编辑的组件上。按 510 的首尾态口径，两次收展通过。`P/css/keymap.css:628`、`P/css/keymap.css:698`、`P/js/phone-session.js:428`、`F/keymap/KeymapPanel.kt:167`、`F/keymap/KeymapPanel.kt:238`。

### 独立删键用例

`parity-states-landscape-ke-b32a5-eletes-only-the-pressed-key/`。正式 `interactions.jsonl:6` 至第 9 行真点 `Ctrl` `(363.5,343.5)`，再点具名「删除」`(379,327)`，两次都有 `canvasHit:true` 对应可信按下。`landscape-keymap-selected-pair.png` 和双侧 ARIA 第 2 行确认选择 `Ctrl` 并显示删除钮。`landscape-keymap-deleted-pair.png` 和 ARIA 确认只移除该键，`Esc`、`Alt`、`Enter` 和其他键保留。双方在编辑草稿中删除，本用例止于删除后的界面。进组合页在收展的同一运行，删键在独立运行。`P/js/keymap.js:85`、`P/js/keymap.js:299`、`F/keymap/KeymapLayer.kt:128`、`F/keymap/KeymapModels.kt:202`、`R/.github/ui-parity/parity-states.spec.mjs:265`。

## 可见实差

| 位置 | 原型表现及源码 | 固定正式表现及源码 | 图组和复现点 | 类型 | 显著度 | 处理范围 |
| --- | --- | --- | --- | --- | --- | --- |
| 组合键空槽 | `y=72` 两槽为 `x=332…401`、`442…511`，净距 40 px。加号两边各 `12px`。`P/css/keymap.css:808`。 | 同高度为 `x=341…410`、`434…503`，净距 23 px。加号横向内边距 `6.dp`，两个 70 px 槽均向中央收。`F/keymap/KeymapPicker.kt:148`、`F/keymap/KeymapPicker.kt:159`。 | `landscape-keymap-combo-reopened-pair.png` 及空槽对照。双侧键盘都从 `y=134` 起。 | 布局与间距 | 细看 | 只改界面 |
| 选中 `Ctrl` 外晕 | `4px` 连续圆形外晕。`x=363` 的 `y=319…322` 可见外晕，`y=323` 进入实线。`P/css/keymap.css:594`。 | 实线同在 `y=323`，上方四个采样像素都与删后底色 `RGB(14,26,60)` 相同。键帽边缘外晕被裁切，四角可见断开的蓝片。绘光在带透明度的键帽图层内。`F/keymap/KeymapLayer.kt:249`、`F/keymap/KeymapLayer.kt:296`。 | `landscape-keymap-selected-pair.png` 放大 `Ctrl`，各侧以 `landscape-keymap-deleted-*.png` 的同坐标为背景参照。 | 颜色与样式 | 细看 | 只改界面 |
| 扫码结果的取景连续性（F48） | 识别前有漂动的示意码，识别后取景内容在绿勾背后保留。`P/js/scan.js:53`、`P/css/scan.css:118`。 | 夹具取景为纯色块。出结果后取景层卸载，只剩背景、四角和绿勾。固定正式相机也受 `result == null` 门控。`F/phone/PhoneScanPage.kt:19`、`F/scan/ScanViewfinder.kt:68`。 | `phone-scan-server-pair.png` 及 `*-scan-after.png`、`*-rescan-after.png`。 | 取景状态与样式 | 一眼 | 相机层与界面协同保留识别时画面 |

组合键间距和选中键外晕的后续提交不在本包，按本版图证保留两项。

## 界面待验

- **引导状态。** 本包有手机未登录 4 步、桌面未登录 8 步及手机重看和跳过。手机已登录设备列表、双端设备详情的在线／无共享／无可选线路、桌面已登录首设备行、双端服务器登录前后、协助未登录／控制面账号／纯 Tailscale、手机「我的」账号引导均缺连续步骤证据。固定注册表按登录身份、目标与候选状态分步。文案改变集中在设备线路、线路有效性、协助批准和扫码确认。原型见 `P/注意事项.md:52`、`P/js/guide.js:43`、`:59`、`:73`、`:75`、`:86`、`:95`，正式见 `F/guide/GuideRegistry.kt:160`、`:228`、`:278`、`:287`、`:348`、`:394`。云端 `GuideLifecycleTest` 的 7 例通过，覆盖模型重建的已读、未登录协助两步、控制中心场景开关和引导弹层所有权。
- **引导操作和动效。** 首启图证实前进和完成。桌面重看、跳过／Esc、双端点击聚光区与返回上一步、换步中间帧和应用重启后不再自动播仍缺对应操作。固定源码有点击聚光、回退、写已读和桌面 Esc 路径。手机远控三步及桌面远控六步缺同版完整引导图。正式手机在可播放的首次会话中进入第 1 步即写已读，桌面 4–6 步已接实际控制中心锚点。`P/js/guide.js:244`、`P/js/guide.js:408`、`P/js/phone-session.js:45`、`P/注意事项.md:113`、`F/guide/GuideOverlay.kt:392`、`F/guide/SecretGuideSeenStore.kt:10`、`F/desktop/DesktopShell.kt:98`、`F/desktop/DesktopGuide.kt:74`、`F/session/RemoteControlCenter.kt:168`、`F/session/RemoteSessionScreen.kt:256`。
- **键位其余状态。** 正常入口启用映射及自动收起、其他设置和回退、单键选择、3D 设置、拖动重定位、填入 2–4 键／清空／保存组合、取消或保存方案再进编辑均缺同版动作图。固定源码里的「其他设置」路由独立于 `beginEdit()`，3D 关闭时区域与双轴禁用，键位层入场、选键页底升和组合槽动效有实现。方案名铅笔在原型是 `stub`，正式提示暂未开放。云端 `KeymapPersistenceTest` 的 4 例通过，覆盖注入存储时的保存、重载及失败回退。正式授权会话当前用 `KeymapState(sessionOnly = true)`，重开工具条仅覆盖本次编辑。`P/js/keymap.js:116`、`:136`、`:272`、`:349`、`F/session/RemoteOperationPanel.kt:220`、`F/keymap/KeymapPanel.kt:189`、`:460`、`F/keymap/KeymapPicker.kt:65`、`:169`、`F/integration/UiFormalRemoteMount.kt:185`。
- **其他过场。** 两端导航切页、弹窗换场、远控子页与键盘、分段滑块、长周期装饰、键位入场／填槽和系统减少动态缺逐帧对照。固定实现以 `LocalPrototypeMotion` 和相应过场代码处理部分路径。`P/js/motion.js:11`、`P/css/motion.css:100`、`:475`、`P/css/tokens.css:134`、`F/theme/PrototypeTransitions.kt:20`、`F/theme/OreachMotion.kt:44`、`F/phone/PhoneShell.kt:167`、`F/session/RemoteSessionScreen.kt:228`。

## 平台和业务

- **真实取景与权限。** 本包输入为合成服务器凭证。Android 壳已接原生相机、拒绝后恢复清提示、相册和手电筒路径。相机授权／拒绝／恢复、真码／无效码、相册识别、手电筒、识别后原生取景连续性均缺真机证据。既存 `ScanPayloadTest` 的 5 例覆盖解析、标准化与拒绝无效输入。`P/注意事项.md:29`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:113`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidQrCamera.kt:31`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:88`。
- **电脑登录码（F27）。** 原型提示支持两种码，手机预览给出电脑名、当前身份及确认或去登录。正式「将服务器登录码放入框内」，相机／相册入口仅解析服务器凭证，`ScanResult.Desktop` 无该入口生产者，确认回调提示授权尚未提供。差异在手机预览与电脑登录授权。原型说明电脑端出码页未制作。本次证实服务器码到指纹页，真实服务器信任保存与登录回执仍待平台和服务证据。`P/注意事项.md:20`、`P/js/scan.js:41`、`F/scan/ScanScreen.kt:74`、`F/scan/ScanPayload.kt:27`、`F/phone/PhoneScanPage.kt:23`、`:41`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:160`。
- **实际远控与系统。** 键位演示 DTO 无 `input`、`media`，夹具动作是空回调。Android 实际触觉、竖持到横屏、指针／双指手势、3D 捕获与远端组合键注入，Windows 原生窗口内引导与两端系统减少动态响应均缺原生验收。实际远控挂载要求有效会话授权，手机首次指南还要求可播放的会话状态。`P/注意事项.md:113`、`P/js/phone-session.js:372`、`R/.github/ui-parity/ParityFixtures.kt:72`、`F/integration/UiFormalRemoteMount.kt:33`、`:114`、`:185`。

FAIL
