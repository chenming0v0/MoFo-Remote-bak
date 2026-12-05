# 477 · 首次引导、扫一扫、键位编辑及动效

**验收不通过。** 横屏键位编辑的正式画面在可信点按展开后仍停在收起态，组合键入口没有恢复。参考侧的工具条能收放，但同版帧只有切换前后，没有工具条本身的中间帧。手机重看／跳过、合成服务器码扫码／重扫、两端未登录首次引导和横屏点选／删除 `Ctrl` 已取到有效证据；电脑端登录码仍未接入正式扫一扫。

## 版本与取证口径

- 只验 `6c9912820133ed1845367f5b26d6410deb61df15`、Actions `46845111085` attempt `1`。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json` 的提交和 gitlink 一致；`build/diagnostics/shared-source-before.json` 的 184 文件清单重算 SHA-256 为 `5c7339a3f87121155a7ed30c20e4004656ffdadc454757f89cc930c95b7e75b5`，与构建及三份动效清单一致。本区抽核 38 个固定 Git blob，无错配；三份清单的原型依赖 36 件在唯一基准目录逐件验散列，无错配。`注意事项.md` 单独只读，不在 HTML 依赖清单内。
- 文中原型路径以 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 为根；正式 Kotlin 简写 `ui/…`，对应 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 内 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/…`，全部从该提交 `git show` 读取。证据路径相对本报告所在根，成对 PNG 左原型、右正式。
- `qa/test-results/results.json` 为 122 通过、1 失败；唯一失败是 `parity-motion.spec.mjs:213` 对展开后「组合键」的 `toBeEnabled` 等待 20 秒无元素。静态重算三组共 310 张 PNG（含首尾）的视口、取样亮度和帧时间顺序。文中 `+ms` 均以各自可信 `pointerup` 为零点，帧时间不是动画内部时钟。验证范围限本分区，不含远控操作和其他键盘功能。

| 活帧简称 | `qa/test-results/` 下的目录 | 视口 |
| --- | --- | --- |
| M 键位 | `parity-motion-landscape-co-449e7-ap-toolbar-with-live-frames` | 844 × 390 |
| M 引导 | `parity-motion-phone-replay-a649a-d-live-frames-on-both-sides` | 390 × 844 |
| M 扫码 | `parity-motion-phone-scans--14007-tic-code-with-live-feedback` | 390 × 844 |

## 键位编辑

### D1 · 正式工具条收起后不能正常展开（功能实差，高；UI 可单改）

两侧动作来自 M 键位的 `motion-evidence.json`；正式侧另有 `interactions.jsonl:6–9` 的 Canvas 实际落点。核的是工具条及折叠把手区域 `x=[150,694), y=[0,85)`，不是背景或远控画面；原记录亮度框是 `x=[395,449), y=[18,42)`。

| 阶段 | 可信命中（截图坐标） | 工具条区域实际帧 |
| --- | --- | --- |
| 原型收起 | `BUTTON[data-act=km-fold]` `(422,67)` | `reference-collapse-before.png` 有条、上箭头；`frame-00` +16 ms 已无条、下箭头到顶，`frame-01` +228 ms 的目标区域与 `after` 逐像素相同。框内 Y' 31.60 → 5.52，没有中间帧。 |
| 原型展开 | `BUTTON[data-act=km-fold]` `(422,11)` | `reference-expand-frame-00` +3 ms 与收起态相同；`frame-01` +77 ms 起十帧中的其余帧在目标区域均与 `after` 相同，条和上箭头已到位。Y' 5.52 → 57.86；晚帧的其他区域变化不算展开过程。 |
| 正式收起 | `CANVAS` `(422,67)` | `app-collapse-frame-00` +11 ms 条仍全在；`frame-03` +200 ms 条上移、顶端裁切、下箭头在途中，确有中间帧；`frame-04` +235 ms 起条消失。Y' 63.16 → 33.07 → 31.53；`frame-05` +285 ms 与 `after` 整图像素一致，把手仍约从 y=7 起，未到源码目标 y=0。 |
| 正式展开 | `CANVAS` `(422,18)` | 点击在截图中 `(x≈400–443, y≈7–28)` 的下箭头把手内。`app-expand-before.png`、唯一活帧 `frame-00` +5 ms 和约 1.05 秒观察窗后的 `app-expand-after.png` 整图逐像素相同，也与 `app-collapse-after.png` 相同。Y' 始终 31.53；没有画出展开，更没有恢复可点的组合键。 |

- **画面与语义分开判断。** `error-context.md:36` 及 `failure.aria.yml:1` 虽出现「组合键」等普通文本（重复）且把手语义已变回「收起编辑工具栏」，画面仍是下箭头和收起态，工具项没有按钮角色，同时快照出现「预览加载失败」。本次不能归为没点到 Canvas、等待不足或单纯定位器误报；用例在角色断言中止，确实没有展开后再点「组合键」的动作。该阶段 DTO 只有预览配置快照。
- **正式源码有可独立推导的布局缺陷。** `ui/keymap/KeymapPanel.kt:174–185` 以过冲 `OreachMotion.spring` 把把手位置从 `56.dp` 动画到 `0.dp`，并在 `ui/keymap/KeymapPanel.kt:250–264` 把结果当作 `padding(top = tabTop)`。按 `ui/theme/OreachMotion.kt:15`、`:37` 的采样静态代入，动效内部约 154 ms 已到 `−1.624.dp`，约 192 ms 到 `−4.592.dp`；Compose 的 padding 不允许负值。这与把手未走完、画面冻结及加载失败吻合；包中没有页面异常堆栈。`ui/keymap/KeymapPanel.kt:221`、`:295` 与 `ui/session/Motion.kt:93` 显示正常展开时组合键应恢复点击回调，不能用换文本选择器绕过。修正位置动画的布局用法后，用可见把手真点收起、展开，再真点组合键进入加键页。
- **参考中间相单列缺证。** 原型 `js/keymap.js:132`、`:252` 通过 `render()` 切换 `up`；`js/phone-session.js:421`、`:428` 用 `innerHTML` 重建编辑条和把手。因此 `css/keymap.css:645`、`:656`、`:698` 中的过渡声明不证明这条路径上同一个 DOM 节点在内插。当前参考图实际是前后跳变；应如实记录，不能拿背景动帧、初进编辑条的入场或其它场景的静帧补齐。正式侧的中间收起帧成立，展开中间帧和展开可用态均不成立。

### 本版已证：选中、删除、直接进入组合键

- `qa/test-results/parity-states-landscape-ke-b32a5-eletes-only-the-pressed-key/landscape-keymap-selected-pair.png` 中，两侧 `Ctrl` 被圈亮，只有一枚红色、具名「删除」按钮。正式 `interactions.jsonl:6–9` 依次在 `(363.5,343.5)` 和 `(379,327)` 可信命中；参考按固定 `.github/ui-parity/parity-states.spec.mjs:258–278` 用 Playwright 原生点击 `Ctrl` 和唯一删除钮。实看 `landscape-keymap-deleted-pair.png`，`Ctrl` 和红叉消失，原位留空，邻位 `Alt`、边侧 `Esc` 与 `Enter` 仍在；双方 `*-deleted-*.aria.yml:1` 与点击后断言一致。对应原型 `js/keymap.js:14`、`:85`、`:299`、`:349` / `css/keymap.css:588`、`:607`，正式 `ui/keymap/KeymapModels.kt:58`、`:202` 和 `ui/keymap/KeymapLayer.kt:128`、`:145`，按选中键 ID 删除，未清空布局；邻键证到保留，未拿远端输入作证。
- `qa/test-results/parity-states-landscape-keymap-editing/landscape-keymap-edit-pair.png` 到 `landscape-keymap-combo-empty-pair.png` 是**直接**点编辑条的独立成功态：正式 `interactions.jsonl:6–8` 的组合键框 `x=334, y=16, 79×32`，可信 Canvas 点 `(373.5,32)`；参考 `.github/ui-parity/parity-states.spec.mjs:242–246` 真点 `data-p=combo`。实图两侧两格「请添加」、保存禁用，58 px/dp 槽区、32 px/dp 标签区已对齐。对应原型 `js/keymap.js:172`、`:272`、`:291` / `css/keymap.css:808`、`:853`，正式 `ui/keymap/KeymapPicker.kt:88`、`:112`、`:148`、`:598` 与 `ui/keymap/KeymapModels.kt:222`。该成功态不覆盖 D1。
- 源码层另对齐 500 ms 三段 `0/40/80 ms` 键位入场、选中删除钮 `400 ms`、空槽整块 `1600 ms` 呼吸和两处 `620 ms` 标签／分段指示器：原型 `css/keymap.css:502`、`:619`、`:836`、`js/motion.js:6`、`:40`，正式 `ui/keymap/KeymapLayer.kt:92`、`:148`、`ui/keymap/KeymapPicker.kt:170`、`:252`、`:385`、`ui/theme/PrototypeIndicator.kt:44`。本包的静态空槽不验证呼吸或滑条过程；组合键填充／保存、拖位和重开持久化也没有同版连续用户路径。

## 首次引导

- **首次流程。** `qa/test-results/parity-states-phone-first-launch-guide/` 的 4 步为从登录开始 → 官方账号 → 自己的服务器 → Tailscale；`qa/test-results/parity-states-desktop-first-launch-guide/` 的 8 步先讲我的设备、开始协助、线路与登录、右上角，再接同一登录段。双侧逐步 ARIA、正式 4／8 次「下一步／知道了」真实 Canvas 命中、参考 Playwright 逐步点击和两个 `*-guide-completed` 状态相符。实看 `phone-guide-02-pair.png` 和 `desktop-guide-06-pair.png`，确实自动开登录窗并圈住其中的账号项；完成后引导消失、登录窗保留。原型 `注意事项.md:31`、`:43`、`:61`、`js/guide.js:36`、`:52`、`:303`、`:335` 对正式 `ui/guide/GuideRegistry.kt:128`、`:199`、`:489`、`ui/guide/GuideOverlay.kt:177`、`ui/phone/PhoneGuide.kt:28` 和 `ui/desktop/DesktopGuide.kt:61`。
- **重看／跳过（浅色手机，M 引导）。** 重看双方落点 `(195,359)`，原型 `guide-replay`、正式可信 Canvas；跳过分别 `(73,638.19)`、`(72.5,639)`，原型 `coach-skip`、正式可信 Canvas。原型 `reference-enter-frame-02` +166 ms 已切到设备页，`frame-04` +246 ms 有扩张聚光，`frame-06` +323 ms 可见气泡；正式 `app-enter-frame-02` +134 ms 正在切页，`frame-03` +203 ms 已有聚光，`frame-05` +412 ms 可见气泡。两侧稳定都圈住「去登录」，显示「从登录开始」与 `1/4`。`x=[12,24), y=[150,174)` 的重看首尾 Y' 为原型 `251.60→50.15`、正式 `251.60→50.52`；首值在「我的」页，不用这个差值反推遮罩时长。
- **退出活帧。** 原型 `reference-exit-frame-01/02/04` 为 `+58/108/207 ms`，Y' `70.18/84.21/89.77`（`50.15→89.77`）；正式 `app-exit-frame-01/02/05` 为 `+65/108/230 ms`，Y' `61.82/77.54/89.78`（`50.51→89.96`）。两侧图里气泡和遮罩一起淡出，`*-exit-after.png` 无气泡、无聚光，回到未登录设备页，DTO 无连接或 POST。原型 `js/guide.js:335`、`:401` / `css/guide.css:3`、`:15`、`:63` 对正式 `ui/phone/PhoneShell.kt:102`、`ui/guide/GuideOverlay.kt:269`、`:322`、`:338`、`:393`。关闭保留绘制帧但撤掉输入、对话框语义是源码可证；没有退出过程中穿透点击的单独实测。
- **低显著动效实差，UI 可单改。** 上面的原型 `reference-enter-frame-04/05` 是宽圈缩回，蓝色边缘在 `y=420–554` 的宽度一度约 384 px（`+284 ms`）；正式 `app-enter-frame-03/04` 已约 306 px 宽，主要随「我的」至设备页的换页位移收稳。原型 `css/guide.css:21`、`css/motion.css:48` 有 `700 ms`、`scale(2.4)` 聚光入场；正式 `ui/guide/GuideOverlay.kt:344–369` 以锚点矩形、遮罩透明度和小脉冲实现，没有等价的首圈缩放。定态没有失焦，不能把导航的合成延时算成聚光或退场时长。
- **文案口径。** 上述两个官账泡的实图及对应自建泡，仍区分官方无中继和自建的能力，但正式按实际查询／公布能力描述，未照抄原型「永久免费，只负责打洞」及自建必有回落中继；桌面协助步骤也提示账号来源和明确批准，未承诺原型的设备 ID 加验证码流程。见 `js/guide.js:38`、`:54` 对 `ui/guide/GuideRegistry.kt:137`、`:145`、`:207`；属业务文案差异，需随实际能力定稿，不是引导错步。其余已登录页面的场景替换、桌面就地重播、本地已读重启只核到 `js/guide.js:114`、`:128`、`:383` 与 `ui/guide/GuideRegistry.kt:489`、`:529`、`ui/guide/SecretGuideSeenStore.kt:7`、`ui/desktop/DesktopPopovers.kt:241`／`ui/desktop/DesktopModel.kt:519`，本轮没有同级连续实证。

## 扫一扫

- **取景到确认。** 原型 `注意事项.md:18–29`、`js/pages.js:89`、`js/scan.js:30`、`:87` 对正式 `ui/phone/PhoneMinePage.kt:69`、`ui/phone/PhoneScanPage.kt:19`、`:31`、`ui/scan/ScanResultSheet.kt:95`、`:128`：入口均在「我的」页头部右上、不受登录态条件包裹，已登态入口由固定源码确认。本版实看 `qa/test-results/parity-states-phone-scan-server/phone-scan-server-pair.png` 和 `phone-scan-review-fingerprint-pair.png`；服务器名称与主机相同，须点「添加服务器」。正式 `interactions.jsonl:5–7` 的 `(278.5,781)` 可信命中，参考固定 `.github/ui-parity/parity-states.spec.mjs:35–40` 真点 `scan-go`，都进入指纹第 2 步，显示同一 SHA-256 分段及主机，未扫完直接登录。正式「信任并保存」之后按 `ui/phone/business/PhoneServerModals.kt:73`、`:91` 才保存配置、再入独立账号密码步；本包扫码专用路径只实证到指纹页。
- **扫码／重扫真点和相位（M 扫码）。** 扫码原型 `(351.46,57.56)` 命中 `scan`，正式 `(357,47)` 命中 Canvas；重扫原型 `(112.5,781)` 命中 `scan-again`，正式 `(111.5,781)` 命中 Canvas。`reference-rescan-frame-00` +12 ms、`app-rescan-frame-00` +17 ms 均已回到取景且旧结果消失，接着可见扫线移动，后来重新出现服务器结果。两侧四相均有可辨活帧；合成码用例 DTO 无连接或 POST。

| 阶段 | 扫描中末次样本 → 首张可辨识别反馈 t₀ | t₀ 后的实际中间帧与末态 |
| --- | --- | --- |
| 原型扫码 | `reference-scan-frame-35` +1632 ms 仍有扫线；`frame-36` +1685 ms 开始有绿勾和结果板 | `frame-37/38` 为 `+34/+86 ms`，徽标放大、板升起；`frame-49` 为 `+556 ms`，已与末态徽标读数一致。 |
| 正式扫码 | `app-scan-frame-15` +824 ms 仍有扫线；`frame-16` +864 ms 扫线和工具已撤、框暂空 | `frame-17` `+43 ms` 有淡徽标，`frame-18/19` `+80/+134 ms` 已见徽标与上升结果板；`frame-27` `+480 ms` 达末态亮度。 |
| 原型重扫 | `reference-rescan-frame-35` +1594 ms 还在扫；`frame-36` +1653 ms 开始反馈 | `frame-37/38` `+49/+93 ms` 徽标／结果板在长大、升起；`frame-48` `+556 ms` 接近末态。 |
| 正式重扫 | `app-rescan-frame-16` +799 ms 还在扫；`frame-17` +849 ms 扫线和工具已撤、框暂空 | `frame-18/19/20` `+50/+100/+150 ms` 从小徽标、淡板到可读预览；`frame-27` `+470 ms` 达末态亮度。 |

- **同相比较。** 原型 `js/scan.js:67–85` 定时 1600 ms；正式合成识别等待 800 ms（`.github/ui-parity/ParityFixtures.kt:27–35`），不是扫描性能。以扫线／工具撤除的首张可辨帧归一，正式首帧有短暂空框，下一两帧出现徽标和结果板；参考首张捕获的识别态已经起勾。两侧确有扫线位移、徽标放大回弹和底板从下进入，中间相没有被静态末态顶替。末态绿环像素外接框同为 `x=161–228, y=216–283`，中心样本 Y' `169.18 / 169.20`。对应原型 `css/scan.css:86`、`:98`、`:127`、`:173` / `css/motion.css:36`、`:61`，正式 `ui/scan/ScanViewfinder.kt:60`、`:83`、`:102`、`ui/scan/ScanResultSheet.kt:70–88`、`ui/theme/OreachMotion.kt:15–26`：扫线 2200 ms、12%/88% 渐隐区间，徽标 600 ms、板 620 ms／46 dp。空框和中间相是采样观测，不能用帧间距精确判定实现时长；原型保留定格的示意 QR，正式夹具仅提供色块且识别后退出取景内容（`ui/phone/PhoneScanPage.kt:20`），不拿这个差别推断真机镜头表现。
- **D2 · 电脑端登录码尚未接入（能力实差，中；需扫码与授权协同）。** `注意事项.md:20`、`:27`、`js/scan.js:41`、`:73` 的原型支持选「电脑端登录码」演示预览、取消、确认登录或去登录。正式 `ui/scan/ScanScreen.kt:74` 和 `ui/guide/GuideRegistry.kt:425` 只提示服务器码；`ui/phone/PhoneScanPage.kt:22–26` 只构造 `ScanResult.Server`，`:41` 的桌面确认是未提供授权的提示。`ui/scan/ScanResultSheet.kt:115`、`:128` 虽有电脑种类分支，真实入口还到不了。此包扫码图均为服务器码，不能把模型分支或原型提示当正式能力。对齐需电脑出码、手机识别与明确授权接通，不应先用 UI 宣称支持。

## 补证优先级

1. 修正式把手布局后，按 `844×390` 复验双侧收放，记录实际目标框、真点及目标区首尾／中间相；正式展开要在同一序列真点「组合键」看到加键页。参考若仍是 DOM 重建的跳变，记录跳变，不把重复首尾计成连续动效。
2. 另行验真机摄像头、权限、相册／手电筒和真实证书后续；固定 `AndroidQrCamera.kt:22`、`AndroidScanCamera.kt:77`、`AndroidScanToolsProvider.kt:18` 仅证有宿主接入。系统减少动态也需独立验宿主偏好及实际呈现；原型 `css/tokens.css:134` 和正式 `LocalPrototypeMotion` 分支不能替代系统切换实证。本包无实际媒体和远端按键端到端证据。

FAIL
