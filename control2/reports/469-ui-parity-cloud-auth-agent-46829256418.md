# 490 / 469 · 双端登录、服务器信任与账号独立复验

**结论：FAIL。** 本轮两端登录窗的具名语义和点内保留、点外关闭已实证；手机官方登录与「我的账号」均只比原型高 2 px；高级入口移入标题，自建详情完整地址可读，预存密码未在账号与身份窗展示。自建详情的信息层级仍有明显差别，固定档案换证重核和原生授权仍缺关键证据。**可单改 UI 的实差 4 项、跨层依赖 7 项、缺证 6 组。**

## 固定版本与证据边界

- 只取正式 `8c5bfd2016cb7e2e577b431453ef59eb27e9542b`、[Actions 46829256418 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46829256418/attempts/1)。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 的上层提交、gitlink、SHA、run、attempt 与取证组一致。36 个原型资源与指定目录逐字节匹配；固定 `git show` 读取的 27 个本区共享源码 blob 与构建前清单匹配，183 个共享文件的清单哈希为 `8e1883643ca4c95043224316e124bafdefcb77ae7019089570d22949caec8388`（`E/build/diagnostics/shared-source-before.json:188`）。
- 静态校验 **25 组核心、32 组入口矩阵**：同版元数据、两槽状态、双侧 ARIA 和四类 PNG 头部尺寸；并排图左原型、右正式。核心只有深色标准视口。实看 **8 组**：手机 `phone-official-login`、`phone-account`、`phone-server-add`、`phone-server-fingerprint`、`phone-self-hosted-detail`（并排 `780×844`）；桌面 `desktop-server-add`、`desktop-server-credentials`、`desktop-self-hosted-detail`（并排 `2880×900`）。其余只核同版 ARIA、动作、DTO、元数据及固定源码。未使用旧图、未运行本机应用、测试或媒体。
- `E/build/diagnostics/build.log:113` 记录生产构建成功，上传的 Wasm JUnit 共 395 项、0 失败；`Q/results.json:5424` 记录 Playwright 110 项符合预期、1 项异常，本区相关的 17 个用例均通过。唯一异常是区外的**手机 Tailnet 连接选线**：全页读屏定位同时匹配两个「连接」，在 `T/parity-connect.spec.mjs:49` 终止，未到该用例的后续连接动作（`Q/results.json:124`、`:141`、`:148`）。它不否定本区具名登录窗，也不提供 Tailscale 登录授权结果。

路径：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`；`A` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain`；`T` = `R/.github/ui-parity`；`D` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/design-preview`；`V` = `D/src/wasmJsMain/kotlin/io/github/chenming0v0/oreach/preview`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46829256418`；`Q` = `E/qa/test-results`。`R/F/A/T` 下引用均为固定提交的行号。

### 同版证据索引

下列目录均在 `Q`。组名对应 `-pair.png`、`-{app,reference}.aria.yml`、`-comparison.json`；动作及 DTO 为同目录 `interactions.jsonl`、`demo-dto.json`。`*` 表示两端各一组。

| 组名 | 目录 |
| --- | --- |
| `*-login-pick`；面板内外点击 | `parity-scenes-{phone,desktop}-login-picker`；`parity-overlays-phone-moda-43922--only-outside-taps-close-it`、`parity-overlays-desktop-mo-8223f--only-outside-taps-close-it` |
| `*-official-login`、`*-official-detail` | `parity-scenes-{phone,desktop}-official-login`、`parity-scenes-{phone,desktop}-official-authenticated-details` |
| `*-tailscale-{login,auth-key,awaiting-auth}` | `parity-scenes-{phone,desktop}-tailscale-login` |
| `*-server-{add,fingerprint,credentials}`；`phone-scan-review-fingerprint` | `parity-scenes-{phone,desktop}-server-add`；`parity-states-phone-scan-server` |
| `phone-self-hosted-detail`、`desktop-self-hosted-detail` | `parity-overlays-phone-auth-394ea--self-hosted-server-details`、`parity-overlays-desktop-au-1c01f--self-hosted-server-details` |
| `*-account`、`*-display-identity` | `parity-scenes-phone-accoun-a9f59-r-reveals-saved-credentials`、`parity-scenes-desktop-acco-6f8aa-r-reveals-saved-credentials` |
| `{phone,landscape,desktop,compact}-{Dark,Light}-{signed-out,success}-{mine,servers}` | `parity-matrix-<组名>`，只作登录／账号入口和密码反查，未覆盖弹窗短视口 |

## 已复验的修复与流程

1. **无障碍与点击 · 双端已证。** 原型 `P/js/app.js:118`、`:319` 是普通 `dialog`、`aria-modal`，只在命中遮罩时关窗。正式 `F/theme/PrototypeModal.kt:100`、`:116` 分离点内与点外处理，标题由 `F/phone/PhoneComponents.kt:529`、`F/desktop/DesktopModals.kt:109` 上报。25/25 份正式核心 ARIA 均有一个按标题具名的 `dialog`，25 份原型均为无名 `dialog`。例如 `phone-login-pick-app.aria.yml:8`、`desktop-login-pick-app.aria.yml:21` 下三入口及「稍后再说」分别可读，未再出现整窗同名按钮。`T/parity-overlays.spec.mjs:11` 断言唯一具名窗、无旧名按钮、内点后仍在、外点后为零；`Q/results.json:3149`、`:3189` 均通过。对应动作日志 `:4`、`:5` 为可信 Canvas 指针：手机 `(44,424)`／`(6,619)`，桌面 `(542,252)`／`(255,450.5)`。实点覆盖两端登录选择窗，原生焦点管理另验。
2. **手机高度 · 紧凑修复已实拍。** 原型 `P/js/modal-auth.js:17`、`:143`，`P/css/shell.css:254`、`:272`、`P/css/components.css:223`、`:352`；正式 `F/phone/business/PhoneAuthModals.kt:33`、`:42`、`F/phone/business/PhoneAccountModals.kt:33`、`:73`、`F/phone/PhoneComponents.kt:529`、`:579`、`:588`。按原图面板直边（高度单位 px，原型／正式）量得官方登录 **394／396**、我的账号 **442／444**；四个面板下边界均为 `y=826`，主按钮上沿均为 **724／722**。字段、两个账号行和底部链接未因压缩移除，账号仍显示来源和「显示中」。
3. **高级入口 · 标题收纳已证，能力分步保留。** 原型 `P/js/modal-auth.js:69`、`:84`、`P/css/components.css:352` 的默认正文各只有两字段。正式手机在第 1 步标题右侧保留名称和可选 PEM（`F/phone/business/PhoneServerModals.kt:22`、`:38`）；桌面第 1 步标题右侧保留 PEM、第 3 步标题右侧保留服务器备注（`F/desktop/business/DesktopServerDialogs.kt:40`、`:48`、`:88`、`:96`）。三组并排图和 `phone-server-add-app.aria.yml:15`、`desktop-server-add-app.aria.yml:28`、`desktop-server-credentials-app.aria.yml:28` 确认入口为独立具名按钮，不额外占正文整行；桌面第 1／3 步高 **402／398、380／384 px**。两端第 1 步真实点开、收起（动作日志 `:7`、`:8`、`:10`、`:11`），收起前祖先文案含预期字段，`T/parity-scenes.spec.mjs:109` 断言输入框分别 **手机 2→4→2、桌面 2→3→2**。桌面第 3 步仅看到收起态和源码，没有展开动作。
4. **指纹与扫码确认 · 新增手动流程双端已证。** `P/js/modal-auth.js:77`、`P/css/pages.css:520` 要求分段核对，`P/js/scan.js:87` 只将已确认的码带入第 2 步；正式 `F/phone/business/PhoneServerModals.kt:43`、`F/phone/PhoneComponents.kt:613`、`F/desktop/business/DesktopServerDialogs.kt:71`、`F/desktop/DesktopComponents.kt:480` 同为四列四行，主机盾牌已改次要灰色（手机实拍、桌面源码）。两端第 2 步 ARIA 有主机名、16 组指纹、返回及明确信任，日志 `:23`、`:26` 确认真实下一步和信任。合成扫码确认日志 `parity-states-phone-scan-server/interactions.jsonl:6` 进入 `phone-scan-review-fingerprint`，无后端 POST（`T/parity-states.spec.mjs:33`、`F/phone/PhoneScanPage.kt:34`）；不是换证或实际相机证据。
5. **完整地址 · 两端详情实拍及 ARIA 均已证。** `P/js/modal-auth.js:92`、`:99`、`P/css/components.css:390` 对照 `F/phone/business/PhoneServerModals.kt:122`、`:126`、`F/desktop/business/DesktopServerDialogs.kt:153`、`:156`。两端日志 `:4`、`:5` 确认点开同一服务器；命名窗内断言完整 URL（`T/parity-overlays.spec.mjs:82`、`:88`，`Q/results.json:3424`、`:3469`）。地址为 `https://home.preview.example.invalid`，手机两侧完整换行、桌面一行；`phone-self-hosted-detail-app.aria.yml:15`、同组 `reference.aria.yml:16`、桌面 `app.aria.yml:32`、同组 `reference.aria.yml:30` 无省略。正式两个槽均带有效自建身份，样本为公共 CA，不代表固定指纹详情；桌面固定指纹值已接等宽参数（`F/desktop/business/DesktopServerDialogs.kt:158`、`F/desktop/DesktopModals.kt:160`），仍待该状态的图证。
6. **已存密码 · 账号与身份窗有反向证据。** `P/注意事项.md:13`、`:14`，`P/js/pages.js:80`、`P/js/desktop-shell.js:132`、`P/js/modal-auth.js:26`、`:92`、`:131` 对照 `F/phone/PhoneMinePage.kt:28`、`F/desktop/DesktopPopovers.kt:203`、`F/phone/business/PhoneAccountModals.kt:33`、`F/desktop/business/DesktopAccountDialogs.kt:50`、`F/phone/business/PhoneAuthModals.kt:144`、`F/desktop/business/DesktopAuthDialogs.kt:105` 及两端自建详情实现。与构建清单匹配的 `V/DemoSecretStore.kt:37` 确认 `password-visibility` 同时预存官方、自有两个条目（`V/DemoFixtures.kt:24`，同一合成值、不同保存键）。账号和身份四组的 8 份 ARIA 无密码字段／显隐；其 16 份文字证据（含动作、DTO、状态）均无该值。桌面已登录菜单见账号场景动作 `:7`，手机点名字／来源进账号窗；四组已登录 `success` 详情的 8 份 ARIA、两张自建详情图及入口矩阵无密码控件，但详情没有使用专门预存密码的场景。历史 `F/integration/UiPasswordState.kt:30` 无 UI 调用点；当前凭据栏为新输入，桌面自建详情只在未登录分支提供（`F/desktop/business/DesktopServerDialogs.kt:163`）。
7. **三入口与账号选择 · 结构对照完成。** `P/js/modal-auth.js:17`、`:45`、`:119`、`:143`、`P/js/core.js:95` 对照 `F/phone/business/PhoneAuthModals.kt:16`、`:30`、`:193`、`F/desktop/business/DesktopAuthDialogs.kt:21`、`:34`、`:170`、`F/integration/UiModelProjection.kt:58`。双端入口顺序、三种底色的源码、官方表单的取消／登录／注册，以及 Tailscale 的两登录方式、展开空 Key 后仍保留两方法卡均符合结构。双端 `*-account` 有管理登录、完成、退出全部；`*-display-identity` 保留自动优先序、两身份、确定，两个槽均为自动。副题单行省略由 `P/js/modal-route.js:87`、`P/css/route.css:337` 对照 `F/desktop/DesktopModals.kt:259`、`F/phone/business/PhoneModalParts.kt:98` 确认源码，未目视本轮身份子窗；未把打开子窗计作切换成功。

## 可单改 UI 的实差（4 项）

| 项目与两侧定位 | 同版证据、影响与显著度 |
| --- | --- |
| U1 · 手机添加第 1 步留白：`P/js/modal-auth.js:69`、`P/css/pages.css:500`、`P/css/components.css:352`；`F/phone/business/PhoneServerModals.kt:21`、`F/phone/PhoneComponents.kt:529` | `phone-server-add-pair.png` 默认窗高 **401／410 px**、主按钮同在 `y=756`，额外高度留在上方而非多一行高级控件。**布局 · 细看**；可单调步骤条到标题的占位，保留入口触控。 |
| U2 · 手机指纹主机行紧于原型：`P/js/modal-auth.js:81`、`P/css/components.css:374`；`F/phone/business/PhoneServerModals.kt:45` | `phone-server-fingerprint-pair.png` 上沿 `y=424／437`、底部动作齐平。盾牌已同为灰色，正式的主机文字更小、靠近下方动作，未影响逐组读指纹。**布局 · 细看**；可单调主机行字级与间距。桌面没有实看该组，不套用手机测值。 |
| U3 · 自建详情转交信息层级：`P/js/modal-auth.js:103`、`P/css/components.css:374`；`F/phone/business/PhoneServerModals.kt:129`、`F/phone/PhoneComponents.kt:556`、`F/desktop/business/DesktopServerDialogs.kt:159`、`F/desktop/DesktopModals.kt:160` | 双端 `*-self-hosted-detail-pair.png`、ARIA：正式将「接受官方转交」挤进固定标签列、折为两行，解释消失，「其他操作」跟在其下；普通窗短 **手机 46／桌面 50 px**。**信息层级 · 明显**；可单改为清晰的标签与状态布局。开关、默认动作和测速依赖见 D5，不能用视觉占位冒充能力。 |
| U4 · Tailscale 等待图形：`P/js/modal-auth.js:37`、`:41`、`P/css/components.css:431`、`P/css/pages.css:555`；`F/phone/PhoneComponents.kt:645`、`:656`、`F/desktop/business/DesktopAuthDialogs.kt:158`、`F/desktop/DesktopComponents.kt:471` | `*-tailscale-awaiting-auth` ARIA 有等待状态和取消；静态源码显示原型为带箭头的刷新图标、正式为紫色圆弧。桌面等待卡仍为 `18 dp` 圆角和竖内距、最低 `80 dp`，本轮未目视该卡。**图标 · 细看**；可单改图形，持续动效和浏览器跳转不由静帧推断。 |

## 跨层依赖（7 项）

| 项目与两侧定位 | 可见/流程影响、证据与级别 |
| --- | --- |
| D1 · 固定证书变更后重核入口的生命周期：`P/注意事项.md:178`；`R/engine/core/src/backend.rs:173`、`A/AccountStore.kt:181`、`:257`、`:583`、`F/integration/UiProjection.kt:82`、`F/integration/UiRuntime.kt:122`，入口 `F/phone/business/PhoneServerModals.kt:173`、`F/desktop/business/DesktopServerDialogs.kt:200` | 旧有 PIN、已退出且无按档案通知时，复登失败仍被拒；当重核入口只靠全局错误匹配时，启用 `backend_api` 的周期刷新清全局通知并跳过未存会话的档案，窗内错误可留而「重新核对证书」消失。**信任恢复 · 关键 · 当前源码确认该分支，未实拍换证**；应按档案保留恢复状态，不放宽校验。非单改样式。 |
| D2 · 添加验证、剪贴板及 CA/PEM：`P/js/modal-auth.js:207`、`:213`、`P/注意事项.md:143`；`F/phone/business/PhoneBusinessContract.kt:46`、`F/phone/business/PhoneServerModals.kt:74`、`F/desktop/business/DesktopServerDialogs.kt:51`、`A/ServerProfiles.kt:24`、`A/AccountStore.kt:85`、`R/engine/core/src/trust.rs:48`、`:95` | 原型填示例并分别报空地址、明文 URL、短指纹；正式读剪贴板、合并校验提示。桌面手动添加要求非空指纹，手机无旧固定指纹且无 PEM 时可进入明确的公共 CA 确认。固定指纹仍须明确信任，CA 不能代替已固定指纹，PEM 与确认指纹须匹配。当前只经真实指针填公开字段。**校验 · 关键**；错误文案可独立改，信任边界需账号层及引擎。 |
| D3 · 第 3 步保存、回退与注册：`P/js/modal-auth.js:77`、`:84`、`:209`；`F/phone/business/PhoneServerModals.kt:51`、`:63`、`:90`、`F/desktop/business/DesktopServerDialogs.kt:82`、`:100`、`:108`、`:124` | 两端分开账号、实例名。原型第三步可返回且登录才入档；手机先「信任并保存」，再「稍后登录」或登录，并提供注册；桌面暂存信任，返回会清密码和确认，提交才保存，首次新增的第三步无注册入口，已有匹配档案才显示。`*-server-credentials` 双侧 ARIA、动作 `:26`、`-comparison.json:41`／`:105` 及 DTO 证明手机两槽各多一档、桌面仍只有官方档，两端无认证 POST、无已登录身份。**流程 · 明显**；统一行为需保留档案生命周期和显式信任。 |
| D4 · 官方登录/详情的数据差：`P/js/modal-auth.js:17`、`:26`、`:31`、`P/注意事项.md:171`；`F/phone/business/PhoneAuthModals.kt:37`、`:93`、`:145`、`F/desktop/business/DesktopAuthDialogs.kt:39`、`:64`、`:106`、`F/integration/UiProjection.kt:33`、`A/AccountStore.kt:184` | `*-official-login` ARIA 和手机实拍显示「用户名或邮箱」变为「用户名」，注册接真实开放/邀请/关闭策略。`*-official-detail` ARIA 显示正式缺「日本」，账号、信令、打洞及不提供中继保留；右侧是演示候选，左侧图适配器清空线路（经清单核对的 `D/reference/adapter.js:11`），不能据此通过独立线路名。**文案/服务能力 · 明显**；邮箱、地点与线路需服务契约或目录，不能照抄样例。 |
| D5 · 自建转交、默认、测速、复登与移除：`P/js/modal-auth.js:95`、`:103`、`:108`、`:226`、`:238`、`P/注意事项.md:156`；`F/phone/business/PhoneServerModals.kt:123`、`:134`、`:153`、`F/desktop/business/DesktopServerDialogs.kt:135`、`:159`、`:177`、`:187`、`F/integration/UiModelProjection.kt:9`、`A/AccountStore.kt:270` | 两端详情实拍均为转交「暂不可用」、无「设为默认线路」、中继能力未确认、服务器 HTTPS 待测速；原型样例有开关和默认动作。双端 DTO 只有初始化账号 GET，无测量、拨号、退出。正式把测量及单登退出收在「其他操作」，手机还可编辑地址和信任；未登录手机开独立窗，桌面在详情填新凭据；移除须二次确认。**能力/交互 · 明显**；转交依后端、默认依候选；保持真实复登和清理，HTTPS 往返不能当设备线路延迟。 |
| D6 · Tailscale 授权与已登录详情：`P/js/modal-auth.js:37`、`:55`、`:200`；`F/phone/business/PhoneAuthModals.kt:170`、`:193`、`:222`、`F/phone/PhoneModel.kt:405`、`:549`、`F/desktop/business/DesktopAuthDialogs.kt:130`、`:168`、`:181`、`:198`、`F/desktop/DesktopModel.kt:520`、`F/integration/UiActions.kt:53` | 两端日志 `:7`、`:10` 真点 Key 模式、浏览器授权；DTO 各一笔 `login_interactive`，等待组为 `synthetic-account-service`、两个槽均未登录。正式 Key 掩码、前缀提示；等待文案不提前声称浏览器已开，手机取消等退出结果，桌面先关窗并请求取消。已登录详情正式从引擎状态读「状态」而非原型演示 Tailnet 名称。**平台/引擎 · 关键**；等待静帧不能代授权、回流、取消或 Auth Key 结果。 |
| D7 · 显示身份持久化及退出反馈：`P/js/modal-route.js:122`、`P/js/modal-auth.js:184`；`F/phone/business/PhoneAccountModals.kt:81`、`:94`、`F/desktop/business/DesktopAccountDialogs.kt:101`、`F/desktop/DesktopModals.kt:221`、`F/desktop/DesktopPopovers.kt:232`、`F/integration/UiActions.kt:12`、`A/AccountStore.kt:63`、`:366` | 原型点选即更新并留窗，退出全部直接清状态。正式选项提交 `PinIdentity`，失效时回自动；退出逐档处理并区分本地清理与远端撤销，桌面账号菜单先收起再报结果。账号日志最后只到打开身份子窗，没有选项、确认或退出事件。**持久化/反馈 · 明显**；需真实账号状态及退出结果，不能以改文案替代。 |

## 缺证（6 组）

1. **固定指纹详情与换证重核 · 关键。** 双端实拍都是公共 CA，核对图都是新增；缺旧证变化的拒绝、重核入口跨刷新、取消保留旧信任、显式确认后复登。另缺 PEM 匹配／不匹配、手机初次公共 CA 及真实剪贴板错误（`P/注意事项.md:143`、`:178`；D1/D2 正式定位）。
2. **原生 Tailscale · 关键。** 缺双端实际打开浏览器、授权回流、打开失败、取消／过期、Auth Key 拒绝与成功、已登录详情及退出。云端只有空 Key 与合成等待（`P/js/modal-auth.js:37`、`:55`；D6 正式定位）。
3. **登录、注册与服务器后续操作 · 关键。** 缺官方/自建的真实认证、错误、不同注册策略及返回；缺桌面第三步展开备注、两端回退或稍后登录、编辑、其他操作、测量、单独退出和确认删除的结果。云端只走到空凭据表单或打开详情（`P/js/modal-auth.js:17`、`:84`、`:92`；D3/D4/D5 正式定位）。
4. **身份选择与退出全部 · 明显。** 缺手选自有身份后留窗、确定返回、头部更新、恢复自动与失效回退；缺退出全部成功和部分失败的剩余身份及提示（`P/js/modal-route.js:87`、`:122`、`P/js/modal-auth.js:184`；D7 正式定位）。
5. **同预存密码夹具进入详情 · 明显。** `password-visibility` 只取账号窗与身份窗，官方与自建详情为 `success`。补同夹具下两个已登录详情（含「其他操作」展开），检查无密码读值及显隐入口（`P/注意事项.md:14`；第 6 项正式定位）。
6. **短视口、原生交互、连续状态 · 明显。** 缺浅色、手机横屏/软键盘、桌面窄窗核心弹窗和跨窗返回；外围点击只覆盖登录选择窗，缺原生读屏焦点、键盘/系统返回、进退场及等待动画的连续证据。扫码只见合成输入确认后的指纹，无实际相机；本区无真实媒体证据（`P/css/shell.css:254`、`:289`、`P/js/app.js:330`；`F/theme/PrototypeModal.kt:86`、`F/phone/PhoneComponents.kt:574`、`F/phone/PhoneShell.kt:140`、`F/desktop/DesktopModals.kt:98`、`F/desktop/DesktopShell.kt:99`）。

FAIL
