# 468 · 双端设备详情、选线与连接云端复验

## 版本与取证

- 复验固定正式提交 `0dd46d98de7f4d3bf05fc26deea8a1810b1ed028`，[Actions 46824411351 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46824411351/attempts/1)，构建根 `26f8ed5e1b755590396419755c06aa63ce54fc5a`。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 与本区 20 个 `*-comparison.json:14` 的提交、run、attempt、共享源摘要一致；`build/diagnostics/build.log:113` 为 `BUILD SUCCESSFUL`。核对了 17 个正式 Kotlin 文件的固定 Git blob 哈希、每组 15 个原型依赖的哈希、PNG 文件头与尺寸及双侧 ARIA 文件的存在性。
- `P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`，原始 JS、CSS 与 `注意事项.md` 为唯一基准。`W` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，`S` = `W/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`，`U` = `S/ui`；全部正式源码及覆盖层行号取固定提交的 `git show`。`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46824411351/qa/test-results`；DTO `#N` 为数组中从 1 起的序号。
- 实看 6 张 `-pair.png`（左原型、右正式）：`desktop-default-route-measured`、`phone-default-route-measured`、`desktop-device-info`、`phone-device-info`、`phone-device-route-unavailable`、`desktop-tailnet-expired`。均为深色，单侧桌面 1440×900、手机 390×844。其余 14 组以同版 ARIA、DTO、动作与 comparison 状态为依据：双端工作站／离线手机详情 4 组、无目标默认线路 2 组、桌面不可用选线 1 组、其余 Tailnet 状态 7 组。

## HTTPS 重测：双端动作与完成态已证

| 端与证据组（`E/` 下） | `interactions.jsonl` | `demo-dto.json` | 完成态 |
| --- | --- | --- | --- |
| 桌面 `parity-scenes-desktop-defa-7bca7-ers-after-browsing-a-device` | 第 4、6、9、12 行：工作站 → 线路与登录 → 默认线路 → 重新测速；第 13 行为可信 `pointerdown` | `#34` 是浏览时唯一的 `routes`；测速 `#55` 自有、`#56` 官方 | `desktop-default-route-measured-app.aria.yml:33`：演示家庭服务器 `352.3 ms`、官方服务器 `351.9 ms`；第 36 行按钮恢复「重新测速」。 |
| 手机 `parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device` | 第 4、7、9、12、15 行：工作站 → **返回** → 服务器 → 默认线路 → 重新测速；第 8、16 行对应可信 `pointerdown` | `#33` 是浏览时唯一的 `routes`；测速 `#55` 自有、`#57` 官方 | `phone-default-route-measured-app.aria.yml:16`：演示家庭服务器 `352.3 ms`、官方服务器 `352.0 ms`；第 19 行按钮恢复「重新测速」。 |

- 两端各有两次不同 URL 的 `GET /v0/capabilities`：`https://home.preview.example.invalid` 与 `https://official.preview.example.invalid`，四条 DTO 均有夹具响应 `{}`，且请求不带设备 ID；两组全量 DTO 均为 0 次 `connect`，没有重测后新增的候选查询。`W/.github/ui-parity/parity-scenes.spec.mjs:43` 在点击前后核对新增响应数及无拨号，覆盖层 `W/.github/ui-parity/install-fixtures.py:37` 对 GET 注入 350 ms 延时及空 JSON；结果证明 UI 动作、请求口径与反馈链路，数值为夹具耗时。
- 两张完成态均在弹窗内独立显示「服务器 HTTPS 测速」和两条读数，旧 `device_offline`／`unsupported` 候选行未显示在结果区。原型 `P/js/modal-route.js:64`、`P/js/app.js:189` 模拟重采样与完成提示，测速对象按 `P/js/core.js:35` 的全局线路列表；正式手机 `U/phone/business/PhoneRouteModals.kt:55`、桌面 `U/desktop/business/DesktopRouteDialogs.kt:83` 分区展示，`U/integration/UiProjection.kt:95` 限 `LatencyTarget.Server`，`U/integration/UiActions.kt:78` → `S/domain/AccountStore.kt:271` 对各服务器计时。手机返回接线为 `U/phone/PhoneDevicePage.kt:56` → `U/phone/PhoneModel.kt:373`（原型 `P/js/page-device.js:151`）。

## 设备详情与设备选线

- **工作站设备信息窗｜本例对齐。** 实看两张 `*-device-info-pair.png`：设备名、`Windows · 在线`、完整 64 字符设备 ID、`绑定账号 1`、官方标签与「重命名／完成」一致；长演示 ID 的折行位置不同，内容完整。桌面 `parity-scenes-desktop-device-official-workstation/desktop-device-info-app.aria.yml:36`（原型第 33 行），该组 `interactions.jsonl:7`、`:10`、`:13` 为更多 → 设备详情 → 完成；手机对应 `parity-scenes-phone-device-official-workstation/phone-device-info-app.aria.yml:13`（原型第 13 行），动作第 7、10 行为更多 → 完成。基准 `P/js/page-device.js:128`、`P/css/components.css:374`；正式 `U/phone/business/PhoneRouteModals.kt:145`、`U/desktop/business/DesktopDeviceDialogs.kt:50`。
- **在线／离线二级页｜入口与主体已证。** `parity-scenes-{desktop,phone}-device-official-{workstation,phone}` 的 `interactions.jsonl:4` 都实际点击了相应设备并有第 5 行可信指针事件；同名 `*-app.aria.yml` 与 `*-reference.aria.yml` 出现设备名状态和详情控件，没有把主页当详情。工作站有在线画面入口，离线手机仍可看详情；桌面离线的文件传输、观看模式均禁用（正式 ARIA 第 22–29 行），手机有返回、离线说明和竖版「设备详情」（正式 ARIA 第 1–6 行）。基准 `P/js/page-device.js:44`、`:77`、`P/css/device.css:51`、`P/js/desktop-pages.js:24`；正式 `U/phone/PhoneDevicePage.kt:45`、`:132`、`U/desktop/DesktopDevicePage.kt:48`、`:113`。离线画面的色调、裁切未实看。
- **不可用候选｜两端保留原因和重查，不可拨。** 上述工作站组在完成设备信息窗后再从画面打开选线（桌面动作第 16 行、手机第 13 行）。设备查询返回两种不可用候选：自建 `device_offline` 与官方 `unsupported`（最后一次查询桌面 `#62`、手机 `#55`）；当前目标只绑定官方，所以选线保留官方候选与完整「当前引擎尚未实现这项能力。」、提供「重新查询」，禁用「连接」，两组均无 `connect`。手机 `phone-device-route-unavailable-pair.png` 可见原因换行未裁掉（正式 ARIA 第 13–17 行）；桌面 `desktop-device-route-unavailable-app.aria.yml:36` 至第 39 行为同分支语义证据。图左及双端原型 ARIA 是无示例线路时的「未登录／去登录」回退，条件不同，不把这一对图当同候选视觉对齐。原型 `P/js/page-device.js:89`、`:104`、`P/css/route.css:337`；正式 `U/phone/business/PhoneBusinessContract.kt:11`、`U/phone/business/PhoneRouteModals.kt:81`、`U/phone/business/PhoneModalParts.kt:165`、`U/desktop/DesktopConnectModals.kt:66`、`:145`、`:164`。

## 连接、失败与换线：双端二次确认已证

- 桌面 `E/parity-connect-desktop-Tai-8d8fd--failure-and-explicit-retry`、手机 `E/parity-connect-phone-Tailn-e90a4--failure-and-explicit-retry` 各有 `*-tailnet-{picker,awaiting,expired,reselect}-comparison.json` 与双侧 ARIA。两端 `interactions.jsonl:25`、`:28`、`:31` 都是「连接 → 切换线路 → 连接」，每次紧随可信 `pointerdown`。`picker` 与第二次确认前的 `reselect` 两槽各为 1 条可拨候选且 `routes_busy=false`、`connection_busy=false`；两次 `*-app.aria.yml` 均可读「可连接 · 30 秒内有效」与可用「连接」（桌面第 34–36 行、手机第 14–16 行）。候选 `expires_at - generated_at` 两端均为 30,000 ms；原型用静态可用性，正式按真实有效期校验（`P/js/page-device.js:25`、`:100`、`P/css/route.css:337`；`S/domain/RouteDiscovery.kt:47`、`U/phone/business/PhoneRouteModals.kt:86`、`U/desktop/DesktopConnectModals.kt:69`）。

| 端 | 第一次确认用的候选 | 切换线路后、第二次确认前 | 第二次确认 |
| --- | --- | --- | --- |
| 桌面 | `#34 routes` → `a6d47182…`，`#42 connect` 使用同 ID | `#63 tailnet_media(cancel)` 指向第一次的会话；`#64 routes` 返回 `2ca8884b…` | `#72 connect` 使用 `2ca8884b…` |
| 手机 | `#34 routes` → `e5a3cb05…`，`#40 connect` 使用同 ID | `#63 tailnet_media(cancel)` 指向第一次的会话；`#64 routes` 返回 `04e4c4d4…` | `#72 connect` 使用 `04e4c4d4…` |

- 两端各另有 `#29 routes` 预取，未用于拨号；两端在全量 DTO 各仅两条 `connect`，目标始终为 `demo-tailnet-peer`，两次均 `user_confirmed=true`。固定用例在重选截图后、第二次点击前确认总数仍为 1（`W/.github/ui-parity/parity-connect.spec.mjs:69`）；证据只显示新候选 ID 和重新确认，未发生不同来源或传输路径之间的切换。原型 `P/js/modal-misc.js:130`、`P/js/page-device.js:163`；正式 `U/phone/PhoneModel.kt:507`、`U/phone/business/PhoneRouteModals.kt:131`、`:231`，`U/desktop/DesktopModel.kt:571`、`U/desktop/DesktopConnectModals.kt:115`、`:219`；共享 `U/integration/UiActions.kt:120`、`:142` 先释放、后发现、只在明确确认且候选与目标相符时拨号。
- **等待与失败｜四阶段轮廓、警告和按钮已证。** 两端首次连接响应为 `media_pending`；`tailnet_media(get)` 从 `pending` 变为 `expired/media_terminated`（均首见 `#56`），`expired` comparison 两槽是 `authorization_expired`，不同于选线候选的 30 秒期限。`*-tailnet-awaiting-app.aria.yml` 有「等待伙伴批准／取消」（桌面第 33–34 行、手机第 13–14 行），`*-tailnet-expired-app.aria.yml` 有「会话授权已过期，请刷新线路并重新申请。／关闭／切换线路」（桌面第 33–35 行、手机第 13–15 行）。桌面失败实图仍有完成行绿勾、失败行红叉和红色提示卡，四步结构与原型一致；原型夹具是 `stage: 1` 后强置 `fail`，显示「建立 WireGuard 隧道」失败和通用官方打洞提示，正式错误跟随夹具的授权状态，不能套用官方打洞文案。基准 `P/js/modal-misc.js:13`、`:29`、`P/css/pages.css:571`、`:639`、`P/注意事项.md:200`；正式 `U/integration/UiModelProjection.kt:109`、`U/phone/business/PhoneRouteModals.kt:204`、`U/desktop/DesktopConnectModals.kt:174`、`:214`；强置失败见 `W/.github/ui-parity/parity-connect.spec.mjs:58`。

## UI 实差

- **双端默认线路残留上次设备的空态｜一眼可见｜可单改 UI。** 按上表浏览工作站、离开详情并重测，`*-default-route-measured-pair.png` 右侧在专用 HTTPS 结果上方仍写「当前设备暂无可用线路，请重新查询」，窗内却只有服务器「重新测速」，无法按提示重查设备；左侧按全局来源展示，与上次设备无关。正式 ARIA 桌面第 33 行、手机第 16 行直接同屏读出设备空态与两条成功读数；未选设备的 `*-default-route-app.aria.yml` 同位置则写「先在设备页选择目标，再查询候选线路」。基准 `P/js/modal-route.js:34`、`P/js/core.js:35`、`P/css/route.css:290`、`P/注意事项.md:151`；正式 `U/desktop/business/DesktopRouteDialogs.kt:52`、`:83`、`U/phone/business/PhoneRouteModals.kt:18`、`:55` 和 `U/integration/UiProjection.kt:87`。保留独立 HTTPS 结果，将目标设备空态／重查提示留在设备选线窗；仅过滤不可用行不够。
- **双端默认手选仍绑定设备候选 ID｜源码确认，运行缺对应场景｜界面状态需和线路模型对齐。** 原型以稳定全局线路 ID 保存手选；设备只在能到达时沿用，临时选线不改全局设置（`P/js/modal-route.js:112`、`P/js/core.js:35`、`P/js/page-device.js:25`、`:163`）。正式默认窗的列表来自 `projectLines()` 投影的当前目标，再过滤为可用候选；双端的「自动／手动」读 `connection.routes.selectedId`，本次「连接」也写同一字段。浏览到仍有可用候选的目标时，该候选可出现在全局弹窗；更换或刷新目标后，新候选 ID 不会沿用旧手选。见 `U/integration/UiProjection.kt:33`、`U/phone/PhoneModel.kt:275`、`:452`、`U/desktop/DesktopModel.kt:320`、`:448`、`U/integration/UiActions.kt:68`、`:135`、`S/domain/ConnectionStore.kt:150`、`S/domain/Routes.kt:20`。当前默认线路四组的 `dialable_line_count` 均为 0，未拍到可用旧候选或手选回填；应分离来源偏好与短效拨号 ID，维持拨号确认与授权门控。
- **手机在线详情的预览连接按钮无名称｜读屏明显｜可单改 UI。** 进「演示工作站」，`phone-device-official-workstation-reference.aria.yml:5` 为「连接」，正式 `phone-device-official-workstation-app.aria.yml:4` 仅 `button`；该组 `interactions.jsonl:13` 的实际选线点击目标也无文案或标签。电源图和命中区存在，但读屏不能辨认主操作。基准 `P/js/page-device.js:55`、`P/css/device.css:51`；正式 `U/phone/PhoneDevicePage.kt:173` 在 `clickable` 预览上未提供名称，图标只在绘制层。离线手机预览同样为空名（正式 ARIA 第 5 行），状态文案应随可用性一起对读屏可辨。

## 缺证与协同

- **查询中取消、等待中取消、候选到期后的禁止与重查｜关键动作缺证。** 本轮 Tailnet 组的「取消」只有等待／选线 ARIA 和静帧；`#63` 是切换线路触发的旧会话取消，不是点击「取消」。也未等待一个已展示候选过了 30 秒再点连接、重查；授权过期图不能替代。源码已区分选线 `CancelDiscovery` 与进度 `Stop`：`U/phone/PhoneModel.kt:385`、`U/desktop/DesktopModel.kt:535`、`U/integration/UiActions.kt:63` 及 `S/domain/ConnectionStore.kt:143`（仅目标匹配且在查时使旧结果失效）；连接取消和限时重查仍需同端的点击、关闭／停机反馈与查询／拨号日志。基准 `P/js/page-device.js:100`、`:121`、`P/js/modal-misc.js:43`、`:62`，正式过期提示 `U/phone/business/PhoneRouteModals.kt:115`、`U/desktop/DesktopConnectModals.kt:99`。
- **重测过渡与多候选选择｜未覆盖。** 双端只记录启动前、成功完成后的界面状态和成功响应；没有失败服务器样本、瞬时「测速中…」或完成提示条的独立证据。Tailnet 每端只有一条候选，没点候选行、没验证不同来源手选或「最快」标签／读数样式；正式 `U/integration/UiProjection.kt:56` 要求至少两条同口径有效样本，不能用混合的服务器 HTTPS 与设备延迟代验（基准 `P/js/app.js:189`、`P/js/modal-route.js:68`、`P/js/page-device.js:89`、`P/css/route.css:352`；正式 `U/phone/business/PhoneRouteModals.kt:62`、`:108`、`U/desktop/business/DesktopRouteDialogs.kt:90`、`U/desktop/DesktopConnectModals.kt:94`）。
- **离线信息窗、Tailnet IP、重命名保存｜未取证。** 实际开关信息窗只在在线官方工作站，各端离线仅取二级页语义。原型 `P/js/page-device.js:128` 依数据展示 `Tailnet IP` 或设备 ID，重命名为占位；正式 `U/phone/business/PhoneRouteModals.kt:149`、`:185`、`U/desktop/business/DesktopDeviceDialogs.kt:54`、`:77` 已区分地址和设备 ID、接编辑保存，不能由「完成」动作代验这些分支。
- **远端目录／引擎／平台协同。** 离线手机正式说明「不接收远程协助」并提示重新上线（桌面画面显示「设备离线」），原型静态样例标「没有允许屏幕共享」（双端 `*-device-official-phone-*.aria.yml`），显著差别来自目录 `accepting` 与共享许可语义不同；不能把前者画成未经确认的权限状态。原型 `P/js/page-device.js:77`、`P/js/desktop-pages.js:30`，正式 `U/integration/UiModelProjection.kt:25`、`U/phone/PhoneDevicePage.kt:132`、`U/desktop/DesktopDevicePage.kt:145`。本包也没有同一触发条件的官方真实打洞失败、自建真实中继、伙伴实际批准、原生 HTTPS 或拨号证据：官方样例止于 `unsupported`，Tailnet 样例止于模拟授权失败／二次请求。官方不中转提示已在正式失败分支接入（`U/phone/business/PhoneRouteModals.kt:226`、`U/desktop/DesktopConnectModals.kt:218`），不能用 Tailnet 图验收该提示或用夹具证明网络能力。

## 结论

双端服务器级 HTTPS 重测和换线后二次确认在本次夹具内成立；默认线路仍把上次设备状态带入全局弹窗，手机主连接入口读屏无名，且双端候选到期后禁拨与两类取消缺动作证据。

FAIL
