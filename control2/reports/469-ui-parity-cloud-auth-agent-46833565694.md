# 494 / 469 · 双端认证与账号独立复验

**结论：FAIL。** 双端自有服务器详情已恢复「官方转交」的标签、主文和次级说明，并明确显示暂不可用；完整地址、账号页的密码隐藏和具名弹窗保持。仍有 **4 项可单改 UI 的实差、7 项跨层差异或依赖、6 组缺证**。原生 Tailscale 授权和既有档案换证重核是关键缺证。

## 版本与证据

- 唯一正式提交 `f4a41157609744bd9c9de9cb4de98be5c5d5952e`，[Actions 46833565694 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46833565694/attempts/1)。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 记录上层提交 `c4eb8ed9f6f5f45bc9a91526e82053b1113056c4` 及对应的 gitlink、正式 SHA、run、attempt；`E/build/diagnostics/shared-source-before.json:189` 与构建元数据及组内摘要一致。独立校验了原型 36 个 HTML 依赖和本区固定 `git show` 的 28 个 Kotlin blob 的字节哈希；规则取指定目录 `P/注意事项.md`。
- 静态核验 **25 组核心、32 组入口矩阵**的同版元数据、双侧 ARIA、两槽状态及每组四张 PNG 的文件头与尺寸。实看 **8 组**：`{phone,desktop}-{self-hosted-detail,official-login,account}`、`phone-server-add`、`phone-server-fingerprint`。逐像素核对这 8 组并排图的两半与各自单图，左原型、右正式；按面板中段直边量高，不算圆角阴影。其余只读源码、元数据、语义与日志。核心是深色、手机 `390×844` 和桌面 `1440×900` 的 Compose/Wasm 取证；入口矩阵不补短视口弹窗。本机未编译、运行应用、测试或媒体，旧稿仅作复测索引。
- `Q/results.json:5592` 为 Playwright **115 符合预期、0 异常**，本区所查 17 个用例均通过；构建日志 `E/build/diagnostics/build.log:113` 成功，上传的 Wasm JUnit 共 400 项、0 失败。这些记录与截图、动作证明分别使用。

路径：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`W` = `C:/Users/HEI/Desktop/MoFo-Remote(2)`；`R` = `W/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` / `A` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/{ui,domain}`；`T` = `R/.github/ui-parity`。`R/F/A/T` 的引用均为固定提交的行号。`V` = `W/design-preview/src/wasmJsMain/kotlin/io/github/chenming0v0/oreach/preview`，补充取证夹具和适配器经构建清单哈希核对。`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46833565694`；`Q` = `E/qa/test-results`。

| 场景组名 | `Q` 下同版目录 |
| --- | --- |
| `*-self-hosted-detail` | `parity-overlays-phone-auth-394ea--self-hosted-server-details`；`parity-overlays-desktop-au-1c01f--self-hosted-server-details` |
| `*-login-pick`；登录窗内外点击 | `parity-scenes-{phone,desktop}-login-picker`；`parity-overlays-phone-moda-43922--only-outside-taps-close-it`、`parity-overlays-desktop-mo-8223f--only-outside-taps-close-it` |
| `*-official-login`、`*-official-detail` | `parity-scenes-{phone,desktop}-official-login`、`parity-scenes-{phone,desktop}-official-authenticated-details` |
| `*-tailscale-{login,auth-key,awaiting-auth}` | `parity-scenes-{phone,desktop}-tailscale-login` |
| `*-server-{add,fingerprint,credentials}`；`phone-scan-review-fingerprint` | `parity-scenes-{phone,desktop}-server-add`；`parity-states-phone-scan-server` |
| `*-account`、`*-display-identity` | `parity-scenes-phone-accoun-a9f59-r-reveals-saved-credentials`；`parity-scenes-desktop-acco-6f8aa-r-reveals-saved-credentials` |
| `{phone,landscape,desktop,compact}-{Dark,Light}-{signed-out,success}-{mine,servers}` | `parity-matrix-<组名>`，只核入口及账号文本 |

组名接 `-pair.png`、`-{app,reference}.aria.yml`、`-comparison.json`；动作与 DTO 分别为同目录 `interactions.jsonl`、`demo-dto.json`。

## 已复验

1. **双端自建详情：「官方转交」层级已修复，不可用事实已显示。** 原型 `P/js/modal-auth.js:103`、`P/css/components.css:374`、`P/注意事项.md:156` 的结构是短标签「官方转交」、正文「接受官方转交的穿透申请」、次级说明及演示开关。正式 `F/phone/business/PhoneServerModals.kt:129`、`F/phone/PhoneComponents.kt:556`、`F/desktop/business/DesktopServerDialogs.kt:159`、`F/desktop/DesktopModals.kt:160` 恢复左侧单行标签、右侧主文与小号灰色说明；说明末尾写「此功能暂不可用」，没有可误点的开关，「其他操作」单列在后。双端 `*-self-hosted-detail-pair.png` 实看，正式 ARIA 手机 `:14`、桌面 `:31`，原型手机 `:15`、桌面 `:29`；本版 `T/parity-overlays.spec.mjs:88` 断言完整 URL 和不可用说明，`Q/results.json:3415`、`:3460` 均通过。原型／正式窗高手机 **480／458 px**、桌面 **480／449 px**，按钮组合不同见 D5；上一轮缺说明和标签折行不再复现。
2. **完整地址保持。** `P/js/modal-auth.js:99`、`P/css/components.css:390` 对照 `F/phone/business/PhoneServerModals.kt:126`、`F/desktop/business/DesktopServerDialogs.kt:156`、`F/desktop/DesktopModals.kt:168`、`F/desktop/DesktopComponents.kt:109`。两端都经 `interactions.jsonl:4`、`:5` 真点服务器后取证。完整 `https://home.preview.example.invalid` 同时见于双侧图和 ARIA（应用／原型：手机 `:15`／`:16`，桌面 `:32`／`:30`）；手机两侧可换行，正式在协议后断行，桌面均一行，无省略。两槽均是已登录自有身份；正式样本为公共 CA，原型适配器把指纹留空（`W/design-preview/reference/adapter.js:10`），本项不覆盖固定指纹详情。
3. **既存密码保持不可见。** 原型 `P/注意事项.md:13`、`:14`、`P/js/pages.js:80`、`P/js/desktop-shell.js:132`、`P/js/modal-auth.js:26`、`:92`、`:131`；正式 `F/phone/PhoneMinePage.kt:28`、`F/desktop/DesktopPopovers.kt:203`、`F/phone/business/PhoneAccountModals.kt:33`、`F/desktop/business/DesktopAccountDialogs.kt:50`，且 `F/integration/UiModelProjection.kt:68` 投影账号显示名及来源，不带凭据。`V/DemoSecretStore.kt:37`、`V/DemoFixtures.kt:24` 证实 `password-visibility` 在官方和自有档案分别预存（不同存储键、同一合成值）。双端账号、身份四组 8 份 ARIA 无密码字段或显隐项，24 份同场景文字证据（包括元数据、动作与 DTO）无该值；手机点名字及来源进账号窗（动作 `:4`），桌面从账号菜单进（`:7`，祖先文案含「显示哪个身份」「退出全部登录」）。两端 `success` 官方／自建详情的 8 份 ARIA、两组自建详情实拍和 32 组入口矩阵亦未见密码控件。详情使用不同夹具，单列缺证。`F/integration/UiPasswordState.kt:30` 在固定 UI 树无调用点；桌面自建详情字段仅在未登录分支，由空的登录草稿接收新输入（`F/desktop/business/DesktopServerDialogs.kt:164`、`F/desktop/DesktopModel.kt:192`）。
4. **登录选择和具名关闭保持。** `P/js/modal-auth.js:119`、`P/js/app.js:118`、`:319` 的三个入口及遮罩关闭，对照 `F/phone/business/PhoneAuthModals.kt:16`、`F/desktop/business/DesktopAuthDialogs.kt:21`、`F/theme/PrototypeModal.kt:100`、`:116`，标题由 `F/phone/PhoneComponents.kt:529`、`F/desktop/DesktopModals.kt:109` 上报。25 组核心每组正式有一个具名 `dialog`，原型同组为无名 `dialog`。两端 `*-login-pick-app.aria.yml` 手机 `:8`、桌面 `:21` 可分别读三入口和「稍后再说」；详情「关闭」、官方登录「取消」、账号「完成」、显示身份「确定」在各自窗口内具名。`T/parity-overlays.spec.mjs:11` 实测一个具名窗、无旧的整窗按钮、点内保持、点外为零；`Q/results.json:3140`、`:3180` 均通过。可信 Canvas 指针记录在两份内外点击日志 `:4`、`:5`：手机 `(44,424)`／`(6,619)`、桌面 `(542,252)`／`(255,450.5)`。实际关闭动作覆盖登录选择窗的点外；其余关闭按钮由双侧语义和源码核实。
5. **登录／账号版式保持主结构。** `P/js/modal-auth.js:17`、`:143`、`P/css/shell.css:254`、`:272`、`P/css/components.css:223`、`:352` 对照 `F/phone/business/PhoneAuthModals.kt:33`、`F/phone/business/PhoneAccountModals.kt:33`、`:73`、`F/desktop/business/DesktopAuthDialogs.kt:34`、`F/desktop/business/DesktopAccountDialogs.kt:50`、`:93`。两端实拍都保留字段、取消／登录和注册链接；账号保留登录数量、两个来源行、「显示中」、身份入口和底部三动作。手机官方登录、我的账号高 **394／396、442／444 px**，底边均 `y=826`，主按钮上沿均 **724／722 px**。桌面官方登录 **394／394 px**，主按钮上沿 **545／543 px**；桌面我的账号 **442／430 px**，说明换行差见 U3。账号日志只点到身份窗；两端 `*-display-identity` 的双侧 ARIA 均保留自动优先序、两种示例身份及确定（正式手机 `:14`、桌面 `:36`），两槽均仍自动。原型 `P/js/modal-route.js:87`、`P/css/route.css:337` 与正式 `F/phone/business/PhoneModalParts.kt:98`、`F/desktop/DesktopModals.kt:266` 均用单行省略承载选择项副题。
6. **添加和明确核对路径保持。** `P/js/modal-auth.js:69`、`:77`、`P/css/pages.css:500`、`:520` 对照 `F/phone/business/PhoneServerModals.kt:21`、`:38`、`:43`、`F/phone/PhoneComponents.kt:618`、`F/desktop/business/DesktopServerDialogs.kt:40`、`:71`、`:88`、`F/desktop/DesktopComponents.kt:480`。双端第 1 步常态仅两输入，高级入口在标题处，手机可显示名称与 PEM，桌面第 1 步可显示 PEM、第 3 步保留备注入口。`T/parity-scenes.spec.mjs:109` 与双端添加日志 `:7`、`:8`、`:10`、`:11` 证实第 1 步真实展开/收起，输入数手机 **2→4→2**、桌面 **2→3→2**。录入公开字段后，日志 `:23`、`:24`、`:26`、`:27` 确认真点下一步和信任；双端第 2 步 ARIA 可读主机名、16 组四位指纹、返回和确认，固定源码为四列四行。手机图证盾牌为次要灰色，桌面由源码 `F/desktop/business/DesktopServerDialogs.kt:75` 核实。`P/js/scan.js:87` 对照 `F/phone/PhoneScanPage.kt:34`，合成服务器码经确认点击才进入指纹页（`T/parity-states.spec.mjs:33`、扫码日志 `:6`、`:7`，无认证 POST）。

## 可单改 UI 的实差（4 项）

| 项目与双侧定位 | 同版证据、影响与严重度 |
| --- | --- |
| U1 · 手机添加第 1 步顶部占位：`P/js/modal-auth.js:69`、`P/css/pages.css:500`；`F/phone/business/PhoneServerModals.kt:21`、`F/phone/PhoneComponents.kt:529` | `phone-server-add-pair.png` 窗高 **401／410 px**，主动作上沿均 `y=756`；正式步骤条上移 9 px，标题仍大致齐平，标题内高级入口不额外占正文。**布局 · 细看**；可调整步骤条到标题的占位，保留入口触控。 |
| U2 · 手机核对页主机行更紧：`P/js/modal-auth.js:81`、`P/css/components.css:374`；`F/phone/business/PhoneServerModals.kt:45`、`F/phone/PhoneComponents.kt:618` | `phone-server-fingerprint-pair.png` 窗高 **402／389 px**，确认按钮上沿均 `y=756`；正式主机名更小、更靠下方动作，16 组不受损。**字级／间距 · 细看**；可单调主机行。未实看桌面核对图，不套用测值。 |
| U3 · 桌面账号说明和垂直节奏：`P/js/modal-auth.js:143`、`P/css/components.css:359`、`:367`；`F/desktop/business/DesktopAccountDialogs.kt:54`、`:57`、`F/desktop/DesktopModals.kt:120` | `desktop-account-pair.png` 原型顺序说明两行，正式单行；已登录区随之上收，主按钮上沿 **569／561 px**。**排版 · 细看**；仅需校准说明文字度量和段距，账号数量与操作不变。 |
| U4 · Tailscale 等待标记：`P/js/modal-auth.js:37`、`:41`、`P/css/components.css:431`、`P/css/pages.css:555`；`F/phone/PhoneComponents.kt:650`、`:661`、`F/desktop/business/DesktopAuthDialogs.kt:158`、`F/desktop/DesktopComponents.kt:471` | 固定渲染源码显示原型为带箭头的刷新符号、两端正式为紫色圆弧；同版 `*-tailscale-awaiting-auth` ARIA 证明等待状态及取消。**图标 · 细看**；可单改图形，未目视这组，不据此判断连续转动。 |

## 跨层差异与依赖（7 项）

| 项目与双侧定位 | 已证差异或依赖、影响与严重度 |
| --- | --- |
| D1 · 换证重核入口寿命：`P/注意事项.md:178`；`R/engine/core/src/backend.rs:171`、`A/AccountStore.kt:181`、`:257`、`:583`、`F/integration/UiProjection.kt:82`、`F/integration/UiRuntime.kt:122`，入口 `F/phone/business/PhoneAuthModals.kt:70`、`F/phone/business/PhoneServerModals.kt:174`、`F/desktop/business/DesktopServerDialogs.kt:151`、`:201` | **信任恢复 · 关键 · 源码确认条件分支。** 已退出且无按档案错误时，复登换证失败仍拒绝请求，但重核入口依赖全局通知与窗内错误匹配。启用 `backend_api` 的周期刷新会清全局通知并跳过无会话档案，窗内错误可留而「重新核对证书」消失。需按档案保留恢复状态；本版无真实换证轨迹。 |
| D2 · 添加校验和证书模式：`P/js/modal-auth.js:208`、`:213`、`P/注意事项.md:143`；`F/phone/business/PhoneBusinessContract.kt:46`、`F/phone/business/PhoneServerModals.kt:74`、`F/desktop/business/DesktopServerDialogs.kt:51`、`A/ServerProfiles.kt:24`、`A/AccountStore.kt:85`、`R/engine/core/src/trust.rs:48`、`:95` | **校验／信任 · 关键。** 原型按钮填样例并分开报空地址、明文和短指纹；正式读实际剪贴板并合并格式提示。桌面手动添加要求指纹；手机无既有固定指纹和 PEM 时可明确选公共 CA，旧固定档案不能借此跳过核对。引擎要求 PEM 与已确认指纹一致，公共 CA 验证不能替代已固定指纹。文案可独立调整，信任边界需账号层及引擎联动。 |
| D3 · 第 3 步保存、返回、注册：`P/js/modal-auth.js:84`、`:209`、`:219`；`F/phone/business/PhoneServerModals.kt:51`、`:63`、`:90`、`F/desktop/business/DesktopServerDialogs.kt:82`、`:100`、`:108`、`:124` | **流程 · 明显。** 原型第 3 步用「名称／密码」，可返回，登录才入档；正式分开实例名和账号。手机先「信任并保存」，再提供稍后登录、登录或注册；桌面暂存信任，第 3 步返回会清密码及确认，提交才保存，尚未有匹配档案时无注册入口。双端 `*-server-credentials` ARIA（手机 `:14`、桌面 `:26`）及 `-comparison.json:41` 证实手机两槽各多一档，桌面仍仅官方档；无认证 POST、无已登录身份。统一需保留档案生命周期和显式信任。 |
| D4 · 官方登录文案、注册与详情数据：`P/js/modal-auth.js:17`、`:26`、`P/注意事项.md:171`；`F/phone/business/PhoneAuthModals.kt:37`、`:93`、`:145`、`F/desktop/business/DesktopAuthDialogs.kt:39`、`:64`、`:106`、`A/AccountStore.kt:184`、`F/integration/UiProjection.kt:33` | **文案／服务契约 · 明显。** 双端官方登录实拍和 ARIA「用户名或邮箱」变成「用户名」，后端字段为 `username`，本轮未验证邮箱。注册现读开放、邀请、关闭或不可用策略。双端官方详情语义正式缺「日本」，账号、信令、打洞及不提供中继保留；右侧为演示线路，左侧适配器主动清空（`W/design-preview/reference/adapter.js:11`），不能验收正式线路名。邮箱、地点和线路应按实际服务数据对齐。 |
| D5 · 自建转交、默认动作及后续操作：`P/js/modal-auth.js:95`、`:103`、`:108`、`:226`、`:238`、`P/注意事项.md:156`；`F/phone/business/PhoneServerModals.kt:123`、`:131`、`:154`、`F/desktop/business/DesktopServerDialogs.kt:135`、`:159`、`:164`、`:188`、`F/integration/UiModelProjection.kt:9`、`A/AccountStore.kt:270` | **能力／交互 · 明显。** 两端详情同版实拍：转交不可用，无原型的默认线路按钮；中继能力未确认，服务器 HTTPS 待测速。正式转交当前没有启用路径，默认线路要有实际候选；两份详情 DTO 的账号端仅 GET `/v0/account`，无测量或退出。正式把测量、单独退出收在其他操作，手机还可编辑地址与信任；待登录时手机另开窗，桌面可在详情输入新凭据，删除须再确认。不能以演示开关补能力，也不能把到服务器的 HTTPS 往返当设备线路延迟。 |
| D6 · Tailscale 授权、取消与详情：`P/js/modal-auth.js:37`、`:55`、`:200`；`F/phone/business/PhoneAuthModals.kt:171`、`:193`、`:222`、`F/phone/PhoneModel.kt:405`、`F/desktop/business/DesktopAuthDialogs.kt:125`、`:170`、`:198`、`F/desktop/DesktopModel.kt:520`、`F/integration/UiActions.kt:53` | **平台／引擎 · 关键。** 双端实际点开空 Auth Key 和浏览器方式（日志 `:7`、`:8`、`:10`、`:11`），各有一笔 `login_interactive`，合成等待组两槽都未登录（`T/parity-scenes.spec.mjs:98`、`*-tailscale-awaiting-auth-comparison.json`）。正式掩码 Key、不先宣称浏览器已打开；手机等待取消结果，桌面先关窗并请求退出；正式已登录详情源码显示引擎状态，而非原型演示 Tailnet 名。等待截图不替代实际授权回流、取消或 Key 结果。 |
| D7 · 身份持久化及退出反馈：`P/js/modal-route.js:122`、`P/js/modal-auth.js:184`；`F/phone/business/PhoneAccountModals.kt:81`、`:94`、`F/desktop/business/DesktopAccountDialogs.kt:101`、`F/desktop/DesktopModals.kt:229`、`F/desktop/DesktopPopovers.kt:232`、`F/integration/UiActions.kt:12`、`:29`、`A/AccountStore.kt:63`、`:366` | **持久化／反馈 · 明显。** 原型即时改演示状态；正式点选提交 `PinIdentity`、校验身份有效后持久化，失效回自动。退出逐档执行，区分本地清理和远端撤销；桌面账号菜单先收起。账号场景日志末尾只到打开身份子窗（手机 `:7`／桌面 `:10`），需真实身份和退出结果，不能只改反馈文案。 |

## 缺证（6 组）

1. **固定指纹详情及换证恢复 · 关键。** 两端详情是公共 CA、指纹核对图为新增。缺既有固定档案证书变化被拒、重核入口跨刷新、取消保留旧信任、明确确认后复登的同版完整过程；也缺 PEM 匹配／不匹配和手机公共 CA 的真实交互（`P/注意事项.md:143`、`:178`；正式 D1/D2）。上传 JUnit 的档案信任修改／密码清理用例不等于服务端换证。
2. **原生 Tailscale 授权 · 关键。** 有双端等待和合成 DTO，无本机浏览器打开及失败、授权回流、取消／过期、Auth Key 拒绝／成功、已登录详情及退出。上传 `TailscaleControlTest` 覆盖 DTO 契约，不是平台授权证据（`P/js/modal-auth.js:37`、`:55`；正式 D6）。
3. **认证、注册及详情后续动作 · 关键。** 缺官方／自建真实登录成功与失败、注册策略分支和返回；未到剪贴板导入／错误、桌面第 3 步展开备注、回退或稍后登录、展开其他操作、编辑、实测 HTTPS、单独退出或确认删除的结果（`P/js/modal-auth.js:17`、`:84`、`:92`、`:208`；正式 D2–D5）。
4. **身份选择和退出全部 · 明显。** 缺手选自有身份后留窗、确定返回、头部更新、重启保持、回自动，以及退出全部或部分失败时剩余身份与反馈（`P/js/modal-route.js:87`、`:122`、`P/js/modal-auth.js:184`；正式 D7）。
5. **同预存夹具的已登录详情 · 明显。** `password-visibility` 只有账号／身份两端四组，官方／自建详情用 `success`，也无「其他操作」展开图。应在同一预存夹具进入两种详情反查，不把当前图误判为已存密码可见（`P/注意事项.md:14`；正式见已复验第 3 项）。
6. **其他视口和原生操作 · 明显。** 缺浅色、手机横屏／软键盘、桌面窄窗的核心弹窗，以及原生读屏焦点、桌面 Esc／手机系统返回、逐个具名关闭的真实交互和进退场／连续等待时序；扫码只证合成输入的确认后跳转（`P/css/shell.css:254`、`:289`、`P/js/app.js:330`、`P/js/scan.js:67`；`F/theme/PrototypeModal.kt:86`、`F/desktop/DesktopShell.kt:99`、`F/phone/PhoneScanPage.kt:34`）。

FAIL
