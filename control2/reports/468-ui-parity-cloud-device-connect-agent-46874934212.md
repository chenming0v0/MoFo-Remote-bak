# 468 · 双端设备详情与连接独立复验

固定正式提交 `e5f490122b56011a79d12943fbe6a6659926ddca`，取证为 [Actions 46874934212 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46874934212/attempts/1)。本区的 8 个设备和默认线路用例通过，6 个 Tailnet 用例均卡在 Auth Key 输入辅助工具。双端候选三态和待批取消缺少同版证据，桌面到期后旧读屏文案能否清除仍待验证。

`P/` 为唯一原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)`，规则见 `P/注意事项.md:68`、`:132`、`:151`、`:200`。`F/` 和 `D/` 是固定提交内 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/` 下的 `ui/` 和 `domain/`，正式源码只从 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 用 `git show <固定提交>:<路径>` 读取。`Q/` 为图包内 `qa/test-results/`，对照图左原型、右正式。

`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 的正式 SHA、根提交、运行号及 attempt 与 12 组 `*-comparison.json` 相符。静态复算原型清单 36 项、正式共享源码 184 项 SHA-256，全数匹配。12 组对照均实看，每组有两侧 PNG、差异图、拼图及两侧 ARIA，单侧尺寸为手机 390×844、桌面 1440×900。6 个 Tailnet 失败目录共 0 组场景图，均有失败 ARIA、动作、DTO 和状态快照。证据使用正式 Compose/Wasm 界面及演示引擎。

## 同版实证

| 场景与证据 | 判定 | 双侧源码 |
| --- | --- | --- |
| 双端 `*-device-official-workstation-pair.png`、`*-device-official-phone-pair.png`、`*-device-info-pair.png` | 在线工作站有手机电源键与桌面「进入桌面」。离线手机的预览去饱和、变暗，手机底部「设备详情」为图标在上，桌面仍使用整块预览。真点打开并关闭工作站信息窗，两端均显示 `Windows · 在线`、完整设备 ID、绑定账号 1、官方标签与账号、「重命名／完成」。信息窗 ARIA 见手机第 13 行、桌面第 35 行。离线提示实差见下。 | `P/js/page-device.js:44`、`:128`，`P/js/desktop-pages.js:24`，`P/css/device.css:83`、`:206`，`P/css/desktop.css:330`。`F/phone/PhoneDevicePage.kt:49`、`:134`，`F/desktop/DesktopDevicePage.kt:113`，`F/theme/PrototypeImages.kt:62`，`F/phone/business/PhoneRouteModals.kt:146`，`F/desktop/business/DesktopDeviceDialogs.kt:55`。用例 `.github/ui-parity/parity-scenes.spec.mjs:190`。 |
| 双端 `*-device-route-unavailable-pair.png`，同目录 `interactions.jsonl`、`demo-dto.json` | 手机 `interactions.jsonl:13` 命中电源键 `(195,178)`，桌面第 16 行命中「进入桌面」`(838,393.5)`，下一行均为可信 Canvas 指针。两端各有两次目标 `routes`，无 `connect`。右侧的「官方演示服务」为弱色，显示「点对点直连 · 当前引擎尚未实现这项能力。」「不可用」，保留「重新查询」及「取消」。手机 ARIA 第 14、18 行、桌面第 36、40 行分别把候选行和弹窗「连接」标为 `[disabled]`。此用例覆盖固定不可用行、入口与禁用呈现。左侧走「未登录／去登录」兜底，同状态的原型候选行缺图。 | `P/js/page-device.js:89`、`:106`，`P/css/route.css:365`。`F/phone/business/PhoneRouteModals.kt:82`、`:116`，`F/desktop/DesktopConnectModals.kt:67`、`:102`，`F/integration/UiProjection.kt:34`，`D/RouteDiscovery.kt:42`、`:63`。用例 `.github/ui-parity/parity-scenes.spec.mjs:202`。 |
| 双端 `*-default-route-pair.png`，选择目标前 | 真点进入默认线路窗。两侧都有被选中的「自动选择」、账号分组、「重新测速／完成」。正式在候选为空时指向设备页查询，并独立说明 HTTPS 测速口径。原型自建禁用行与正式对应分组的呈现差异见下。 | `P/js/modal-route.js:34`、`:64`，`P/注意事项.md:151`。`F/phone/business/PhoneRouteModals.kt:20`，`F/desktop/business/DesktopRouteDialogs.kt:50`。用例 `.github/ui-parity/parity-scenes.spec.mjs:35`。 |
| 双端 `*-default-route-measured-pair.png`，浏览工作站后 | 手机「演示家庭服务器 352.3 ms」「官方服务器 352.4 ms」，桌面分别为 538.2 ms、362.7 ms。名称和数值在图上均完整，手机 `phone-default-route-measured-app.aria.yml:19`、桌面 `desktop-default-route-measured-app.aria.yml:36` 同证。手机动作第 15 行命中 `(112.5,781)`，桌面第 12 行命中 `(614,660)`，下一行均为可信 Canvas 指针。两边 DTO 第 55、56 项都有不同服务器的 `GET /v0/capabilities` 回包，无 `connect` 或设备 RTT `probe`。读数来自带 350 ms 延时夹具的服务请求计时，范围标为 `synthetic-server-https-timing`。 | `P/js/modal-route.js:64`、`P/js/app.js:189`。`F/phone/business/PhoneRouteModals.kt:57`、`F/phone/PhoneComponents.kt:557`、`F/desktop/business/DesktopRouteDialogs.kt:85`、`F/desktop/DesktopModals.kt:160`、`F/integration/UiProjection.kt:96`、`D/AccountStore.kt:270`。用例 `.github/ui-parity/parity-scenes.spec.mjs:47`，夹具 `.github/ui-parity/install-fixtures.py:43`。 |

## Auth Key 阻断与连接缺证

`Q/results.json:141`、`:210`、`:279`、`:348`、`:417`、`:486` 的失败都落在 `.github/ui-parity/parity-connect.spec.mjs:19` 调用的 `enterText`。云端堆栈及代码片段指向 `qa/interactions.mjs:169`。辅助工具确认 `.compose-backing-field` 唯一、已聚焦后，调用 `locator.inputValue()`，其命中的节点类型不在 `<input>`、`<textarea>`、`<select>` 之列。异常发生在选择旧文本和键入之前。6 份 `interactions.jsonl:10` 都记录字段真点，手机 `(195,701)`、桌面 `(720,550)`，第 11 行 `trusted=true`，后续没有 `beforeinput` 或提交点击。两端 `failure.aria.yml:19`、`:32` 只呈现空字段的占位提示，DTO 的 `tailscale` 操作仅为 `initialize`、`snapshot`，两槽均 `tailscale_logged_in=false`。因此产品端 Auth Key 接收、掩码与 `login_auth_key` 回执仍待证。表单及提交分支见 `P/js/modal-auth.js:37`、`:205`，`F/phone/business/PhoneAuthModals.kt:196`、`:213` 和 `F/desktop/business/DesktopAuthDialogs.kt:177`、`:189`。

| 被阻断的双端用例 | 本轮缺失的验收证据 | 源码对应 |
| --- | --- | --- |
| `parity-connect-*-ref*` 候选到期与待批取消 | `candidate-valid`、`candidate-expired`、`candidate-renewed` 六组 PNG／ARIA 均未生成。缺到期前有效说明和勾选、到期去掉旧「可连接 · 30 秒内有效」、只留传输说明与「已过期」、实点禁拨且 `connect=0`、真点重查拿新 ID、重新确认才拨号。缺同一 `session_id` 的 `pending → cancel → cancelled` 与关闭「正在连接」的证据。 | `P/js/page-device.js:89`、`:100`、`:121`，`P/css/route.css:352`、`:365`。原型按 `ok` 模拟可用性，正式期限由 `F/integration/UiProjection.kt:34`、`D/ConnectionState.kt:60`、`F/integration/UiActions.kt:120` 校验。正式待批取消回执接线见 `F/phone/PhoneModel.kt:385`、`F/desktop/DesktopModel.kt:535`、`D/ConnectionStore.kt:385`。用例 `.github/ui-parity/parity-connect.spec.mjs:83`。 |
| `parity-connect-*-Tai*` 进度、会话授权过期与显式换线 | 缺选线、等待、失败和重选成对图，缺 `tailnet_media.get → expired`、真点「切换线路」、用新 ID 第二次明确确认及零媒体启动的完整序列。这里的会话授权过期发生在发起连接之后。四阶段实际推进、官方打洞失败关闭及自建中继也没有同版流程图。 | `P/js/modal-misc.js:13`、`:29`、`:130`，`P/css/pages.css:571`。`F/phone/business/PhoneRouteModals.kt:205`、`F/desktop/DesktopConnectModals.kt:182`、`F/phone/PhoneModel.kt:489`、`F/desktop/DesktopModel.kt:585` 和 `F/integration/UiModelProjection.kt:117` 保留四步形态，阶段取自真实连接／媒体事件。用例 `.github/ui-parity/parity-connect.spec.mjs:26`。 |
| `parity-connect-*-ign*` 查询中取消 | 缺查询中禁用与先关窗、之后返回可用结果但不回填的可信动作、快照和 DTO。应见两槽 `routes_busy=false`、`route_target=null`、`dialable_line_count=0`，且无 `connect`。 | `P/js/page-device.js:100`、`P/js/modal-route.js:133`。正式在 `F/phone/PhoneModel.kt:389`、`F/desktop/DesktopModel.kt:537`、`F/integration/UiActions.kt:63` 撤销在途查询，`D/ConnectionStore.kt:143` 用代次隔离回包。用例 `.github/ui-parity/parity-connect.spec.mjs:126`。 |

云端共享组件报告已有 `ComposeWebDisabledRegressionTest:102` 的通用节点禁用转换通过记录，位置为 `build/reports/tests/wasmJsBrowserTest/wasmJsBrowserTest.io.github.chenming0v0.oreach.preview.accessibility.ComposeWebDisabledRegressionTest/index.html:102`。该记录覆盖通用节点状态更新。此处需要的应用级证据是同一次选线中的三态整窗 ARIA、PNG、可信点击和对应回执。

## 桌面候选静态核对

- `F/desktop/DesktopConnectModals.kt:93` 按 `line.id` 绑定组合身份，`:153` 在同一行一直传非空点击回调，以 `enabled = l.ok` 控制禁用。`F/desktop/DesktopComponents.kt:154` 因此持续挂着同一个 `Modifier.clickable` 分支，禁用由参数表达。手机在 `F/phone/business/PhoneRouteModals.kt:103` 已按候选 ID 定位行。相同候选 ID 在到期时预期保有组合身份，重查取得新 ID 时进入新一行。`F/integration/UiProjection.kt:34` 从 `expiresAt` 得出过期标签与可用性，`F/integration/UiModelProjection.kt:43` 在到期时只投影传输说明，两端共享。
- `F/desktop/DesktopConnectModals.kt:140`、`:166` 改用 `onSurface2` 绘制不可用名称，选中用主色，其余可用项用正文色。主题定义见 `F/theme/OreachTheme.kt:66`、`:99`，深色禁用名称 `#8F8F8F`，浅色 `#8A8F99`。原型 `P/js/page-device.js:89` 配 `P/css/route.css:365` 将禁用行图标和主文本降至 `0.45` 不透明度。两边都降低了禁用名称的亮度对比。实图覆盖深色静态官方不可用行，桌面 Tailnet 由有效变过期的实际颜色及读屏节点留存仍缺证。
- `.github/ui-parity/parity-connect.spec.mjs:98`、`:109` 已加入排除旧有效文案与重查后排除「已过期」的断言。512 指出的旧桌面 ARIA 残留是前一版的实证。本轮的应用级断言没有执行到该处，无法判断浏览器是否还保留旧节点。

## 可见实差与协同

| 位置 | 本轮可见差异 | 类型与处理范围 |
| --- | --- | --- |
| 双端离线且拒收的设备页 | `*-device-official-phone-pair.png` 左侧明确提示「该设备没有允许屏幕共享」，右侧手机提示「该设备当前不接收远程协助」并叫用户上线后查看，桌面只在预览写「设备离线」。原型 `P/js/page-device.js:77`、`P/js/desktop-pages.js:30` 有独立 `noShare` 标记。正式 `F/phone/PhoneDevicePage.kt:136`、`F/desktop/DesktopDevicePage.kt:145` 使用目录接收状态及离线优先级，字段投影见 `F/integration/UiProjection.kt:21`、`F/integration/UiModelProjection.kt:34`。 | 文案／状态呈现，一眼可见。离线与接收状态的呈现可单改，独立的系统屏幕共享能力需要平台／目录协同。 |
| 双端默认线路窗 | `*-default-route-pair.png` 与 `*-default-route-measured-pair.png` 左侧「我的服务器」分组保留弱色的「演示家庭服务器」禁用行。正式分组只剩「1 台」，名称只在重测后的 HTTPS 区出现。原型用全局线路偏好且无效时回退自动，正式在无可用目标候选时引导用户到设备页查询。`P/js/modal-route.js:49`、`P/js/core.js:59`、`P/css/route.css:365` 对照 `F/phone/business/PhoneRouteModals.kt:28`、`F/desktop/business/DesktopRouteDialogs.kt:52`、`F/phone/PhoneModel.kt:457`、`F/desktop/DesktopModel.kt:454`。 | 状态行与功能模型，一眼可见。已知服务器的不可用占位可单改。形成可跨目标推选的默认线路、手选失效回退及同口径最快线路，需要稳定偏好与短期授权 ID 分离，并有真实候选及延迟数据。 |

- **补充交互覆盖**。在本次视口实际打开设备选线和默认线路，底部按钮可见，另有官方不可用行及重测真点。双端正文可滚动且底部按钮不随正文滚走，见 `P/css/shell.css:289`、`F/phone/PhoneComponents.kt:580`、`F/desktop/DesktopModals.kt:98`。多条可用线路手选、同口径最快标、超时行、长名单真滚、在线但拒收实点、设备目录在线移除及 Tailnet IP 信息窗仍缺场景证据。`F/integration/UiProjection.kt:34`、`:59`、`F/phone/PhoneDevicePage.kt:168`、`F/desktop/DesktopDevicePage.kt:160`、`F/phone/PhoneShell.kt:140` 与 `F/integration/UiModelProjection.kt:94` 提供各自分支。
- **引擎与平台协同**。原型 `P/js/page-device.js:21`、`:59`、`P/js/desktop-pages.js:24`、`P/js/modal-misc.js:57` 和 `P/注意事项.md:136` 演示多账号、设备工具及进入远控的界面形态。`F/integration/UiModelProjection.kt:34` 仍按来源投影设备，跨账号合并、第三方控制者及最后在线、Tailnet 端点类型、授权缩略图需要目录／平台提供相应状态。文件传输和终端的按钮能够呈现，接线目前反馈能力未接入，见 `F/phone/PhoneDevicePage.kt:87`、`F/desktop/DesktopDevicePage.kt:94`。真实对端授权、设备 RTT、公网 HTTPS、直连／中继、媒体首帧及原生资源释放仍需真实环境证据。

FAIL
