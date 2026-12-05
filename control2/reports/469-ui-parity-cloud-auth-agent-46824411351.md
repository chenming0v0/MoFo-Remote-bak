# 485 / 469 · 双端三类登录、证书与账号云端独立复验

**结论：FAIL。** 两端已补到已登录自建详情，完整 HTTPS 地址在画面及读屏里均可读。桌面等待卡高度、身份副题单行已修复；预存密码夹具下的账号窗和身份子窗未展示密码。手机官方登录与「我的账号」仍明显偏高，普通添加流程额外占用一行高级入口，两端自建详情仍有操作与信息层级差异。固定指纹换证重核、退出结果、原生授权仍缺关键证据。

## 固定版本与取证范围

- 正式 SHA `0dd46d98de7f4d3bf05fc26deea8a1810b1ed028`，[Actions 46824411351 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46824411351/attempts/1)。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 的上层提交、正式 gitlink、SHA、run、attempt 与逐组元数据一致。Wasm 生产构建成功（`E/build/diagnostics/build.log:113`），上传的 Wasm JUnit XML 合计 395 项、0 失败，Playwright 109 项符合预期、0 异常（`Q/results.json:5332`）。这是云端构建与回归状态，界面结论另行判定。
- 按 `P/index.html:7`、`:25` 实际载入的 CSS／JS 及 `P/注意事项.md` 比较，36 个原型依赖资源的字节哈希全部吻合。固定 `git show` 读取的 33 个本区共享源码 blob 全部与清单一致；183 项共享源码清单聚合哈希 `464b47277efd23cefc942c197de77e249cbde1521a9a4ac5747dd62beee8acbc` 与构建前清单及逐组元数据一致（`E/build/diagnostics/shared-source-before.json:188`）。云端适配器只用于解释演示数据，不替代原型。
- **57 组**有效文件：25 组核心、32 组「服务器／我的」入口矩阵。均核 SHA／run／attempt、原型在左、正式在右、四类 PNG 头部尺寸、双侧 ARIA、主题／场景及两槽状态。读完 50 份核心 ARIA；矩阵只核认证入口与既存密码反查。核心全深色：登录选择、官方表单和 Tailscale 为 `signed-out`，添加三步为 `empty`（左侧 `signed-out` 并清空服务器），两类详情为 `success`，账号和身份为 `password-visibility`。等待与第 3 步各两组标为 `synthetic-account-service`，扫码后核对一组标为 `synthetic-camera-input`。

路径：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`；`A` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain`；`D` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/design-preview`；`V` = `D/src/wasmJsMain/kotlin/io/github/chenming0v0/oreach/preview`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46824411351`；`Q` = `E/qa/test-results`。`R`、`F`、`A` 的行号来自固定提交。

### 实看 8 张并排图

| 视口／并排尺寸 | 实看图组（`-pair.png`） |
| --- | --- |
| 手机 `390×844`／`780×844` | `phone-self-hosted-detail`、`phone-account`、`phone-official-login`、`phone-server-add` |
| 桌面 `1440×900`／`2880×900` | `desktop-self-hosted-detail`、`desktop-tailscale-awaiting-auth`、`desktop-display-identity`、`desktop-server-credentials` |
| 手机横屏 `844×390`／`1688×390`；桌面窄窗 `960×640`／`1920×640` | 无核心弹窗图；仅入口矩阵，未目视 |

### 同版证据定位

目录均在 `Q`。组名对应 `-pair.png`、`-{app,reference}.aria.yml` 和 `-comparison.json`。其余 17 组核心图只核双侧读屏、比较元数据内 `final_state`、同目录 `interactions.jsonl` 及 `demo-dto.json`。`{phone,desktop}` 表示双端各一份。

| 组名 | 目录 |
| --- | --- |
| `{phone,desktop}-login-pick` | `parity-scenes-{phone,desktop}-login-picker` |
| `{phone,desktop}-official-login`／`{phone,desktop}-official-detail` | `parity-scenes-{phone,desktop}-official-login`／`parity-scenes-{phone,desktop}-official-authenticated-details` |
| `{phone,desktop}-tailscale-{login,auth-key,awaiting-auth}` | `parity-scenes-{phone,desktop}-tailscale-login` |
| `{phone,desktop}-server-{add,fingerprint,credentials}`／`phone-scan-review-fingerprint` | `parity-scenes-{phone,desktop}-server-add`／`parity-states-phone-scan-server` |
| `phone-self-hosted-detail`／`desktop-self-hosted-detail` | `parity-overlays-phone-auth-394ea--self-hosted-server-details`／`parity-overlays-desktop-au-1c01f--self-hosted-server-details` |
| `{phone,desktop}-{account,display-identity}` | `parity-scenes-phone-accoun-a9f59-r-reveals-saved-credentials`／`parity-scenes-desktop-acco-6f8aa-r-reveals-saved-credentials` |
| `{phone,landscape,desktop,compact}-{Dark,Light}-{signed-out,success}-{mine,servers}` | `parity-matrix-<组名>`；只佐证入口和已登录展示 |

## 已核对的对齐项与本轮修复

1. **自建详情地址（C29）：双端实拍、语义确认。** `R/.github/ui-parity/parity-overlays.spec.mjs:63` 点击「演示家庭服务器」，在该详情的可访问名称内断言「地址」后是完整 `https://home.preview.example.invalid`（`:70`），再拍图（`:73`）。两端 `interactions.jsonl:4` 命中服务器行，`:5` 为可信指针事件；`Q/results.json:3349`、`:3394` 均通过。`phone-self-hosted-detail-app.aria.yml:14`、`desktop-self-hosted-detail-app.aria.yml:31` 和两侧画面都能读出相同完整 URL。手机原型在域名末段前换行，正式在协议后换行；桌面两侧均一行。正式两槽均有有效 `SelfHosted` 身份，样本为公共 CA、未选目标、待测速。原型 `P/js/modal-auth.js:92`、`:99`、`P/css/components.css:390`；正式 `F/phone/business/PhoneServerModals.kt:124`、`F/desktop/business/DesktopServerDialogs.kt:152`。
2. **预存密码（C35）：本轮无密码展示或显隐入口。** `V/DemoSecretStore.kt:37` 在 `password-visibility` 为官方、自有各存一个不同的合成密码（`V/DemoFixtures.kt:24`；两文件哈希匹配构建清单）。双端账号与身份的 8 份 ARIA、同夹具交互／DTO／状态历史都无两个密码值，窗内无密码输入或显隐控件；手机账号、桌面身份图相符。桌面账号日志 `interactions.jsonl:7` 的菜单祖先文本有身份、账号、显示身份、线路与登录和退出，没有密码字段或显隐；手机点击已登录头部进账号窗。四组 `success` 详情的 8 份 ARIA、两张自建详情图和 32 组入口矩阵的双侧 ARIA 都无密码字段或动作；`success` 详情没有专门注入上述预存密码。原型 `P/注意事项.md:13`、`:14`、`P/js/pages.js:80`、`P/js/desktop-shell.js:132`、`P/js/modal-auth.js:26`、`:92`、`:131`；正式 `F/phone/PhoneMinePage.kt:28`、`F/desktop/DesktopPopovers.kt:203`、`F/phone/business/PhoneAccountModals.kt:33`、`F/desktop/business/DesktopAccountDialogs.kt:50`、`F/phone/business/PhoneAuthModals.kt:139`、`F/desktop/business/DesktopAuthDialogs.kt:103`、`F/phone/business/PhoneServerModals.kt:119`、`F/desktop/business/DesktopServerDialogs.kt:159`。旧的 `F/integration/UiPasswordState.kt:30` 读取辅助无正式 UI 挂载；复登密码为新输入，桌面自建详情仅未登录分支渲染该字段。
3. **桌面等待卡（C07）：高度和底部间距已对齐。** 实看 `desktop-tailscale-awaiting-auth`，按原图平直边量得原型／正式 **81／80 px**，卡底至取消按钮均约 **22 px**。正式圆角 `18 dp`、竖内距 `18 dp`、最低 `80 dp`；原型圆角和竖内距各 `18 px`。桌面整窗仍短约 26 px，主要因正式说明只占一行，且不预先宣称已打开浏览器。手机圆角、内距仅核源码，两端等待 ARIA 均读到授权地址、进度和取消。`P/js/modal-auth.js:37`、`P/css/pages.css:555`；`F/desktop/business/DesktopAuthDialogs.kt:154`、`F/phone/business/PhoneAuthModals.kt:181`、`F/phone/PhoneComponents.kt:645`。同组 `interactions.jsonl:10` 点击浏览器方式，`demo-dto.json` 每端各一条 `login_interactive`；是演示 URL，两槽仍未登录。
4. **桌面身份副题（C36、C40）：已恢复单行省略。** `desktop-display-identity` 两侧均为副题单行、三行等高、末尾勾位与「确定」保留，唯一勾在「自动」。正式第三行灰底与指针 `(720,512)` 留在该行相符（`interactions.jsonl:10`、`:11`），不是第二个选中项。源码为 `maxLines = 1` 和 `Ellipsis`；双侧身份读屏保留副题全文，各自都未标 `selected`。原型 `P/js/modal-route.js:73`、`:87`、`:122`、`P/css/route.css:301`、`:337`；正式 `F/desktop/DesktopModals.kt:213`、`:241`、`:252`、`F/phone/business/PhoneModalParts.kt:98`。本轮只打开子窗，手选与确认联动待验。
5. **三入口、官方表单和账号结构（C04–C06、C11、C38–C42）。** `*-login-pick` 的顺序、文案为官方账号 → 自己的服务器 → Tailscale → 稍后再说，三色由源码确认；手机将「稍后再说」放在滚动正文外，上距 `6 dp`。`*-official-login` 有公益说明、账号／密码、取消／登录、注册链接；`*-tailscale-login`、`*-tailscale-auth-key` 的方法副题以及展开后保留两张方法卡的结构一致。`*-account` 同为两个身份、来源、「显示中」、自动、管理登录／完成／退出全部；手机显示行内距 `24/20 dp`，两槽自动显示官方。`P/js/modal-auth.js:17`、`:45`、`:119`、`:143`、`P/js/core.js:95`、`P/css/pages.css:539`；`F/phone/business/PhoneAuthModals.kt:16`、`:30`、`:193`、`F/desktop/business/DesktopAuthDialogs.kt:21`、`:34`、`:170`、`F/phone/business/PhoneAccountModals.kt:33`、`:59`、`F/desktop/business/DesktopAccountDialogs.kt:50`、`:78`、`F/integration/UiModelProjection.kt:58`。其余未经目视的卡间距不判对齐。
6. **添加、核对、官方详情主文案（C12、C13、C16、C18、C20、C22）。** `*-server-add` 有 TUI 两凭证提示、HTTPS 地址、SHA-256、粘贴／下一步；两端 `interactions.jsonl:7`、`:12`、`:17`、`:20` 记录聚焦两字段、点下一步及显式信任。两端 `*-server-fingerprint` 及手机扫码后的六份 ARIA 都有 16 组指纹、主机名、返回和信任；四列四行、`26 dp` 行高、`2 dp` 行间距由组件确认，未目视。扫码确认只进入核对（`R/.github/ui-parity/parity-states.spec.mjs:33` 和对应日志 `:6`），无登录请求。第 3 步均说明账号由该自有服务器验证且请求不经官方后端；`*-official-detail` 双侧均有账号、信令、打洞判定、不提供中继及退出／关闭。`P/js/modal-auth.js:26`、`:69`、`:77`、`:84`、`P/js/scan.js:87`、`P/css/pages.css:520`；`F/phone/business/PhoneServerModals.kt:22`、`:41`、`F/desktop/business/DesktopServerDialogs.kt:39`、`:68`、`:85`、`F/phone/PhoneScanPage.kt:34`、`F/phone/PhoneComponents.kt:602`、`F/desktop/DesktopComponents.kt:480`、`F/phone/business/PhoneAuthModals.kt:139`、`F/desktop/business/DesktopAuthDialogs.kt:103`。

## 可单改 UI 的残差

| 位置／复现及证据 | 原型与固定实现差别 | 类型 · 显著度 · 建议 |
| --- | --- | --- |
| 手机官方登录、我的账号；`phone-official-login-pair.png`、`phone-account-pair.png` | 原型贴底与标题间距见 `P/css/shell.css:254`、`P/css/components.css:352`，内容见 `P/js/modal-auth.js:17`、`:143`。正式也贴底，但按原图底色上沿分别上移约 **22 px、26 px**，主按钮上移约 **12–13 px**。`F/phone/business/PhoneAuthModals.kt:33`、`F/phone/business/PhoneAccountModals.kt:33`、`F/phone/PhoneComponents.kt:526`、`:569`、`:578`。 | 布局 · 一眼；核标题、按钮和底部链接垂直间距，保留可滚正文。其余弹窗不套用该测值。 |
| 双端添加第 1 步、桌面第 3 步；`phone-server-add-pair.png`、`desktop-server-credentials-pair.png`、双端第 1 步 ARIA | 原型两字段后即主操作（`P/js/modal-auth.js:69`、`:84`）；正式默认显示「高级选项」，手机第 1 步上沿高约 **39 px**，桌面第 3 步居中窗总高约多 **38 px**。手机第 1 步展开有名称与 PEM；桌面第 1 步展开有 PEM，第 3 步有备注（`F/phone/business/PhoneServerModals.kt:30`、`F/desktop/business/DesktopServerDialogs.kt:42`、`:88`）。 | 控件／布局 · 一眼；可收纳入口或缩紧占位，保留真实名称／备注／PEM 能力。展开状态未被点击。 |
| 指纹核对主机行；`*-server-fingerprint`、`phone-scan-review-fingerprint` ARIA＋源码 | 原型灰盾置于标准信息行（`P/js/modal-auth.js:81`、`P/css/components.css:374`）；两端正式为蓝盾及更紧凑的独立行（`F/phone/business/PhoneServerModals.kt:43`、`F/desktop/business/DesktopServerDialogs.kt:73`）。 | 颜色／间距 · 细看；静态确认，具体位置未目视。保持四列四行及显式信任。 |
| 桌面 Tailscale 等待图标；`desktop-tailscale-awaiting-auth-pair.png` | 卡形已对齐，原型为带箭头的刷新形旋转图标（`P/js/modal-auth.js:41`、`P/css/components.css:431`），正式为紫色圆弧（`F/desktop/business/DesktopAuthDialogs.kt:162`、`F/desktop/DesktopComponents.kt:470`）；手机源码同为圆弧（`F/phone/PhoneComponents.kt:634`）。 | 图标 · 细看；可单改图形，保留实际状态驱动；静帧不核动效。 |
| 官方详情副题；`*-official-detail` 双侧 ARIA | 原型「公益后端 · 日本 · 永不收费」（`P/js/modal-auth.js:28`、`P/注意事项.md:171`），正式两端省略地点（`F/phone/business/PhoneAuthModals.kt:145`、`F/desktop/business/DesktopAuthDialogs.kt:106`）。 | 文案 · 细看；有权威部署数据再补地点，当前读屏已确认差别。 |
| 已登录自建详情普通视图；双端 `*-self-hosted-detail-pair.png`、ARIA | 原型把「官方转交」、说明及开关放在同区（`P/js/modal-auth.js:103`）；正式固定键列把「接受官方转交」折成两行，值为「暂不可用」，底部多「其他操作」，原型蓝色主操作缺位。`F/phone/business/PhoneServerModals.kt:127`、`F/desktop/business/DesktopServerDialogs.kt:155`、`F/phone/PhoneComponents.kt:546`、`F/desktop/DesktopModals.kt:153`。 | 信息层级 · 一眼；可单改标签与次级入口，保留真实不可用提示；开关及默认动作需协同。 |
| 固定指纹档案详情；双端 `*-self-hosted-detail` 是公共 CA，固定指纹分支只核源码 | 原型分组用等宽值（`P/js/modal-auth.js:101`）；手机等宽，桌面分组后走普通值文字（`F/phone/business/PhoneServerModals.kt:126`、`F/desktop/business/DesktopServerDialogs.kt:154`、`F/desktop/DesktopModals.kt:157`）。 | 样式 · 细看；桌面可独立对齐，公共 CA 图不能核固定指纹可读性。 |
| 本区登录、账号及详情弹窗读屏；例 `phone-self-hosted-detail-reference.aria.yml:15`、同组 `app.aria.yml:14`、`desktop-display-identity-app.aria.yml:36` | 原型是 `role="dialog" aria-modal="true"`（`P/js/app.js:118`）。正式 Wasm 快照罩层、面板均暴露为重名嵌套按钮，正文并进整窗按钮名而重复，子控件仍可读。对应正式遮罩及面板的 `clickable`（`F/theme/PrototypeModal.kt:82`、`:90`、`:95`）。自建地址通过改用合并名称取证，未修正这层语义。 | 无障碍结构 · 读屏明显；可独立调整，保留点外关闭及子操作，原生读屏另验。 |

## 账号、后端、引擎与平台协同

| 位置／复现 | 原型、正式及同版证据 | 分类 · 显著度 |
| --- | --- | --- |
| 固定档案换证后复登（C15）；已退出、无保存令牌、无该档案独立通知 | `P/注意事项.md:178` 要求变化后再次确认。引擎拒绝且返回 `identity_changed`（`R/engine/core/src/backend.rs:173`）；直接登录失败时账号层转成全局 `fingerprint`，`needsPinReview` 以全局通知和表单错误匹配作回退（`A/AccountStore.kt:181`、`:583`、`F/integration/UiProjection.kt:82`）。启用 `backend_api` 的 60 秒刷新清全局通知且跳过无令牌档案（`F/integration/UiRuntime.kt:122`、`A/AccountStore.kt:256`），表单错误可留着而「重新核对证书」消失。入口：`F/phone/business/PhoneAuthModals.kt:70`、`F/phone/business/PhoneServerModals.kt:171`、`F/desktop/business/DesktopServerDialogs.kt:156`、`:196`。 | 恢复入口生命周期 · 一眼 · 静态确认、缺换证动作。应把重核原因绑定档案或提交，保持拒绝策略。 |
| 第 1、2 步粘贴、CA、PEM（C17、C19） | 原型填样例，分别报空地址、HTTP、短指纹（`P/js/modal-auth.js:207`、`:213`，`P/注意事项.md:143`）；正式读真实剪贴板、合并提示。桌面要求非空指纹，手机无旧 PIN 且无 PEM 时可进公共 CA 确认（`F/phone/business/PhoneBusinessContract.kt:46`、`F/phone/business/PhoneServerModals.kt:72`、`F/desktop/business/DesktopServerDialogs.kt:49`、`A/ServerProfiles.kt:24`）。已有 PIN 不会被 CA 绕过，保存须明确确认，连接时精确比对 PIN 后仍验名称和有效期，导入 PEM 须与确认指纹匹配（`A/AccountStore.kt:85`、`R/engine/core/src/trust.rs:48`、`:95`）。添加云端记录只填公开字段、无粘贴、PEM 或失败。 | 校验 · 细看；提示可按字段单改 UI，CA／PIN／PEM 边界需协同。 |
| 第 3 步保存、回退与首次注册（C14、C18） | 原型信任只前进，第 3 步可返回，提交登录才入档（`P/js/modal-auth.js:77`、`:84`、`:209`）。手机「信任并保存」已入档，第 3 步为「稍后登录」而非返回，且有注册；桌面「信任并继续」暂存确认，返回会清本次信任和密码，提交才保存后认证。桌面首次第 3 步无注册链接，有已存且匹配档案才显示。两端分开账号和服务器名称。`F/phone/business/PhoneServerModals.kt:49`、`:62`、`:88`、`F/desktop/business/DesktopServerDialogs.kt:80`、`:97`、`:120`。`*-server-credentials-comparison.json` 两槽手机都有新档案、桌面仍只有官方档案，两端均 0 登录身份，且 DTO 无认证请求。 | 流程 · 一眼 · 画面／语义／状态确认；统一回退／首次注册需配合档案生命周期，保留实际验证。 |
| 官方用户名、认证、注册及线路（C01–C03、C21） | 原型写「用户名或邮箱」，注册是占位，详情有独立线路名（`P/js/modal-auth.js:17`、`:31`、`:171`）。正式写「用户名」，错误在密码下，有开放／邀请／关闭／不可用注册及返回登录（`F/phone/business/PhoneAuthModals.kt:37`、`:93`、`F/desktop/business/DesktopAuthDialogs.kt:39`、`:64`、`A/AccountStore.kt:184`、`:236`）。`*-official-login` 只开空表单，无账号 POST 或注册动作；详情右侧是演示官方服务，实际取连接候选、无列表则提示选择设备（`F/phone/business/PhoneAuthModals.kt:148`、`F/desktop/business/DesktopAuthDialogs.kt:109`、`F/integration/UiProjection.kt:33`），左侧适配器清空线路（`D/reference/adapter.js:11`；哈希匹配）。 | 能力／数据 · 细看至一眼；邮箱依服务契约，独立线路名需目录来源，演示线路不能替代。 |
| 自建详情转交、默认、复登、测速及删除（C23–C30、C33） | 原型有转交开关、已登录在线可设默认、未登录可一键演示登录及直接删除（`P/js/modal-auth.js:95`、`:108`、`:226`、`:238`，`P/注意事项.md:156`）。两端正式图显示转交「暂不可用」、无「设为默认线路」、中继能力未确认、服务器 HTTPS 待测速；两槽均无目标，对应 DTO 无测速／登录／退出。两端测量与单独退出收在「其他操作」，手机版还可编辑地址与信任；未登录手机开独立登录窗、桌面在详情内输新凭据。两端移除要求二次确认。`F/phone/business/PhoneServerModals.kt:121`、`:133`、`:151`、`:156`、`F/desktop/business/DesktopServerDialogs.kt:131`、`:159`、`:183`、`F/integration/UiModelProjection.kt:9`、`A/AccountStore.kt:270`。 | 能力／交互 · 一眼；转交需后端，默认需候选生命周期；HTTPS 往返不能冒充线路延迟。保留真实复登、编辑、二次确认及清理。 |
| Tailscale 回流、取消与 Auth Key（C07–C10） | 原型计时演示、取消即关、前缀错直接报错（`P/js/modal-auth.js:37`、`:51`、`:200`）。正式 Key 等宽掩码、前缀仅提示；手机请求中禁用取消、之后等退出结果，打不开可重试；桌面先关窗后取消，打不开可复制授权地址。`F/phone/business/PhoneAuthModals.kt:170`、`:196`、`:209`、`F/phone/PhoneModel.kt:405`、`F/desktop/business/DesktopAuthDialogs.kt:130`、`:168`、`:181`、`F/desktop/DesktopModel.kt:520`、`F/integration/UiActions.kt:53`。`R/.github/ui-parity/parity-scenes.spec.mjs:96` 只展开空 Key 表单并点击浏览器授权；两端 DTO 无 Key 登录／退出，只有合成等待。 | 平台授权 · 一眼；实际打开、回流、取消与 Key 结果待验，保留凭据掩码。 |
| 身份持久化及退出（C34、C36、C37） | 原型点选立即更新并留窗，退出全部清状态并提示（`P/js/modal-route.js:122`、`P/js/modal-auth.js:184`）。正式走 `PinIdentity`、失效回自动；退出遍历有存凭据的档案和已登录 Tailscale，账号窗完成且无余下身份才关闭，桌面菜单先收起再报结果，本地清理与远端撤销分开。`F/phone/business/PhoneAccountModals.kt:80`、`:94`、`F/desktop/business/DesktopAccountDialogs.kt:101`、`F/desktop/DesktopModals.kt:213`、`F/desktop/DesktopPopovers.kt:232`、`F/integration/UiActions.kt:12`、`A/AccountStore.kt:63`、`:366`。两端账号日志末次点击只打开身份子窗，状态仍为自动。 | 状态／反馈 · 一眼 · 静态接线；手选确认、失效回退、退出成功／部分失败未取证。 |

## 缺证与补拍顺序

1. **固定指纹详情、换证重核结果：双端各 0 组。** 新自建图是公共 CA，三组核对是新增进场。补固定档案已登录详情、旧证变化被拒、重核入口跨刷新、取消后保留旧信任、明确确认新指纹与复登；另补 PEM 匹配／不匹配、公共 CA 首次确认及真实剪贴板错误。
2. **登录、注册、退出结果：双端各 0 组。** 补官方与自有的空项、失败、实际认证及开放／邀请／关闭注册与返回；补第 3 步返回／稍后登录、其他操作、编辑、单独退出及二次删除。退出全部补成功、部分失败、剩余身份和远端撤销提示。两类详情均补 `password-visibility` 场景；自建再补展开「其他操作」，桌面账号菜单补登录前后独立图（现仅已登录动作日志）。
3. **原生 Tailscale：双端各 0 个授权结果组。** 补浏览器实际打开和回流、打开失败、取消／过期及 Auth Key 拒绝和成功；合成等待卡不作真实授权通过证据。
4. **手选身份及短视口：无相应动作或核心图。** 补选自有账号后留在子窗、确认回父窗／头部、恢复自动及失效回退；核心全深色且为标准视口，补浅色、横屏、窄窗的字段滚动、手机软键盘、「稍后再说」可达和真实父子窗返回。原型 `P/css/shell.css:272`、`:289`；正式 `F/phone/PhoneComponents.kt:564`、`F/desktop/DesktopModals.kt:97`、`F/theme/PrototypeModal.kt:91`。入口矩阵不覆盖这些弹窗状态。

FAIL
