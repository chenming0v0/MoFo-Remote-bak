# 477 · 首次引导、扫一扫与键位编辑复验

**裁决 FAIL。** 横屏编辑工具条已能实际收起、重开并在同一序列进入组合键，删键保留邻键。手机重看已出现首圈缩放，收圈时仍会压暗「去登录」按钮的上半部。手机和桌面的首次启动首圈缺连续帧。合成扫码与重扫拍到了完整反馈相位，电脑端登录码仍缺正式识别与授权链路。

## 版本与取证

- 固定正式提交 `41ab0a76f890284e7281dba07aa6411c3575a1cb`。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:5–9` 中的 gitlink、正式提交、运行号与 attempt 一致。三份动效清单和本区 21 份定态对照清单的绑定字段一致。唯一原型的 36 项清单散列逐项匹配，抽核的 11 个正式 Kotlin Git blob 也匹配构建散列。[Actions 46866745493 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866745493/attempts/1)
- 原型路径以 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 为根，流程依其 `注意事项.md:18–39`。正式 `ui/` 指 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`，正式路径的内容和行号均从固定提交 `git show` 取得。证据路径相对本稿所在目录，对照图左原型、右正式。
- `qa/test-results/results.json` 记录 125 个符合预期的用例、0 个失败、0 个不稳定。独立静态重算三组 294 张 PNG（含首尾）的视口与目标区亮度，均与清单一致，各段时间严格递增。文中 `+ms` 各以对应可信 `pointerup` 为零点，包含页面切换和浏览器调度。取色用 8 位 RGB 按 `0.2126R + 0.7152G + 0.0722B` 求区域平均。

| 动效证据 | `qa/test-results/` 下的目录 | 视口 |
| --- | --- | --- |
| 工具条 | `parity-motion-landscape-co-449e7-ap-toolbar-with-live-frames` | 844 × 390 |
| 引导 | `parity-motion-phone-replay-a649a-d-live-frames-on-both-sides` | 390 × 844 |
| 扫码 | `parity-motion-phone-scans--14007-tic-code-with-live-feedback` | 390 × 844 |

## 工具条收展与组合键

两侧先在 `(422,67)` 真点收起，再在 `(422,11)` 真点重开。原型 `motion-evidence.json` 的可信事件命中 `BUTTON[data-act=km-fold]`。正式清单记录可信 `CANVAS`，`interactions.jsonl:6–9` 也逐次记录位置和可信 `pointerdown`。展开时把手向上，顶部在 `y=56`，收起时条和工具项消失，把手向下，顶部在 `y=0`。

| 阶段 | 工具条自身的采样框 `x=[395,449), y=[18,42)` | 逐帧结果 |
| --- | --- | --- |
| 原型收起 | 57.86 → 5.52 | `reference-collapse-frame-00`（+14 ms）已是收起末态 |
| 原型重开 | 5.52 → 57.86 | `reference-expand-frame-00/01`（+9/+971 ms）分别为收起态和展开末态 |
| 正式收起 | 63.16 → 29.49 | `app-collapse-frame-00/01`（+9/+69 ms）分别为展开态和收起末态 |
| 正式重开 | 29.49 → 63.16 | `app-expand-frame-00/01`（+1/+43 ms）分别为收起态和展开末态 |

- 原型两态在 `x=[150,700), y=[0,90)` 的工具条区域逐像素复原。正式整幅图中，`app-collapse-after.png` 等于 `app-expand-before.png`，`app-expand-after.png` 等于 `app-collapse-before.png`。两侧目标区域只采到切换两态。原型 `js/keymap.js:252` 与 `js/phone-session.js:428` 重建节点，`css/keymap.css:645,698,714` 声明过渡和把手位置。正式 `ui/keymap/KeymapPanel.kt:167–185,238–252` 保留初入 550 ms 弹簧，收展直接切换可见性和 56／0 dp，把手已到边缘。
- 同一动效用例的 `interactions.jsonl:10–12` 记录正式组合键框 `x=334, y=16, 79×32`，重开后 `(373.5,32)` 可信命中 Canvas。固定 `.github/ui-parity/parity-motion.spec.mjs:180–186,213–227` 依次断言收起时无组合键、重开后可用、两侧真点后各有两个「请添加」、`#boot` 隐藏和 `pageerror` 为空。用例首次执行通过，目录无错误上下文。独立的 `parity-states-landscape-keymap-editing/landscape-keymap-combo-empty-pair.png` 及配套 ARIA 显示两槽、58 px/dp 槽区和禁用「保存」。原型 `js/keymap.js:177–193,256`、`css/keymap.css:808` 对应正式 `ui/keymap/KeymapPanel.kt:143–152,209`、`ui/keymap/KeymapPicker.kt:102–114,148–155`。

## 首次引导与重看

- **首次流程。** `qa/test-results/parity-states-phone-first-launch-guide/` 的未登录 4 步从「从登录开始」到官方账号、自己的服务器、Tailscale。`parity-states-desktop-first-launch-guide/` 的 8 步先讲侧栏和标题栏，再走同一登录段。逐步 ARIA 和正式 `interactions.jsonl:1–8`／`:1–16` 核到每步和最后的可信 Canvas 点击。两组第 1 步和 `*-guide-completed` 显示聚光落在对应控件，完成后引导退出、登录弹窗保留。打开登录场景的第 2／6 步也有对照图和 ARIA。原型 `js/guide.js:35–56,114–125,303–348` 对应正式 `ui/guide/GuideRegistry.kt:128–155,199–221,489–499`、`ui/guide/GuideOverlay.kt:170–190,197–209`。
- **重看首圈实帧。** 浅色未登录手机由「我的」页在 `(195,359)` 触发重看，原型可信命中 `guide-replay`，正式可信命中 Canvas。原型 `reference-enter-frame-03/05`（+192/+288 ms）可见聚光从横贯视口缩到约 360 px，随后围住「去登录」。正式 `app-enter-frame-03`（+303 ms）的上边蓝线横截范围约 `x=6…383`，定态 `app-enter-after.png` 约 `x=54…335`，也有实拍收圈。`css/guide.css:21–29`、`css/motion.css:48–50` 对应 `ui/guide/GuideOverlay.kt:355–378`、`ui/theme/OreachMotion.kt:15` 的 700 ms、2.4 倍缩到 1 倍。遮罩区域 `x=[12,24), y=[150,174)` 的亮度在原型 +239/+336 ms 为 133.33/53.95，正式 +213/+367 ms 为 141.63/50.84，定态为 50.15/50.51。两组点击前都在「我的」页，该亮度序列同时含换页。
- **UI 实差 · 首圈短暂错位（中，UI 可单改）。** 正式 `app-enter-frame-04`（+367 ms）中，`x=145` 处「去登录」按钮占 `y=466…511`，圈的上沿约 `y=487…489`，下沿约 `y=541…542`。按钮上部 20 px 的像素约为 RGB `(121,124,132)`，下半部分为白色。`frame-05`（+441 ms）的按钮上缘仍被压暗，定态才全亮。原型 `reference-enter-frame-05/07`（+288/+386 ms）的上下边缘围绕 `y≈487` 收拢，`frame-10`（+511 ms）出现完整亮按钮。原型 `js/guide.js:180–192,250–271` 按布局位置取锚。正式 `ui/phone/PhoneShell.kt:167–182` 切页期间移动内容，`ui/guide/GuideTargets.kt:37–46` 取根坐标，`ui/guide/GuideOverlay.kt:342–378` 又对锚矩形位置插值并独立缩放。实帧里圈还在向上追到按钮，用户会先看到半暗的目标。
- **跳过实帧。** 原型 `(73,638.19)` 真点 `coach-skip`，正式 `(72.5,639)` 可信 Canvas，正式落点可追到引导目录的 `interactions.jsonl:6–7`。同一遮罩样本上，`reference-exit-frame-01/02/05`（+54/+94/+226 ms）亮度为 60.94/81.65/89.78，`app-exit-frame-02/03/06`（+109/+154/+292 ms）为 61.83/82.18/89.89。两侧实图中气泡、圈与遮罩渐隐，`*-exit-after.png` 回到无遮挡的未登录设备页，DTO 无连接或 POST。原型 `js/guide.js:335–348,400`、`css/guide.css:15–18` 对应正式 `ui/guide/GuideOverlay.kt:177–186,322–339,522,578–583`。
- **关键缺证。** 手机和桌面的 `*-guide-01-comparison.json` 都使用 `motion=still`，原型步骤由 `MF.guide.reset()` 起播，成对抓图关了动画。双侧首圈过程的实帧目前来自手机真点重看。首次自动启动有原型 `js/guide.js:352–367` 和正式 `ui/guide/GuideOverlay.kt:261–275` 的路由与定态证据，两端从首次加载到首圈定态的连续图仍缺。桌面菜单重看也缺连续帧，入口见 `js/desktop-shell.js:160`、`js/guide.js:401–405` 和 `ui/desktop/DesktopPopovers.kt:241`、`ui/desktop/DesktopModel.kt:519`。取证方式见 `.github/ui-parity/parity-states.spec.mjs:44–75`、`.github/ui-parity/parity-evidence.mjs:20–30`。

## 扫码与重扫

扫码双侧可信命中原型 `scan` `(351.16,59.60)` 和正式 Canvas `(357,47)`，重扫双侧可信命中 `scan-again` `(112.5,781)` 和正式 Canvas `(111.5,781)`。正式 `interactions.jsonl:3–6` 有坐标及命中。重扫后原型 `reference-rescan-frame-01`（+54 ms）、正式 `app-rescan-frame-01`（+50 ms）已经收掉旧结果，取景工具恢复，随后扫线重新下移。两段末态都显示服务器预览。

| 阶段 | 扫线的实际中间帧 | 识别反馈的实际中间帧 |
| --- | --- | --- |
| 原型扫 | `reference-scan-frame-12/22/33`（+588/+1048/+1585 ms），线峰在 `y=159/231/335` | `frame-35/36/38`（+1674/+1714/+1817 ms），绿勾变大且板顶约从 `y=645` 升到 `607` |
| 正式扫 | `app-scan-frame-04/09/13`（+411/+616/+836 ms），线峰在 `y=146/160/179` | `frame-14`（+891 ms）扫线撤掉，`frame-16/17`（+976/+1016 ms）绿环外径 50→70 px、板顶约 `y=637→625` |
| 原型重扫 | `reference-rescan-frame-04/12/35`（+203/+602/+1595 ms），线峰在 `y=144/160/336` | `frame-37/38/40`（+1666/+1720/+1813 ms），勾再次弹出，板顶约 `y=645→627→607` |
| 正式重扫 | `app-rescan-frame-04/10/18`（+179/+449/+827 ms），线峰在 `y=143/150/181` | `frame-20/21/23`（+922/+958/+1041 ms），绿环再次长大，板顶约 `y=643→631→608` |

- 双侧扫线下移、绿勾放大回弹、底板由下升起均有不同的实帧，末态绿环同为约 68 px。原型 `css/scan.css:86–102,118–129,173–185`、`css/motion.css:36–38,61–63` 对应正式 `ui/scan/ScanViewfinder.kt:60–96,102–116`、`ui/scan/ScanResultSheet.kt:70–90` 的 2200 ms 扫线、600 ms 徽标和 620 ms／46 dp 底板。原型定时 1600 ms，正式夹具定时 800 ms，因此同批图中扫线走过的距离不同。两组时间来自合成输入，正式初次进入在 +215 ms 仍显示「我的」，+257 ms 已见取景，点击到显示还包含页面入场。对应 `js/scan.js:67–85`、`.github/ui-parity/ParityFixtures.kt:27–35` 和 `ui/scan/ScanScreen.kt:48–62`。
- **确认链路已证到指纹。** `qa/test-results/parity-states-phone-scan-server/phone-scan-server-pair.png` 两侧同时显示相同演示服务器名、主机及「重新扫描／添加服务器」。正式 `interactions.jsonl:6–7` 的 `(278.5,781)` 真点「添加服务器」，原型真点 `scan-go`，双方在 `phone-scan-review-fingerprint-pair.png` 与对应 ARIA 提供相同主机和 16 组指纹。两组扫码证据 DTO 都无连接或 POST。扫码入口与确认见原型 `js/pages.js:89`、`js/scan.js:36–39,87–91`，正式 `ui/phone/PhoneMinePage.kt:69–72`、`ui/phone/PhoneScanPage.kt:31–41`、`ui/scan/ScanResultSheet.kt:123–143`。

## 删除选中键

`qa/test-results/parity-states-landscape-ke-b32a5-eletes-only-the-pressed-key/` 的 `interactions.jsonl:6–9` 记录正式先真点 `Ctrl` `(363.5,343.5)`，再真点右上角具名「删除」按钮 `(379,327)`，均可信命中 Canvas。原型在同一用例中鼠标点按 `Ctrl` 和唯一删除钮，见 `.github/ui-parity/parity-states.spec.mjs:249–278`。`landscape-keymap-selected-pair.png` 两侧都有一个红叉，`landscape-keymap-deleted-pair.png` 两侧 `Ctrl` 和红叉都消失，`Alt`、`Esc`、`Enter` 仍在。对应 ARIA 中的删除按钮角色也消失，`Esc` 与 `Enter` 的字形区域在各自前后图中逐像素一致。原型 `js/keymap.js:87–102,299–303,368–377`、`css/keymap.css:588–619` 对应正式 `ui/keymap/KeymapLayer.kt:128–159` 和 `ui/keymap/KeymapModels.kt:202–205` 的按 ID 删除。

## 原生与业务能力

- **电脑端登录码（能力及可见文案实差，中，扫码与授权协同）。** 原型取景提示「服务器登录码、电脑上的登录码都能扫」，有电脑名和将使用的账号预览，再让用户确认。正式 `phone-scan-finder-pair.png` 的右侧写「将服务器登录码放入框内」，「我的」引导也只讲服务器码。当前摄像头和相册回调只调用 `parseScanServerCode`，失败显示服务器凭证提示。电脑结果 UI 虽有分支，此入口无法产生该结果，确认回调也只显示尚无授权。对应原型 `注意事项.md:18–29`、`js/scan.js:41–44,58,67–75`，正式 `ui/scan/ScanScreen.kt:74`、`ui/guide/GuideRegistry.kt:425–429`、`ui/phone/PhoneScanPage.kt:19–28,41`、`ui/scan/ScanResultSheet.kt:115–120,128–143`。取景提示的差异与实际可识别范围一致，完整对齐需要电脑出码、手机识别及授权接入。
- **取景画面与设备证据。** 原型识别前展示示意 QR，识别后将它留在绿勾下方。正式夹具只输出一块底色，识别后共享页卸载取景内容，预览图上绿勾后方只剩背景。原型 `js/scan.js:17–27,48–57`、`css/scan.css:118–129` 对应 `.github/ui-parity/ParityFixtures.kt:27–35`、`ui/phone/PhoneScanPage.kt:19–29`。`androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:97,113`、`AndroidQrCamera.kt:51–77` 有原生摄像头与销毁分支。真机取景、权限、相册、手电筒与系统减少动态的呈现缺同版用户路径证据。横屏键位图走 `sessionOnly` 预览夹具，组合键实际存储和远端输入另需平台或业务取证。
- **引导和指纹页的业务文案。** 首次引导的官方账号改讲账号与连接请求及无中继，自建服务器按实际能力描述，桌面「开始协助」改讲账号来源和对方批准。差异可在手机 `guide-02/03`、桌面 `guide-02/06/07` 的 ARIA 查到，分别对应 `js/guide.js:38–39,54` 与 `ui/guide/GuideRegistry.kt:137–149,207–212`。扫码进指纹页后，原型显示「信任并继续」，正式显示「信任并保存」。原型 `js/modal-auth.js:82,219–224` 在此先进入密码步，正式 `ui/phone/business/PhoneServerModals.kt:73,91–104` 在确认后先提交配置，再进入账号密码步。该扫码序列实证止于指纹页，后续持久化及真实登录由对应业务路径验收。

FAIL
