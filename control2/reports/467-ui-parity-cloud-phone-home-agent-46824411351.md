# 467 · 手机四主页及设置／许可云端独立复验

**结论：FAIL。** 设置三行的视觉层级和右对齐已修复。四张登录后服务器页仍有玻璃内框断层，设置／许可仍有重复按钮语义；最近／收藏有源码修订，缺少列表成片和实际回填动作证据。

## 固定版本与覆盖

- 正式提交 `0dd46d98de7f4d3bf05fc26deea8a1810b1ed028`，[Actions 46824411351 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46824411351/attempts/1)。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 记录构建根提交 `26f8ed5e1b755590396419755c06aa63ce54fc5a`、正式 gitlink／提交、运行号与次数；构建于 `2026-12-02 06:28:56 UTC`。按 485、483、480、467、旧区终稿和 `CLOUD-ONLY.md` 取证，只以本版图包下结论。
- 路径记法：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`（唯一原型）；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`K` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46824411351`；`Q` = `E/qa/test-results`。`R`／`K` 源码行号取自 `git show 0dd46d98de7f4d3bf05fc26deea8a1810b1ed028:<仓库内路径>`，不使用工作树草稿。
- 共核 32 组手机主页及 2 组补充弹窗：34 份对照 JSON、34 份正式元数据、68 份 ARIA、34 份 DTO 和 34 份动作日志齐备。逐组比对 SHA、run、attempt、同一共享源码摘要、参考清单、视口和场景；抽验 14 份原型入口／JS／CSS 和 30 份固定 `commonMain` 文件字节哈希，均与清单一致。共享摘要为 `464b47277efd23cefc942c197de77e249cbde1521a9a4ac5747dd62beee8acbc`（`BUILD-INFO.json:837`）；`P/注意事项.md` 直接读取，SHA-256 `55a7ddd471cc7cda83db38b35511b218e39660c01de95775f93e8e97f04f35c2`。
- 手机主矩阵无缺格。下表的每项分别配 `devices`、`assist`、`servers`、`mine`；`M(<组名>)` 代表 `Q/parity-matrix-<组名>/<组名>` 文件前缀，同目录有 `interactions.jsonl` 和 `demo-dto.json`。所有 34 组的原型／正式／差异图 PNG 头为单侧尺寸，并排宽度为两倍，左原型、右正式。`Q/results.json:5335` 记 109 个预期成功；本区 32 个矩阵、两弹窗、横屏分页均为 `passed`，视觉结论以成片为准。

| 单侧视口／主题 | 未登录四页前缀 | 成功态四页前缀 |
| --- | --- | --- |
| 390×844 浅色 | `phone-Light-signed-out` | `phone-Light-success` |
| 390×844 深色 | `phone-Dark-signed-out` | `phone-Dark-success` |
| 844×390 浅色 | `landscape-Light-signed-out` | `landscape-Light-success` |
| 844×390 深色 | `landscape-Dark-signed-out` | `landscape-Dark-success` |

**实看 8 张并排图：** `M(landscape-Light-success-servers)-pair.png`、`M(landscape-Dark-success-servers)-pair.png`、`M(phone-Light-success-servers)-pair.png`、`M(phone-Dark-success-servers)-pair.png`、`M(phone-Light-success-assist)-pair.png`、`M(phone-Dark-success-devices)-pair.png`、`Q/parity-overlays-phone-settings-dialogs/phone-settings-dialog-pair.png`、`Q/parity-overlays-phone-licenses-dialogs/phone-licenses-dialog-pair.png`。其余 26 个矩阵只核同版 ARIA／DTO／日志、尺寸和元数据，包括四个未登录服务器空卡和「我的」独立首屏。两张弹窗均为深色竖屏，「我的」为底页。

`PhoneApp` 是云端 Compose/Wasm 的 Android 视口。`success` 是官服＋一个自建登录、Tailscale 未登录；两侧按 `(ID, 来源, 在线)` 一致，均 4 台、2 在线，正式 slot 0／1 相同；未登录时均为 0 台。八组服务器两侧均 0 候选，正式两 slot 都未选目标。参考适配后的零候选不改变原型 `P/js/core.js:35` 的全局线路规则。演示角标、长演示 ID 在参考卡中的溢出、版本号和字体抗锯齿不记为 UI 实差。

## 已确认

| 位置 | 本版确认及定位 | 证据边界 |
| --- | --- | --- |
| 四页外壳 | 底栏「我的设备／远程协助／服务器／我的」顺序、代表图的选中色与单列布局对应；横屏约 760 px 正文，80 px 底栏横贯视口。`P/js/app.js:10`、`P/css/shell.css:205`、`P/css/shell.css:229`；`K/ui/phone/PhoneShell.kt:153`、`K/ui/phone/PhoneShell.kt:218`、`K/ui/phone/PhoneComponents.kt:394`。 | 32 组双侧 ARIA 都有四按钮，正式每组有底栏点击及可信 `pointerdown`；视觉限实看组，地标差见下。 |
| 我的设备 | 未登录标题、空态和「去登录」一致；登录后四台分为在线／离线各 2 台，租约过期设备归离线，深色竖屏平台／来源角标对应。八组双侧 ARIA 无「刷新设备／加载更多」。登录后全空也用同一登录 CTA，在线角标模糊已接到源码。`P/js/pages.js:37`、`P/js/pages.js:57`、`P/css/pages.css:107`；`K/ui/phone/PhoneDevicesPage.kt:48`、`K/ui/phone/PhoneDevicesPage.kt:86`、`K/ui/phone/PhoneDevicesPage.kt:219`、`K/ui/integration/UiProjection.kt:20`。 | `M(phone-Dark-success-devices)-pair.png` 及八组 `*-devices-{reference,app}.aria.yml`；未登录／登录全空的玻璃画面未实看，登录全空分支仅源码。 |
| 横屏触底分页 | `Q/parity-pagination-landscap-0430f-page-at-the-scroll-boundary/interactions.jsonl:1` 在 `(422,226)` 一次滚轮 `deltaY=480`，第 2 行为可信 CANVAS 事件。该组 `demo-dto.json:1` 的自建首批 2 台，官服首批 2 台并返回 `demo page/2+`；唯一有游标的追加请求为 `demo-official` 携带原样 `demo page/2+`，返回「演示平板」。`preview-state-history.json:1` 序号 19／21／22 两 slot 从 `[4,4]` 经 `[4,5]` 到 `[5,5]`，`preview-state.json:1` 序号 28 仍各 5 台且新 ID 各一次。 | 原型直接渲染全数组（`P/js/pages.js:75`）。正式只在设备页活跃、来源匹配且触底时续载并按 ID 去重（`K/ui/phone/PhoneDevicesPage.kt:52`、`K/ui/integration/DeviceListLoading.kt:19`、`K/domain/AccountStore.kt:289`）。`R/.github/ui-parity/parity-pagination.spec.mjs:9` 与 `Q/results.json:3433` 补证追加设备入树；该专项无追加后的并排图。 |
| 远程协助主页 | 发起／接收两卡、最近连接及收藏入口都在。四组未登录没有接收开关或审批入口，四组已登录空输入禁用「开始远控」，正式已保留具名复制、开关、由本机批准，移除空动作刷新。仅 TS／已登录未登记有各自文本分支（仅源码）。`P/js/assist.js:48`、`P/js/assist.js:75`、`P/css/pages.css:265`；`K/ui/phone/PhoneAssistPage.kt:57`、`K/ui/phone/PhoneAssistPage.kt:81`、`K/ui/phone/PhoneAssistPage.kt:106`。 | `M(phone-Light-success-assist)-pair.png`、八组 `*-assist-{reference,app}.aria.yml`；接收授权模型差异见依赖。 |
| 服务器主页 | 四组未登录的空态正文及「去登录」入口语义一致；登录后零候选均有空卡及「查看」。官服、Tailscale、自建、两处添加入口同序；TS 未登录文案相同，登录徽标为行内文本。正式已把自建的「待测速」独立放右；有效样本的数值／`HTTPS` 和离线「超时」分支仅核源码。`P/js/page-servers.js:31`、`P/js/page-servers.js:59`、`P/js/page-servers.js:83`；`K/ui/phone/PhoneServersPage.kt:37`、`K/ui/phone/PhoneServersPage.kt:74`、`K/ui/phone/PhoneServersPage.kt:198`、`K/ui/phone/PhoneServersPage.kt:232`、`K/ui/phone/PhoneComponents.kt:209`。 | 八组 `*-servers-{reference,app}.aria.yml:3`，四张成功态并排；主页玻璃和密度仍有实差。 |
| 我的主页 | 未登录「点击登录」，成功态只有官方演示账号名称与服务器标记；登录前后扫一扫、六项菜单和开源页脚都在。八组双侧 `*-mine` ARIA 均无密码字段；正式自建取服务器名而非用户名，所有身份共用不渲染密码的头部。`P/注意事项.md:13`、`P/注意事项.md:22`、`P/js/pages.js:80`、`P/css/pages.css:419`；`K/ui/phone/PhoneMinePage.kt:27`、`K/ui/phone/PhoneMinePage.kt:49`、`K/ui/integration/UiModelProjection.kt:58`。 | `M(phone-Dark-success-mine)-app.aria.yml:1`、`M(phone-Light-signed-out-mine)-app.aria.yml:1`、两弹窗底图。自建／TS 头部显示及回退仅源码，扫码只核入口。 |
| 设置三行 | 「线路测速／开机自启／版本」已恢复左侧主色标签、右侧次色值，三个右缘对齐，保持 52 dp 行节奏；外观两段固定 150 dp、深色选中，「我的」页显示是同高度的「自动」入口。旧版左弱右强、值贴在固定标签列后的实差消失。`P/js/modal-misc.js:97`、`P/css/components.css:374`；`K/ui/phone/business/PhoneSettingsModals.kt:42`、`K/ui/phone/business/PhoneSettingsModals.kt:65`、`K/ui/phone/business/PhoneSettingsModals.kt:85`。 | `Q/parity-overlays-phone-settings-dialogs/phone-settings-dialog-pair.png`。值的功能差异与读屏分别见下。 |
| 开源与许可 | 标题、说明、关闭及五项顺序／许可值一致：MoFo-Remote／辰夕易达 `AGPL-3.0`，Moonlight／Sunshine `GPLv3`，miuix `Apache-2.0`，Tailscale `BSD-3-Clause`。`P/js/modal-misc.js:116`、`P/css/components.css:374`；`K/ui/phone/business/PhoneSettingsModals.kt:97`。 | `Q/parity-overlays-phone-licenses-dialogs/phone-licenses-dialog-pair.png` 和 `phone-licenses-dialog-{reference,app}.aria.yml:16`。两个弹窗各目录 `interactions.jsonl:4` 是从「我的」点击对应行，第 5 行是可信 CANVAS 点击；固定用例只证打开（`R/.github/ui-parity/parity-overlays.spec.mjs:50`）。 |
| 最近／收藏（静态） | 最近行按自有／伙伴区分图标，底座已改中性色并有行分隔；收藏改为实金 `#F5A524` 底、白星，保留具名取消；最近行尾接相对时间、副题接已记录的实际路径，按时间倒序、按 ID 去重后最多 8 条。有效来源的伙伴最近／收藏收窗并回填 ID 和来源，不发查询；自有最近命中目录时转到该设备，目录不命中且来源失效时提示。`P/js/assist.js:154`、`P/js/assist.js:173`、`P/js/assist.js:218`、`P/js/assist.js:234`；`K/ui/phone/business/PhoneAssistModals.kt:49`、`K/ui/phone/business/PhoneAssistModals.kt:64`、`K/ui/phone/business/PhoneAssistModals.kt:81`、`K/ui/phone/PhoneModel.kt:536`、`K/ui/integration/UiModelProjection.kt:89`。 | `M(phone-Light-success-assist)-app.aria.yml:4` 只证入口。下列图色残差由固定色值可判；打开列表和回填未获动作证据。 |

## UI 实差

以下均可单改 UI。P1 为主状态一眼可见的阻断；P2 为影响导航或读屏；P3 为可见细节或特定状态的操作差。

| 位置／显著度 | 原型 | 固定实现与用户影响 | 复现／本版证据 |
| --- | --- | --- | --- |
| **P1 · A54 服务器空卡内侧断层（一眼）** | 圆角玻璃内的底图连续柔化，渐变、颗粒和内高光跟随轮廓，无内缩直角框（`P/js/page-servers.js:31`、`P/css/route.css:88`、`P/css/route.css:107`）。 | 即使背景已改为独立合成、扩画布、`26 dp` 无界模糊再清除圆角玻璃外像素，正式玻璃内部仍出现内缩矩形边及底部横贯灰带，和正常外沿是两条边（`K/ui/phone/PhoneServersPage.kt:82`、`K/ui/phone/PhoneComponents.kt:670`、`K/ui/theme/PrototypeRouteBackground.kt:101`、`K/ui/theme/PrototypeRouteBackground.kt:127`、`K/ui/theme/PrototypeRouteGlass.kt:47`）。 | 登录后打开服务器页，四个成功态并排均可见，浅色横屏最容易辨认。对同四图取避开文字的中央区，单侧 `y=248→249` 亮度差中位数横屏为 −11、竖屏为 −13（两个主题结果相同），各自原型该处变化绝对值不超过 1。只证该版 Wasm 合成边，四张未登录图未实看，有线彩卡无图。 |
| **P2 · 设置／许可缺弹窗语义（读屏明显）** | 单个 `role="dialog"`，控件是有序且独立的子项（`P/js/app.js:118`、`P/js/modal-misc.js:101`、`P/js/modal-misc.js:116`）。 | 遮罩和内容列分别可点，语义树出现两层用全部窗文命名的 `button`，无 `dialog`；设置的静态三行并入同一文本并先于外观选项及身份行播报，和视觉顺序不一致（`K/ui/phone/business/PhoneBusinessDialog.kt:12`、`K/ui/theme/PrototypeModal.kt:82`、`K/ui/theme/PrototypeModal.kt:95`、`K/ui/phone/business/PhoneSettingsModals.kt:65`）。 | 两个补充组的 `*-app.aria.yml:14` 对 `*-reference.aria.yml:16`，位置是「我的」→「设置」／「开源与许可」。对本轮 Web 语义树成立。 |
| **P2 · 四页底栏／页标题导航语义（读屏明显）** | `<nav>` 包底部按钮；设备、协助、服务器有页标题，协助还有卡片标题（`P/js/app.js:26`、`P/js/pages.js:60`、`P/js/assist.js:76`、`P/js/page-servers.js:97`）。 | 四个有名按钮仍可找，但裸露为普通按钮，失去底栏地标；三页的页名及协助卡片标题为普通文本。按地标或标题跳转时缺目标（`K/ui/phone/PhoneShell.kt:218`、`K/ui/phone/PhoneComponents.kt:409`、`K/ui/phone/PhoneAssistPage.kt:38`）。 | 32 组比较中，参考 32 组有 `navigation`、设备／协助／服务器 24 组有 `heading`，正式两者均 0。例 `M(landscape-Light-success-servers)-reference.aria.yml:10` 对 `M(landscape-Light-success-servers)-app.aria.yml:10`，页标题见双方第 1 行。 |
| **P3 · 服务器竖屏名单密度（细看）** | 「登录」／「我的服务器」的双行列表更紧凑（`P/js/page-servers.js:101`、`P/css/components.css:35`、`P/css/components.css:62`）。 | 正式标题、副题和垂直内距叠加后单行组更高，第二张名单随之下移，卡底比原型低约 16 px（`K/ui/phone/PhoneServersPage.kt:46`、`K/ui/phone/PhoneComponents.kt:362`、`K/ui/phone/PhoneComponents.kt:377`）。 | `M(phone-Light-success-servers)-pair.png` 和 `M(phone-Dark-success-servers)-pair.png` 两组。可调布局，保留右侧真实延迟值。 |
| **P3 · A38 最近连接行首的次色前景（源码，细看）** | 实色 `surface-3` 底座、`on-surface` 前景；浅色图标 `#1A1A1A`、深色 `#F2F2F2`（`P/js/assist.js:157`、`P/css/components.css:101`、`P/css/tokens.css:15`、`P/css/tokens.css:65`）。 | 中性底已对齐，正式仍用 `onSurface2`，同底上的图标浅色 `#8A8F99`、深色 `#8F8F8F`，辨识度更弱。收藏金底白星的色值已对齐（`K/ui/phone/business/PhoneAssistModals.kt:69`、`K/ui/theme/OreachTheme.kt:61`、`K/ui/theme/OreachTheme.kt:94`）。 | 打开有自有设备或伙伴记录的「最近连接」；八组主页 ARIA 只有入口，本包无该列表成片。 |
| **P3 · A39 添加收藏的确认位置（源码，细看）** | 待添加目标 ID 与星标、动作词同处「收藏 …」按钮（`P/js/assist.js:168`、`P/js/assist.js:179`）。 | 已有足长输入和有效来源时，目标放在独立详情行，底部动作只叫「收藏」；用户需跨行核对。可保持真实长 ID 和来源选择，独立调整操作标识与对应关系（`K/ui/phone/business/PhoneAssistModals.kt:99`、`K/ui/phone/business/PhoneAssistModals.kt:109`）。 | 输入未收藏的有效伙伴 ID，打开收藏并查看所选来源下的确认；本包无点击与成片。 |

## 依赖

| 位置／显著度 | 双侧差异及本轮证据 | 协同边界 |
| --- | --- | --- |
| 默认线路全局语义、测量（P2，一眼） | 原型登录后按来源列全局候选、无效手选转自动，演示曲线约每 4 秒更新（`P/js/core.js:35`、`P/js/core.js:58`、`P/js/app.js:370`、`P/注意事项.md:83`）。正式候选绑定目标／时效／远控授权，仅同测量对象可直接比较；已登录未选目标显示「先在设备页选择目标，再查询候选线路」，有候选时使用真实历史及「最近测速／待测速」（`K/ui/integration/UiProjection.kt:48`、`K/ui/integration/UiProjection.kt:87`、`K/ui/phone/PhoneModel.kt:452`、`K/ui/phone/PhoneServersPage.kt:128`）。四个成功态并排及 `*-servers-app.aria.yml:3` 只证未选目标。 | 全局来源偏好可与目标授权拆分；不能以臆造候选、HTTPS 代设备 RTT 或演示刷新冒充已对齐。 |
| 自建能力／已登录 TS 行（P3，细看） | 原型自建标「中继可用／仅打洞」，TS 行带 Tailnet 名（`P/js/page-servers.js:69`、`P/js/page-servers.js:83`）。正式自建在本组显示「已登录／待测速」（成功态 `*-servers-{reference,app}.aria.yml:8`），目录读取没有填出中继能力；TS 已登录只显示名字（`K/ui/phone/PhoneServersPage.kt:202`、`K/ui/phone/PhoneServersPage.kt:235`、`K/ui/integration/UiModelProjection.kt:9`、`K/domain/AccountControl.kt:23`、`K/domain/TailscaleState.kt:12`）。 | 需可靠能力状态和网络名投影，不能把未知当作仅打洞；TS 已登录及有效 HTTPS 样本行本区无证。 |
| 协助寻址、验证码和异服（P2，一眼） | 原型为短 ID、六位验证码、伙伴归属与两方向转交／阻断／直连提示（`P/js/assist.js:13`、`P/js/assist.js:30`、`P/js/assist.js:193`、`P/注意事项.md:222`）。正式为完整设备 ID、先选已登录非 TS 来源、再显式请求批准；引擎拒绝旧验证码参数，不同服务器改走导入、核对信任及登录（`K/ui/phone/PhoneAssistPage.kt:32`、`K/ui/phone/business/PhoneAssistModals.kt:17`、`R/engine/core/src/routes.rs:323`）。`M(phone-Light-success-assist)-pair.png` 与八组协助 ARIA 有发起文案证，后续分支仅源码。 | 依赖可信短号、伙伴归属及转交协议。保留现有批准和信任流程。 |
| 协助接收／系统授权（P2，一眼） | 原型是总开关及验证码；仅 TS 去设备页（`P/js/assist.js:57`、`P/注意事项.md:95`）。正式为优先已登记来源的 120 秒新请求窗口、核对／批准／拒绝；TS 另有监听，Android 仍需本机授权共享（`K/ui/phone/PhoneAssistPage.kt:81`、`K/ui/phone/PhoneAssistPage.kt:129`、`K/ui/phone/business/PhoneApprovalModal.kt:20`、`K/domain/AccountStore.kt:501`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidCaptureControls.kt:35`）。成功态的关闭态和审批入口可见，其余未取证。 | 需控制面、引擎及 Android 授权；保留显式批准和系统许可。 |
| 历史类型与来源隔离（P2，点击即见） | 原型保存 `r.device`，目录不再有自有设备时提示、不写伙伴输入；收藏只按 ID 去重（`P/js/assist.js:168`、`P/js/assist.js:219`）。正式持久化键含来源，`owned` 取当前目录；账号仍有效但历史自有设备已移除或未载入时走伙伴回填。连接时间、路径及收藏持久化已接线（`K/ui/phone/business/PhoneAssistModals.kt:49`、`K/ui/phone/business/PhoneAssistModals.kt:81`、`K/domain/DeviceLibrary.kt:20`、`K/domain/DeviceLibrary.kt:52`、`K/ui/integration/UiRuntime.kt:99`）。 | 源码可判；需设备库保留自有／伙伴属性，保留来源隔离。 |
| 设备目录和续页保留（P2，主列表可见） | 原型同一设备合并来源、可见「被控中」与预览（`P/js/pages.js:20`、`P/js/pages.js:37`）；正式按可信来源键分别投影，目录无截图／第三方会话状态，TS 平台为 `unknown`（`K/ui/integration/UiProjection.kt:20`、`K/ui/integration/UiModelProjection.kt:25`、`K/ui/phone/PhoneDevicesPage.kt:159`）。另有已加载多页、后台刷新取续页报错时以空 `ServerSnapshot` 替换该来源，设备卡随之消失的可达分支（`K/ui/integration/UiRuntime.kt:122`、`K/domain/AccountStore.kt:440`、`K/domain/AccountStore.kt:461`）。 | 需可信多来源映射、会话／授权缩略图、端内快照保留。主矩阵 ID 不重合，分页专项只证成功，没有刷新失败动作。本地快照可单独修复。 |
| 设置真功能（P2，实拍） | 原型开机自启是可切换的原型状态，测速写「每 4 秒自动刷新」（`P/js/modal-misc.js:109`、`P/js/modal-misc.js:149`）。正式只读「当前不可用」及「按需测量，显示实际结果」（`K/ui/phone/business/PhoneSettingsModals.kt:73`、`K/ui/phone/PhoneModel.kt:253`），设置并排图和正式 ARIA 第 16 行可见。 | 要对齐功能需平台自启／偏好和真实测量调度。 |

## 关键缺证

| 优先 | 缺什么、为何缺、需补什么 |
| --- | --- |
| **P1 · 最近／收藏颜色与实际回填** | 本区 34 份点击日志和分页日志无「最近连接／收藏设备／取消收藏」目标，协助矩阵只保存主页树，例如 `M(phone-Dark-success-assist)-app.aria.yml:4`。补深浅色有记录成片，覆盖空列表、自有／伙伴最近、来源退出、收藏增删；对有效伙伴／收藏记录点击前后输入和来源，确认到再次主动发起之前不查线；自有只证导航目标即可。`P/js/assist.js:154`、`P/js/assist.js:218`、`P/js/assist.js:234`；`K/ui/phone/business/PhoneAssistModals.kt:57`、`K/ui/phone/business/PhoneAssistModals.kt:81`。 |
| **P1 · 服务器主页其他线路状态** | 八组 `*-servers-comparison.json:20` 与双侧 ARIA 仅给未登录、已登录未选目标；「查询中」「有目标无可用候选」「手选失效」仅可读正式分支。缺这些主页空态、三来源有线彩卡／可信样本曲线，以及自建行离线／有效样本、TS 已登录组合。应在服务器主页取图和相应状态／测量 DTO。`P/js/page-servers.js:31`、`P/js/page-servers.js:44`、`P/js/page-servers.js:83`；`K/ui/integration/UiProjection.kt:87`、`K/ui/phone/PhoneServersPage.kt:112`、`K/ui/phone/PhoneServersPage.kt:232`、`K/domain/ConnectionStore.kt:150`。 |
| **P2 · 设置／许可与我的的操作链** | 两个补充用例点开即取图（`R/.github/ui-parity/parity-overlays.spec.mjs:50`）；无浅色／横屏弹窗、切主题及重入、从设置选身份及确认回到「我的」、关闭／系统返回、自建／TS 头部与退出后自动回退证据。补对应动作、状态和树。`P/js/pages.js:80`、`P/js/modal-misc.js:97`、`P/js/modal-misc.js:116`；`K/ui/phone/PhoneMinePage.kt:49`、`K/ui/phone/business/PhoneSettingsModals.kt:42`、`K/ui/phone/PhoneShell.kt:135`。 |
| **P2 · 设备与跨页状态** | 主矩阵只有默认筛选与展开首屏，分页专项以一次成功滚轮结束。缺登录后全空、按来源筛选及筛空、折叠、离页返回保留滚动、追加后画面和故障重试；补对应动作和两 slot 快照。源码已有页面键 `SaveableStateProvider`、滚动记忆及筛选／折叠分支。`P/js/app.js:69`、`P/js/pages.js:50`、`P/js/modal-route.js:103`；`K/ui/phone/PhoneShell.kt:130`、`K/ui/phone/PhoneShell.kt:174`、`K/ui/phone/PhoneDevicesPage.kt:52`、`K/ui/phone/business/PhoneAccountModals.kt:130`。 |
| **P2 · 监听／原生容器** | 协助矩阵仅未登录或已登记但关闭；缺未登记／仅 TS／混登、监听启停及过期、批准／拒绝、系统共享授权。更窄 Android、安全区／IME、换主题后系统栏和权限提示触发／关闭／跳系统设置、TalkBack 也无原生证据；宿主源码已把提示改为可关闭的覆盖层，并同步系统栏明暗。`P/注意事项.md:95`、`P/css/shell.css:108`、`P/css/components.css:396`；`K/ui/phone/PhoneAssistPage.kt:90`、`K/ui/phone/PhoneShell.kt:92`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:80`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:115`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:139`。 |

只复验手机四主页及其本区操作，不查设备详情、登录弹层、默认线路弹层。以上是既有云端产物与固定源码的静态复验。

FAIL
