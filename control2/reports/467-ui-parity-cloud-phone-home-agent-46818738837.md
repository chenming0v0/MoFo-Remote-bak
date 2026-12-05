# 467 · 手机四主页云端复验

**结论：FAIL。** 32 组主页和 3 组补充并排均已实看。服务器默认线路空卡在深浅色、横竖屏、登录前后仍有独立于圆角外框的矩形硬边和底部灰带；手机设置的三行信息层级及设置／许可弹窗的读屏结构仍有实差。开源与许可的可见内容已对齐，横屏触底追加通过；最近连接和收藏的回填有固定源码接线，没有本轮实际点击回填的云端证据。

## 固定版本与取证

- 正式提交 `b9bc5a80045848d0aa89fffc05d9034f24b511e8`，[Actions 46818738837 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46818738837/attempts/1)。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 载明构建根提交 `8199b15bd3c216c0f4d940c9cacaf635c3b908e4`、正式 gitlink 和提交、运行号及次数；构建时间 `2026-12-02 05:43:20 UTC`。旧报告只用来定位检查点。
- 路径记法：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`（唯一原型）；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`K` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46818738837`。`R`、`K` 的源码行号均来自 `git show b9bc5a80045848d0aa89fffc05d9034f24b511e8:<仓库内路径>`。
- 静态核对 35 份对照记录、35 份正式元数据和 70 份双侧 ARIA；SHA、run、attempt、共享源码摘要、视口及出图顺序一致。抽核本区 11 份原型 JS/CSS 与清单、19 份正式 Kotlin 与固定 Git 对象的字节 SHA-256。共享源码汇总 `1847445e79b007699183eb58a98e84161c36220afd5c95daed9f2985e06468f1`（`BUILD-INFO.json:837`）；未列入构建清单的 `P/注意事项.md` 直接读原文件，SHA-256 `55a7ddd471cc7cda83db38b35511b218e39660c01de95775f93e8e97f04f35c2`。
- 35 组三联（原型／正式／差异，共 105 张）及 35 张并排均齐；实看 **35 张并排**，其他图只查 PNG 头。单侧手机 `390×844`、横屏 `844×390`，并排 `780×844`／`1688×390`，左原型、右正式，`android / PhoneApp` 的 Compose/Wasm 静帧。主矩阵 `success` 为官方和一个自建来源有效、Tailscale 未登录；双方四台设备的 `(ID, 来源, 在线)` 一致，各两台在线。八组服务器图的两侧均零候选，正式两个 slot 均未选目标；原型取证适配后的零候选不覆盖原始 JS 全局线路规则。右下角演示提示、原型接收卡被注入的 64 位十六进制演示 ID 溢出，以及单纯的字体抗锯齿不计产品实差。
- `E/qa/test-results/results.json:5404` 记录 106 项符合预期、3 项不符合预期。两项为自建详情（归 469），另一项 `phone default retest measures servers after browsing a device` 失败时仍停在工作站详情，只有 `parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device/failure.aria.yml:1` 等失败记录，无正式测速后配对；共用重测归 468，本报告不把该用例算作服务器主页测速证据。

## 实看图组

主矩阵每组取 `E/qa/test-results/parity-matrix-<组名>/<组名>-pair.png`，**0 缺格**。

| 视口／主题 | 未登录 | 登录后 |
| --- | --- | --- |
| 竖屏浅色 | `phone-Light-signed-out-devices`、`phone-Light-signed-out-assist`、`phone-Light-signed-out-servers`、`phone-Light-signed-out-mine` | `phone-Light-success-devices`、`phone-Light-success-assist`、`phone-Light-success-servers`、`phone-Light-success-mine` |
| 竖屏深色 | `phone-Dark-signed-out-devices`、`phone-Dark-signed-out-assist`、`phone-Dark-signed-out-servers`、`phone-Dark-signed-out-mine` | `phone-Dark-success-devices`、`phone-Dark-success-assist`、`phone-Dark-success-servers`、`phone-Dark-success-mine` |
| 横屏浅色 | `landscape-Light-signed-out-devices`、`landscape-Light-signed-out-assist`、`landscape-Light-signed-out-servers`、`landscape-Light-signed-out-mine` | `landscape-Light-success-devices`、`landscape-Light-success-assist`、`landscape-Light-success-servers`、`landscape-Light-success-mine` |
| 横屏深色 | `landscape-Dark-signed-out-devices`、`landscape-Dark-signed-out-assist`、`landscape-Dark-signed-out-servers`、`landscape-Dark-signed-out-mine` | `landscape-Dark-success-devices`、`landscape-Dark-success-assist`、`landscape-Dark-success-servers`、`landscape-Dark-success-mine` |

补充三张均为深色竖屏：`parity-overlays-phone-settings-dialogs/phone-settings-dialog-pair.png`、`parity-overlays-phone-licenses-dialogs/phone-licenses-dialog-pair.png`、`parity-scenes-phone-accoun-a9f59-r-reveals-saved-credentials/phone-display-identity-pair.png`，位置均在 `E/qa/test-results`。前两组双方均为 `success`，参考底页为 `mine`；身份选择正式是 `password-visibility` 夹具经账号入口打开，参考是 `success/mine`，两侧都显示官方、自建两个同名身份且当前为「自动」。该图可证共用选择窗的显示，不能代替从设置点击进去、选择再返回的动作。`compact` 是桌面，共用 `phone-default-route` 是已展开的选线窗，均未当作主页图。

## 已确认对齐

| 范围 | 本轮确认 | 原型／正式定位及证据边界 |
| --- | --- | --- |
| 共用外壳 A01 | 竖屏底栏顺序、图标、选中色和浅深背景对应；横屏正文约 760 px，左右各约 42 px，80 px 底栏跨满视口。 | `P/css/shell.css:205`、`:229`；`K/ui/phone/PhoneShell.kt:153`、`:218`，`K/ui/phone/PhoneComponents.kt:394`。所有四页；横屏配对只记录首屏滚动位置。 |
| 我的设备 A08–A14 当前场景 | 未登录竖屏插图、磨砂区、空态说明与「去登录」对应；登录后「全部设备」、两组各 2 台、租约过期归离线，平台／来源角标对应。双侧八组 ARIA 均无「刷新设备／加载更多」。 | `P/js/pages.js:37`、`:57`；`K/ui/phone/PhoneDevicesPage.kt:48`、`:86`、`:159`、`:219`。横屏空态只拍到插图上部；离线列表同时以配对 ARIA 核对。 |
| 远程协助 A26–A27、A33 当前场景 | 发起／接收两卡和最近／收藏入口齐；未登录有登录 CTA，不显示接收开关和审批入口；登录后空输入在四组双侧 ARIA 均禁用发起。正式关闭态保留具名复制操作、开关及「由本机批准」。 | `P/js/assist.js:48`、`:75`；`K/ui/phone/PhoneAssistPage.kt:57`、`:81`、`:106`；`phone-Dark-success-assist-app.aria.yml:4` 起。横屏首屏不见接收卡，接收画面以两张竖屏登录图为准。 |
| 服务器 A40、A50、A52 当前场景 | 八组都是「暂无可用线路」空卡，没有以诊断直连充作默认线路；四组未登录正文／CTA 对齐。官服、TS、自建以及页头／列表两个添加入口在；TS 未登录文案、行内登录徽标和自建单行入口对应。 | `P/js/page-servers.js:31`、`:59`、`:94`；`K/ui/phone/PhoneServersPage.kt:37`、`:74`、`:198`、`:232`，`K/ui/integration/UiProjection.kt:48`。竖屏看完整列表，横屏看空卡和语义。 |
| 我的 A55、A59 官方态 | 未登录头像和「点击登录」，登录后单头像、名和「官方服务器」标记；矩阵八组双侧头部未出现已存密码或显示入口。六项菜单、页脚和扫一扫对应；横屏只见头部及菜单前段。正式其他身份也复用无密码头部。 | `P/注意事项.md:13`、`P/js/pages.js:80`；`K/ui/phone/PhoneMinePage.kt:27`、`:49`、`:76`，`K/ui/integration/UiModelProjection.kt:58`。仅官方选中态有登录后配对图。 |

## 设置与许可

- **打开动作已证。** 两个弹窗各自的 `interactions.jsonl:4` 是从「我的」点对应菜单项，第 5 行是实际命中 `CANVAS` 的可信 `pointerdown`；随即拍到弹窗主体。固定取证脚本 `R/.github/ui-parity/parity-overlays.spec.mjs:50` 也只覆盖打开和拍图。原型入口 `P/js/pages.js:91`、`P/js/modal-misc.js:146`；正式 `K/ui/phone/PhoneMinePage.kt:82`、`:92`。
- **设置：** 标题、外观两段、深色选中、显示行「自动」、关闭入口均可见（`P/js/modal-misc.js:97`；`K/ui/phone/business/PhoneSettingsModals.kt:34`）。开机自启已改成**只读**「当前不可用」；正式 ARIA 第 14–20 行无独立自启按钮，固定 Kotlin 第 74 行无监听动作。真实自启和按需测速差异见协同项；版本号分别为原型示例 `0.2.0` 及本次正式构建 `0.1.0-control2.1`（`K/domain/Preferences.kt:7`），版本值本身不计 UI 残差。
- **许可：** 标题、两行说明、五项及许可证值、顺序和关闭按钮逐项一致：本项目 `AGPL-3.0`，Moonlight／Sunshine `GPLv3`，miuix `Apache-2.0`，Tailscale `BSD-3-Clause`。画面与 `phone-licenses-dialog-{reference,app}.aria.yml:17` 均有证（`P/js/modal-misc.js:116`；`K/ui/phone/business/PhoneSettingsModals.kt:85`）。这里的「许可」为开源许可，Android 系统权限另记缺证。
- **显示身份：** 选择窗的标题、自动顺序、自动勾选、官服／自建项和确定按钮相符（`P/js/modal-route.js:87`；`K/ui/phone/business/PhoneAccountModals.kt:94`）。正式取证点击的是账号窗的「在『我的』页显示」（该组 `interactions.jsonl:7`）；从设置选择、确认及退出后回退均未拍到。

## 服务器空态与设备分页

空卡正式统一沿 `K/ui/phone/PhoneServersPage.kt:74` 和 `K/ui/integration/UiProjection.kt:87`；原型无线路时共用 `P/js/page-servers.js:31` 的正文，只切换「去登录／查看」。

| 状态 | 正式正文 | 本轮证据 |
| --- | --- | --- |
| 未登录 | 登录官方账号、添加自己的服务器或登录 Tailscale 后即可选择 | 四组 `*-signed-out-servers` 图及双侧 ARIA，逐字一致。 |
| 已登录，未选目标 | 先在设备页选择目标，再查询候选线路 | 四组 `*-success-servers` 画面与正式 ARIA；两 slot 的 `route_target=null`、`available_route_count=0`。参考仍用登录／添加来源说明。 |
| 已登录，正在查询 | 正在查询目标设备的可用线路… | 只核源码：`K/domain/ConnectionStore.kt:150` 设忙并清候选，完成后退忙。 |
| 已登录，有目标无可用候选 | 当前设备暂无可用线路，请重新查询 | 只核源码：目标已选、非查询中、未保留手选。`K/ui/integration/UiActions.kt:193`、`UiProjection.kt:87`。 |
| 已登录，原手选失效 | 原先选择的线路已失效，请重新查询并确认 | 只核源码：`K/ui/phone/PhoneModel.kt:452`、`K/domain/Routes.kt:20`，保留失效手选，不替用户换线拨号。 |

**横屏触底追加已证。** `E/qa/test-results/parity-pagination-landscap-0430f-page-at-the-scroll-boundary` 中 `interactions.jsonl:1` 记录 `05:48:38.080Z` 在 `(422,226)` 发出 `deltaY=480`，第 2 行是同次滚轮命中 `CANVAS`（可信）。`demo-dto.json:1` 共三条 `control_plane/list`：自建首批 2 台且无下一页，官方首批 2 台并返回 `demo page/2+`，后续只有一条带游标的请求，来源 `demo-official`、游标逐字 `demo page/2+`，返回 1 台「演示平板」。`preview-state-history.json:1` 的两个正式 slot 从序号 18 的 `[4,4]` 变为 21 的 `[4,5]`、22 的 `[5,5]`，最终 `preview-state.json:1` 序号 28 仍各 5 台，新 ID 各一次。固定脚本还确认滚动前没有带游标调用、追加设备已进入语义树（`R/.github/ui-parity/parity-pagination.spec.mjs:9`）。专项没有追加后的成对画面。

原型完整数组直接渲染（`P/js/pages.js:75`）；正式只在设备主页活跃且滚到底、来源已登录并满足筛选、有游标且账号空闲时触发续页（`K/ui/phone/PhoneDevicesPage.kt:52`；`K/ui/integration/DeviceListLoading.kt:19`），按 ID 去重（`K/domain/AccountStore.kt:289`）。失败后若能上滚离开边界，源码会清尝试标记，重新触底可重试（`DeviceListLoading.kt:29`）；本次动作只覆盖成功，无权将失败重试和定时刷新判通过。

## 最近连接与收藏回填

**实际回填缺证。** 从新图包盘点并静态解析 60 份非桌面 `interactions.jsonl`，对「最近连接」「收藏设备」「取消收藏」的准确点击目标均为 0；手机 ARIA 只有入口，没有最近／收藏弹窗或点行后输入框快照。应分别取一条已登记的自有最近、一条有效来源的伙伴最近和一条收藏，记录点行前后输入与来源；另拍退出来源的历史、添加及取消收藏。核对伙伴和收藏点行只回填、未自动查线，自有最近进到对应设备。

- **原型：** 自有最近仅在设备仍在目录时进详情；不在目录只提示，伙伴最近直接写入 `partnerId`；收藏点击只写入 ID、收窗。初始演示记录见 `P/js/data.js:62`；动作见 `P/js/assist.js:218`、`:234`、`:241`。
- **固定正式：** 依据 `trustKey` 查看当前目录，命中自有最近时转「我的设备」并打开详情；其他有效非 TS 的历史或收藏关闭后设置 `partnerId` 和 `assistProfileId`，不启动查询。来源失效先提示、不覆盖原输入；TS 分支引导到设备页。再次主动发起时优先预选回填来源（`K/ui/phone/business/PhoneAssistModals.kt:62`、`:80`；`K/ui/phone/PhoneModel.kt:536`）。目录记录来自实际运行时连接记录（`K/ui/integration/UiRuntime.kt:99`、`:117`），最近按时间取最多 8 条（`K/ui/integration/UiModelProjection.kt:89`）；有效来源上的收藏增删已接本地库（`K/ui/integration/UiActions.kt:174`、`K/domain/DeviceLibrary.kt:45`）。
- **已核到的源码修订：** 有记录行已有 30 dp 圆角底座、第二行起有分隔、删除按钮传「取消收藏」，来源退出场景不再覆盖输入（`K/ui/phone/business/PhoneAssistModals.kt:69`、`:79`、`:86`、`:93`；原型 `P/js/assist.js:154`、`:171`、`:219`）。空态字样仍一致；底座色层与收藏确认布局的残差见下。源码接线不等同于本次实际回填证据。

## UI 可独立修复

严重度：P1 为主态一眼可见或关键取证阻断；P2 为明显影响阅读／操作；P3 为可见细节。证据区分「实拍」「ARIA」「源码」。

| 位置／状态 | 原型 | 固定正式残差 | 复现／类型／显著度 |
| --- | --- | --- | --- |
| **P1 · A54 默认线路空卡玻璃** | 外沿圆角，内侧为连续柔化底图，带颗粒和内高光（`P/css/route.css:88`、`:106`）。 | 实拍仍有内缩的矩形过渡：底部横贯玻璃的大段直灰带，上沿及左右折线在横屏尤其清楚，和正常圆角边框是两条不同的边。虽已整图二次绘制后按 20 dp 圆角采样区裁切，使用矩形边界的 26 dp 模糊层在本轮 Wasm 成片仍露硬边（`K/ui/phone/PhoneServersPage.kt:82`；`K/ui/theme/PrototypeRouteBackground.kt:91`、`:113`；`PrototypeRouteGlass.kt:47`）。 | 八组 `*-servers` 均可复现，最易看 `landscape-Dark-signed-out-servers` 和 `landscape-Light-success-servers`；颜色与材质，一眼。彩色有线卡无图，不外推。 |
| **P2 · 设置三行信息布局** | 「线路测速／开机自启／版本」以亮色主标签放左，值或开关靠右，值为次色（`P/js/modal-misc.js:100`、`:109`；`P/css/components.css:374`、`:390`）。 | 三行改用通用详情行，左标签变弱，值变亮且贴在 72 dp 标签列后，和上面「外观／我的页显示」形成两套视觉层级。可保留真实值、只修对齐和层级（`K/ui/phone/business/PhoneSettingsModals.kt:73`；`K/ui/phone/PhoneComponents.kt:546`）。 | `phone-settings-dialog` 实拍，下半三行尤其版本；布局／层级，一眼。 |
| **P2 · 设置／许可及共用选择窗读屏** | 一个 `dialog`，内含相应文本和单独的按钮（`P/js/app.js:119`）。 | 遮罩与内容列分别暴露为嵌套 `button`，整窗文本被重复当成两个按钮名称，没有 `dialog` 地标；设置的静态三行也在浅／深及身份行前被合并播报。共享宿主的外层点击收窗及内层空点击直接产生可点语义（`K/ui/phone/business/PhoneBusinessDialog.kt:12`；`K/ui/theme/PrototypeModal.kt:82`、`:90`、`:95`）。 | 三组正式 ARIA 第 14–16 行对参考第 16 行；可访问性，读屏下明显。结论针对云端 Web 语义树，需原生 TalkBack 另验。 |
| **P3 · 服务器竖屏列表密度** | 两个标题和两张名单卡更紧凑，仍以 66 px 为列表最小行高（`P/css/components.css:35`、`:62`；`P/js/page-servers.js:101`）。 | 正式双行文本和间隔叠加后行更高，第二组卡的位置及底沿累计下移；四张竖屏服务器图中「我的服务器」卡底大致低 12–16 px，同页布局差超出单字抗锯齿（`K/ui/phone/PhoneServersPage.kt:46`；`K/ui/phone/PhoneComponents.kt:362`、`:377`）。 | 比 `phone-Light-signed-out-servers`／`phone-Dark-success-servers`；布局与间距，细看。「我的」单行菜单未出现该累计偏差。 |
| **P3 · A38 最近／收藏有记录的色层** | 最近图标为中性色底和前景；收藏是实金色底、白色星，行间有分隔（`P/js/assist.js:157`、`:173`；`P/css/components.css:78`、`:101`）。 | 底座和分隔已接；最近用主色淡底和主色图标，收藏用金色淡底和金色星，仍有配色差（`K/ui/phone/business/PhoneAssistModals.kt:69`、`:79`）。 | 打开有记录的最近或收藏；源码对照，待成对图确认实际显著度；颜色／图标，预计细看。 |
| **P3 · A39 添加收藏的目标确认** | 星标、动作词和已格式化目标 ID 同在收藏按钮（`P/js/assist.js:168`、`:179`）。 | 有有效来源时目标可核对，但放在「待收藏的设备 ID」详情行，页脚只写「收藏」（`K/ui/phone/business/PhoneAssistModals.kt:98`、`:109`）；保留完整实际 ID 不算错。 | 输入未收藏的有效目标并选来源；源码对照，无成对图；布局／动作标签，预计细看。 |

## 后端、引擎或平台协同

| 位置／严重度 | 原型与正式的实际差异 | 复现／证据／依赖 |
| --- | --- | --- |
| **A15–A21 · P2 协助短号、验证码和伙伴来源** | 原型用九位分组 ID，发起门槛是归一化后至少六字符，验证码校验 `^\w{6}$`，并按伙伴归属展示同服、两方向转交、缺来源阻断与其他自建直连（`P/js/core.js:18`；`P/js/assist.js:30`、`:48`、`:94`、`:193`；`P/注意事项.md:222`）。正式非空即可进查找，先选已登录非 TS 来源，使用公钥绑定的设备 ID 和明确批准；旧验证码提交在引擎明确拒绝，异服改由添加、核对信任并登录（`K/ui/phone/PhoneAssistPage.kt:32`、`:45`、`:106`；`K/ui/phone/business/PhoneAssistModals.kt:17`；`R/engine/core/src/control_plane/profile.rs:296`、`R/engine/core/src/routes.rs:323`）。 | 八组协助发起卡实见文案差，竖屏登录图可见接收控件差；填写非空伙伴 ID 后的分支仅源码。功能模型／文案，一眼；依赖可信短号、归属及转交协议，保留明确授权。 |
| **A22–A25 · P2 接收与 Tailnet** | 原型是全局开关，关后说其他设备无法远控；仅 TS 时引导去设备页，无另一审批卡（`P/js/assist.js:57`、`:88`；`P/注意事项.md:95`）。正式开的是优先已登记账号的 120 秒新请求窗口，另有查看、核对、批准、拒绝或结束；TS 另可监听审批，Android 被控仍需系统共享许可（`K/ui/phone/PhoneAssistPage.kt:81`、`:129`；`K/domain/AccountStore.kt:501`；`K/ui/phone/business/PhoneApprovalModal.kt:22`；`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidCaptureControls.kt:34`）。 | 两张竖屏已登录图实见关闭态和审批入口，监听过程、Tailnet 与系统授权只核源码。状态／控件，一眼；依赖控制面、审批和 Android 系统授权。 |
| **A28、A37 · P2 历史属性和来源隔离** | 原型保留 `r.device` 区分自有历史，并仅按 ID 判重收藏（`P/js/assist.js:168`、`:219`）。正式按 `profileId + ID` 保存，当前目录不命中就不再识别为自有；账号有效但设备已移除或该分页尚未载入时，会走伙伴回填，和原型的提示不改输入不同；同一 ID 的不同来源可各自收藏（`K/domain/DeviceLibrary.kt:20`；`K/ui/phone/business/PhoneAssistModals.kt:49`、`:64`、`:80`）。 | 先有自有历史，再让当前目录缺该设备而来源仍有效；只核源码。交互／状态，一眼；需设备库保留自有记录语义或可靠识别，不能去掉来源隔离。来源真正失效时的旧覆盖问题已从 UI 分支移除。 |
| **A05–A07、A12–A13 · P2 设备合并、被控状态和缩略图** | 原型同设备合并多来源标签，能显示「被控中」及示意屏幕图，区分手机／桌面（`P/js/pages.js:20`、`:25`、`:37`）。正式按来源与设备身份各出一条；卡仅对照本机会话、与在页会话互斥，第三方被控状态未投影，目录无 `shot`，TS peer 平台标 `unknown`（`K/ui/integration/UiProjection.kt:20`；`UiModelProjection.kt:25`；`K/ui/phone/PhoneDevicesPage.kt:159`、`:235`；`PhoneShell.kt:147`）。 | 多来源同设备、第三方被控／PiP、授权缩略图与 TS 手机上复现；主矩阵的四个 ID 各不同，均只核源码。状态／功能，被控与重复项明显；需可信设备映射、会话和平台字段、授权预览。 |
| **A10 · P2 定时刷新失败时保留列表** | 完整设备数组渲染，无续页故障分支（`P/js/pages.js:75`）。正式正常刷新重取至原已加载数量或游标耗尽；任一续页刷新失败时，`refreshServer` 错误分支仍用只含错误的空 `ServerSnapshot` 覆盖该来源，旧卡会消失（`K/domain/AccountStore.kt:440`、`:453`、`:461`）。 | 已载多页后在定时刷新时发生暂时故障；源码可达，此图包只证滚轮成功。状态，一眼；需端内快照与列表失败态协同。 |
| **A41–A45、A51 · P2 全局默认与实测速** | 原型登录后可从全局来源选线，按基准延迟自动最快，手选失效回退；「实时」曲线用演示抖动每四秒更新（`P/js/core.js:35`、`:58`、`:73`；`P/js/app.js:158`；`P/js/page-servers.js:44`）。正式候选绑定目标、时效与远控授权；手选过期要求重新确认，样本同测量对象且齐全才可比，状态为「最近测速／待测速」，曲线使用真实历史（`K/ui/integration/UiProjection.kt:48`、`:56`；`K/ui/phone/PhoneModel.kt:452`；`PhoneServersPage.kt:128`、`:142`）。 | 登录不选目标的正文差在四图可见；有线卡、重新确认及曲线只核源码。功能／文案，一眼；服务级默认偏好可与目标级授权分开，不能混比服务器 HTTPS 与设备 RTT。 |
| **A46–A49 · P3 服务器能力与测量标记** | 自建在线区分「中继可用／仅打洞」；TS 登录行展示账号与网络名；线路行显示延迟（`P/js/page-servers.js:69`、`:83`）。正式本场景自建为「已登录／待测速」，副标题尾由 `phone-Dark-success-servers-{app,reference}.aria.yml:8` 核到；没有可确认的中继能力时不声称「仅打洞」。TS 登录后当前只读账号，状态对象没有网络名；自建有有效样本时显示数值和 `HTTPS`，离线有专门分支（`K/ui/phone/PhoneServersPage.kt:202`、`:235`；`K/domain/AccountControl.kt:23`、`TailscaleState.kt:12`）。 | 自建未测在两张竖屏登录图可见；TS 登录、离线及有效样本只核源码。状态／文案，细看；依赖真实中继能力与 Tailnet 名投影。 |
| **A56 · P2 设置的功能值** | 原型可切换开机自启并写「每 4 秒自动刷新」（`P/js/modal-misc.js:109`、`:149`）；正式去掉了无效自启动作，实拍只读「当前不可用」，测速写「按需测量，显示实际结果」（`K/ui/phone/business/PhoneSettingsModals.kt:73`）。 | `phone-settings-dialog` 图及 ARIA；控件／功能，一眼。要补自启需 Android 与偏好、真实连续测速需测量调度，不能复刻演示数值或提供空开关。 |

## 缺证与下一步取证

主矩阵没有空格。以下 **27 项按主题计**，分别缺成对画面或实际动作；两个设置类弹窗已证打开，横屏续页已证成功，不能用静帧代替其余状态。最近／收藏实回填和三类登录后线路空态为本轮优先补证（P1）。

| 范围 | 数量 | 要补的证据与两侧定位 |
| --- | ---: | --- |
| 共用外壳 | 4 | 更窄真手机；离开当前页再回来的滚动复位；Android 系统栏／切口／IME 及主题联动；原生权限提示触发、系统设置跳转与关闭。`P/css/shell.css:205`、`P/js/app.js:69`；`K/ui/phone/PhoneShell.kt:174`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:50`、`:80`、`:115`、`:139`。 |
| 我的设备 | 6 | 登录后全空；四来源筛选、筛空和折叠；追加后第五卡的并排；续页故障再试与跨定时刷新；同设备多来源；第三方被控／小窗回主页、授权预览与 TS 平台标记。`P/js/pages.js:20`、`:50`、`:63`；`K/ui/phone/PhoneDevicesPage.kt:52`、`:62`、`:128`、`K/ui/integration/UiProjection.kt:20`。 |
| 远程协助 | 6 | 最近空／有、伙伴／自有／来源失效点击；收藏空／有、增删与回填；未登记和 TS 独占／混登；监听开启、关闭与过期；来源选择及查找结果；审批空／待处理、核对／拒绝／结束以及真正的本机共享授权。`P/js/assist.js:57`、`:94`、`:154`；`K/ui/phone/PhoneAssistPage.kt:81`、`K/ui/phone/business/PhoneAssistModals.kt:17`、`:47`、`PhoneApprovalModal.kt:22`。 |
| 服务器 | 6 | 查询中空卡；有目标无候选空卡；手选过期空卡；各来源彩色默认卡、自动推荐和真实样本曲线；自建无配置／中继／离线／有 HTTPS 样本行；TS 登录行。`P/js/page-servers.js:31`、`:59`、`:83`；`K/ui/phone/PhoneServersPage.kt:74`、`:112`、`:198`、`:232`，`K/ui/integration/UiProjection.kt:87`。 |
| 我的／设置／许可 | 5 | 浅色与横屏完整设置／许可；从设置切主题及重进；经设置进身份窗并确认改选回到主页；自建和 TS 头部、退出后的自动回退；两弹窗点击关闭／系统返回。`P/js/pages.js:80`、`P/js/modal-misc.js:97`、`:116`；`K/ui/phone/PhoneMinePage.kt:49`、`K/ui/phone/business/PhoneSettingsModals.kt:42`、`:85`、`PhoneAccountModals.kt:94`。 |

范围只计手机四主页及其独有弹窗和直接用户影响。取证只读既有图证、动作、源码及元数据，未启动应用、编译、运行测试或媒体。主要阻断是服务器玻璃实差、设置界面与语义差异，以及最近／收藏真实回填缺证。

FAIL
