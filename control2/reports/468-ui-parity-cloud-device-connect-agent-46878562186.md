# 468 手机及桌面设备与连接独立复验

双端 Auth Key 输入后提交、候选三态、到期禁拨、重查后明确确认、待批取消和慢查询取消均有同版实证。分区仍未通过。默认线路弹窗缺少已知自建服务器的不可用行，离线且拒收设备的提示与原型有实差，手机详情的根界面仍可绕过目录更新保护。长名单滚动、多候选手选及若干设备状态欠交互证据。

## 版本与取证

- 固定正式提交 `daa4971fc3a1ee72a09606286aa45a89dbe6a6d6`，根提交 `b1fba8347b454c058064bb23179722decf9d3180`。[Actions 46878562186 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46878562186/attempts/1)
- `P/` 为 `C:/Users/HEI/Desktop/MoFo-Remote(3)`。`R/` 为固定提交内的仓库根，`F/` 与 `D/` 分别是其 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/` 与 `domain/`。正式文件从 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 以 `git show daa4971fc3a1ee72a09606286aa45a89dbe6a6d6:<文件>` 读取。`Q/` 为本图包的 `qa/test-results/`。原型的设备入口、默认线路和官方线路业务说明见 `P/注意事项.md:68`、`P/注意事项.md:151`、`P/注意事项.md:200`。
- `build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4`、`:652`、`:847` 与本区 22 份 `*-comparison.json`、对应正式元数据及 12 份独立截图元数据相符。逐文件复算 184 项固定共享源码及 36 项原型清单散列，全部匹配。16 个相关浏览器用例均通过。全包 130 个浏览器用例通过，见 `Q/results.json:6361`。
- 实看 22 组左右对照（原型在左），核两侧 PNG、差异图、拼图和 ARIA 文件，另实看 12 张正式独立状态图及各自 ARIA。单侧尺寸为手机 390×844、桌面 1440×900。`phone-Dark-success-devices` 与 `desktop-Dark-success-devices` 两组主矩阵只确认在线／离线入口。状态、DTO 和指针来自云端 Compose/Wasm 演示运行。

## Auth Key 与三态候选

8 个 `Q/parity-connect-*` 用例均先真点密钥字段。各 `interactions.jsonl:10` 的手机 `(195,701)` 或桌面 `(720,550)` 与第 11 行可信 Canvas 指针一致。第 12 至 46 行之间各有 18 个单字符、`trusted=true` 的 `beforeinput`，目标为 `.compose-backing-field`。用例逐键输入后校验等长掩码，随后才点「登录」。轨迹第 50、51 行给出登录按钮和可信命中，每案有一笔 `tailscale.login_auth_key → logged_in=true`，密钥在 DTO 中已脱敏，之后两槽均为 `tailscale_logged_in=true`。八份附带动作日志与各自 `interactions.jsonl` 一致。表单对照见 `P/js/modal-auth.js:50`、`:205`，正式见 `F/phone/business/PhoneAuthModals.kt:198`、`:213`、`F/desktop/business/DesktopAuthDialogs.kt:181`、`:189`、`F/integration/UiActions.kt:57`，用例见 `R/.github/ui-parity/parity-connect.spec.mjs:13`。另案 `*-tailscale-auth-key` 取的是空表单，录入证据来自上述同流程断言和轨迹。`R/.github/ui-parity/parity-scenes.spec.mjs:102`

三态图、ARIA 和轨迹位于 `Q/parity-connect-phone-refus-64a20-nd-cancels-pending-approval/` 与 `Q/parity-connect-desktop-ref-1642c-nd-cancels-pending-approval/`。下文 DTO 项号从 1 起。

| 状态 | 手机 | 桌面 |
| --- | --- | --- |
| 到期前 | `phone-candidate-valid.png` 有蓝底、勾选、待测速和蓝色「连接」。同名 ARIA 第 14、16 行读出「可连接 · 30 秒内有效」和可用按钮。元数据序号 105 两槽可拨候选为 1，`effective_route_id` 对应 DTO 第 33 项 `5fc9a6b6…`。 | `desktop-candidate-valid.png` 同样显示选中和可用按钮。ARIA 第 33、35 行有有效说明与可用按钮。序号 116 两槽可拨候选为 1，对应 DTO 第 37 项 `fdec035a…`。 |
| 到期 | `phone-candidate-expired.png` 中候选变弱色、失勾、连接置灰，显示「已过期」与「重新查询」。ARIA 第 14 至 18 行中，候选与窗内「连接」均为 `[disabled]`，候选只读传输说明和到期标签，整页旧有效说明为零。第 60、61 行真点 `(277.5,781)`，可信指针比候选到期晚 4.617 秒。序号 228 两槽可拨候选为 0。 | `desktop-candidate-expired.png` 的候选名称、图标与连接均变弱，选中勾消失。ARIA 第 33 至 37 行只留传输说明和到期标签，候选与窗内「连接」均为 `[disabled]`，整页旧有效说明为零。第 60、61 行真点 `(826,578)`，可信指针晚于到期 3.407 秒。序号 239 两槽可拨候选为 0。 |
| 重查及确认 | 第 63、64 行真点「重新查询」`(195.5,725)`，DTO 第 80 项返回新 ID `a31a020d…`。`phone-candidate-renewed.png` 恢复蓝底、勾和可用按钮，ARIA 第 14、16 行恢复有效说明，整页无「已过期」。序号 249 两槽绑定新 ID，可拨数回到 1。第 66、67 行才真点「连接」`(277.5,781)`。 | 第 63、64 行真点「重新查询」`(558,513)`，DTO 第 84 项返回新 ID `9d0f8d5b…`。`desktop-candidate-renewed.png` 与 ARIA 第 33、35 行恢复有效态，整页无「已过期」。序号 258 两槽绑定新 ID、可拨数回到 1。第 66、67 行才真点「连接」`(826,551)`。 |

表中动作均为几何命中后出现的同坐标可信 `pointerdown`。到期尝试及重查后确认前，各案的 `connect` 计数均为 0。全案各仅一笔 `connect`，手机 DTO 第 88 项、桌面第 89 项均使用本案的新 ID、`target_device_id=demo-tailnet-peer`、`user_confirmed=true`。手机 ARIA 第 5 行是遮罩后的设备预览入口，弹窗的禁用判定对应第 18 行。候选行的禁用有截图、语义及源码证据，本案真点的是禁用的确认按钮。重查后为单候选默认勾选。

原型由 `.sel`、`.dis`、`noop` 和底部 `disabled` 表示选择及不可用，列表数据没有期限字段。固定实现按同一个候选 ID 保持组合身份，使用 `enabled` 切换点击能力。双端共享 `expiresAt <= nowMillis` 的投影，到期副标题仅保留传输说明。按键及运行时分别再校验目标、来源、用途、期限和用户确认。对照 `P/js/page-device.js:89`、`:100`、`:121`、`P/css/route.css:352`、`:365`，`F/phone/business/PhoneRouteModals.kt:103`、`:134`、`F/phone/business/PhoneModalParts.kt:133`、`F/desktop/DesktopConnectModals.kt:93`、`:120`、`:140`、`:153`、`F/desktop/DesktopComponents.kt:159`、`F/integration/UiProjection.kt:34`、`F/integration/UiModelProjection.kt:43`、`D/ConnectionState.kt:60`、`F/integration/UiActions.kt:120`。取证断言见 `R/.github/ui-parity/parity-connect.spec.mjs:115`。

## 取消时序与失败重选

| 场景 | 同版结论与时序 | 双侧依据 |
| --- | --- | --- |
| 已发起连接，待伙伴批准时取消 | 两个三态目录 `interactions.jsonl:69`、`:70` 真点进度窗「取消」，手机 `(195,781)`，桌面 `(720,574)`。手机 DTO 第 88、89、94 项串起同一会话 `c3ec8619…` 的 `connect → tailnet_media.get: pending → tailnet_media.cancel: cancelled`，桌面第 89、91、95 项同证 `1b494bd5…`。`*-cancelled-pending-approval.png`、ARIA 回到设备详情。桌面图有停止反馈。全程无媒体启动。 | 原型关窗后定时推进停止。手机正式等待回到空闲并释放资源，桌面先关闭进度窗，同时发送停止。`P/js/modal-misc.js:43`、`:57`、`F/phone/PhoneModel.kt:349`、`:389`、`F/desktop/DesktopModel.kt:520`、`:535`、`F/integration/UiActions.kt:141`、`D/ConnectionStore.kt:385`，用例 `R/.github/ui-parity/parity-connect.spec.mjs:144`。 |
| 尚在查线，取消后收到迟到回包 | `Q/parity-connect-phone-ignor-48c46-after-cancelling-the-picker/` 与 `Q/parity-connect-desktop-ign-5e262-after-cancelling-the-picker/` 的 `*-slow-route-before-cancel` 显示「正在查询可用线路…」与禁用按钮，ARIA 分别第 13 至 15 行和第 32 至 34 行。`interactions.jsonl:61`、`:62` 真点取消，手机 `(112.5,781)`，桌面 `(614,525)`。用例先确认窗消失且 DTO 尚无对应回包，之后收到可用候选，分别为 DTO 第 45、48 项。两槽从 `route_target=demo-tailnet-peer`、`routes_busy=true` 变成 `route_target=null`、`routes_busy=false`、`dialable_line_count=0`。状态历史从序号 107 至 139、127 至 150 持续为空，末图仍在详情页，两案 `connect=0`。 | 夹具给目标查线回包延迟 15 秒，应用按目标撤销查询并用代次丢弃回包。`P/js/page-device.js:121`、`P/js/modal-route.js:133`、`F/phone/PhoneModel.kt:393`、`F/desktop/DesktopModel.kt:535`、`F/integration/UiActions.kt:63`、`D/ConnectionStore.kt:143`、`:150`、`R/.github/ui-parity/install-fixtures.py:52`、`R/.github/ui-parity/parity-connect.spec.mjs:158`。 |
| 会话授权逾期，显式换线 | `Q/parity-connect-phone-Tailn-e90a4--failure-and-explicit-retry/` 与 `Q/parity-connect-desktop-Tai-8d8fd--failure-and-explicit-retry/` 的 `*-tailnet-{picker,awaiting,expired,reselect}-pair.png` 共 8 组。进度图有四步、首步绿勾与正在等待的第二步，失败图保留绿勾、第二步转红。正式失败文案为「会话授权已过期，请刷新线路并重新申请」，两槽错误码为 `authorization_expired`。手机 DTO 第 40、56、64、70 项和桌面第 46、61、69、77 项依次为首次确认、同一会话的逾期回执、目标重查、新 ID 重试。`interactions.jsonl:64`、`:65` 真点「切换线路」，回选线阶段 `connect` 仍为 1，第 67、68 行再次真点才为 2。两次都明确确认且无媒体启动。 | 原型失败图由夹具将 Tailnet 步骤置失败，模板固定显示官方打洞说明。正式以业务回执区分会话逾期，在当前来源是官方时才补不中转说明。正式先处理旧连接再发现候选。`P/js/modal-misc.js:13`、`:29`、`:43`、`:130`、`P/css/pages.css:578`、`F/phone/business/PhoneRouteModals.kt:205`、`:224`、`F/desktop/DesktopConnectModals.kt:182`、`:226`、`F/phone/PhoneModel.kt:511`、`F/desktop/DesktopModel.kt:571`、`F/integration/UiModelProjection.kt:117`、`F/integration/UiActions.kt:142`、`D/EngineJson.kt:63`。取证见 `R/.github/ui-parity/parity-connect.spec.mjs:58`。 |

候选逾期发生于 `connect` 前，授权逾期发生于 `connect` 后。原型用寻址、隧道、握手演示进度，正式使用查询、伙伴批准、媒体授权和首帧阶段。待批、失败、取消的界面形态有证，真实打洞或握手推进仍需对应引擎事件。

## 手机目录移除回退

`R/app/src/commonTest/kotlin/io/github/chenming0v0/oreach/ui/phonebusiness/PhoneBusinessContractTest.kt:62` 的用例在同包 `build/test-results/wasmJsBrowserTest/TEST-wasmJsBrowserTest.io.github.chenming0v0.oreach.ui.phonebusiness.PhoneBusinessContractTest.xml:6` 通过，套件 16 项无失败。它经 `openDevice` 打开自建来源的一条目录设备，再直接对 `PhoneUiState` 投递 `loaded=true, busy=true` 的空目录，断言仍保留 `detailId`。接着投递 `busy=false` 的同一空目录，断言详情 ID 清除、标签仍是 `Devices`、本地设备库仍可解析该键。夹具设备的 `lastConnectedAt` 与收藏状态使用默认值，覆盖范围是设备库回退。`F/phone/PhoneModel.kt:339`、`:375`、`F/integration/UiModelProjection.kt:91`、`D/DeviceLibrary.kt:20`

**界面接线有残差。** `PhoneApp` 在 `F/phone/PhoneShell.kt:95` 应用快照并在第 101 行挂载根界面。`PhoneShell` 第 140 行仍独立监听 `detailId` 和目录列表，第 142 行在条目缺失时直接关详情，无 `loaded`／`busy` 条件。第 185 至 198 行随详情键选择页面及是否露出底栏。若更新中投递了与单测相同的缺项快照，根界面会提前清详情，即使模型保留该键。正式账号刷新逐服务器发布目录，各轮全部结束才清 `busy`，因此更新中的缺项有正常入口。`D/AccountStore.kt:257`、`:440`、`:583`、`F/integration/UiRuntime.kt:78`。原型从可见目录清理详情并恢复列表与底栏，见 `P/js/app.js:64`、`:75`、`:83`。本包有模型测试，无挂载后的目录移除、恢复或底栏回退图与轨迹。`*-slow-route-late-result` 的设备仍在目录，覆盖的是关弹窗后留在详情。此项为 B08，属界面状态接线，提前退出时一眼可见。

## 设备详情、默认线路及可见实差

| 场景和图组 | 同版核验 | 原型与正式入口 |
| --- | --- | --- |
| 双端 `*-device-official-workstation`、`*-device-official-phone`、`*-device-info` | 在线工作站分别给出电源键和「进入桌面」。离线预览变暗并降饱和度，手机「设备详情」图标在文字上。在线工作站信息窗的完整设备 ID、`Windows · 在线`、绑定账号数量、官方标签、账号名与「重命名／完成」均可见。工作站目录动作日志中手机第 7、10 行和桌面第 7、10、13 行覆盖实际开启和完成。 | `P/js/page-device.js:44`、`:77`、`:128`、`P/js/desktop-pages.js:24`、`P/css/device.css:83`、`:206`、`P/css/desktop.css:330`，`F/phone/PhoneDevicePage.kt:49`、`:134`、`F/theme/PrototypeImages.kt:62`、`F/desktop/DesktopDevicePage.kt:113`、`F/phone/business/PhoneRouteModals.kt:146`、`F/desktop/business/DesktopDeviceDialogs.kt:55`。用例 `R/.github/ui-parity/parity-scenes.spec.mjs:189`。 |
| 双端 `*-device-route-unavailable` | 手机第 13、14 行 `(195,178)`、桌面第 16、17 行 `(838,393.5)` 真点工作站预览进入选线，各两笔目标 `routes` 且无 `connect`。右图保留弱色「官方演示服务」，副标题说明当前引擎未实现，候选与连接均禁用，手机 ARIA 第 14、18 行、桌面第 36、40 行。左图是「未登录／去登录」兜底，未形成双方同原因的禁用行对照。 | `P/js/page-device.js:89`、`:106`、`P/css/route.css:365`，`F/phone/business/PhoneBusinessContract.kt:11`、`F/phone/business/PhoneRouteModals.kt:116`、`F/desktop/DesktopConnectModals.kt:67`、`:102`、`D/RouteDiscovery.kt:42`、`:63`。用例 `R/.github/ui-parity/parity-scenes.spec.mjs:202`。 |
| 双端 `*-default-route`、`*-default-route-measured` | 选择目标前窗口有选中的「自动选择」、三类来源、「重新测速／完成」。手机测量动作第 15、16 行 `(112.5,781)`、桌面第 12、13 行 `(614,660)`。两案 DTO 第 55、56 项各有两个不同服务器的 `GET /v0/capabilities` 回包，无 `connect` 或设备 `probe`。实图和 ARIA 显示「演示家庭服务器／官方服务器」及手机 352.2／352.4 ms、桌面 572.8／703.3 ms。名称完整。口径是有 350 ms 注入延时的服务器 HTTPS 请求。 | `P/js/modal-route.js:34`、`:64`、`P/注意事项.md:151`，`F/phone/business/PhoneRouteModals.kt:20`、`:57`、`F/desktop/business/DesktopRouteDialogs.kt:50`、`:85`、`D/AccountStore.kt:270`，用例 `R/.github/ui-parity/parity-scenes.spec.mjs:35`、`:47`，夹具 `R/.github/ui-parity/install-fixtures.py:43`。 |
| 双端 `*-default-route-nonempty` | 浏览工作站后回到服务器页，正式大卡两端都显示完整「演示 Tailnet 工作站」「Tailscale」「待测速」。手机第 55、56 行真点设备，第 58、59 行真点返回，桌面第 55、56 行真点设备再回服务器页。两案 DTO 第 30 项有目标的新候选，两槽可拨候选各为 1，未发出 `connect`。左图的 `null ms` 和「实时」来自适配器给原型注入的空延迟及样例趋势，正式主卡显示诚实占位。 | `P/js/page-servers.js:33`、`:45`、`F/phone/PhoneServersPage.kt:42`、`:138`、`F/desktop/DesktopServersPage.kt:89`、`:110`、`R/.github/ui-parity/parity-connect.spec.mjs:33`。 |

| 位置 | 原型表现及源码 | 正式表现及源码 | 同版图／复现 | 类型 | 显著度 | 处理边界 |
| --- | --- | --- | --- | --- | --- | --- |
| 双端离线且拒收的设备详情 | 「该设备没有允许屏幕共享」，桌面先显示该提示再判断离线。`P/js/page-device.js:77`、`P/js/desktop-pages.js:30` | 手机写「该设备当前不接收远程协助」及待上线提示，桌面画面仅写「设备离线」。目录只提供 `acceptingSessions`，正式将它投影为拒收状态。`F/phone/PhoneDevicePage.kt:136`、`F/desktop/DesktopDevicePage.kt:145`、`F/integration/UiProjection.kt:21`、`F/integration/UiModelProjection.kt:34` | 双端 `*-device-official-phone-pair.png` | 文案／状态 | 一眼 | 现有离线与拒收字段的呈现可单改。屏幕共享权限需由平台与目录单独提供。 |
| 双端默认线路窗的自建分组 | 有已知服务器名的弱色行。`P/js/modal-route.js:13`、`:54`、`P/css/route.css:365` | 「我的服务器」下只有「1 台」。重新测速后，名称出现在独立 HTTPS 区，候选分组仍空。`F/phone/business/PhoneRouteModals.kt:28`、`:48`、`F/desktop/business/DesktopRouteDialogs.kt:52`、`:70` | 双端 `*-default-route-pair.png`、`*-default-route-measured-pair.png` | 状态行缺失 | 一眼 | 已知服务器的不可用行可单改。全局默认线路需共享路由策略支持。 |
| 桌面默认线路的侧栏读数 | 正常样例以延迟数值绘制，取证适配器的空基值会显示 `null ms`。`P/js/desktop-shell.js:84`、`P/js/core.js:85`、`R/.github/ui-parity/parity-connect.spec.mjs:38` | 弹窗候选和大卡已写「待测速」，侧栏将同一可用候选的空延迟插值为 `null ms`。`F/desktop/DesktopShell.kt:302`、`F/desktop/DesktopComponents.kt:341`、`:356` | `desktop-default-route-nonempty-pair.png` 及该目录 `interactions.jsonl:57` | 读数占位 | 细看 | 同一共享线路的桌面呈现可单改。 |

## 覆盖边界

- **已有分支，缺对应场景。** 双端观看和主连接已走同一离线／拒收守卫，取证只打开了离线详情。B07 缺在线拒收后分别真点两个入口，以及离线点按反馈。B11 有手机按压缩放接线，缺按下时画面。B14 有 Tailnet IP 投影，缺节点地址信息窗。也缺同版手机后台回到远控、他端正在控制、最后在线及已授权的设备实图。`P/js/page-device.js:47`、`:139`、`:156`、`P/css/device.css:105`、`F/phone/PhoneDevicePage.kt:93`、`:168`、`:183`、`F/desktop/DesktopDevicePage.kt:94`、`:160`、`F/integration/UiModelProjection.kt:94`
- **选线未覆盖的组合。** 两端分别有一条真可用候选、一个固定不可用候选和一条自然到期候选。多条同时可用时，手点非默认候选与改选、同口径「最快」、超时行和需要滚动的长名单均无本区状态图及实点。现有视口内底部按钮均可达。原型及正式默认窗、选线窗将正文设为滚动区，按钮独立于正文。当前正式只在至少两个候选都有同口径测值时标最快，未知延迟保持待测速。`P/js/page-device.js:89`、`P/js/core.js:85`、`P/css/shell.css:289`、`F/integration/UiProjection.kt:34`、`:59`、`F/phone/PhoneComponents.kt:580`、`F/desktop/DesktopModals.kt:98`
- **连接状态缺证。** 同版有 Tailnet 待批、主动取消和授权过期重选。官方打洞失败及其「关闭」真点、自建改走中继、进入媒体授权和首帧前取消各无同版流程案。官方出处提示、按模式显示末步、绿勾保留和失败色已在固定源码接线，其中后两项可由本轮的 Tailnet 对照图核验。`P/js/modal-misc.js:29`、`:57`、`F/phone/business/PhoneRouteModals.kt:205`、`:224`、`F/desktop/DesktopConnectModals.kt:182`、`:226`
- **业务及平台。** 原型以静态多来源线路和定时事件演示。正式目录按来源投影，同设备跨账号合并、第三方控制者、端点系统类型、最近在线、共享许可和真实缩略图需对应事实来源。文件传输、终端有入口及能力提示，完整工作流需引擎接线。全局偏好与短期目标授权需分离，设备 RTT 排序需要同口径实测，服务器 HTTPS 样本只支撑该项读数。真实伙伴批准、官方直连、自建或 DERP 中继、真实媒体及原生资源释放需另在业务环境验收。`P/注意事项.md:130`、`:136`、`:151`、`P/js/page-device.js:19`、`F/integration/UiProjection.kt:21`、`:44`、`F/phone/PhoneDevicePage.kt:93`、`F/desktop/DesktopDevicePage.kt:94`、`D/Routes.kt:20`、`D/RouteDiscovery.kt:29`、`D/ConnectionStore.kt:377`

FAIL
