# 477 引导、扫码、键位与动效复验

手机重看首圈已在实帧中跟住「去登录」，未复现按钮上部压暗。重看、跳过、合成扫码和重扫均有中间帧。键位工具条收展已证实前后态和可信点击，重开后同一用例确有组合键双槽图。组合键双槽间距和选中键外晕仍有可复核的界面差异，扫码结果态的取景背景也与原型不同。

## 版本和取证口径

- 固定提交 `e5f490122b56011a79d12943fbe6a6659926ddca`，GitHub Actions `46874934212` attempt `1`。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:5` 的 Git link、提交和运行标识一致。3 份 `motion-evidence.json` 的版本、共享源码摘要及参考清单与构建清单相同，22 份本区 `*-comparison.json` 的版本和参考清单一致。独立比对参考清单中的 31 个 JS/CSS 文件和构建清单中的 15 个本区 Kotlin 文件，其 SHA-256 均匹配。
- 原型路径从 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 起算。正式源码只取 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 的固定 `git show`。下文 Kotlin 路径相对 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`，`.github/` 路径相对仓库根。图、ARIA、动作和 DTO 均在本证据根的 `qa/test-results/` 下，对照图左原型、右正式。帧时间以各侧可信 `pointerup` 为零点，像素坐标用各自单图的左上角作原点。

## 引导

**有中间帧 · 手机浅色重看和跳过。** `parity-motion-phone-replay-a649a-d-live-frames-on-both-sides/`，390×844。

- 两侧从「我的」点「新手引导」，可信点均为 `(195,359)`。正式 `interactions.jsonl:3` 定位到该行，第 5 行记录可信 Canvas `pointerdown`。原型 `motion-evidence.json:59` 记录 `BUTTON / guide-replay`，正式同文件第 331 行记录 `CANVAS / trusted:true`。两侧回首页开始「从登录开始」。原型 `js/guide.js:401`，正式 `guide/GuideOverlay.kt:261`、`guide/GuideRegistry.kt:128`。
- 正式由 `app-enter-frame-02.png`（+242 ms）到 `-03`（+319 ms）、`-04`（+396 ms），同一按钮主体顶边由 `y=482` 移到 `470`、`466`，首圈始终围着当时的按钮。随按钮位置平移采 `x=128…165` 的面色，上部取顶边下 2～10 px，下部取 31～39 px。`-02` 两块均为 `RGB(252,253,253)`，`-03` 至 `-29` 两块均为 `RGB(255,255,255)`。旧问题对应的 `-04` 上部 `y=468…476` 和下部 `y=497…505` 同为纯白，`app-enter-after.png` 的按钮仍完整。`-00`、`-01` 处在回首页的过渡阶段。原型 `js/guide.js:180`、`:250` 用布局锚点，`css/guide.css:21`、`css/motion.css:48` 定义首圈缩入。正式 `guide/GuideTargets.kt:37` 收集实时边界，`guide/GuideOverlay.kt:344` 在首圈的 700 ms 入场期间直接用当前锚点绘孔，后续位置仍有动画。
- 入场留有原型 23、正式 30 张合成帧。原型 `reference-enter-frame-05/06.png`（+318/+364 ms）的按钮仍带过渡蓝色，`-10`（+573 ms）的按钮上部已亮白。外围区域 `(12,150,12,24)` 在正式从 `251.60` 经过 `124.91`、`70.38`、`51.52` 降至 `50.52`，原型亦经过多个色阶到 `50.15`。外围读数说明遮罩在变化，按钮亮度以按钮局部取样为准。采样时间含点击回首页和页面入场。原型 `css/guide.css:3`、`:63`，正式 `guide/GuideOverlay.kt:328`、`:406`，两侧入场时长参数及气泡延时均可在源码对应。
- 「跳过」原型点 `(73,638.19)`，`motion-evidence.json:195` 记录 `coach-skip`，正式点 `(72.5,639)`，同文件第 501 行和 `interactions.jsonl:7` 记录可信抬起及按下。两侧有 23、25 张退出帧。原型 `reference-exit-frame-01/02/05.png` 在 +61/+114/+245 ms 的外围灰度为 `60.94/81.65/89.78`，正式 `app-exit-frame-02/03/05.png` 在 +101/+146/+256 ms 为 `61.83/77.60/89.54`，末图为 `90.00`。两侧末图无圈和气泡，正式保持未登录的空设备页，DTO 无 `connect`。原型 `js/guide.js:334`、`css/guide.css:15`，正式 `guide/GuideOverlay.kt:177`、`:326`、`:441`。

**逐步静态与操作记录 · 双端深色首启。** `parity-states-phone-first-launch-guide/` 与 `parity-states-desktop-first-launch-guide/`。

- 手机 4 步依次圈「去登录」、官方、自建和 Tailscale，桌面从外壳 4 步接相同的登录 4 步。两侧 `*-guide-01` 至 `*-guide-04`／`*-guide-08` 的 PNG、ARIA 与 `results.json` 的 `guide-coverage` 附件相符。正式 `interactions.jsonl` 分别记录 4 次、8 次可信 Canvas 按下，最后「知道了」后 `*-guide-completed` 仍有登录窗，已无「引导」。原型 `注意事项.md:43`、`:61`、`js/guide.js:34`、`:114`、`:302`，正式 `guide/GuideRegistry.kt:128`、`:489`、`phone/PhoneGuide.kt:28`、`desktop/DesktopGuide.kt:61`、`.github/ui-parity/parity-states.spec.mjs:44`。
- 官方和自建说明在实际气泡中有业务措辞差异，正式描述账户与连接请求、线路能力和实际可用中继。标题、目标和三种入口的讲解次序一致。这两句涉及业务承诺。原型 `js/guide.js:38`，正式 `guide/GuideRegistry.kt:137`，双侧手机 `phone-guide-02/03-*.aria.yml` 和桌面 `desktop-guide-06/07-*.aria.yml`。

## 扫一扫

**有中间帧 · 手机深色合成码首次识别和重扫。** `parity-motion-phone-scans--14007-tic-code-with-live-feedback/`，390×844。

- 原型 `motion-evidence.json:59`、`:330` 记录 `scan`、`scan-again` 的可信按钮事件。正式 `interactions.jsonl:3` 至第 6 行记录 `(357,47)`、`(111.5,781)` 命中 Canvas 及可信按下，`motion-evidence.json:591`、`:756` 另有可信抬起。重扫撤掉旧勾和结果页，先恢复取景工具和扫描线，再出现新勾及结果页。原型 `js/scan.js:48`、`:69`、`:83`，正式 `phone/PhoneScanPage.kt:19`、`:32`、`scan/ScanScreen.kt:73`。
- 正式初扫 29 帧。`app-scan-frame-02.png`（+248 ms）至 `-13`（+822 ms），中线蓝色扫光由 `y=144…145` 下移到 `183…184`。`-15`（+928 ms）已有小勾，`-17`、`-18` 看得到结果页上移，到 `app-scan-after.png` 为稳定预览。正式重扫 36 帧，`app-rescan-frame-01.png`（+64 ms）已撤去旧结果，`-04` 到 `-13` 的蓝线由约 `y=143` 移到 `162`，`-19`（+947 ms）见小勾，`-21`、`-22` 见结果页升起。两次绿色主体均从小尺寸长到约 54 px 后稳定。原型初扫 50 帧、重扫 48 帧，`reference-scan-frame-37/38/40.png`、`reference-rescan-frame-35/36/38.png` 分别可见勾与底部预览入场，首个有绿像素的样本为 +1718、+1673 ms。双方使用 2200 ms 扫线、600 ms 勾入场和 620 ms 结果页升起；原型 1600 ms 定时产出模拟结果，正式预览夹具 800 ms 后注入，点击到见勾的时间由识别输入和渲染共同决定。原型 `css/scan.css:86`、`:118`、`:174`、`js/scan.js:69`，正式 `scan/ScanViewfinder.kt:60`、`scan/ScanResultSheet.kt:70`、`theme/OreachMotion.kt:26`、`.github/ui-parity/ParityFixtures.kt:47`。

**静态与可信确认 · 取景、预览、证书核对。** `parity-states-phone-scan-finder/` 与 `parity-states-phone-scan-server/`。

- `phone-scan-finder-pair.png` 两侧有返回、四角和「手电筒」「相册」。`phone-scan-server-pair.png` 及双侧 ARIA 都给出具名「扫描结果」、演示服务器名／主机和「重新扫描」「添加服务器」。正式真点「添加服务器」`(278.5,781)` 后进入「核对证书指纹」，同组 `phone-scan-review-fingerprint-pair.png` 和双侧 ARIA 见相同主机与指纹。`interactions.jsonl:5` 到第 7 行对上动作和命中。扫码、重扫及到达核对页的 DTO 均为预览配置和状态查询。原型 `注意事项.md:18`、`js/scan.js:30`、`:87`，正式 `scan/ScanResultSheet.kt:78`、`phone/PhoneScanPage.kt:34`，取证顺序见 `.github/ui-parity/parity-states.spec.mjs:16`。
- 可见差异，显著度中。取景时，原型显示会摆动的示意码，正式夹具以纯色代相机。识别后原型仍在勾后保留原先的码图，正式确认态清掉取景内容，仅留四角和绿勾。`phone-scan-finder-pair.png`、`phone-scan-server-pair.png` 以及两轮 `*-scan-after.png`、`*-rescan-after.png` 都能区分。正式在 `result != null` 时移除相机内容，生产路径也走这个分支，保留真实取景末帧需 UI 与相机层协同。原型 `js/scan.js:53`、`css/scan.css:66`、`:123`，正式 `phone/PhoneScanPage.kt:19`、`scan/ScanViewfinder.kt:68`、`.github/ui-parity/ParityFixtures.kt:47`。
- 可见的业务差异。取景指引左侧支持两种码，正式说「将服务器登录码放入框内」，生产入口实际只解析服务器凭证。桌面登录码的结果组件存在，完整授权仍需平台和服务端接入。指纹页左钮「信任并继续」，正式「信任并保存」对应请求保存可信服务器，成功回执后才进登录步。本轮可信操作到达指纹页。原型 `注意事项.md:20`、`js/scan.js:41`、`js/modal-auth.js:77`，正式 `scan/ScanScreen.kt:74`、`scan/ScanPayload.kt:27`、`phone/PhoneScanPage.kt:23`、`:41`、`phone/business/PhoneServerModals.kt:73`、`:91`，用例 `phone-scan-finder-*.aria.yml` 与 `phone-scan-review-fingerprint-*.aria.yml` 可对证。

## 键位编辑

**只有前后态 · 横屏工具条收起和重开。** `parity-motion-landscape-co-449e7-ap-toolbar-with-live-frames/`，844×390。

- 两侧可信收起点 `(422,67)`、展开点 `(422,11)`，相差 56 px。原型 `motion-evidence.json:59`、`:105` 有 `km-fold` 的可信按钮抬起，正式同文件第 136、161 行和 `interactions.jsonl:6` 至第 9 行有可信 Canvas 按下及抬起。`*-collapse-before/after.png`、`*-expand-before/after.png` 能看到工具条消失后重现、把手从顶边 `y=56` 到 `y=0` 再回 `y=56`，箭头同步翻转。云用例检查收起时组合键入口不在、重开后可用，`#boot` 隐藏且没有页面异常。原型 `js/keymap.js:131`、`:252`、`js/phone-session.js:428`，正式 `keymap/KeymapPanel.kt:161`、`:238`、`.github/ui-parity/parity-motion.spec.mjs:181`。
- 复算工具条区域 `(395,18,54,24)`。原型收起 `57.86→5.52`，展开 `5.52→57.86`，分别留 5、2 张合成帧，区域像素逐帧只匹配前态或后态。正式收起 `63.16→29.49`，展开 `29.49→63.16`，各一张 `frame-00` 在 +18/+19 ms，区域仍逐像素等于操作前。正式末态由 +1094/+1102 ms 的独立截图确认。原型 CSS 虽声明过渡，收展动作会重建 DOM，现有像素及源码支持直接切换。正式保留进入编辑的 550 ms 入场，收展直接切工具条显示和把手边距。按 510 的验收口径，两次收展用前后态成立。原型 `css/keymap.css:628`、`:648`、`:698`、`js/keymap.js:252`、`js/phone-session.js:428`，正式 `keymap/KeymapPanel.kt:169`、`:238`、`.github/ui-parity/parity-motion.spec.mjs:229`。

**同一用例的重开后静态对照和可信点击。**

- 收展目录的 `interactions.jsonl:10` 至第 12 行紧接重开，正式语义定位「组合键」并在 `(373.5,32)` 记录 `canvasHit:true` 和可信 `pointerdown`。固定用例在原型对展开的组合键按钮调用 Playwright `.click()`，原型该次点击没有单独的 `isTrusted` 采样。紧接双方操作保存的 `landscape-keymap-combo-reopened-pair.png` 是 1688×390，左右单图逐像素可与对照拼图对上。两侧真有两个「请添加」和中间加号，首槽是虚线，保存置灰，双侧 ARIA 分别在正式第 5～6 行、原型第 7～8 行。正式 DTO 只含 `preview.stream_configuration`。原型 `js/keymap.js:138`、`:173`、`:256`，正式 `keymap/KeymapPanel.kt:209`、`keymap/KeymapPicker.kt:102`、`:148`、`.github/ui-parity/parity-motion.spec.mjs:218`。
- 可见差异，显著度低，可单改 UI。上述同用例双槽图的槽位高度、宽度和标签条高度一致，键盘均从 `y=134` 起。在 `y=72`，原型两槽水平边界分别为 `x=332…401`、`442…511`，净间距 40 px。正式为 `341…410`、`434…503`，净间距 23 px。两槽向加号各收约 8～9 px。原型在加号两侧各留 12 px，正式各用 6 dp。原型 `css/keymap.css:808`、`:818`，正式 `keymap/KeymapPicker.kt:148`、`:159`。

**选中和删除的前后态。** `parity-states-landscape-ke-b32a5-eletes-only-the-pressed-key/`。

- 正式 `interactions.jsonl:6` 至第 9 行真点 `Ctrl` `(363.5,343.5)`，再点具名「删除」`(379,327)`。`landscape-keymap-selected-pair.png` 两侧都有选中框和红色叉，双侧 ARIA 第 2 行都给出 `button "删除"`。`landscape-keymap-deleted-pair.png` 及 ARIA 显示仅当次 `Ctrl` 和删除钮消失，`Esc`、`Alt`、`Enter` 都保留。原型 `js/keymap.js:85`、`:299`、`:369`，正式 `keymap/KeymapLayer.kt:128`、`:145`、`keymap/KeymapModels.kt:202`，原型点击和邻键断言见 `.github/ui-parity/parity-states.spec.mjs:249`。
- 可见差异，显著度低，可单改 UI。`landscape-keymap-selected-pair.png` 中原型是完整的圆形外晕，正式 `Ctrl` 外晕在键帽图层外缘裁成平边，四角有折断的蓝色片段。正式在施加透明度的键帽图层内向外画光，图上纵轴 `x=363`、`y=322` 仍是底色，`y=323` 已进实线。选中及删除的命中仍成立。原型 `css/keymap.css:594`，正式 `keymap/KeymapLayer.kt:249`、`:296`。

## 缺证和协同边界

- 首启逐步截图证实手机 4 步、桌面 8 步及登录窗保留。桌面重看和跳过、点聚光区和返回的专门操作记录、跨重启已读、换步中间帧和系统减少动态的实际响应在本区图包缺证。已读与系统减少动态可静态定位到原型 `js/guide.js:128`、`:244`、`css/tokens.css:134`，正式 `guide/GuideRegistry.kt:513`、`guide/GuideOverlay.kt:296`、`:392`。
- 缺原生相机权限和真码、相册识别、手电筒实证，也缺电脑登录码确认和真实保存／证书信任回执的完整链路。取景夹具只验证共享扫描 UI 和服务器凭证回调。平台实现位于固定 `androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanCamera.kt:77`、`AndroidScanTools.kt:94`、`AndroidScanToolsProvider.kt:23`。
- 缺拖动、填入组合键、保存方案后重载及真实远端输入的实证。收展用例里的重开是工具条展开，截图内组合键为空。夹具 `KeymapState(sessionOnly = true)` 和无媒体 DTO 支持本地编辑界面的结论。原型 `js/keymap.js:272`、`:317`、`:349`，正式 `keymap/KeymapModels.kt:163`、`:222`、`integration/SecretKeymapStorage.kt:13`、`.github/ui-parity/ParityFixtures.kt:82`。

FAIL
