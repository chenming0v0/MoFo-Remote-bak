# 494 / 468 · 双端设备详情、选线与连接独立复验

## 版本与证据

- 正式提交 `f4a41157609744bd9c9de9cb4de98be5c5d5952e`，[Actions 46833565694 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46833565694/attempts/1)。`R` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46833565694`，`E` = `R/qa/test-results`。父任务已验图包；本区 20 组 `*-comparison.json:14` 的构建根 `c4eb8ed9f6f5f45bc9a91526e82053b1113056c4`、正式 SHA、run、attempt 和共享源摘要与 `R/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4`、`:840` 一致。独立比对了 19 个固定 Kotlin blob、每组 36 个原型依赖的 SHA-256，核对了 80 个 PNG 文件头和尺寸及 40 份双侧 ARIA 的存在性；`R/qa/playwright-report/index.html:85` 内嵌汇总的 10 个本区用例均为 `expected`，各 1 次结果。
- `P` = 唯一原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`W` = 隔离工作树 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`S` = `W/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`，`U` = `S/ui`，`Q` = `W/.github/ui-parity`。正式实现与测试行号均取固定 SHA 的 `git show`。下文动作行号指各目录的 `interactions.jsonl`；`DTO #N` 指单行 `demo-dto.json:1` 数组第 N 项（从 1 起）。
- 实看 **8 组** `*-pair.png`：`P-T` 手机 Tailnet 四阶段、`P-W` 与 `D-W` 的设备信息窗、`P-H` 与 `D-H` 的 HTTPS 完成态。左原型、右正式，深色静帧，单侧手机 390×844、桌面 1440×900。其余 12 组用本版 ARIA、动作、DTO 与元数据；旧终稿仅用于定位回归点。

| 代号 | `E` 下目录 |
| --- | --- |
| `P-W` / `D-W` | `parity-scenes-phone-device-official-workstation` / `parity-scenes-desktop-device-official-workstation` |
| `P-O` / `D-O` | `parity-scenes-phone-device-official-phone` / `parity-scenes-desktop-device-official-phone` |
| `P-G` / `D-G` | `parity-scenes-phone-default-route-before-choosing-a-target` / `parity-scenes-desktop-default-route-before-choosing-a-target` |
| `P-H` / `D-H` | `parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device` / `parity-scenes-desktop-defa-7bca7-ers-after-browsing-a-device` |
| `P-T` / `D-T` | `parity-connect-phone-Tailn-e90a4--failure-and-explicit-retry` / `parity-connect-desktop-Tai-8d8fd--failure-and-explicit-retry` |

## 双端设备详情与设备选线

- **手机两个设备名的标题语义已修｜读屏可见，UI。** 原型 `P/js/page-device.js:49`、`:52` 是 `<h2>`，样式在 `P/css/device.css:34`；正式 `U/phone/PhoneDevicePage.kt:70` 给设备名加 `heading()`，保留在线／离线胶囊和更多。`P-W/phone-device-official-workstation-app.aria.yml:3` 是 `heading "演示工作站"`，`P-O/phone-device-official-phone-app.aria.yml:3` 是 `heading "演示手机"`，双侧参考均在第 3 行（原型显式二级）。两组动作 `:4`、`:5` 均为进入相应设备及可信指针事件；固定 `Q/parity-scenes.spec.mjs:149`、`:153` 对两个名称逐一断言。桌面原型 `P/js/desktop-pages.js:52`、`:54`，画面样式 `P/css/desktop.css:313`；正式 `U/desktop/DesktopDevicePage.kt:48`、`:71`。`D-W/desktop-device-official-workstation-app.aria.yml:23`、`D-O/desktop-device-official-phone-app.aria.yml:23` 与对应参考第 21 行有同名标题，动作同为 `:4`、`:5`。
- **详情连接入口与工作站信息窗｜结构及动作已证，UI。** 原型手机 `P/js/page-device.js:55`、`P/css/device.css:89` 的画面电源键名为「连接」，正式 `U/phone/PhoneDevicePage.kt:186` 保留名称；`P-W/phone-device-official-workstation-app.aria.yml:5` 与参考第 5 行一致，动作 `:13`、`:14` 点进选线。桌面对照 `P/js/desktop-pages.js:30`、`:60`、`P/css/desktop.css:335` 和 `U/desktop/DesktopDevicePage.kt:128`，`D-W/desktop-device-official-workstation-app.aria.yml:26`／参考第 24 行是「进入桌面」，动作 `:16`、`:17` 点进选线。两端信息窗来自 `P/js/page-device.js:128`、`P/css/components.css:374`，正式 `U/phone/business/PhoneRouteModals.kt:146`、`U/desktop/business/DesktopDeviceDialogs.kt:55`。两张 `*-device-info-pair.png` 均能读设备名、`Windows · 在线`、完整 64 字符设备 ID、`绑定账号 1`、官方账号和「重命名／完成」；两侧 ID 折行不同（低、无信息损失）。正式语义比参考多窗名：`P-W/phone-device-info-app.aria.yml:12`／参考第 12 行，`D-W/desktop-device-info-app.aria.yml:34`／参考第 32 行。手机动作 `:7`、`:10` 为更多、完成；桌面 `:7`、`:10`、`:13` 为更多、设备详情、完成。离线信息窗另列缺证。
- **正式不可用候选未变成可拨线路｜首要门槛已证，依赖引擎返回。** `P-W DTO #56`、`D-W #65` 最后一轮查询均返回自有 `device_offline` 和官方 `unsupported`。目标绑定官方，窗内保留对应的「当前引擎尚未实现这项能力。」及「重新查询」，确认禁用，两组各 0 次 `connect`。证据 `P-W/phone-device-route-unavailable-app.aria.yml:12`、`:18`，`D-W/desktop-device-route-unavailable-app.aria.yml:34`、`:38`；对应参考第 12、32 行起为原型无示例线路时的「未登录／去登录」，与已查询但不可用的条件不同。原型 `P/js/page-device.js:89`、`:100`、`P/css/route.css:337`；正式 `U/phone/business/PhoneBusinessContract.kt:11`、`U/phone/business/PhoneRouteModals.kt:82`、`:116`、`U/desktop/DesktopConnectModals.kt:66`、`:99`。本版证到说明和禁拨，未点击「重新查询」。

## Tailnet：四阶段、具名窗内确认与失败后重试

上轮手机停在全页两个「连接」的严格定位冲突，本版取证阻断已解除。`Q/parity-connect.spec.mjs:49` 在「远程控制 · 选择线路」中取确认，`:55`、`:75` 两次使用同一具名窗作用域；正式窗名由 `U/theme/PrototypeModal.kt:117` 发布，确认由 `U/phone/business/PhoneRouteModals.kt:132`、`U/desktop/DesktopConnectModals.kt:115` 渲染。原型 `P/js/app.js:119` 有对话框角色，`P/js/page-device.js:118`、`:123` 有可见窗标题和确认；参考对话框在 ARIA 中无名称。手机本版两次的 `P-T/phone-tailnet-picker-app.aria.yml:5`、`P-T/phone-tailnet-reselect-app.aria.yml:5` 仍有背景预览「连接」，同文件第 12 行为具名窗、第 16 行才是窗内可用确认。

| 阶段 | 手机实看与双侧 ARIA | 桌面同版日志 | 差异与显著度 |
| --- | --- | --- | --- |
| 首次选线 | `P-T/phone-tailnet-picker-pair.png`；`P-T/phone-tailnet-picker-app.aria.yml:12`／`P-T/phone-tailnet-picker-reference.aria.yml:12` | `D-T/desktop-tailnet-picker-app.aria.yml:31`／`D-T/desktop-tailnet-picker-reference.aria.yml:29` | 同为分组、单条勾选、取消和确认。原型夹具为「最快／null ms」，正式为「连接路径待确认／待测速／30 秒内有效」；低、数据口径差异。仅 1 条未测候选，正式不宣称最快。 |
| 等待批准 | `P-T/phone-tailnet-awaiting-pair.png`；`P-T/phone-tailnet-awaiting-app.aria.yml:12`／`P-T/phone-tailnet-awaiting-reference.aria.yml:12` | `D-T/desktop-tailnet-awaiting-app.aria.yml:31`／`D-T/desktop-tailnet-awaiting-reference.aria.yml:29` | 手机同为四步、第一步绿勾、当前转圈、底部「取消」。正式第二步「等待伙伴批准」，原型为「建立 WireGuard 隧道」；中、阶段依赖连接状态。 |
| 授权过期 | `P-T/phone-tailnet-expired-pair.png`；`P-T/phone-tailnet-expired-app.aria.yml:12`／`P-T/phone-tailnet-expired-reference.aria.yml:12` | `D-T/desktop-tailnet-expired-app.aria.yml:31`／`D-T/desktop-tailnet-expired-reference.aria.yml:29` | 手机同为失败叉、红色提示卡及「关闭／切换线路」。正式「会话授权已过期，请刷新线路并重新申请。」，原型强设失败后显示通用的官方打洞提示；高辨识度、应保留真实失败原因。 |
| 重选 | `P-T/phone-tailnet-reselect-pair.png`；`P-T/phone-tailnet-reselect-app.aria.yml:12`／`P-T/phone-tailnet-reselect-reference.aria.yml:12` | `D-T/desktop-tailnet-reselect-app.aria.yml:31`／`D-T/desktop-tailnet-reselect-reference.aria.yml:29` | 切换后回具名选线窗，仍为一条可确认的 Tailnet 线路；新 ID 由 DTO 证明，未改变传输来源。 |

选线原型为 `P/js/page-device.js:22`、`:89`、`:118`、`P/css/route.css:352`，正式 `U/phone/business/PhoneRouteModals.kt:91`、`U/desktop/DesktopConnectModals.kt:71`、`U/integration/UiProjection.kt:56` 只给可比的有效样本标最快。等待、失败及重试的原型为 `P/js/modal-misc.js:13`、`:29`、`:130`、`P/css/pages.css:571`、`:639` 与 `P/注意事项.md:200`；参考阶段和失败分别由 `Q/parity-connect.spec.mjs:59`、`:68` 设置。正式四步来自 `U/phone/PhoneModel.kt:489`、`U/desktop/DesktopModel.kt:585`，状态和错误由 `U/integration/UiModelProjection.kt:109`、`U/phone/business/PhoneRouteModals.kt:205`、`U/desktop/DesktopConnectModals.kt:174`、`:214` 投影。两端 `picker`／`reselect` 的 comparison 第 19 行起，双槽各 1 条可拨候选、查询和连接均不忙。

| 端 | 可信指针与窗归属 | 首次确认、等待及过期 | 失败后切换与第二次确认 |
| --- | --- | --- | --- |
| 手机 `P-T` | 动作 `:22`、`:23` 是背景「连接」开窗；`:25`、`:26` 与 `:31`、`:32` 是 `远程控制 · 选择线路` 后代「连接」，两次 `canvasHit=true`，可信 `CANVAS pointerdown` 均为 `(277.5, 781)`；`:28`、`:29` 从「连接失败」点击「切换线路」。 | `#28 routes` 为预取；`#33 routes` 生成 `936453f483c097741745912e8f161b08`，`#41 connect` 使用该 ID；同会话 `#43 get` 为 `pending/media_pending`，`#57 get` 首次为 `expired/media_terminated`。 | `#64 tailnet_media(cancel)` 的 `session_id` 与 `#41` 的响应相同；`#65 routes` 刷新为 `8c82333eca42d0ce846e73add206e568`，`#73 connect` 使用新 ID。 |
| 桌面 `D-T` | 动作 `:22`、`:23` 从「进入桌面」开窗；`:25`、`:26` 与 `:31`、`:32` 均点同名具名窗内「连接」，可信 Canvas 坐标 `(826, 551)`；`:28`、`:29` 从失败窗点「切换线路」。 | `#32 routes` 为预取；`#38 routes` 生成 `d15f9e026fa01cf53d7ed162254899db`，`#48 connect` 使用该 ID；同会话 `#49 get` 为 `pending/media_pending`，`#61 get` 首次为 `expired/media_terminated`。 | `#68 tailnet_media(cancel)` 的 `session_id` 与 `#48` 的响应相同；`#69 routes` 刷新为 `4ee68e59a6e56f06ebf841ab5b728b77`，`#77 connect` 使用新 ID。 |

- **两次明确确认、重选不自动拨｜双端夹具已证，应用层门槛。** 每端全量仅 2 个 `connect`，参数都是 `target_device_id=demo-tailnet-peer`、`requested_grant=media_session`、`user_confirmed=true`、`bind_addr=0.0.0.0:0`，分别引用上表的旧、新 `route_id`。固定测试 `Q/parity-connect.spec.mjs:53` 在首点击前断言 0 次，`:74` 在重选图后、二次点击前断言仍为 1 次，`:76` 至 `:80` 再验第二次和零媒体。原型 `P/js/page-device.js:162`、`:163` 将临时选择留在窗内，`P/js/modal-misc.js:130` 失败只重开选线；正式 `U/phone/PhoneModel.kt:491`、`:507`、`U/desktop/DesktopModel.kt:571`、`:587`、`U/integration/UiActions.kt:120`、`:142` 先清理再查询，确认后才请求连接；线上字段拼装见 `S/domain/ConnectionStore.kt:204`。手机 73／桌面 79 条 DTO 全部 `demo=true`、`real_media_evidence=false`，各 0 次 `media`、0 次 `input`、0 个 `media_ready=true`。两次响应均 `media_pending`；`tailnet_media` 是夹具的会话授权查询／清理，`preview.stream_configuration` 仅快照。
- **这里到期的是会话授权｜关键区分，双端夹具已证。** `P-T/phone-tailnet-expired-comparison.json:103`、`:186` 与桌面对应 metadata 的双槽为 `authorization_expired`，与上表 `get` 的 `expired/media_terminated` 同事件。候选的 `expires_at - generated_at` 均为 30,000 ms；两端首次已消费候选的期限在失败取图时仍有 8,947 / 9,386 ms，且 `S/domain/ConnectionStore.kt:197` 在发起请求时就使该候选不可复用。原型选线依据静态 `ok`（`P/js/page-device.js:100`、`:123`），失败演示依据阶段（`P/js/modal-misc.js:37`、`:63`）；正式期限校验 `S/domain/RouteDiscovery.kt:47`、`S/domain/Routes.kt:17` 和会话失败投影 `U/integration/UiModelProjection.kt:109` 分属两条状态链。此图不验候选到时禁拨，也不把失败后的清理当作等待中点击取消。

## 全局默认与 HTTPS

- **旧设备不可用提示已消失｜双端所测场景已证，UI。** `P-G/phone-default-route-app.aria.yml:14`、`D-G/desktop-default-route-app.aria.yml:31` 与双端测后快照都显示通用「连接设备前，可在设备页查询并选择线路」，没有「当前设备暂无可用线路，请重新查询」或旧目标离线提示。`P-G`、`D-G` 的 `interactions.jsonl:4`、`:5` 是首次真实打开，全量 0 次 `routes`；后两组虽仍有上台设备 `route_target`，四组 comparison 双槽的可拨候选数都为 0。对照 `P/js/modal-route.js:34`、`P/css/route.css:290`、`P/注意事项.md:151` 与 `U/phone/business/PhoneRouteModals.kt:56`、`U/desktop/business/DesktopRouteDialogs.kt:84`、`U/integration/UiProjection.kt:87`。有可拨旧候选的全局分支另列。
- **两端各两次服务器级 HTTPS 请求，独立结果且无误拨｜夹具已证。** `P/js/modal-route.js:64`、`:68`、`P/js/app.js:189` 对原型线路模拟重采样；正式 `U/phone/business/PhoneRouteModals.kt:57`、`:63` 和 `U/desktop/business/DesktopRouteDialogs.kt:85`、`:92` 分区展示，`U/integration/UiActions.kt:78` → `S/domain/AccountStore.kt:271`，`U/integration/UiProjection.kt:93` 只取 `LatencyTarget.Server`。两端各向 `https://home.preview.example.invalid` 和 `https://official.preview.example.invalid` 发 1 次 `GET /v0/capabilities`，请求仅 `url`、`method`、`path`，四次都回 `{}`；两组都只有浏览时的 `#34 routes`、0 次 `connect`。`Q/parity-scenes.spec.mjs:47`、`:52` 至 `:68` 关联点击前后的两条响应和完成态；`Q/install-fixtures.py:37` 为 350 ms 延时和空 JSON 夹具，读数是本次演示耗时。

| 端 | 实际操作／DTO | 完成态 |
| --- | --- | --- |
| 手机 `P-H` | 动作 `:4`、`:7`、`:9`、`:12`、`:15` 为工作站 → **返回** → 服务器 → 默认线路 → 重新测速；`:8`、`:16` 为可信指针。GET 为 `#56` 自有、`#57` 官方。原型返回 `P/js/page-device.js:151`，正式 `U/phone/PhoneDevicePage.kt:60` → `U/phone/PhoneModel.kt:373`。 | `P-H/phone-default-route-measured-app.aria.yml:19`：演示家庭服务器 **431.0 ms**、官方服务器 **430.2 ms**；`:20` 恢复「重新测速」。参考 `P-H/phone-default-route-measured-reference.aria.yml:15` 起为原型全局线路窗。 |
| 桌面 `D-H` | 动作 `:4`、`:6`、`:9`、`:12` 为工作站 → 线路与登录 → 默认线路 → 重新测速；`:13` 为可信指针。GET 为 `#59` 自有、`#60` 官方。 | `D-H/desktop-default-route-measured-app.aria.yml:36`：演示家庭服务器 **847.0 ms**、官方服务器 **438.3 ms**；`:37` 恢复「重新测速」。参考 `D-H/desktop-default-route-measured-reference.aria.yml:29` 起为原型全局线路窗。 |

## 已证差异与依赖

- **P1｜全局偏好仍耦合设备短效候选，需 UI 与共享线路模型协同。** 原型按来源形成独立列表（`P/js/core.js:35`、`:65`、`P/js/modal-route.js:34`、`:112`、`P/css/route.css:301`），设备只在可用时沿用全局手选的稳定线路 ID，点设备临时线路不回写全局（`P/js/page-device.js:25`、`:162`）。正式双端默认窗仍取 `projectLines()` 投影出的目标候选；没有可拨候选时，两张 `*-default-route-measured-pair.png` 上官方和自有来源只剩组头，HTTPS 读数另列；有可拨候选时，源码会显示「设备候选 · [设备名]」并用临时 `route_id` 作全局手选。`U/phone/business/PhoneRouteModals.kt:18`、`:27`、`U/desktop/business/DesktopRouteDialogs.kt:52`、`:62`、`U/integration/UiProjection.kt:33`。双端自动／手动读同一个 `connection.routes.selectedId`（`U/phone/PhoneModel.kt:274`、`:457`，`U/desktop/DesktopModel.kt:319`、`:454`），设备确认拨号也写它（`U/integration/UiActions.kt:68`、`:135`），刷新后的新 ID 不继承稳定偏好（`S/domain/Routes.kt:20`、`S/domain/ConnectionStore.kt:150`）。应分离稳定来源／配置偏好与限时拨号 ID，保留目标、授权和确认门槛。动态缺证：旧目标有可拨线路时打开全局窗、全局手选、换目标沿用及临时改选后的回填。
- **P3｜HTTPS 长名称折行，UI 可单改。** 两张完成态对图的「演示家庭服务器」在正式结果区折为两行，读数和名称都完整。原型服务器条目采用可伸缩主列（`P/js/modal-route.js:54`、`P/css/route.css:327`、`:332`），无单列 HTTPS 区；正式复用固定 72 dp 键列（`U/phone/PhoneComponents.kt:556`、`:564`，`U/desktop/DesktopModals.kt:160`、`:165`）。保留独立结果区，用匹配服务器名长度的列宽即可；不涉及测速逻辑。
- **P2｜离线状态说明与可选账号由数据决定，需目录协同。** `P-O/phone-device-official-phone-app.aria.yml:5`、`:6` 明确「不接收远程协助／设备离线」并保留第 7 行「设备详情」，`D-O/desktop-device-official-phone-app.aria.yml:26` 显示离线并禁用「文件传输」「观看模式」；参考 `P-O/phone-device-official-phone-reference.aria.yml:5`、`D-O/desktop-device-official-phone-reference.aria.yml:24` 是「没有允许屏幕共享」。原型 `P/js/page-device.js:77`、`P/js/desktop-pages.js:30` 用样例 `noShare`；正式 `U/integration/UiProjection.kt:20`、`U/integration/UiModelProjection.kt:25` 区分在线及 `acceptingSessions`，并对每条目录记录只投影一个来源，界面见 `U/phone/PhoneDevicePage.kt:134`、`U/desktop/DesktopDevicePage.kt:145`。不要把离线／拒接改写成未经证实的屏幕权限；多绑定需真实目录和候选，同一设备 ID 不跨来源借用线路。
- **P1｜正式路径、审批与媒体需引擎／平台协同。** `P/注意事项.md:70`、`:140`、`:143`、`:200` 与 `P/js/modal-misc.js:13` 区分官方不中转、自有中继及真实连接。正式官方失败提示在 `U/phone/business/PhoneRouteModals.kt:227`、`U/desktop/DesktopConnectModals.kt:218`，HTTPS 由 `S/domain/AccountStore.kt:271` 请求。官方样例止于 `unsupported`；Tailnet 候选 `path=unknown`、授权为夹具过期；域名为 `.invalid`。缺真实官方打洞失败、自建中继、Tailnet 伙伴批准与直连／DERP、真实媒体首帧或输入、原生 HTTPS 与证书验证。设备页次要入口也不可由主连接图代验：原型 `P/js/page-device.js:59`、`:156` 与 `P/js/desktop-pages.js:271` 可演示工具，正式 `U/phone/PhoneDevicePage.kt:100`、`U/desktop/DesktopDevicePage.kt:96` 把文件传输／终端等交给不支持提示。

## 关键动作及其他缺证

| 项目 | 原型与固定实现 | 尚需同版证据 |
| --- | --- | --- |
| 设备查询中取消 · P1 | `P/js/page-device.js:121`；`U/phone/PhoneModel.kt:385`、`U/desktop/DesktopModel.kt:535` → `U/integration/UiActions.kt:63` → `S/domain/ConnectionStore.kt:143`、`:163`。正式在目标匹配且查询中使旧一代结果失效。 | 两端未在慢查询中点「取消」；缺关窗后迟到候选不回填、不拨号的记录。 |
| 待批准时取消及失败窗直接关闭 · P1 | `P/js/modal-misc.js:43`、`:62`；`U/phone/PhoneModel.kt:345`、`:390`、`U/desktop/DesktopModel.kt:535`、`U/desktop/DesktopConnectModals.kt:220`、`:236` → `U/integration/UiActions.kt:141`。固定 `W/app/src/commonTest/kotlin/io/github/chenming0v0/oreach/domain/TailnetMediaConnectionTest.kt:97`、`:109` 是会话级用例。 | 「取消」和「关闭」均只有界面证据；已点的是失败后的「切换线路」。缺待批取消的同会话停机、关闭反馈和迟到批准隔离；失败窗直接关闭及键盘／外点退出也未采动作。具名窗定位不代替读屏焦点实测。 |
| 候选期限、过期后重查 · P1 | `P/js/page-device.js:100`、`:123`、`P/css/route.css:365`；`U/phone/business/PhoneRouteModals.kt:89`、`:116`、`U/desktop/DesktopConnectModals.kt:76`、`:99`、`U/integration/UiActions.kt:128`。固定 `W/app/src/commonTest/kotlin/io/github/chenming0v0/oreach/domain/TailnetMediaConnectionTest.kt:76` 单独覆写时间。 | 保持选线窗跨过候选期限后，缺「线路已过期」、按钮失效／0 次拨号、真实重查及新 ID 再确认。已证的会话授权失败不能代验。 |
| 候选比较与来源切换 · P2 | `P/js/page-device.js:22`、`:89`、`:104`、`P/css/route.css:352`；`U/integration/UiProjection.kt:56`、`U/phone/business/PhoneRouteModals.kt:103`、`U/desktop/DesktopConnectModals.kt:83`。 | 可拨用例每端只有一条；缺手点不同候选、同口径排序与最快标记、跨来源／传输路径的确认。服务器 HTTPS 不替代设备 RTT。 |
| 测速异常、过渡与连续动效 · P2 | `P/js/app.js:189`、`P/js/modal-route.js:68`、`P/css/pages.css:610`；`U/phone/business/PhoneRouteModals.kt:63`、`U/desktop/business/DesktopRouteDialogs.kt:92`、`U/desktop/DesktopConnectModals.kt:201`、`S/domain/AccountStore.kt:277`。 | 只见测速成功后恢复按钮；未取服务器失败或测速中即时反馈、完成提示的独立证据。`motion=still` 不能检验转圈与步骤切换的连续时序。 |
| 设备信息分支 · P2 | `P/js/page-device.js:128`、`P/css/components.css:374`；`U/phone/business/PhoneRouteModals.kt:156`、`:182`、`U/desktop/business/DesktopDeviceDialogs.kt:60`、`:82`。 | 未开两端离线信息窗，未验 Tailnet IP、重命名保存与回填；离线详情页的画面裁切、灰化没有实看。 |

## 结论

手机在线／离线两个设备名标题、手机 Tailnet 四组图及双端具名窗内两次确认、候选刷新与零真实媒体均已证；双端 HTTPS 动作与独立结果在夹具内成立。全局默认仍耦合设备短效候选，且双端查询中取消、待批取消、候选到期后禁拨与重查缺关键动作证据。

FAIL
