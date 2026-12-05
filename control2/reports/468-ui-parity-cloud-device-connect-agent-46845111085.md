# 468 · 设备与连接独立复验

双端候选到期后都禁拨，重查得到新 ID 后须再次确认，待批取消和慢回包隔离也都有可信动作及 DTO。到期行却仍写「可连接 · 30 秒内有效」，与同屏的「已过期」直接冲突。官方、自建连接和真实网络的关键联调证据仍缺。

## 版本与取证

- 固定提交 `6c9912820133ed1845367f5b26d6410deb61df15`、[Actions 46845111085](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46845111085) attempt 1。核对 `BUILD-INFO.json`、`qa/test-results/results.json`、本区相关的 28 份正式图元数据和 20 份配对元数据。复算 `shared-source-before.json` 的排序文件映射散列 `5c7339a3f87121155a7ed30c20e4004656ffdadc454757f89cc930c95b7e75b5`，并以 `git show` 抽验 12 个相关文件。复算原型清单 36 个依赖散列，全部一致。云端连接六例及 HTTPS 双端两例均通过各自断言。
- 原型路径相对于 `C:/Users/HEI/Desktop/MoFo-Remote(3)`。正式 Kotlin 路径相对于 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 上述提交的 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/`。图包路径相对于本报告，配对左原型、右正式。逐看双端到期图、双端 HTTPS 配对、手机待批配对、桌面授权失效配对、手机慢查和桌面离线手机配对，共八组。其余交叉核对同版 ARIA、动作和状态。

| 场景 | 手机取证目录（`qa/test-results/` 下） | 桌面取证目录（`qa/test-results/` 下） |
| --- | --- | --- |
| 候选到期、重查、待批取消 | `parity-connect-phone-refus-64a20-nd-cancels-pending-approval` | `parity-connect-desktop-ref-1642c-nd-cancels-pending-approval` |
| 慢查询取消 | `parity-connect-phone-ignor-48c46-after-cancelling-the-picker` | `parity-connect-desktop-ign-5e262-after-cancelling-the-picker` |
| 选线、四阶段、授权失效、换线 | `parity-connect-phone-Tailn-e90a4--failure-and-explicit-retry` | `parity-connect-desktop-Tai-8d8fd--failure-and-explicit-retry` |
| 浏览设备后重新测速 | `parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device` | `parity-scenes-desktop-defa-7bca7-ers-after-browsing-a-device` |

## 确认的 UI 实差

- **双端到期行文案冲突，显著度中，可单改 UI。** 两张 `*-candidate-expired.png` 都在同一行显示「WireGuard 加密 · 连接路径待确认 · 可连接 · 30 秒内有效」及「已过期」，下方又提示重查。手机 ARIA 第 14–18 行、桌面第 31–35 行复现，用户必须辨别相反提示才知道为何点不动。原型 `js/page-device.js:89`、`:100` 把不可用行和选中状态分开，`css/route.css:365` 将不可用行弱化。正式 `domain/RouteDiscovery.kt:48`、`:63` 写入固定期限说明，`ui/integration/UiProjection.kt:33` 已按时钟投影「已过期」，但 `ui/integration/UiModelProjection.kt:34`、`:48` 把原始 `reason` 原样拼回双端副标题。手机 `ui/phone/business/PhoneModalParts.kt:166`、桌面 `ui/desktop/DesktopConnectModals.kt:164` 渲染该副标题。可在双端共享的 UI 投影中随有效期移除可连接说明，连接门控已生效。
- **HTTPS 名称完整，暗色标签对比度略低，显著度低，可单改 UI。** 两张 `*-default-route-measured-pair.png` 右侧均完整显示「演示家庭服务器」「官方服务器」，数值独立靠右，ARIA 分别在手机第 19 行、桌面第 36 行。用正式原尺寸 PNG 取标签实色 `#8F8F8F` 和底色 `#2A2A2A`，得到约 `4.44:1`，略低于普通文字 `4.5:1` 的对比度参考值。原型 `js/modal-route.js:13`、`:64` 与 `css/route.css:270`、`:327` 使用可伸缩名称和紧凑延迟列。正式 `ui/phone/business/PhoneRouteModals.kt:57`、`ui/desktop/business/DesktopRouteDialogs.kt:85` 已改用可伸缩名称列，文本颜色取自 `ui/phone/PhoneComponents.kt:557`、`ui/desktop/DesktopModals.kt:160` 及 `ui/theme/OreachTheme.kt:62`、`:67`。

## 已核实的流程

- **到期禁拨与重查。** 同版 `*-tailnet-picker-app.aria.yml` 显示 30 秒有效期和可用「连接」，该组截图元数据到期前仍各有一个可拨候选。到期专用用例中，旧候选 TTL 均为 30,000 ms，`preview-state-history.json` 双槽从 1 个可拨候选变为 0。手机旧 ID `6a5cf0e3…` 到期后 3.879 秒点禁用按钮，桌面旧 ID `56551c03…` 到期后 4.047 秒点按。各自 `interactions.jsonl` 第 24–25 行记录控件坐标与可信 `pointerdown`，此时没有 `connect`。第 27–28 行真点「重新查询」，手机换 `5c505b57…`、桌面换 `6512d088…`，两端各到第 30–31 行的明确点击才出现唯一 `connect`，目标同为 `demo-tailnet-peer` 且 `user_confirmed=true`。手机 `demo-dto.json` 第 32、79、84 条，桌面第 33、80、83 条对应旧查询、新查询、拨号。原型 `js/page-device.js:122`、`:162` 确认后才进入连接。正式 `ui/phone/business/PhoneRouteModals.kt:82`、`:116`、`:134` 和 `ui/desktop/DesktopConnectModals.kt:66`、`:99`、`:117` 分别管重选和禁用，`domain/ConnectionState.kt:59`、`ui/integration/UiActions.kt:120`、`domain/Routes.kt:53` 再校验目标、授权及期限。
- **主动取消待批。** 上述用例手机 DTO 第 85、88 条和桌面第 84、87 条显示同一拨号会话仍为 `pending`。双端动作第 33–34 行可信命中「正在连接」里的「取消」，手机第 90 条、桌面第 89 条对各自相同 `session_id` 返回 `cancelled`。`*-cancelled-pending-approval.aria.yml` 回到设备详情，无进度窗，最终双槽 `connection_busy=false`。原型 `js/modal-misc.js:43`、`:61` 关闭即停止推进。正式 `ui/phone/PhoneModel.kt:385` 和 `ui/desktop/DesktopModel.kt:520` 调 `Stop`，`ui/integration/UiActions.kt:141`、`domain/ConnectionStore.kt:385`、`:426` 关闭待批会话。
- **慢回包隔离。** `*-slow-route-before-cancel.aria.yml` 显示查询中、禁拨，手机实图一致。两端动作第 25–26 行可信命中选线窗的「取消」。第 45 条 `routes` 回包有可用候选，到晚回包取图时手机、桌面分别还剩约 13.7 秒和 13.1 秒有效期。`*-slow-route-late-result.aria.yml` 上选线窗未重开，两个最终观察槽均为 `routes_busy=false`、`route_target=null`、可拨数 0，DTO 中没有 `connect`。原型 `js/page-device.js:122` 支持关闭选线；慢查询由正式业务处理，`ui/phone/PhoneModel.kt:389`、`ui/desktop/DesktopModel.kt:537` 接 `CancelDiscovery`，`ui/integration/UiActions.kt:63` 与 `domain/ConnectionStore.kt:143`、`:150` 防止已取消查询的结果回填。云端延时来源见 `.github/ui-parity/install-fixtures.py:49`。
- **四阶段与授权失效后的换线。** 原型按线路显示寻址、打洞或隧道、握手、进入画面，保留进度点、失败卡与换线，见 `js/modal-misc.js:12`、`:29`、`:130`、`css/pages.css:571`、`注意事项.md:68`、`:200`。同版手机待批、桌面授权失效配对及双端 ARIA 保留四行和操作结构，正式第二步显示「等待伙伴批准」、第三步显示「媒体授权与画面准备」，属于业务阶段差。`tailnet_media get` 变 `expired` 后才见「会话授权已过期，请刷新线路并重新申请」。该场景的动作第 25–26、28–29、31–32 行分别点首次连接、切换线路、再次连接。手机 DTO `c6167afb… → d2f763e6…`，桌面 `8d14f37b… → cfa269a2…`，两次拨号均明确确认，换线路动作本身只重开选线。正式 `ui/phone/PhoneModel.kt:489`、`:507`，`ui/desktop/DesktopModel.kt:571`、`:585`，`ui/phone/business/PhoneRouteModals.kt:205` 与 `ui/desktop/DesktopConnectModals.kt:174` 对应其阶段与操作。原型配对的失败是手动推进演示状态，见 `.github/ui-parity/parity-connect.spec.mjs:60`、`:67`。
- **HTTPS 请求与结果归属。** 手机动作第 7–8 行可信点「返回」离开设备，第 15–16 行点「重新测速」，桌面第 12–13 行可信重测。手机 DTO 第 55、57 条、桌面第 55、56 条各有两个不同 HTTPS 主机的 `GET /v0/capabilities`，均回 `{}`；两端均未因测速新增设备查线或拨号，默认窗未串入上一台设备的不可用提示。家庭、官方读数手机为 `351.9 ms`、`352.1 ms`，桌面为 `429.2 ms`、`352.0 ms`。原型 `js/modal-route.js:64`、`js/app.js:160`、`:189` 给线路模拟采样。正式 `ui/integration/UiActions.kt:77`、`domain/AccountStore.kt:271`、`domain/BackendClient.kt:14` 用独立服务器请求，`ui/integration/UiProjection.kt:93` 按服务器配置取名并投影读数。浏览器夹具为每个请求加约 350 ms 并回空对象，见 `.github/ui-parity/install-fixtures.py:40`。
- **设备详情。** `parity-scenes-{phone,desktop}-device-official-workstation` 的双侧 ARIA 核到工作站标题、手机「连接」及桌面「进入桌面」，信息窗保留设备 ID、绑定账号和重命名。桌面 `desktop-device-official-phone-pair.png` 两侧均为整块横向画面、离线工具置灰。离线原因有可见业务文案差，左侧称未允许屏幕共享，右侧优先称「设备离线」。手机双侧 ARIA 分别写原型设置中的屏幕共享和正式远程协助状态。原型 `js/page-device.js:77`、`:127`、`js/desktop-pages.js:24`、`css/desktop.css:312`、`注意事项.md:15`。正式 `ui/phone/PhoneDevicePage.kt:49`、`:134`、`ui/desktop/DesktopDevicePage.kt:113`、`:145`，详情见 `ui/phone/business/PhoneRouteModals.kt:146` 和 `ui/desktop/business/DesktopDeviceDialogs.kt:55`。正式状态来自 `ui/integration/UiProjection.kt:21` 与 `ui/integration/UiModelProjection.kt:25` 的在线和接收会话字段，若要对齐各原因的语义需联调，单改文案无法判知真实屏幕捕获权限。

## 联调差与关键缺证

- **全局默认和官方、自建连接。** 原型允许在默认窗按账户线路点选并记住默认线路，见 `js/modal-route.js:34`、`:112`、`注意事项.md:151`。本版双端默认窗能重测服务器，设备候选空时仍须先去设备查询。正式 `ui/phone/business/PhoneRouteModals.kt:15`、`ui/desktop/business/DesktopRouteDialogs.kt:50` 只列可用候选，候选按目标和期限失效，见 `domain/Routes.kt:20`、`:31`、`ui/integration/UiActions.kt:68`。双端 `*-device-route-unavailable-app.aria.yml` 和对应 `demo-dto.json` 中，演示工作站官方候选 `unsupported`、自建候选 `device_offline`，仅证禁拨。登录后可先改默认线路、官方打洞失败、自建回退中继及真实连接到首帧缺同版联调证据，影响原型完整使用路径，需引擎和服务协同。
- **真实链路。** 六组连接 DTO 均标 `prototype_demo`、`real_media_evidence=false`，拨号响应均 `media_ready=false`。候选、待批取消和换线的验收范围是浏览器内的正式 UI、状态机与夹具请求。真实伙伴审批和服务端取消、直连或中继的实际状态、原生画面首帧及两台实际服务器的 HTTPS 往返仍缺同版证据。上面的 HTTPS 数字验证显示与归属，真实测量需原生引擎和服务端联调。
- **逐状态图证。** 到期专用用例留有到期与待批取消后图片。到期前有效文案和重查后可用样式有同版独立 Tailnet 场景，专用用例的旧、新 ID 则由状态及 DTO 直接闭合。该专用用例缺到期前、重查后的独立 PNG/ARIA，无法逐帧核同一候选的文案切换。授权过期失败窗的「关闭」有静帧和源码，本版该失败用例实际点击的是「切换线路」。

FAIL
