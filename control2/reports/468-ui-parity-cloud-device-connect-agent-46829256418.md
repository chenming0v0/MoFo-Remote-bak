# 490 / 468 · 双端设备详情、选线与连接独立复验

## 版本与证据索引

- 固定正式提交 `8c5bfd2016cb7e2e577b431453ef59eb27e9542b`，[Actions 46829256418 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46829256418/attempts/1)。证据根 `R` 为 `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46829256418`，`E` 为 `R/qa/test-results`。`R/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 与 16 组 `*-comparison.json:14` 的根提交、正式提交、run、attempt 一致，共享源摘要匹配构建清单第 837 行。静态校验了 16 个固定 Kotlin blob 及每组 36 个原型依赖的 SHA-256、双侧 ARIA 文件、PNG 文件头与尺寸。
- `P` = 唯一原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`W` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`S` = `W/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`，`U` = `S/ui`。正式源码和测试行号均取固定提交的 `git show`。`DTO #N` 指 `demo-dto.json` 数组中从 1 起的序号；动作行号指对应目录 `interactions.jsonl`。
- 实看 8 张 `*-pair.png`，左原型、右正式，均深色，手机单侧 390×844、桌面 1440×900：双端 `*-default-route-measured`、双端 `*-device-info`、`phone-device-official-workstation`、`phone-device-route-unavailable`、`desktop-tailnet-awaiting`、`desktop-tailnet-expired`。其余 8 组核同版语义、动作和元数据：双端首次默认窗、双端离线手机详情、桌面工作站详情／不可用选线、桌面 Tailnet 首选／重选。不用旧图补手机 Tailnet。

| 下文代号（均在 `E/` 下） | 用例目录 |
| --- | --- |
| `P-W`、`D-W` | `parity-scenes-phone-device-official-workstation`、`parity-scenes-desktop-device-official-workstation` |
| `P-O`、`D-O` | `parity-scenes-phone-device-official-phone`、`parity-scenes-desktop-device-official-phone` |
| `P-G`、`D-G` | `parity-scenes-phone-default-route-before-choosing-a-target`、`parity-scenes-desktop-default-route-before-choosing-a-target` |
| `P-H`、`D-H` | `parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device`、`parity-scenes-desktop-defa-7bca7-ers-after-browsing-a-device` |
| `P-T`、`D-T` | `parity-connect-phone-Tailn-e90a4--failure-and-explicit-retry`、`parity-connect-desktop-Tai-8d8fd--failure-and-explicit-retry` |

## 手机连接入口与唯一浏览器失败

- **手机在线预览入口已命名｜读屏修复已证。** 原型 `P/js/page-device.js:55`、`P/css/device.css:89` 的电源画面标「连接」；正式 `U/phone/PhoneDevicePage.kt:185` 给同一可点击画面设置 `Role.Button` 和名称。`P-W/phone-device-official-workstation-reference.aria.yml:5`、正式第 4 行同为 `button "连接"`；对图保留居中电源键，动作第 13、14 行由该按钮实际点进选线。`P-O/phone-device-official-phone-app.aria.yml:5` 也不再空名，读作「设备离线」。桌面对照 `P/js/desktop-pages.js:30`、`:60`、`P/css/desktop.css:335` 和 `U/desktop/DesktopDevicePage.kt:118`，`D-W/desktop-device-official-workstation-app.aria.yml:26`、原型第 24 行均有「进入桌面」，正式动作第 16、17 行点入选线。
- **手机 Tailnet 用例停在全局定位｜P1 取证阻断，只需改测试定位。** 静态解开 `R/qa/playwright-report/index.html` 内嵌报告：111 例中 110 符合预期，唯一 `unexpected` 是手机 Tailnet。`W/.github/ui-parity/parity-connect.spec.mjs:45` 已打开选线；第 49 行 `expect(control(page, '连接')).toBeEnabled()` 在整页命中两个按钮而报 `strict mode violation`。`P-T/failure.aria.yml:4` 是背景设备预览，第 11 行已出现具名的「远程控制 · 选择线路」，第 15 行是窗内确认；`error-context.md:18`、`:27`、`:35` 可交叉核查。原型分别定义预览及窗内动作（`P/js/page-device.js:57`、`:123`），正式对应 `U/phone/PhoneDevicePage.kt:190`、`U/phone/business/PhoneRouteModals.kt:132`；窗角色及名称见 `U/theme/PrototypeModal.kt:117`。背景仍在本次 ARIA 树内，键盘焦点及真实读屏操作未验；保留入口名称，改为在具名选线窗内断言并点击确认（同测试第 54、74 行也使用窗内作用域）。
- **手机 Tailnet 仅证到选线就绪。** `P-T/interactions.jsonl:22`、`:23` 是命中预览的真实点击；`DTO #29` 是预取，`#34` 返回该目标的新候选 `f1c4dae1…`，有效期 30,000 ms，失败快照两槽各 1 条可拨候选、查询和连接均不忙。全量 **0 次 `connect`**，没有窗内确认点击。报错早于 `parity-connect.spec.mjs:51`，所以 **`phone-tailnet-picker`、`phone-tailnet-awaiting`、`phone-tailnet-expired`、`phone-tailnet-reselect` 四组配对图和配对 ARIA 均缺**；选线有单侧失败 ARIA，等待、授权失败、切换及二次确认无手机运行证据。此次报错不能判为手机拨号失败。

## 两端设备页与选线

- **设备二级页及在线信息窗｜已证。** 四个工作站／离线手机场景动作第 4、5 行均真实进入设备页；`P-O/phone-device-official-phone-app.aria.yml:1` 保留返回、离线说明和「设备详情」，`D-O/desktop-device-official-phone-app.aria.yml:22` 保留主设备页和禁用的文件传输／观看模式。原型 `P/js/page-device.js:44`、`:77`、`P/css/device.css:51`、`P/js/desktop-pages.js:24`、`P/css/desktop.css:313`、`P/注意事项.md:15`；正式 `U/phone/PhoneDevicePage.kt:48`、`:133`、`U/desktop/DesktopDevicePage.kt:48`、`:113`。双端信息窗图的设备名、`Windows · 在线`、完整 64 字符 ID、`绑定账号 1`、官方标签及「重命名／完成」齐全，ID 折行不同且内容完整。`P-W` 的 `phone-device-info-app.aria.yml:11`、参考第 12 行起，真实动作第 7、10 行；`D-W` 的 `desktop-device-info-app.aria.yml:34`、参考第 32 行起，真实动作第 7、10、13 行。原型 `P/js/page-device.js:128`、`P/css/components.css:374`；正式 `U/phone/business/PhoneRouteModals.kt:146`、`U/desktop/business/DesktopDeviceDialogs.kt:55`。离线画面裁切与色调未实看。
- **设备候选归属和不可拨保护｜两端已证。** `P-W DTO #55`、`D-W #62` 均返回自有 `device_offline` 和官方 `unsupported`；当前工作站绑定官方，本窗仅保留对应来源，完整显示「当前引擎尚未实现这项能力。」、提供「重新查询」并禁用窗内「连接」，两组 0 次 `connect`。手机不可用对图中原因正常折行；`*-device-route-unavailable-app.aria.yml` 手机第 11、桌面第 34 行起可核。参考 ARIA 手机第 12、桌面第 32 行起为无示例线路的「未登录／去登录」回退，条件不同，不能当同候选图。原型 `P/js/page-device.js:89`、`:100`、`P/css/route.css:337`；正式 `U/phone/business/PhoneBusinessContract.kt:11`、`U/phone/business/PhoneRouteModals.kt:82`、`U/phone/business/PhoneModalParts.kt:165`、`U/desktop/DesktopConnectModals.kt:66`、`:164`。此处未实际点击「重新查询」。

## 全局默认线路与 HTTPS 重测

- **旧设备无线路提示已移除｜双端所测场景已证。** 首次打开的 `P-G/phone-default-route-app.aria.yml:14`、`D-G/desktop-default-route-app.aria.yml:31`，以及浏览后重测的 `P-H`、`D-H`，均无「当前设备暂无可用线路，请重新查询」「目标未在线等待连接」或「先在设备页选择目标，再查询候选线路」。两张完成态实图中，通用说明「连接设备前，可在设备页查询并选择线路」与独立「服务器 HTTPS 测速」分开；设备空态仍在设备选线窗。原型 `P/js/modal-route.js:34`、`:64`、`P/css/route.css:290`、`P/注意事项.md:151`；正式 `U/integration/UiProjection.kt:87`、`U/phone/business/PhoneRouteModals.kt:56`、`U/desktop/business/DesktopRouteDialogs.kt:84`。这四组两槽可拨候选数均为 0；有可用旧候选时走不同分支，见差异 1。
- **两端各完成两次服务器级 GET｜夹具内动作、响应、结果已证。** 原型 `P/js/modal-route.js:64`、`P/js/core.js:35`、`P/js/app.js:189` 在全局线路内模拟重采样；正式单列 HTTPS 结果，不用设备 RTT 当服务器读数。正式返回接线 `U/phone/PhoneDevicePage.kt:58` → `U/phone/PhoneModel.kt:373`（原型 `P/js/page-device.js:151`）；重测 `U/phone/business/PhoneRouteModals.kt:57`、`U/desktop/business/DesktopRouteDialogs.kt:85` → `U/integration/UiActions.kt:78` → `S/domain/AccountStore.kt:271`；结果只投影 `LatencyTarget.Server`（`U/integration/UiProjection.kt:93`）。

| 端 | 可信点击及该组 DTO | 完成态本轮 ARIA |
| --- | --- | --- |
| 桌面 `D-H` | 动作第 4、6、9、12 行：工作站 → 线路与登录 → 默认线路 → 重新测速；第 13 行可信 `pointerdown`。唯一设备查询 `#34`；重测 `#55` 自有、`#56` 官方。 | `desktop-default-route-measured-app.aria.yml:36`：演示家庭服务器 `352.1 ms`、官方服务器 `373.1 ms`；第 37 行可重新测速。原型 `desktop-default-route-measured-reference.aria.yml:29` 起为默认窗。 |
| 手机 `P-H` | 动作第 4、7、9、12、15 行：工作站 → **返回** → 服务器 → 默认线路 → 重新测速；第 8、16 行可信 `pointerdown`。唯一设备查询 `#33`；重测 `#55` 自有、`#57` 官方。 | `phone-default-route-measured-app.aria.yml:19`：演示家庭服务器 `352.2 ms`、官方服务器 `359.9 ms`；第 20 行可重新测速。原型 `phone-default-route-measured-reference.aria.yml:15` 起为默认窗。 |

四条请求均为 `GET /v0/capabilities`，每端分别发给 `https://home.preview.example.invalid`、`https://official.preview.example.invalid`，请求字段只有 `method`、`path`、`url`，均收到 `{}`。两组重测全量各 0 次 `connect`，无额外 `routes`。见 `W/.github/ui-parity/parity-scenes.spec.mjs:43`、`:55`、`:62`；`W/.github/ui-parity/install-fixtures.py:37` 注入 350 ms 延时及空 JSON，上述读数是夹具耗时。

## 桌面 Tailnet 进度、失败与重试

- **等待和失败四步布局｜桌面已证，手机缺证。** `D-T` 两张实图都有完成勾、当前环或失败叉、余下步骤及底部按钮；失败图有红色提示卡。正式 `desktop-tailnet-awaiting-app.aria.yml:31` 读到「等待伙伴批准／取消」，`desktop-tailnet-expired-app.aria.yml:31` 读到「会话授权已过期，请刷新线路并重新申请。／关闭／切换线路」。`DTO #42` 为 `media_pending`，`#43` 为 `pending`，`#57` 首次为 `expired`、`media_terminated`，失效图元数据两槽均 `authorization_expired`；这是**会话授权**，不是选线候选 30 秒后过期。参考 `*-awaiting-reference.aria.yml:29`、`*-expired-reference.aria.yml:29` 的 WireGuard 阶段和官方打洞提示是测试强设原型阶段及失败（`W/.github/ui-parity/parity-connect.spec.mjs:58`、`:67`）；正式阶段跟随连接／媒体状态，不把 Tailnet 审批过期说成官方打洞失败。原型 `P/js/modal-misc.js:13`、`:29`、`P/css/pages.css:571`、`:639`、`P/注意事项.md:200`；正式 `U/integration/UiModelProjection.kt:109`、`U/desktop/DesktopModel.kt:585`、`U/desktop/DesktopConnectModals.kt:174`、`U/phone/PhoneModel.kt:489`、`U/phone/business/PhoneRouteModals.kt:205`。
- **切换线路不自动拨，第二次显式确认用新候选｜桌面已证。** `D-T/interactions.jsonl:25`、`:28`、`:31` 依次为「连接 → 切换线路 → 连接」，第 26、29、32 行是可信指针事件。`DTO #28` 仅预取；`#36` 候选 `e902d652…` → `#42 connect`；`#64 tailnet_media(cancel)` 对应第一次会话 → `#65 routes` 刷新出 `b0ac0637…` → `#73 connect` 用新 ID。两次均为 `demo-tailnet-peer`，`user_confirmed=true`，各候选的 `expires_at - generated_at` 为 30,000 ms。`desktop-tailnet-picker-app.aria.yml:31`、`desktop-tailnet-reselect-app.aria.yml:31` 各有 1 条「可连接 · 30 秒内有效」和可用确认，双槽 `dialable_line_count=1`；对应原型 ARIA 第 29 行起是同一单候选选线结构。固定测试第 73 行在二次点击前断言只有 1 次拨号；全量 2 次 `connect`、0 次 `media`／`input`。验证重新发现和确认；候选始终是 Tailnet，未切换来源或传输路径。原型 `P/js/modal-misc.js:130`、`P/js/page-device.js:163`、`P/css/route.css:352`；正式 `U/desktop/DesktopModel.kt:571`、`U/desktop/DesktopConnectModals.kt:115`、`:219`、`U/phone/PhoneModel.kt:507`、`U/phone/business/PhoneRouteModals.kt:232`；共享 `U/integration/UiActions.kt:120`、`:142` 先释放、再发现，显式确认后才允许拨号。

## 可修产品差异（2 项）

1. **两端默认线路仍依赖短效设备候选｜P1，需 UI 与共享线路模型。** 原型按来源生成独立于设备的全局列表，手选保存稳定线路 ID；设备只在同源可达时沿用，临时选线不改全局（`P/js/core.js:35`、`:65`、`P/js/modal-route.js:112`、`P/js/page-device.js:25`、`:163`、`P/css/route.css:352`、`P/注意事项.md:151`）。正式全局窗仍读设备限定的 `projectLines()`；无可拨候选时，实图中已登录组只剩标题，服务器读数另列；有候选时源码会显示「设备候选 · ${it.name}」并将该设备临时候选列在全局窗。`U/phone/business/PhoneRouteModals.kt:18`、`:27`、`U/desktop/business/DesktopRouteDialogs.kt:52`、`:62`、`U/integration/UiProjection.kt:33`。两端自动／手动均读 `connection.routes.selectedId`（`U/phone/PhoneModel.kt:274`、`:457`、`U/desktop/DesktopModel.kt:319`、`:454`）；拨号也写同一字段（`U/integration/UiActions.kt:68`、`:135`），刷新后的新 ID 不继承旧选择（`S/domain/Routes.kt:20`、`S/domain/ConnectionStore.kt:150`、固定 `W/app/src/commonTest/kotlin/io/github/chenming0v0/oreach/domain/RealRoutesTest.kt:56`）。旧设备**不可用提示**已修，独立的全局偏好未落地。应以稳定来源或真实线路配置保存偏好，与限时拨号 ID 分开，保留目标、授权和再次确认门槛。四组全局图均无可拨候选，有可用旧候选时是否串入的场景仅有源码；缺手选、换目标及跨目标保留偏好的动作。
2. **手机在线／离线详情标题没有标题语义｜P3，单改 UI。** 原型 `P/js/page-device.js:52` 是 `<h2>`，`P/css/device.css:34` 定义标题样式；正式 `U/phone/PhoneDevicePage.kt:69` 仅绘制名称。`P-W/phone-device-official-workstation-reference.aria.yml:3` 与 `P-O/phone-device-official-phone-reference.aria.yml:3` 是二级标题，两组正式第 2 行均是合并的状态和普通文本。画面上名称存在，读屏按标题跳转无法以设备名为标题定位；与已修的「连接」按钮名称无关。桌面正式有标题（`U/desktop/DesktopDevicePage.kt:71`）。

## 证据缺口（7 类）

1. **手机 Tailnet 四个场景｜P1。** 全局同名定位在首张图前阻断，见上方错误与四组清单（`P/js/page-device.js:57`、`:123`，`U/phone/business/PhoneRouteModals.kt:132`、`:205`，`W/.github/ui-parity/parity-connect.spec.mjs:49`）；补具名窗内定位后需同版采图、双侧语义及两次确认的 DTO。
2. **线路查询中取消｜P1。** `P/js/page-device.js:121` 是关窗；正式 `U/phone/PhoneModel.kt:389`、`U/desktop/DesktopModel.kt:535` → `U/integration/UiActions.kt:63` → `S/domain/ConnectionStore.kt:143` 仅在匹配目标且查询中使旧结果失效。两端候选用例只证到查询完成和「取消」入口，缺慢查询中真实点取消、关窗和迟到结果不回填／不拨号的证据。
3. **待伙伴批准时点击取消｜P1。** 原型 `P/js/modal-misc.js:43`、`:62` 关窗后停止推进；正式 `U/phone/PhoneModel.kt:345`、`:390`、`U/desktop/DesktopModel.kt:535`、`U/integration/UiActions.kt:141` 触发停机。固定 `W/app/src/commonTest/kotlin/io/github/chenming0v0/oreach/domain/TailnetMediaConnectionTest.kt:97`、`:109` 有会话级取消与迟到批准隔离用例，未证明本轮 UI 关停。`D-T DTO #64` 是失败后点**切换线路**清理旧会话；没有等待时点击「取消」并核对同一会话停止、界面反馈和零媒体启动的双端证据。
4. **候选过期禁拨、重查后再确认｜P1。** 原型的可用性与禁用按钮见 `P/js/page-device.js:100`、`:121`、`P/css/route.css:365`；正式 `U/phone/business/PhoneRouteModals.kt:88`、`:116`、`U/desktop/DesktopConnectModals.kt:76`、`:99`、`U/integration/UiActions.kt:120` 有时限门控；固定 `S/domain/RouteDiscovery.kt:47` 与上述 `TailnetMediaConnectionTest.kt:76` 分别定义和测试 30 秒期限。此次只证到时限文案、DTO 和**授权**过期；未保持选线窗跨过候选期限，再验证按钮禁用／无拨号、真实重查和新候选确认。
5. **多候选的手选、最快标签及分组｜P2。** 原型 `P/js/page-device.js:22`、`:89`、`:104`、`P/css/route.css:352`；正式 `U/integration/UiProjection.kt:56`、`U/phone/business/PhoneRouteModals.kt:103`、`U/desktop/DesktopConnectModals.kt:83`。两端可拨场景仅一条，没有实际点另一候选或对多条同口径读数排序；也缺默认手选跨目标应用的动作。服务器 HTTPS 报数不等于同口径设备线路样本。
6. **HTTPS 测速过程、失败和连续动效｜P2。** 原型 `P/js/app.js:189`、`P/js/modal-route.js:68`、`P/css/pages.css:610`；正式 `U/phone/business/PhoneRouteModals.kt:62`、`U/desktop/business/DesktopRouteDialogs.kt:91`、`U/desktop/DesktopConnectModals.kt:181`、`S/domain/AccountStore.kt:277`。两端均只采成功完成态，未采「测速中…」、单服务器失败或完成提示；`motion=still` 的静帧不能验证转圈、弹窗和进度阶段的连续过渡。
7. **设备详情分支｜P2。** 原型 `P/js/page-device.js:128`、`P/css/components.css:374`；正式 `U/phone/business/PhoneRouteModals.kt:146`、`:182`、`U/desktop/business/DesktopDeviceDialogs.kt:55`、`:82`。只有在线官方信息窗打开和完成；离线信息窗、Tailnet IP、重命名保存和回填缺动作证据。

## 业务与平台依赖（2 类）

- **目录与真实线路数据｜P2，不应只改 UI。** 离线设备原型样例标「没有允许屏幕共享」，本版手机报「不接收远程协助」、桌面报「设备离线」（`P-O` 正式 ARIA 第 4 行／原型第 5 行，`D-O` 正式第 26 行／原型第 24 行）。基准 `P/js/page-device.js:77`、`P/js/desktop-pages.js:30`，正式 `U/integration/UiProjection.kt:20`、`U/integration/UiModelProjection.kt:25`、`U/phone/PhoneDevicePage.kt:135`、`U/desktop/DesktopDevicePage.kt:145`：目录 `acceptingSessions` 和在线状态不同于屏幕共享许可；当前每条目录记录只投影一个账号来源。多绑定、独立配置及路径切换需真实目录、线路和可比延迟样本，不能改文案冒充权限或把其他 profile 的候选借来拨号。
- **网络、审批与媒体｜P1，需引擎／平台。** `P/注意事项.md:140`、`:200`、`P/js/modal-misc.js:13` 的官方不中转、自建中继及真实会话需独立取证；正式官方提示在 `U/phone/business/PhoneRouteModals.kt:227`、`U/desktop/DesktopConnectModals.kt:218`；门控及 HTTPS 见 `U/integration/UiActions.kt:78`、`:120`、`S/domain/AccountStore.kt:271`。本包官方候选止于 `unsupported`，Tailnet 是模拟申请过期，HTTPS 是夹具响应。缺真实官方打洞失败、自建中继、伙伴实际批准、原生 HTTPS／拨号、媒体首帧或输入证据。

## 结论

手机在线连接入口已具名，双端旧设备不可用空态在所测全局窗中消失，双端各两次 HTTPS 请求及独立结果已证，桌面换线后二次确认已证。两端全局偏好仍耦合短效候选；手机 Tailnet 被测试定位阻断，双端查询和待批取消、候选过期后禁拨与重查缺关键动作证据。

FAIL
