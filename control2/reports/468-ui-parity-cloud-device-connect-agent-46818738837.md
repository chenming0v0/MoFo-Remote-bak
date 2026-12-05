# 468 · 双端设备详情与连接窄范围复验

## 版本与图证
- 正式提交 `b9bc5a80045848d0aa89fffc05d9034f24b511e8`，[Actions 46818738837 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46818738837/attempts/1)，构建根 `8199b15bd3c216c0f4d940c9cacaf635c3b908e4`。包内 `BUILD-INFO.json:4`、所用 comparison 的 SHA/run/attempt 一致；`build/diagnostics/build.log:113` 为 `BUILD SUCCESSFUL`。
- `P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；所引原型 JS/CSS 与构建清单哈希一致。`S` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`，`U` = `S/ui`；正式行号均取固定提交的 `git show`。
- `E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46818738837/qa/test-results`。下文 DTO 序号为数组内从 1 起的位置。
- 实看四组 `-pair.png`（左原型、右正式）：`desktop-default-route-measured`、`phone-device-route-unavailable`、`phone-device-info`、`desktop-device-info`。均为深色；单侧桌面 1440×900、手机 390×844。重选与进度只核静态产物，不沿用旧图。

## 已确认
- **桌面 HTTPS 重测｜夹具已证。** 浏览演示工作站 → 线路与登录 → 默认线路 → 重新测速（`interactions.jsonl:12`）。`demo-dto.json` 第 33 条为此前设备查询；第 50、56 条分别向自有、官方 HTTPS 地址 `GET /v0/capabilities`，请求不带设备目标，也没有第二条 `routes`。候选目标仍保留在 comparison 状态中，但未被用于 HTTPS 请求。
- **桌面重测反馈｜完成态已证。** 并排图与正式 ARIA 第 29 行显示自有服务器 `352 ms HTTPS`，第 36 行按钮已恢复「重新测速」。原型模拟忙态后提示（`P/js/modal-route.js:68`、`P/js/app.js:189`）；正式单独管理测速状态并播报结果（`U/desktop/business/DesktopRouteDialogs.kt:86`、`U/desktop/DesktopModel.kt:382`），按账号服务器而非设备计时（`U/integration/UiActions.kt:78`、`S/domain/AccountStore.kt:271`）。瞬时忙态／提示条没有同轮截图。
- **双端设备信息｜本例对齐。** 手机「更多」、桌面「更多 → 设备详情」打开工作站信息：同名、Windows · 在线、完整设备 ID、一个官方绑定和「重命名／完成」；两端图、ARIA、点击关闭记录相符。原型 `P/js/page-device.js:128`、`P/css/components.css:374`；正式 `U/phone/business/PhoneRouteModals.kt:140`、`U/desktop/business/DesktopDeviceDialogs.kt:50`。长夹具 ID 折行不同，内容完整。
- **手机设备选线｜禁用与完整说明已证。** 工作站点连接；右图原因「当前引擎尚未实现这项能力」完整换行，正式 ARIA 第 14、17 行均禁用，保留「重新查询」。左图走「未登录／去登录」回退，在原型中无候选也走此分支（`P/js/page-device.js:104`）；与右侧已返回不可用候选不同，不能据该组认定整窗对齐。正式 `U/phone/business/PhoneRouteModals.kt:96`、`:126`。
- **限时说明｜文本与布局源码已核。** 双端 `*-tailnet-reselect-app.aria.yml` 含「可连接 · 30 秒内有效」；正式字幕允许多行（`U/phone/business/PhoneModalParts.kt:165`、`U/desktop/DesktopConnectModals.kt:164`），相比原型副标题单行省略（`P/css/route.css:337`）；30 秒上限在 `S/domain/RouteDiscovery.kt:48` 校验。手机不可用说明实图已证，限时说明本身只核文本和源码。

## 双端二次明确确认
- `E` 下双端 `parity-connect-…--failure-and-explicit-retry`：`awaiting` ARIA 有等待批准与取消，`expired` 有授权过期与切换线路；`reselect` comparison 在第二次点击前各有 1 条可拨候选、连接不忙，ARIA 的「连接」可用。两端 `interactions.jsonl` 第 25／28／31 行为连接 → 切换线路 → 再连接，下一行各有可信 `pointerdown`。
- **桌面**：第 35 条查询得到 `35dc0d56…`，第 43 条首次连接；第 63 条取消旧会话、第 64 条查询取得 `2e24cad9…`，第 72 条才连接新候选。
- **手机**：第 32 条查询得到 `670e71e8…`，第 40 条首次连接；第 63 条取消旧会话、第 64 条查询取得 `3b32d452…`，第 70 条才连接新候选。两端各仅两条 `connect`，同一 peer，均 `user_confirmed=true`；换线未自动拨号。
- 原型先回选线后另点连接（`P/js/modal-misc.js:130`、`P/js/page-device.js:163`）；正式桌面 `U/desktop/DesktopConnectModals.kt:117`、`:221` 与 `U/desktop/DesktopModel.kt:571`，手机 `U/phone/business/PhoneRouteModals.kt:126`、`:227` 与 `U/phone/PhoneModel.kt:507`。`U/integration/UiActions.kt:120` 校验明确确认、目标与候选有效期，`:142` 停旧会话后只查询。

## UI 残差
- **桌面默认线路仍带设备级状态｜一眼可见／可单改 UI。** 复现：浏览工作站后回服务器并打开默认线路。测完 HTTPS，正式图仍在「演示家庭服务器」候选下显示「离线／目标未在线等待连接」，和背后的服务器 HTTPS 读数同屏；原型按全局来源分组，无上次目标的离线原因（`P/js/modal-route.js:54`）。正式弹窗复用当前设备的投影线路（`U/desktop/DesktopModel.kt:448`、`U/desktop/business/DesktopRouteDialogs.kt:52`、`:163`）。应区分设备候选状态与服务器探测状态。

## 协同与缺证
- **手机重测｜关键缺证。** `parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device` 的交互止于点击工作站（第 4 行），`error-context.md:15` 仍在设备详情；DTO 只有既有浏览查询，无 `/v0/capabilities` 探测；不存在 `phone-default-route-measured` comparison。无目标组 `phone-default-route-app.aria.yml:21` 只有按钮入口，无点击或反馈。
- 补证路径：工作站详情 → 返回 → 服务器 → 默认线路 → 重新测速，采集探测请求、忙态与完成读数。原型 `P/js/modal-route.js:68`、`P/js/app.js:189`；正式 `U/phone/business/PhoneRouteModals.kt:56` 已接独立忙态与成功／失败反馈，源码不能替代运行证据。
- **引擎／平台协同。** 原型可演示打洞及换线（`P/js/modal-misc.js:30`），正式官方候选的不支持原因与 Tailnet 的授权过期是两种状态（`S/domain/RouteDiscovery.kt:63`、`U/desktop/DesktopConnectModals.kt:215`、`U/phone/business/PhoneRouteModals.kt:219`）。本包证实夹具请求和 UI 分支，不证实真 HTTPS 网络、伙伴批准、原生拨号或媒体首帧。
- **其他未覆盖。** 未取得同候选条件的手机选线对照、双端过期选线与查询中取消的视觉／动作全链路；信息窗只验证入口和关闭，不含重命名保存（原型 `P/js/page-device.js:143`，正式 `U/phone/business/PhoneRouteModals.kt:165`、`U/desktop/business/DesktopDeviceDialogs.kt:69`）。

## 结论
FAIL
