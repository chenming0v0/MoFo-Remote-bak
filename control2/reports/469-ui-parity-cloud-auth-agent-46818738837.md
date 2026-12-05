# 483 / 469 · 双端登录、证书与账号复验

**结论：FAIL。** 三种登录入口顺序、指纹四列四行、第 1 步部署 TUI 提示、第 3 步验证说明和账号显示行均有本轮证据；显示身份子窗两端已补图，已实拍的登录后页面未展示既存密码。手机「我的账号」及官方登录弹层仍明显偏高，桌面等待卡和身份子窗仍有布局差异。两端自建服务器详情的精确文本断言阻断截图，证书轮换、退出全部和原生授权也缺结果证据。

## 固定版本与覆盖

- 正式 SHA `b9bc5a80045848d0aa89fffc05d9034f24b511e8`；[Actions 46818738837 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46818738837/attempts/1)。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 的正式 gitlink、SHA、run、attempt 与比较记录相符。Wasm 生产构建完成（`E/build/diagnostics/build.log:113`）；另有 Wasm 共享测试 394 项中 1 项失败（`E/build/diagnostics/shared-tests.log:86`），Playwright 106 项符合预期、3 项异常，其中两项是本区自建详情。构建可取证，不能将这轮称为全绿。
- **55 组有效产物**：23 组认证核心、32 组「服务器／我的」入口矩阵。逐组核对 SHA、run、attempt、场景、输入夹具、主题、端别、左右顺序、原型／正式／差分／并排 PNG 尺寸及双侧 ARIA 文件；核心 46 份读屏快照已读。原型资源 36/36 字节哈希一致；固定 `git show` 抽查 25/25 个 Kotlin blob 与构建清单匹配。183 个共享源码条目的聚合哈希 `1847445e79b007699183eb58a98e84161c36220afd5c95daed9f2985e06468f1` 与构建前清单及逐组元数据一致。
- **目视 35 张并排图**（左原型、右正式 Compose/Wasm 演示）。23 张核心均为深色；两端等待授权、服务器第 3 步是 `synthetic-account-service`，手机扫码后核对是 `synthetic-camera-input`。其余 20 张入口矩阵只验元数据与文件。矩阵只核与认证相关的入口和账号头部。

| 视口／并排尺寸 | 实看图组（省略 `-pair.png`） |
| --- | --- |
| 手机 `390×844`／`780×844`，16 | `phone-`：`login-pick`、`official-login`、`official-detail`、`tailscale-login`、`tailscale-auth-key`、`tailscale-awaiting-auth`、`server-add`、`server-fingerprint`、`server-credentials`、`scan-review-fingerprint`、`account`、`display-identity`；`phone-{Dark,Light}-{signed-out,success}-mine` |
| 桌面 `1440×900`／`2880×900`，13 | `desktop-`：`login-pick`、`official-login`、`official-detail`、`tailscale-login`、`tailscale-auth-key`、`tailscale-awaiting-auth`、`server-add`、`server-fingerprint`、`server-credentials`、`account`、`display-identity`；`desktop-Dark-{signed-out,success}-servers` |
| 手机横屏 `844×390`／`1688×390`，2 | `landscape-{Dark,Light}-success-mine` |
| 桌面窄窗 `960×640`／`1920×640`，4 | `compact-{Dark,Light}-{signed-out,success}-mine` |

路径前缀：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`；`D` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/design-preview`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46818738837`；`Q` = `E/qa/test-results`。`R`、`F` 行号均来自固定 SHA 的 `git show`。

## 两端自建详情：已打开，缺并排图

1. `R/.github/ui-parity/parity-overlays.spec.mjs:63` 在 `success` 场景点击已登录的自建服务器；两端都通过第 68 行的弹窗附着检查，随后第 69 行用 `getByText(..., { exact: true })` 找独立地址文本，20 秒超时。第 70–72 行的原型打开和 `capturePair` 未执行。两端各 **0 组** `*-self-hosted-detail`，失败附件只有交互记录及错误上下文。结果见 `Q/results.json:3352`、`Q/results.json:3421`。
2. 失败快照都包含已登录服务器行和已打开详情，地址在合并语义文本中可读；还读到「自有服务器 · 中继能力未确认」「公共 CA 证书」「接受官方转交 · 暂不可用」及其他操作／删除／关闭。手机显示「延迟／到服务器 · 待测速」，桌面显示「HTTPS／待测速」。交互日志第 4 条点击命中正确行。证据：`Q/parity-overlays-phone-auth-394ea--self-hosted-server-details/failure.aria.yml:14`、`Q/parity-overlays-desktop-au-1c01f--self-hosted-server-details/failure.aria.yml:31`；对应源码 `F/phone/business/PhoneServerModals.kt:119`、`F/desktop/business/DesktopServerDialogs.kt:149`，原型是 `P/js/modal-auth.js:92`。精确定位失败与文本合并相符，不能据此报「缺地址」或判画面对齐。
3. 补拍应在已定位的弹窗内断言「地址」及其值存在于实际可读内容，再取双侧图与读屏。分别拍公共 CA 和固定指纹的已登录详情；本轮失败样本只能确认语义里的公共 CA，不能验证固定指纹排版、按钮或视觉层级。

## 已对齐与静态确认

- **登录入口（C04–C06、C11）**：`*-login-pick` 双侧读屏与画面均为官方账号 → 自己的服务器 → Tailscale → 稍后再说，三色和副题一致。手机选择器正文现为可滚动 `DialogBody`，底部按钮在正文外，上间距 `6 dp`。`*-official-login` 的公益说明、取消／登录／注册顺序一致；双端 Tailscale 方法标题、副题及展开 Auth Key 后保留两张方法卡的结构一致。`P/js/modal-auth.js:17`、`:45`、`:119`；`F/phone/business/PhoneAuthModals.kt:16`、`:30`、`:193`；`F/desktop/business/DesktopAuthDialogs.kt:21`、`:34`、`:169`；`F/phone/PhoneComponents.kt:564`。
- **指纹与显式信任（C12、C16、C20）**：两端 `*-server-fingerprint` 和 `phone-scan-review-fingerprint` 都是 16 组、四列四行，指纹卡在原始 PNG 上均约 `138 px` 高。原型 `14.5 px × 1.8` 行高、`2 px` 行间距；正式两端为 `26 dp` 最小行高、`2 dp` 行间距。图及读屏含主机名、返回和明确的信任动作；扫码确认进入第 2 步，不直接通过。`P/css/pages.css:520`、`P/js/modal-auth.js:77`、`P/js/scan.js:87`；`F/phone/PhoneComponents.kt:602`、`F/desktop/DesktopComponents.kt:480`、`F/phone/PhoneScanPage.kt:34`。固定 SHA 静态核对：有 PIN 时精确比对是前置条件，并继续验名称和有效期；导入 PEM 要求已确认且匹配的指纹。`R/engine/core/src/trust.rs:48`、`:95`，`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:85`。
- **服务器文案（C13、C18、C22）**：`*-server-add` 两端均恢复部署 TUI、地址与证书指纹两项提示及「64 位十六进制」；`*-server-credentials` 均说明账号由该自有服务器验证、登录请求不经过官方后端，手机注册入口完整可见。两端 `*-official-detail` 的「提供」已含账号、信令、打洞判定及不中继，仍是退出／关闭。`P/js/modal-auth.js:26`、`:69`、`:84`；`F/phone/business/PhoneServerModals.kt:22`、`F/desktop/business/DesktopServerDialogs.kt:39`、`:85`；`F/phone/business/PhoneAuthModals.kt:139`、`F/desktop/business/DesktopAuthDialogs.kt:103`。
- **账号与身份（C36、C38–C42）**：`*-account` 图和读屏一致呈现两个身份、来源、「显示中」、自动与三个操作；手机显示行左右内距 `24/20 dp` 对上原型 `24/20 px`。`*-display-identity` 已实拍：两端都有「自动」勾、官方／自有条目和「确定」，双方当前都是自动。四份子窗快照读得到选项文本，均未把视觉勾暴露为选中状态。既有云端动作只打开子窗（`R/.github/ui-parity/parity-scenes.spec.mjs:133`）；点选后留在子窗、确定返回、失效回自动有源码依据。`P/js/modal-auth.js:143`、`P/js/modal-route.js:73`、`:122`；`F/phone/business/PhoneAccountModals.kt:59`、`:94`，`F/desktop/business/DesktopAccountDialogs.kt:78`、`F/desktop/DesktopModals.kt:213`、`F/integration/UiModelProjection.kt:58`。
- **既存密码不展示（C35）**：`password-visibility` 为已登录官方、自有写入两个不同的合成既存密码（`D/src/wasmJsMain/kotlin/io/github/chenming0v0/oreach/preview/DemoSecretStore.kt:37`，夹具及常量文件哈希匹配）。两端 `*-account`、`*-display-identity` 和 `success` 的 `*-official-detail` 画面及 12 份双侧读屏都无密码字段、显隐动作或这两个夹具值；手机「我的」头部按已登录／未登录显示对应入口。桌面账号菜单及已登录自建详情按源码确认，后者仅在未登录分支提供新密码输入。旧 `UiPasswordState` 读取辅助仍在，共享正式 UI 没有挂载调用。`P/注意事项.md:14`、`P/js/desktop-shell.js:138`、`P/js/modal-auth.js:131`；`F/phone/PhoneMinePage.kt:28`、`F/desktop/DesktopPopovers.kt:203`、`F/phone/business/PhoneServerModals.kt:119`、`F/desktop/business/DesktopServerDialogs.kt:159`、`F/integration/UiPasswordState.kt:30`。

## 只改界面的残差

| 位置／复现 | 原型 | 固定实现及本轮结果 | 类型 · 显著度 |
| --- | --- | --- | --- |
| 登录选择与手机弹层高度；从未登录打开 `*-login-pick`、`phone-official-login`，登录后打开 `phone-account` | 登录方法紧凑排列；说明、内容、底部操作相对贴底。`P/js/modal-auth.js:123`、`:143`；`P/css/pages.css:539`；`P/css/components.css:352` | 原始像素上手机登录选择上沿只高约 **4 px**，末按钮同高；桌面选择约高 **11 px**（居中）。手机官方登录上沿高约 **22 px**、账号窗高约 **26 px**，底仍齐，控件整体上移。两种 Tailscale 登录表单的手机上沿也各高约 **14 px**。`F/phone/business/PhoneAuthModals.kt:16`、`:30`、`:181`；`F/phone/business/PhoneAccountModals.kt:33`；`F/phone/PhoneComponents.kt:526`；`F/desktop/business/DesktopAuthDialogs.kt:21` | 布局 · 账号/官方登录明显，选择器细看 |
| 两端添加第 1 步、桌面第 3 步；`*-server-add`、`desktop-server-credentials` | 第 1 步两字段后就是粘贴／下一步，第 3 步字段后返回／登录。`P/js/modal-auth.js:69`、`:84` | 两端第 1 步及桌面第 3 步额外常驻「高级选项」，手机第 1 步上沿高约 **39 px**。可调整普通流程的入口位置或间距，保留 PEM 和备注能力。`F/phone/business/PhoneServerModals.kt:30`；`F/desktop/business/DesktopServerDialogs.kt:42`、`:88` | 控件／布局 · 一眼 |
| 第 2 步主机行；`*-server-fingerprint`、`phone-scan-review-fingerprint` | 灰盾、主机名在标准信息行中。`P/js/modal-auth.js:81`、`P/css/pages.css:520` | 指纹块大小相同；手机块起点低约 **19 px**、桌面核对窗短约 **27 px**。两端蓝盾且主机行更紧。`F/phone/business/PhoneServerModals.kt:41`、`F/desktop/business/DesktopServerDialogs.kt:68` | 布局／颜色 · 细看 |
| Tailscale 等待；`*-tailscale-awaiting-auth` | 18 圆角、竖内距 18 的等待卡，含刷新形进度、地址和状态，下方取消。`P/js/modal-auth.js:37`、`P/css/pages.css:555` | 手机卡的圆角和内距对齐；桌面用 16 圆角及 14 内距，卡约 **68 px 对 81 px**，取消按钮与等待卡间距也更小。两端均用圆弧进度，说明改为请在浏览器完成授权、结果自动更新，避免提前宣称已打开；夹具地址导致的换行不计实差。`F/phone/PhoneComponents.kt:634`、`:645`；`F/phone/business/PhoneAuthModals.kt:181`；`F/desktop/business/DesktopAuthDialogs.kt:154`、`F/desktop/DesktopComponents.kt:470` | 布局／图标 · 细看 |
| 桌面身份子窗；`desktop-display-identity` 的自动行 | 自动副题单行省略，三行等高。`P/js/modal-route.js:87`、`P/css/route.css:301`、`:337` | 桌面副题允许两行，本轮同一文本换行，自动项及整窗高于原型；手机仍单行省略。正式第三行灰态不算选中，唯一勾在自动；打开子窗时指针落入该行高度。`F/desktop/DesktopModals.kt:237`、`:252`、`F/phone/business/PhoneModalParts.kt:98`；`Q/parity-scenes-desktop-acco-6f8aa-r-reveals-saved-credentials/interactions.jsonl:10` | 布局 · 细看 |
| 官方详情地点（C22）；`*-official-detail` | 副题写部署地。`P/js/modal-auth.js:28` | 两端副题仍只写「公益后端 · 永不收费」，如补地点应取实际部署信息。`F/phone/business/PhoneAuthModals.kt:145`、`F/desktop/business/DesktopAuthDialogs.kt:106` | 文案 · 细看 |
| 自建详情固定指纹样式（C26–C30）；打开固定档案详情，静态 | 指纹按组等宽；删除一步确认。`P/js/modal-auth.js:101`、`:238` | 手机分组等宽，桌面分组但仍用普通值文本；两端保留二次删除确认和其他操作。来源前缀已在两份失败读屏中确认，无图可判最终样式。`F/phone/business/PhoneServerModals.kt:124`、`:156`；`F/desktop/business/DesktopServerDialogs.kt:152`、`:183` | 样式 · 细看；删除确认保留 |

## 账号、引擎与平台协同

| 位置／复核方式 | 原型及固定实现 | 状态与显著度 |
| --- | --- | --- |
| 固定档案换证后复登（C15）：已退出、没有保存令牌且没有该档案的独立 `identity_changed` 通知，登录失败后留在表单 | 原型规定指纹变化须再次确认（`P/注意事项.md:178`）。引擎拒绝并返回 `identity_changed`，账号层直接提交转成全局 `fingerprint` 通知，错误与表单吻合时出现「重新核对证书」。下一次带 `backend_api` 的 60 秒周期刷新清全局通知，又跳过无令牌档案；表单错误可留着，重核入口消失。独立服务器／控制通知不走这个临时条件。`R/engine/core/src/backend.rs:173`；`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:256`、`:583`；`F/integration/UiRuntime.kt:122`、`F/integration/UiProjection.kt:82`。进入重核需再提交新 PIN，信任变化使旧授权失效。`F/phone/business/PhoneAuthModals.kt:68`、`F/phone/business/PhoneServerModals.kt:171`、`F/desktop/business/DesktopServerDialogs.kt:196`。 | 静态确认未消除 · 一眼；把重核原因绑定档案／提交，保持验证强度 |
| 信任后保存、回退与首次注册（C14、C18）；查看两端第 3 步及两槽状态 | 原型第 2 步只推进，可返回，演示登录后才入档（`P/js/modal-auth.js:77`、`:209`）。手机点「信任并保存」已入档，两槽均仍未登录；「稍后登录」关窗留档，不能在该页直接回第 2 步，注册可点。桌面「信任并继续」时未入档，可返回并清本次信任和密码；先保存再鉴权，首次第 3 步没有先注册入口；有已保存且匹配的档案后才出现注册。两端账号与实例名分离。`F/phone/business/PhoneServerModals.kt:49`、`:62`、`:88`；`F/desktop/business/DesktopServerDialogs.kt:80`、`:97`、`:120`。 | 图／读屏＋静态 · 一眼；对齐回退及注册入口，保留显式信任与实际登录 |
| 粘贴、地址错误和公共 CA（C17、C19）；输入不完整或编辑有 PIN 的档案 | 原型按地址、指纹分别报错，播放样例填充（`P/js/modal-auth.js:207`、`P/注意事项.md:143`）。正式读真实剪贴板，错误输入共用提示；桌面要求非空指纹，手机无既存 PIN 且无 PEM 时可进入公共 CA 确认，固有 PIN 不可留空跳过。`F/phone/business/PhoneBusinessContract.kt:46`、`F/phone/business/PhoneServerModals.kt:72`、`F/desktop/business/DesktopServerDialogs.kt:49`。 | 静态 · 细看；可拆字段错误，保持 CA／PIN／PEM 规则 |
| 退出全部（C34、C37）；账号窗／桌面菜单点退出 | 原型清状态、关窗并提示「已退出全部登录」（`P/js/modal-auth.js:184`）。正式遍历有保存凭据的账号及已登录 Tailscale，失败返回 `Unavailable`；账号窗只在完成且无可显示身份时关窗并提示，桌面菜单先收起再报结果。本地退出与远端撤销的待处理／失败分开，不能从已退出提示推定撤销完成。`F/integration/UiActions.kt:12`、`F/phone/business/PhoneAccountModals.kt:80`、`F/desktop/business/DesktopAccountDialogs.kt:101`、`F/desktop/DesktopPopovers.kt:232`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:366`。 | 静态已接线 · 一眼；本轮没有执行退出取证 |
| Tailscale 浏览器回流、取消、Auth Key、已登录详情（C07–C10、C31–C32） | 原型计时演示、取消关窗、前缀错直接报错，已登录后显示所属 Tailnet（`P/js/modal-auth.js:37`、`:55`、`:200`）。正式两端 Key 为等宽掩码，前缀只提示、交真实授权；手机请求中明确禁用取消，之后等实际退出结果，浏览器打不开可重开；桌面先关窗再请求取消，打开失败可复制。详情有本机名（非空时）、DERP 说明，但用「状态」呈现 `backendState`，原生快照没有 Tailnet 名称。`F/phone/business/PhoneAuthModals.kt:170`、`:209`、`:222`、`F/phone/PhoneModel.kt:405`；`F/desktop/business/DesktopAuthDialogs.kt:130`、`:179`、`:197`、`F/desktop/DesktopModel.kt:520`；`R/engine/native/tsnet/internal/bridge/types.go:92`。 | 等待仅合成、Key 仅空表单；真实取消／回流及 Tailnet 字段需平台协同 · 一眼 |
| 官方登录与详情线路（C01–C03、C21）；登录表单或无目标时打开官方详情 | 原型占位「用户名或邮箱」、注册占位、详情读独立线路清单（`P/js/modal-auth.js:17`、`:31`、`:171`）。正式使用用户名和实际认证／注册策略；详情取目标候选，无候选提示选择设备。原型适配器清空官方线路，右侧截图是演示候选，不具同数据的线路比对条件。`F/phone/business/PhoneAuthModals.kt:30`、`:148`，`F/desktop/business/DesktopAuthDialogs.kt:34`、`:109`；`F/integration/UiModelProjection.kt:48`；`D/reference/adapter.js:11`。 | 占位实差可见、结果未取证 · 细看；邮箱和注册以服务契约为准，独立线路目录需数据源 |
| 自建详情转交、设默认、复登与延迟（C23–C25、C28）；打开已登录／未登录详情 | 原型有转交开关、已登录在线时可设默认、未登录演示一键登录，延迟是线路值（`P/js/modal-auth.js:95`、`:226`）。正式转交「暂不可用」，无设为默认；手机开独立复登表单、桌面在详情内验证实际账号；测量是该服务器 HTTPS 往返。未确认中继能力时不写成「仅打洞」。`F/phone/business/PhoneServerModals.kt:121`、`:139`、`:151`、`F/desktop/business/DesktopServerDialogs.kt:131`、`:150`、`:159`；`F/integration/UiModelProjection.kt:9`；`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:270`。 | 失败读屏＋静态 · 一眼；协同实际能力、候选生命周期和测量口径 |

## 缺证与补拍顺序

1. **自建详情两端各 0 图。** 先修取证断言，补已登录详情，再拍固定指纹、复登、其他操作、二次删除和退出结果。服务器列表成功矩阵及失败读屏不能代替详情并排图。
2. **TLS 轮换与退出全部，两端各 0 个结果组。** 补固定旧档案失配、重核入口跨刷新、取消后保留旧信任、确认新指纹及重新登录；退出全部补成功／部分失败和剩余身份，覆盖桌面菜单与账号窗。现有 3 张核对图和 2 张第 3 步图均属新增进场，不覆盖真实粘贴、错误输入、PEM／CA 或认证结果。
3. **原生 Tailscale 两端各 0 个授权结果组，已登录详情各 0 图。** 补浏览器实际打开、回流、取消／过期和打开失败，以及 Auth Key 被拒；等待卡的合成 URL 和两槽未登录只能证实等待展示。
4. **补关键交互与视口。** 显示身份已补两端自动态，缺手选、恢复自动、确定后父窗／头部联动；桌面账号菜单登录前／后缺独立图。官方失败和注册策略、第三步回退／稍后登录后的落点仍缺。核心弹窗没有浅色、手机横屏、桌面窄窗图；补短窗「稍后再说」可达、软键盘、长项滚动及父子回退。原型滚动：`P/css/shell.css:272`、`:289`；正式滚动及壳：`F/phone/PhoneComponents.kt:564`、`F/desktop/DesktopModals.kt:97`、`F/theme/PrototypeModal.kt:91`。

FAIL
