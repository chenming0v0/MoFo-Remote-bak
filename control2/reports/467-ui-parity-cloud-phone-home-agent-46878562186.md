# 467 · 手机四个主页独立复验

手机已用点按取证确认 Tailnet 非空默认线路卡显示实际查得的候选，打开设备再返回服务器页的过程中没有拨号。最近连接回填伙伴 ID、取消收藏后的空态、横屏滚动续载也有同版证据。整区未达验收口径。最近连接的线路在正式截图中被长 ID 挤出，收藏空态的布局与原型有差异，浏览器读屏缺少底栏导航地标。非空默认线路卡的有效延迟读数与折线仍缺证。

## 范围与版本

- 采用任务 519、514、467、466 的口径。覆盖我的设备、远程协助、服务器、我的及各自独有的弹窗。共用选线只核主卡入口、服务器 HTTPS 测量及设备候选之间的区别。登录和账号弹窗取与主页衔接的状态。二级设备详情、扫码、引导和会话归各自分区。
- `P` 为 `C:/Users/HEI/Desktop/MoFo-Remote(3)`。`R` 为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，`F` 和 `D` 分别为 `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui` 和 `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain`。正式源码、云端用例及夹具均取 `git show daa4971fc3a1ee72a09606286aa45a89dbe6a6d6:<文件>`。证据短名在本图包的 `qa/test-results` 下查找。
- `build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 与纳入复验的 41 组对照和正式元数据一致，正式提交及 gitlink 均为 `daa4971fc3a1ee72a09606286aa45a89dbe6a6d6`，运行 `46878562186`、attempt 1。原型清单的 36 项在本地逐字节核对哈希一致，正式 33 个相关 Git blob 与构建清单逐项一致。原型《注意事项》直接以本地只读原件核对。
- 实看 32 组主矩阵、9 组专项的原型／正式合图，并看服务器空卡差异图及原始 PNG 像素。41 组均有原图、正式图、差异图、合图、双侧 ARIA 和正式状态。合图两半与独立 PNG 像素相同。手机竖屏单图为 `390×844`，横屏为 `844×390`。已有浏览器报告是 130 项通过，视觉按实图各自判定。以下命中来自既有云端 `interactions.jsonl` 及同内容附件，坐标均为 Canvas 视口像素。

## 默认线路卡

| 已验状态 | 截图、语义与数据 | 双侧实现 |
| --- | --- | --- |
| 未登录，空卡 | `phone/landscape-*-signed-out-servers` 四组均有构成主义灰色背景、玻璃、「暂无可用线路」、登录说明与「去登录」。四组均无可拨线路，未登录页卡面信息一致。 | 原型 `P/js/page-servers.js:31`、`P/css/route.css:88`。正式 `F/phone/PhoneServersPage.kt:75`、`F/integration/UiProjection.kt:90`。 |
| 已登录，无可用候选 | `phone/landscape-*-success-servers` 四组仍显示空卡和「查看」。原型对照侧被设为零候选，仍沿用登录说明，正式写「连接设备前，可在设备页查询并选择线路」。`phone-default-route` 的 `(195,175)` 可信按下确实打开默认线路，两个状态投影均无目标，无 `routes` 或 `connect`。 | 原型 `P/js/core.js:35` 从身份构造示例线路，`P/js/page-servers.js:34` 的空态文案固定。正式 `F/phone/PhoneServersPage.kt:75`、`F/phone/PhoneModel.kt:454`、`F/integration/UiProjection.kt:34` 以有效目标候选分支。 |
| 已查到 Tailnet 候选，未测速 | `phone-default-route-nonempty` 双侧都有紫色实卡、来源徽标、实际候选同名和「切换线路」。截图左侧名称省略，ARIA 完整，右侧完整显示「演示 Tailnet 工作站」。左侧副标题为「WireGuard 点对点 · 端到端加密」，绿点「实时」、`null ms / 超时` 和一条折线。右侧为「WireGuard 加密 · 直连优先」，灰点「待测速」、`-- ms / 待测速`，没有折线。 | 原型 `P/js/page-servers.js:10`、`:26`、`:44`、`P/css/route.css:117`。正式 `F/phone/PhoneServersPage.kt:114`、`:134`、`:144`、`F/theme/PrototypeRouteGlass.kt:132`。 |

**非空卡命中与有效期。** `parity-connect-phone-shows-43112-ervers-card-without-dialing/interactions.jsonl` 中，Tailscale 行 `(195,428.5)`、使用 Auth Key `(195,693)`、编辑区 `(195,701)`、登录 `(277.5,781)` 均命中 Canvas 并有 `trusted:true` 的 `pointerdown`。中间有 18 次可信 `beforeinput`。固定用例在提交前检查完整掩码。DTO 第 17 条 `tailscale/login_auth_key` 回 `logged_in:true`。再点「我的设备」`(54.5,797.5)`、目标卡 `(195,167)`、「返回」`(28,30)`、服务器底栏 `(241,797.5)`，对应日志第 52、55、58、60 行的几何及紧随其后的可信事件。正式 `openDevice` 发 `Discover`，回退清详情，回到服务器页由 `currentLine` 取已查候选。`R/.github/ui-parity/parity-connect.spec.mjs:13`、`:33`、`:47`，`F/phone/PhoneModel.kt:375`、`:454`。

同目录 `demo-dto.json` 第 30 条且唯一的 `routes` 请求指定 `demo-tailnet-peer`、`include_tailscale:true`、`requested_grant:media_session`，来源账号数组为空。返回唯一候选 `e01d318a01e3765818b51bbb5d00a71e`，名字「演示 Tailnet 工作站」，`source:tailscale`、`path:unknown`、`available:true`、同一目标及授权，`expires_at:1796213867647`。`phone-default-route-nonempty-comparison.json:19` 的截图状态为序号 117，观察时间 `1796213845893`，距到期约 21.75 秒。`slot 0/1` 均已登入且 `routes_busy:false`，目标、有效候选 ID 相同，`available_route_count` 与 `dialable_line_count` 都是 1。40 条 DTO 中 `connect` 为 0，9 条 `tailnet_media` 都是查询 `sessions`。这条链路证明云端预览通过正式查询和状态投影得到候选，业务回执由云端夹具提供。`D/RouteDiscovery.kt:14`、`:29`，`F/integration/UiProjection.kt:34`。

**测量证据的边界。** 同一候选的 `latency` 为 `target:device`、`measurement_state:unmeasured`，`rtt_ms` 与 `measured_at` 都为 `null`，正式待测速显示成立。对照适配器把 `base:null` 的同名 `ts-direct` 注入 `MF.lines()`，比较 JSON 的 `reference_state.available_route_count` 仍是 0。原型渲染直接拼接 `null`，按该线路键读取已有历史，所以图里的 `null ms` 和曲线不能证明此次有样本。固定正式版只对可用线路记录通过新鲜度判断的真实样本，同一来源、设备、路径和测量对象的不同时间至少两点才画线。另一个 `phone-default-route-measured` 的「重新测速」真点 `(112.5,781)`，DTO 第 55、56 条是两次 `GET /v0/capabilities`，截图／ARIA 写「服务器 HTTPS 测速」并列 `352.2 ms` 与 `352.4 ms`。弹层背后的自建服行被遮住，该组 ARIA 第 8 行已读到行尾 `352 ms HTTPS`。该图两份投影均为零可拨候选，`connect` 为 0，证明服务器耗时已投影到测量弹层与名单。`R/.github/ui-parity/parity-connect.spec.mjs:37`、`R/.github/ui-parity/parity-scenes.spec.mjs:47`，`P/js/core.js:79`、`P/js/app.js:158`，`F/integration/RouteLatencyHistory.kt:16`、`F/phone/PhoneComponents.kt:699`、`F/phone/business/PhoneRouteModals.kt:56`、`D/AccountStore.kt:270`。

**空卡静态玻璃。** 对 `*-Dark-{signed-out,success}-servers` 的无字区域按玻璃顶边对齐取灰阶均值，括号内为原型 → 正式。上、下采样分别在玻璃内 `y+7…16` 与 `y+106…123`，横向 20 像素。以下同视口的两个登录态取样相同。

| 视口 | 左亮带峰附近，上／下 | 中央，上／下 | 横屏旧断层位置 |
| --- | --- | --- | --- |
| 竖屏 | `x=85`（`94.14→93.52`／`116.09→119.16`） | `x=195`（`48.09→48.06`／`87.79→93.40`） | 断层检查取横屏。 |
| 横屏 | `x=179`（`106.20→105.39`／`109.52→111.03`） | `x=422`（`53.13→53.10`／`84.20→88.31`） | `x=185…220` 的 `y248→249` 均值变化为原型 `−0.31`、正式 `+0.25`，深色登录后和浅色未登录相同。 |

亮带峰和上部中央对齐，正式下部有 1.5–5.6 灰阶的柔和提亮。实图、差异图及逐行样本均看不到旧横断层，左亮带结束处也平滑。此处通过静态亮带与断层回归。`P/css/route.css:88`、`P/css/motion.css:397`、`:557`，`F/theme/PrototypeRouteGlass.kt:46`、`:58`、`:75`，`F/theme/PrototypeRouteBackground.kt:101`、`:124`。

## 手机最近连接与收藏

同一 `parity-library-phone-fills-5539b-cent-and-removes-a-favorite` 分组的三张合图及 ARIA 构成完整的取证序列。正式夹具按实际存储契约预置两条最近记录，一条为收藏，来源均为 `demo-official`，随后走 `DeviceLibrary.load` 和正式弹窗。对照侧预置同名列表，使用原型自己的动作。`R/.github/ui-parity/ParityFixtures.kt:35`，`R/.github/ui-parity/parity-library.spec.mjs:17`，`D/DeviceLibrary.kt:20`、`:35`，`P/js/assist.js:154`、`:168`，`F/phone/business/PhoneAssistModals.kt:46`。

| 动作 | 本轮已证结果 | 双侧路径 |
| --- | --- | --- |
| 打开最近，点演示伙伴行 | `phone-library-recent` 两边均有两条、行首伙伴图案和 1／2 分钟时间。日志第 4–5 行 `(147.5,348)` 打开，7–8 行 `(195,636.5)` 命中伙伴行。云端用例断言弹窗退出，字段回填正式的 `6a` 重复 32 次，原型为 `246 813 579`。后继收藏图的底页能看到字段与已启用的开始按钮，正式完整文本以字段断言为准。 | `P/js/assist.js:154`、`:219`，`F/phone/business/PhoneAssistModals.kt:65`、`:81`，`R/.github/ui-parity/parity-library.spec.mjs:33`、`:39`。 |
| 打开收藏，点垃圾桶 | `phone-library-favorites` 有唯一同名项及金色星标。第 10–11 行 `(243.5,348)` 打开，第 13–14 行 `(345,582)` 命中 `34×34` 的「取消收藏」按钮。`phone-library-favorites-empty` 双侧同名项消失且出现「还没有收藏」，正式不存在第二个收藏项。回填值仍在，待收藏字段列出该目标。 | `P/js/assist.js:168`、`:247`，`F/phone/business/PhoneAssistModals.kt:94`、`:105`，`F/integration/UiActions.kt:174`，`D/DeviceLibrary.kt:45`、`:77`。 |

该用例 `demo-dto.json` 54 条中 `routes=0`、`connect=0`，双投影始终没有有效目标线路。取消是本地设备库动作，证据来自可见状态切换及现有用例的断言，DTO 没有收藏字段。收藏行本身、移除后重开持久性、成功会话写入最近记录均未在此序列执行。正式库以来源与 ID 保存，最近列表按 ID 去重至 8 条，兼容旧记录缺少路径时用来源标签。记录真实路径的代码已接入，本组只用预填路径验展示。`F/integration/UiModelProjection.kt:98`、`F/integration/UiRuntime.kt:90`、`:107`，`D/DeviceLibrary.kt:52`。

## 四页回归

主矩阵为 `parity-matrix-{phone,landscape}-{Dark,Light}-{signed-out,success}-{devices,assist,servers,mine}` 的全部 32 组。每组都有可信底栏按下及落地页截图，四标签次序和激活色一致。竖屏导航自 `y=764`、横屏自 `y=310`，都是 80 px，横屏两侧内容均居中至 760 px。横屏首屏以下的按钮和名单靠页内滚动进入。原型真实评审外框保持竖构图，云端对照采用视口适配后的 `.screen`，因此横屏结果只验应用内布局。`P/js/app.js:10`、`:20`、`:349`，`P/css/shell.css:99`、`:205`、`:223`、`:229`，`F/phone/PhoneShell.kt:162`、`:226`，`F/phone/PhoneComponents.kt:398`。

| 页面 | 已有有效证据及边界 |
| --- | --- |
| 我的设备 | 未登录空卡的月亮图、磨砂、原说明及白色「去登录」吻合，通用弹层用例的 `(195,489)` 真点空卡按钮。`success` 竖屏两段都是在线 2、离线 2，卡片 96 px、间距 12 px，首张在线卡 `y114→119`、首张离线卡 `y361→369`，无持续累积的行高差。官方／自有角标、离线弱化及两个分组均出现。目录 DTO 中「演示手机」`accepting_sessions:false`，此条同时离线，主页没增加无共享徽标。8 组设备页的可见语义均无「刷新设备」或「加载更多」。固定源码显示总目录空时仍用「去登录」。筛选及折叠可达条件见 `P/js/pages.js:20`、`:37`、`:50`、`:57`，`P/js/modal-route.js:103`、`:127`，`P/css/pages.css:4`、`:204`，`F/phone/PhoneDevicesPage.kt:48`、`:86`、`:128`、`:159`，`F/phone/business/PhoneAccountModals.kt:130`。 |
| 我的设备 · 续载 | `parity-pagination-landscap-0430f-page-at-the-scroll-boundary` 的可信滚轮 `(422,226)`、`deltaY=480`，触发一次 `control_plane/list`，`profile_id:demo-official`，游标 `demo page/2+`。DTO 第 20 条返回「演示平板」，状态双投影从 `[4,4]` 到 `[5,5]`，已有用例确认新卡被挂载且没有「加载更多设备」。该组有操作和 DTO，无单独前后 PNG。正式监听滚动边界、按筛选接受来源及消耗真实游标。`P/js/pages.js:75`，`F/phone/PhoneDevicesPage.kt:52`、`F/integration/DeviceListLoading.kt:19`、`:27`，`D/AccountStore.kt:289`，`R/.github/ui-parity/parity-pagination.spec.mjs:6`。 |
| 远程协助 | 8 组均有两张卡和两个可读标题。未登录只有登录 CTA、最近／收藏及本机接收说明，零身份夹具无开关、无「查看协助请求」。登录后空输入时「开始远控」禁用。竖屏已登记样本为监听关闭，开关语义为 `switch`，ID 可换行并有具名复制键，接收解释写「由本机批准」，无需再点无效的验证码刷新图标。标题及禁用表现通过，文案和接收模型差异见下。`P/js/assist.js:48`、`:75`、`P/css/pages.css:266`、`:316`，`F/phone/PhoneAssistPage.kt:32`、`:79`、`:108`、`:131`、`F/phone/PhoneModel.kt:136`。 |
| 服务器 | 两段名单在竖屏完整可核，深色登录后原型的「登录」「我的服务器」两组卡顶为 `y322/507`，正式为 `y326/511`，前卡高约 `138→136 px`，后卡约 `140→138 px`。官方／Tailscale 登录行、自建来源和添加行的组序、图标与可用入口相符。未登入自建的「登录」为整行内徽标，固定两侧均由该行进详情。右侧已登录无样本显示「待测速」，遇离线源码走「离线」和灰色超时分支，后者无同态图。`P/js/page-servers.js:59`、`:83`、`:94`，`P/css/components.css:35`、`:62`，`F/phone/PhoneServersPage.kt:37`、`:199`、`:235`。 |
| 我的 | 8 组矩阵可读头像、未登录或官方名、来源标、独立扫一扫入口、六条菜单及页尾开源文字，头部没有账号密码入口。`phone-display-identity-selected` 的自建头部在弹层背后仍可辨，顶部 ARIA 为「演示家庭服务器 自有服务器」，可信点选 `(195,709)` 后真点确定 `(195,781)`，双投影切到身份 `1`。固定渲染对官方／自建／Tailnet 共用名字加标记分支，未调用读密，Tailnet 头部单独画面待补。`P/注意事项.md:13`、`:22`，`P/js/pages.js:80`、`P/js/core.js:96`、`P/css/pages.css:420`，`F/phone/PhoneMinePage.kt:23`、`:49`、`:69`、`:76`，`F/integration/UiModelProjection.kt:67`、`:77`。 |
| 我的 · 设置／许可 | `phone-settings-dialog` 正式真点 `(195,491)`，`phone-licenses-dialog` 正式真点 `(195,425)`，均有打开截图、具名 ARIA 与 `(195,781)` 的可信关闭，现有用例断言弹层消失。原型侧由适配器打开弹层用于比图。设置的浅深二段及身份显示行齐全，设置与许可底部按钮位置相符。许可项目与说明逐项吻合。测速说明与开机自启见协同项。`P/js/modal-misc.js:97`、`:116`、`P/css/shell.css:254`、`:299`，`F/phone/business/PhoneSettingsModals.kt:34`、`:67`、`:99`，`R/.github/ui-parity/parity-overlays.spec.mjs:68`。 |

## 同版可见差异

| 位置 | 原型及位置 | 正式及位置 | 图组／复现 | 类型 | 显著度 | 修复依赖 |
| --- | --- | --- | --- | --- | --- | --- |
| 远程协助 · 最近连接副标题 | 短 ID 后可见上次线路。`P/js/assist.js:154`、`P/css/components.css:139`。 | 正式读屏含完整 ID 和「官方服务器」，画面中两条长 ID 都先被省略，线路完全不可见。`F/phone/business/PhoneAssistModals.kt:65`、`F/phone/PhoneComponents.kt:381`。 | `phone-library-recent`。 | 可见信息被截断 | 一眼 | 只改界面，可同时保留真实 ID 和线路。 |
| 远程协助 · 收藏空态位置 | 「还没有收藏」在弹层居中。`P/js/assist.js:179`、`P/css/components.css:424`。 | 空提示贴近左沿。`center=true` 未给文本占满行的宽度。`F/phone/business/PhoneAssistModals.kt:61`、`F/phone/PhoneComponents.kt:449`。 | `phone-library-favorites-empty`。 | 布局 | 一眼 | 只改界面。 |
| 远程协助 · 多来源收藏 | 非空时只有收藏条目和关闭，删除最后一项后按钮直接带短 ID。`P/js/assist.js:168`、`:179`。 | 输入已回填且有两身份时，非空也列出两行来源，取消后再出现独立待收藏 ID 和普通「收藏」。以单侧 PNG `x=195` 的弹层顶取样，非空 `y577→445`，移除后 `y608→395`。`F/phone/business/PhoneAssistModals.kt:53`、`:99`、`:109`。 | `phone-library-favorites` 和 `phone-library-favorites-empty`。 | 控件与布局 | 一眼 | 来源归属依赖业务，来源选择的呈现和占位可由界面调整。 |
| 外壳 · 底栏读屏 | 四项置于 `<nav>`，32/32 原型 ARIA 有 `navigation`。`P/js/app.js:25`、`:48`。 | 四项仍具名且可点，0/32 正式 ARIA 有该地标。共享 UI 的遍历分组和描述未在浏览器形成导航地标。`F/phone/PhoneShell.kt:226`、`:232`。 | 32 组双侧 `*.aria.yml`。 | 无障碍语义 | 读屏可见 | Compose/Wasm 语义映射，Android 原生读屏待单验。 |
| 服务器 · 已登录自建行状态 | 原型演示在线无中继行写「仅打洞」。`P/js/page-servers.js:83`。 | 正式写「已登录」并单列「待测速」，没有暴露此行中继能力，端内有 `relaySupported` 时会显示「中继可用」。`F/phone/PhoneServersPage.kt:238`、`:249`，`F/integration/UiModelProjection.kt:9`。 | `phone-{Dark,Light}-success-servers` 的可见副标题和双侧 ARIA。 | 状态文案 | 细看 | 有可信能力值时可做界面映射，离线或能力未知依赖快照。 |

固定源码还确认一个未入镜的线路描述错误。自建 `relay-quic` 或 `relay` 经 `optionDescription` 先变成「服务器中转」，`PhoneUiState.lineMeta` 把该本地化文本送入 `routeSummary`，后者仅在含英文 `relay` 时显示「中继」，因此自建中转候选的主卡会回落到「打洞直连 · 端到端加密」。原型自建线路按中继能力写说明。该误标发生在 UI 映射，候选原始 `path` 在 DTO 解码仍在，本包无自建中转主卡图可验渲染。`P/js/core.js:73`、`P/js/page-servers.js:49`，`F/integration/UiModelProjection.kt:43`、`:57`，`F/phone/PhoneModel.kt:476`，`F/integration/UiProjection.kt:67`，`D/RouteDiscovery.kt:63`。

## 关键缺证

| 区域 | 已有什么，以及还缺哪段 |
| --- | --- |
| 默认线路 | 非空主卡只有 1 组，即竖屏深色、自动、待测速 Tailnet。0 组有新鲜目标 RTT，0 组有同对象两点可用于正式折线，0 组展示手选后主卡或非空官方／自建／横屏卡。非空此次只验显示，缺点击该卡后的可信轨迹。登录前空卡的「去登录」见图和守卫，本轮有明确命中的空卡动作是已登录「查看」。`P/js/page-servers.js:31`、`:44`、`P/js/modal-route.js:111`，`F/phone/PhoneServersPage.kt:80`、`:123`、`F/phone/PhoneModel.kt:454`。 |
| 最近与收藏 | 3 组证成伙伴历史回填和取消收藏。0 组真点收藏条目回填、首次添加收藏、已拥有设备的历史回详情或无历史的空态。源码已明示其可达性，实际新增和来源失效反馈未取图。`P/js/assist.js:154`、`:218`、`:234`、`F/phone/business/PhoneAssistModals.kt:56`、`:81`、`:99`。 |
| 设备 | 0 组有已登录且目录为空、按实际来源筛选无命中、分组折叠再展开的同态截图及动作。矩阵只取「全部设备」。自动翻页已实证一次，筛选中续载及切页回来恢复滚动只见源码。`P/js/pages.js:50`、`:57`、`P/js/app.js:69`，`F/phone/PhoneDevicesPage.kt:50`、`:65`、`:127`，`F/phone/PhoneShell.kt:139`、`:183`。 |
| 协助 | 0 组从本页真点打开来源查询、切换本机或 Tailnet 监听、复制 ID、查看协助请求。矩阵有未登录和已登记关闭，缺已登录未登记、监听开启、仅 Tailnet 的本页及接收方核对批准的同态对照；Tailnet 非空线路案只去了设备和服务器页。`P/js/assist.js:48`、`:95`、`:252`、`P/注意事项.md:95`，`F/phone/PhoneAssistPage.kt:87`、`:92`、`:131`，`F/phone/business/PhoneApprovalModal.kt:11`。 |
| 服务器名单／我的 | 服务器有未登录、自建在线无读数、Tailnet 已登录图。测量案的 ARIA 已读到自建在线行的 HTTPS 数值，缺收起弹层后的行布局图。0 组自建服已登录离线行。我的有未登录、官方、自建头部，0 组 Tailnet 头部。设置已证打开与关闭，0 组在设置内真点浅深外观后重取截图及状态。`P/js/page-servers.js:59`、`:83`、`P/js/modal-misc.js:103`，`F/phone/PhoneServersPage.kt:235`、`F/phone/PhoneMinePage.kt:40`、`F/phone/business/PhoneSettingsModals.kt:47`。 |
| 原生外壳 | 0 组 Android 真机的系统栏／手势区、系统主题同步、软键盘 inset 或权限拒绝提示。固定 Android 壳调用 `enableEdgeToEdge`，同步状态栏和导航栏明暗，消费系统栏及 IME inset，权限提示浮在底栏上方且可关闭。云端两种尺寸的共享画面不含这些系统层。`P/css/shell.css:123`、`:139`，`F/phone/PhoneShell.kt:95`，`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:45`、`:86`、`:115`、`:128`、`:139`。 |

## 共享业务与平台差异

- **短 ID、验证码与授权。** 原型的设备 ID 展示为九位分组三位，发起按钮判断去空白后至少六字符，验证码校验为 `^\w{6}$`，刷新使用随机 base-36 片段，复制只出提示。本轮正式设备身份为 64 位十六进制，设备库按来源和 ID 绑定，输入有值后进入来源选择，核对实际候选后才能确认连接。接收卡复制本机 ID，按当前来源监听窗口及本机确认决定审批，也有独立 Tailnet 接收流程。两套文案和控件在 `phone-*-{signed-out,success}-assist` 图上可见，原型验证码、异服自动查找和四条转交／访问密钥分岔没有可互换的正式流程。正式存在可批准、拒绝及关闭会话路径，真实收到请求、双方权限和媒体授权需要业务及平台证据。`P/js/assist.js:13`、`:30`、`:65`、`:95`、`:193`、`:260`，`P/注意事项.md:205`、`:222`，`F/phone/PhoneAssistPage.kt:35`、`:47`、`:83`、`:112`、`:131`，`F/phone/business/PhoneAssistModals.kt:17`、`F/phone/business/PhoneApprovalModal.kt:18`、`:43`，`D/AccountStore.kt:501`。
- **线路状态和测量。** 原型按已登录来源生成默认线路并每四秒抖动样本，正式按查到的目标、来源、权限及有效期展示。已登录空卡引导去设备页正确反映该机制。非空图「实时」与「待测速」的差异发生在原型适配器无有效样本的场景，正式的灰态有 DTO 支持。服务器设置里的按需测量由独立 HTTPS 测量佐证。`phone-default-route-nonempty` 的 Tailnet 登录行可见只写显示名，原型同时列 Tailnet 域名，当前 `TailscaleState` 解析只提供显示名和运行态等字段，展示实际域名需要可靠来源。`P/注意事项.md:83`、`:151`，`P/js/core.js:58`、`P/js/app.js:370`、`P/js/page-servers.js:70`，`F/integration/UiProjection.kt:34`、`:59`、`:90`，`F/phone/PhoneServersPage.kt:202`，`D/TailscaleState.kt:35`。
- **开机自启。** `phone-settings-dialog` 中原型可切模拟开关，正式明确显示「当前不可用」。实际能力需要 Android 平台支撑，预览中的版本号取各自构建版本。`P/js/modal-misc.js:109`、`:149`，`F/phone/business/PhoneSettingsModals.kt:75`，`F/phone/PhoneModel.kt:253`。
- **多来源设备与被控状态。** 原型从单一设备对象的 `via` 渲染多个账号标记，可由任一绑定来源匹配筛选，还从控制者列表渲染「被控中」。本轮正式设备投影按来源键建条目，每条只带一个来源，在线卡的「连接中」来自本机当前会话。当前矩阵只提供各归单一来源的在线／离线条目。要验证同一机器跨源绑定、其他设备正在控制等主页状态，需要目录身份归并和会话状态数据。`P/js/pages.js:20`、`:37`、`P/js/data.js:97`，`F/integration/UiModelProjection.kt:29`、`:34`，`F/integration/UiProjection.kt:21`，`F/phone/PhoneDevicesPage.kt:159`、`:199`、`:235`。

FAIL
