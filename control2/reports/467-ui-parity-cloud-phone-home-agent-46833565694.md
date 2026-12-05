# 494／467 · 手机四主页、设置及开源许可独立复验

**结论：FAIL。** 协助两个标题、设置与许可各自点击关闭、深色设置选中外晕均已证实，空卡旧灰带未回归。底栏有具名遍历分组，但 Web 读屏树仍少导航地标；空卡上半面仍偏暗，竖屏服务器名单从偏密改成偏高。最近／收藏仍缺同版列表和回填动作。分列：**3 项同版实证 UI 差异、1 项仅源码可判的 UI 差异、7 项数据／引擎／平台依赖、5 组缺证**。

## 版本与证据

- 唯一原型 `P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；正式树 `R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，`K` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`。正式源码均为 `git show f4a41157609744bd9c9de9cb4de98be5c5d5952e:<仓库内路径>` 的行号。494、490 和 46829256418 本区原稿用于定位复验点，只以本版图证判定。
- 证据根 `E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46833565694`；`Q` = `E/qa/test-results`。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 记录根提交 `c4eb8ed9f6f5f45bc9a91526e82053b1113056c4`、正式 gitlink／提交及 [Actions 46833565694 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46833565694/attempts/1)；`:840` 共享摘要为 `b082a32a922681877f12e2f84cbb3bb0b73c4223df802606817dee358658245a`。抽核 15 个原型入口／JS／CSS 与 24 个固定 `commonMain` Git blob，字节哈希均匹配清单；评审规则用 `P/注意事项.md:126`。
- `M(g)` = `Q/parity-matrix-<g>/<g>`；`O(s)` = `Q/parity-overlays-phone-<s>-dialogs/phone-<s>-dialog`；`I(s)` = `Q/parity-overlays-phone-<s>-dialogs/interactions.jsonl`；`W` = `Q/parity-pagination-landscap-0430f-page-at-the-scroll-boundary`。竖屏 390×844／横屏 844×390 × 深浅 × 未登录／成功 × 四页共 32 组，另有深色竖屏成功态设置、许可 2 组。核了 34 组版本、参考清单、视口、场景、动作及 DTO，68 份双侧 ARIA、136 个 PNG 头；并排左原型右正式。
- **实看 8 组**：`M(phone-Light-success-servers)-pair.png`、`M(phone-Dark-success-servers)-pair.png`、`M(landscape-Light-success-servers)-pair.png`、`M(landscape-Dark-success-servers)-pair.png`、`M(phone-Light-success-assist)-pair.png`、`M(phone-Dark-success-devices)-pair.png`、`O(settings)-pair.png`、`O(licenses)-pair.png`。其余按同版语义、操作、DTO、元数据和服务器静态像素统计；「我的」视觉取两窗底页，独立页核八组 ARIA。
- 成功态为官服＋一家自建，TS 未登录；双侧 `(设备 ID, 来源, 在线)` 一致，正式两个 slot 各 4 台、2 在线，未登录均为 0。矩阵两侧零候选，正式无目标（例 `M(phone-Light-success-servers)-comparison.json:168`、`:311`、`:391`），是同场景配对条件（`R/.github/ui-parity/parity-matrix.spec.mjs:17`）。`Q/results.json:5595` 为 **115/115**；矩阵、两窗和分页均通过自动用例，配对记录的 `verdict` 仍为 `review-required`。元数据 `M(phone-Light-success-servers)-app.metadata.json:20` 为 `prototype_demo`、`real_media_evidence: false`。

## 逐项确认

| 检查点 | 双侧实现与本版结果 |
| --- | --- |
| 四主页及底栏行为 | `P/js/app.js:10`、`:48`、`P/css/shell.css:223` 对 `K/ui/phone/PhoneShell.kt:156`、`:221`、`:241` 和 `K/ui/phone/PhoneComponents.kt:397`。四按钮「我的设备／远程协助／服务器／我的」顺序双侧 32/32；正式 32 次对应 `click` 各跟一条可信 `CANVAS pointerdown`。横屏正文最大 760 px，底栏两方向均高 80 px、横贯视口。设备、协助、服务器大标题正式 24/24 有 `heading`；「我的」两侧无独立大标题。地标见 UI-01。 |
| 我的设备、分页 | `P/js/pages.js:37`、`:50`、`:57` 对 `K/ui/phone/PhoneDevicesPage.kt:48`、`:128`、`:159`。深色竖屏成功图中在线／离线各两台、平台和来源角标一致，过期租约归离线；四个未登录状态均有空态和「去登录」。正式触底追加（`K/ui/phone/PhoneDevicesPage.kt:52`、`K/ui/integration/DeviceListLoading.kt:19`）：`W/interactions.jsonl:1`、`:2` 证 `(422,226)` 可信滚轮 `480`；`W/demo-dto.json:1` 仅一次带游标的官服列表请求，原样 `demo page/2+` 返回演示平板。`W/preview-state-history.json:1` 序号 18／21／23 为 `[4,4] → [4,5] → [5,5]`，`W/preview-state.json:1` 序号 32 仍 `[5,5]`。`R/.github/ui-parity/parity-pagination.spec.mjs:21` 和 `Q/results.json:3527` 证新设备入树。 |
| 远程协助标题及入口 | `P/js/assist.js:76`、`:78`、`:89`、`P/css/pages.css:276` 对 `K/ui/phone/PhoneAssistPage.kt:40`、`:45`、`:84`：两卡标题全部 8/8 进入正式树，登录时接收卡独立保留同名 `switch`，不吞标题。见 `M(phone-Light-success-assist)-reference.aria.yml:2`、`:9` 和 `M(phone-Light-success-assist)-app.aria.yml:2`、`:8`。原型显式 H2/H3，正式快照只导出标题角色、未列层级。实看两卡和最近／收藏入口；四组成功态空输入的「开始远控」禁用，未登录可去登录、无接收开关。来源及批准模型见 D3／D4。 |
| 服务器主页结构 | `P/js/page-servers.js:31`、`:59`、`:83`、`:94` 对 `K/ui/phone/PhoneServersPage.kt:37`、`:75`、`:199`、`:234`。八组均有默认线路、官服／TS、自建和两个添加入口；空卡未登录为「去登录」、已登录为「查看」，正式已登录说明引导去设备页查询，区别于原型的登录说明；自建测量／状态见 D1／D2。见 `M(phone-Light-success-servers)-{reference,app}.aria.yml:3`、`:8` 和四张成功配对。 |
| 我的 | `P/注意事项.md:13`、`:22`、`P/js/pages.js:80`、`:91` 对 `K/ui/phone/PhoneMinePage.kt:27`、`:69`、`:76`。未登录有「点击登录」，成功态只显示官服演示名与身份标记，不露密码；扫一扫是正式侧独立具名按钮，六项菜单及开源页脚齐。例 `M(phone-Dark-success-mine)-{reference,app}.aria.yml:1`；其他身份切换见 G3。 |
| 设置／许可内容及外晕 | `P/js/modal-misc.js:97`、`:116`、`P/css/components.css:374` 对 `K/ui/phone/business/PhoneSettingsModals.kt:39`、`:75`、`:87`、`:101`。设置三行左强右弱、右缘对齐；功能差见 D7。许可说明、五项及顺序、左项目右许可证均保留。`P/js/motion.js:22`、`P/css/motion.css:278` 对 `K/ui/phone/business/PhoneSettingsModals.kt:51`、`K/ui/theme/PrototypeSegmentGlow.kt:11`：深色竖屏选中蓝按钮下方和边缘均可见蓝晕，已不再是纯填色。`O(settings)-pair.png` 同侧坐标 `(320,524)` 原型 `(43,56,76)`、正式 `(45,61,83)`，两侧中性底 `(42,42,42)`；确认本组静态外晕。 |

### 设置／许可分别真关闭

原型 `P/js/pages.js:96`、`P/js/modal-misc.js:113`、`:127` 和 `P/js/core.js:137` 定义各自入口／关闭。正式 `K/ui/phone/PhoneMinePage.kt:92` 打开对应窗；`K/ui/phone/business/PhoneSettingsModals.kt:81`、`:123` 分别 `state.pop()`，`K/ui/phone/PhoneModel.kt:418`、`K/ui/phone/business/PhoneBusinessDialog.kt:14` 走退出与移除；`K/ui/theme/PrototypeModal.kt:117` 暴露具名弹窗。`O(settings)-app.aria.yml:14`、`O(licenses)-app.aria.yml:14` 均仅一个，且有「关闭」；原型两组第 16 行为无名 `dialog`，有可见标题。

| 弹窗 | 正式侧本版真实操作与结果 |
| --- | --- |
| 设置 | `I(settings):4`、`:5` 入口命中 `(195,491)`；`:7` 的目标为「设置」窗内的「关闭」，`:8` 是 `(195,781)` 的可信 Canvas 指针按下。`Q/results.json:3325`、`:3339` 通过本用例。 |
| 开源与许可 | `I(licenses):4`、`:5` 入口命中 `(195,425)`；`:7` 的目标为「开源与许可」窗内的「关闭」，`:8` 是 `(195,781)` 的可信 Canvas 指针按下。`Q/results.json:3370`、`:3384` 通过本用例。 |

`R/.github/ui-parity/parity-overlays.spec.mjs:68` 各自取开窗图后才点具名窗内关闭，`:78` 等同名窗计数为 0。与 `BUILD-INFO.json:514` 哈希一致的 `design-preview/qa/interactions.mjs:107`、`:115` 证按语义定位后用 `page.mouse.click` 命中 Canvas。两窗均可由真实按钮动作退场；无关闭后配对图，窗计数不能确定动画最后一帧。原型弹窗由取证逻辑打开（`R/.github/ui-parity/parity-evidence.mjs:15`），原型关闭为源码证据。另有正式共用登录窗的窗内不关／点遮罩关（`R/.github/ui-parity/parity-overlays.spec.mjs:11`、`Q/results.json:3140`），不替代两窗自己的其他关闭方式。

## UI 余差（均可单改 UI）

- **UI-01 · P2 底栏无 Web 导航地标。** `P/js/app.js:26` 的 `<nav>` 两方向共 32/32 组为 `navigation`。`K/ui/phone/PhoneShell.kt:226` 已设 `isTraversalGroup` 与「底部导航」，正式 32/32 点击日志的同一祖先含四按钮及该标签，但 `role: null`（例 `Q/parity-matrix-phone-Light-success-servers/interactions.jsonl:1`）。同组 `M(phone-Light-success-servers)-reference.aria.yml:10` 有地标，`M(phone-Light-success-servers)-app.aria.yml:10` 起四按钮仍平铺；正式 0/32 有地标或组名。按钮能按名定位，Web 按导航地标跳转仍不对齐；TalkBack 未实测。
- **UI-02 · P3 玻璃上半面仍偏暗，旧断边未回归。** `P/css/route.css:88`、`:107` 是 135° 白色渐变＋背景模糊与纹理。正式 `K/ui/theme/PrototypeRouteGlass.kt:53` 的渐变已为约 `.20/.06/.10`；`:79` 只在圆角外画阴影，模糊层按 `K/ui/theme/PrototypeRouteBackground.kt:101`、`:124` 裁切。四张成功配对中，正式上半面明显暗于原型，尤其竖屏左上亮区较弱；两方向均未看见旧版内缩直角边或横贯灰带。
- **UI-03 · P3 竖屏名单行高过校。** `P/js/page-servers.js:101`、`P/css/components.css:62`、`:131` 对 `K/ui/phone/PhoneServersPage.kt:56`、`:208`、`:245` 和 `K/ui/phone/PhoneComponents.kt:365`：正式保留 66 dp 最小高，名单另按正文及 `13.5.dp` 上下留白求实际行高。相较原型，正式成功态「登录」首行高 3 px、次行高 1 px；「我的服务器」两行各高 3 px，卡头下移 10 px、卡底下移 16 px。两色均可见；可调名单和分段节奏，保留实际状态。横屏首屏名单在底栏下方，未验滚后行高。
- **UI-04 · P3 收藏确认按钮（源码）。** `P/js/assist.js:168`、`:182` 给可新增目标一个带星的「收藏 ＋ 目标 ID」按钮；`K/ui/phone/business/PhoneAssistModals.kt:99`、`:109` 把 ID 移到独立详情行，提交只叫「收藏」。有有效来源且 ID 可新增时，正式需跨行核对目标；可单改呈现，保留长 ID 和可信来源选择。`M(phone-Light-success-assist)-app.aria.yml:7` 仅有入口，未见该弹窗成片或动作。

玻璃以单侧 PNG 左上为原点；用 Pillow `L`，竖屏取 `x=[130,264)`、横屏取 `x=[315,600)`。在远离正文和行尾按钮的 `y=235…255` 求相邻行像素差中位数。同尺寸的四个主题／登录组合数值一致。`y=130` 是上部亮度样本，`y=248` 为下部样本。

| 单侧视口 | `L(y=130)` 原型／正式 | `L(y=248)` 原型／正式 | `248→249` 中位差 | 扫描区最大绝对中位差 原型／正式 |
| --- | --- | --- | --- | --- |
| 竖屏 | 48.5／38 | 92／87 | 0／0 | 1／0 |
| 横屏 | 51／40 | 89／85 | 0／0 | 1／1 |

名单用两色背景填充和组内分隔线量 `顶／分隔／底`，底为后一像素（竖屏 `M(phone-<主题>-<状态>-servers)-{reference,app}.png`）。

| 分组 | 原型 | 正式 |
| --- | --- | --- |
| 登录（两状态） | `322/392/460`（70＋68 px） | `326/399/468`（73＋69 px） |
| 我的服务器（成功） | `507/577/647`（70＋70 px） | `517/590/663`（73＋73 px） |
| 我的服务器（未登录） | `507/577/647`（70＋70 px） | `517/586/659`（69＋73 px） |

## 数据、引擎与平台依赖

| 项目 | 双侧差异、依据与边界 |
| --- | --- |
| D1 · P2 默认线路模型 | `P/注意事项.md:83`、`P/js/core.js:35`、`:71`：原型登录即有全局候选和自动择快。正式 `K/ui/integration/UiProjection.kt:33`、`:56`、`K/ui/phone/PhoneModel.kt:452` 以目标、时效及授权筛可拨候选，测速只比较可比对象；已登录空卡文案差见 `M(phone-Light-success-servers)-{reference,app}.aria.yml:3`。同版 `R/.github/ui-parity/parity-scenes.spec.mjs:43` 与 `Q/results.json:3651` 的两次 HTTPS 探测属弹窗证据，不等于主页全局候选或设备 RTT。全局偏好需与单设备可拨线路分开。 |
| D2 · P3 名单真实状态值 | `P/js/page-servers.js:69`、`:83` 对 `K/ui/phone/PhoneServersPage.kt:202`、`:237`。同版成功态自建原型「仅打洞」，正式「已登录／待测速」（两侧 ARIA 第 8 行，成功图正式右侧实见）；TS 已登录原型有 Tailnet 名，正式按显示名，仅源码可判。`K/domain/AccountControl.kt:23` 的目录返回不带中继能力，`K/ui/integration/UiModelProjection.kt:9` 依赖能力字段，`K/domain/TailscaleState.kt:12` 无独立 Tailnet 名。要用可信能力与观测数据，未知不能当「仅打洞」或硬填延时。 |
| D3 · P2 发起协助寻址 | `P/js/assist.js:30`、`:78`、`:193`、`P/注意事项.md:222` 用演示短号＋验证码和异服转交；`K/ui/phone/PhoneAssistPage.kt:47`、`K/ui/phone/business/PhoneAssistModals.kt:17`、`K/ui/phone/business/PhoneBusinessContract.kt:21` 先按有效非 TS 来源查询，异服须添加凭证、验证信任。`M(phone-Light-success-assist)-pair.png` 实见文案及卡高随文案不同，后续流程仅源码对照。短号／异服转交涉及控制面和引擎，保留明确批准与证书校验。 |
| D4 · P2 接收、批准与授权 | `P/js/assist.js:57`、`P/注意事项.md:95` 的允许开关＋验证码，对 `K/ui/phone/PhoneAssistPage.kt:83`、`:108`、`:131` 的来源监听＋本机批准及独立 Tailnet 监听。`K/domain/AccountStore.kt:503` 为 120 秒请求窗口，`K/ui/phone/business/PhoneApprovalModal.kt:20` 要求批准，原生捕获另需系统同意（`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidCaptureControls.kt:37`）。实看只到关闭态：正式复制、本机批准说明、查看请求俱在，原型验证码区域在同组可见；原型长演示 ID 溢出不记作正式回归。 |
| D5 · P2 最近历史归类 | `P/js/modal-misc.js:93` 保存的最近条目保留 `device`，`P/js/assist.js:219` 先据此判断自有并在不可见时提示。正式 `K/domain/DeviceLibrary.kt:20`、`:52` 持久化来源、时间和路径但不存归类；`K/ui/phone/business/PhoneAssistModals.kt:64`、`:81` 以当前目录判定。若自有设备在下一页尚未加载或已移除、来源仍登录，它会当成伙伴回填，与原型的导航或提示不同。固定源码可判，`W` 只证目录确有未加载续页；要对齐需保留历史身份类别与来源隔离。 |
| D6 · P2 设备来源归并 | `P/js/pages.js:37` 按 `via` 同卡列多来源并用会话表现「被控中」；`K/ui/integration/UiProjection.kt:20`、`K/ui/integration/UiModelProjection.kt:25` 按可信来源分别建条目，TS 平台字段未知。已看设备图每台仅一个来源、无被控状态；跨来源合并及被控／预览需可验证的同设备身份、会话和授权，不能按名字拼。 |
| D7 · P2 设置功能 | `P/js/modal-misc.js:109`、`:149` 为「每 4 秒自动刷新」和可拨动自启；`K/ui/phone/business/PhoneSettingsModals.kt:75`、`K/ui/phone/PhoneModel.kt:473` 为「按需测量，显示实际结果」与「当前不可用」。`O(settings)-pair.png` 和两侧 ARIA 第 21／19 行实见。真实自动测量／自启需调度和平台能力；显示各自版本号不算布局差。 |

## 缺证与最小补证

| 项目 | 本轮缺项与补证 |
| --- | --- |
| G1 · P1 最近／收藏 | `P/js/assist.js:154`、`:168`、`:218`、`:234` 对 `K/ui/phone/business/PhoneAssistModals.kt:57`、`:70`、`:81`、`:94`。源码证最近中性底＋主字色、收藏金底白星的令牌一致（`P/css/tokens.css:15`、`:65` 对 `K/ui/theme/OreachTheme.kt:61`、`:94`），最近按时间倒序去重最多八条（`K/ui/integration/UiModelProjection.kt:89`），有效伙伴点击仅回填 ID 和来源，自有命中才去设备。矩阵 ARIA 只有入口，动作与 DTO 无点击／回填链。补深浅列表或空态成片、时间／路径、伙伴最近及收藏回填前后 ID 和来源及零提前查询、自有已载／未载、失效来源提示和真实增删收藏。 |
| G2 · P1 服务器主页非空态 | 对 `P/js/page-servers.js:31`、`:83`、`P/css/route.css:36` 与 `K/ui/phone/PhoneServersPage.kt:42`、`:113`、`:237`、`K/ui/phone/PhoneModel.kt:458`，缺三来源有线路玻璃、查询中／失效时回页、有效曲线、自建有样本／离线和 TS 已登录的名单；横屏补可信滚动后配对。矩阵每组都无候选，额外的 HTTPS 弹窗取证不补主页；24 秒背景平移和扫光须有连续证据（`K/ui/theme/PrototypeRouteBackground.kt:92`、`K/ui/theme/PrototypeRouteGlass.kt:48`）。 |
| G3 · P2 设置、许可和我的后续状态 | `P/js/app.js:319`、`:331`、`P/js/modal-misc.js:103`、`P/js/core.js:108` 对 `K/ui/theme/PrototypeModal.kt:102`、`K/ui/phone/PhoneShell.kt:139`、`K/ui/phone/business/PhoneSettingsModals.kt:48`、`:68`、`K/ui/phone/business/PhoneAccountModals.kt:103`。两窗按钮关闭已证；缺浅色／横屏、切主题重入与外晕切换、各窗遮罩／系统返回以及选自建或 TS 后回「我的」、失效回自动的真实动作和结果。 |
| G4 · P2 设备页其他状态 | `P/js/app.js:69`、`P/js/pages.js:50`、`:75` 对 `K/ui/phone/PhoneShell.kt:174`、`K/ui/phone/PhoneDevicesPage.kt:52`、`K/ui/phone/business/PhoneAccountModals.kt:130`。分页已证滚轮及新增设备入树；缺续页后成片和失败重试、登录后全空／筛空、切来源／折叠、离页返回滚动保持。补操作、语义及两个 slot 状态。 |
| G5 · P2 协助真实状态、原生容器 | `P/注意事项.md:95`、`P/css/shell.css:205` 对 `K/ui/phone/PhoneAssistPage.kt:92`、`:131`、`K/ui/phone/business/PhoneApprovalModal.kt:20`、`K/ui/phone/PhoneShell.kt:139`。缺未登记／仅 TS／混登、监听启停及过期、批准／拒绝和系统共享授权实况。现有证据为 Compose/Wasm：Android 安全区、IME、系统返回及 TalkBack 巡览未取；扫一扫只验证主页入口。 |

FAIL
