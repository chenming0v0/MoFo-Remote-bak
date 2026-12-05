# 490／467 · 手机四主页、设置及开源许可独立复验

**结论：FAIL。** 八个服务器空卡的旧灰带未复现；三个主页大标题重新进入 Web 读屏树，设置／许可均有唯一具名弹窗并实际点开。正式仍缺底栏导航地标与协助卡片标题，玻璃明暗、服务器名单行距和设置选中外晕存在可见差异；最近／收藏没有同版列表及回填证据。分列统计：**5 项同版实证 UI 差异、1 项仅源码可判的 UI 差异、7 项数据／引擎／平台协同、5 组缺证**。

## 固定版本与取证

- 正式提交 `8c5bfd2016cb7e2e577b431453ef59eb27e9542b`，[Actions 46829256418 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46829256418/attempts/1)。`E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 载明构建根提交 `e3c7d883ea30aec3f007ead8bfa3321b3f582253`、gitlink／正式提交、运行号及次数；`:837` 共享源码摘要 `8e1883643ca4c95043224316e124bafdefcb77ae7019089570d22949caec8388`。
- `P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`K` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46829256418`；`Q` = `E/qa/test-results`。`R`／`K` 行号均取自 `git show 8c5bfd2016cb7e2e577b431453ef59eb27e9542b:<仓库内路径>`。前轮报告只用来定位复测点。
- `M(组)` = `Q/parity-matrix-<组>/<组>`，`O(窗)` = `Q/parity-overlays-phone-<窗>-dialogs/phone-<窗>-dialog`，`W` = `Q/parity-pagination-landscap-0430f-page-at-the-scroll-boundary`。矩阵为竖屏 390×844／横屏 844×390 × 两个主题 × 未登录／成功态 × 四页，共 32 组；另有深色竖屏成功态设置与开源许可两组。核对 34 组对照 JSON／正式元数据／DTO／动作日志、68 份双侧 ARIA、136 个 PNG 头及左原型右正式顺序；抽核 15 个原型入口／JS／CSS 字节及 19 个固定 `commonMain` Git blob，均匹配清单。按 `P/注意事项.md:126` 区分演示数据与真实能力。
- 实看 **8 组**：`M(landscape-Light-success-servers)-pair.png`、`M(landscape-Dark-success-servers)-pair.png`、`M(phone-Light-success-servers)-pair.png`、`M(phone-Dark-success-servers)-pair.png`、`M(phone-Light-success-assist)-pair.png`、`M(phone-Dark-success-devices)-pair.png`、`O(settings)-pair.png`、`O(licenses)-pair.png`。其余按文件结构、静态像素量化、语义及日志取证。「我的」视觉取两窗底页，独立首屏按八组 ARIA 核对。
- `success` 为官服＋一家自建，TS 未登录；两侧 `(设备 ID, 来源, 在线)` 一致，正式两 slot 均 4 台、2 在线，未登录为 0。矩阵两侧候选皆 0、正式均无目标（例 `M(landscape-Light-success-servers)-comparison.json:166`、`:365`）；这是配对取证场景（`R/.github/ui-parity/parity-matrix.spec.mjs:14`），不改变原型源码的全局线路模型。主矩阵 32 组及本区弹窗／分页用例结果均为 `passed`。整包 `Q/results.json:5424` 为 110 expected、1 unexpected；唯一失败是手机 Tailnet 选线／等待／重试（`:184`，468 区），不计为本区失败。视觉按成片判断。

## 本轮确认

| 检查点 | 双侧实现与同版结论 |
| --- | --- |
| 四页与标题 | 底栏四按钮按「我的设备／远程协助／服务器／我的」排列，主矩阵每组都有正式侧对应点击及可信 `CANVAS pointerdown`（32 次）；横屏正文 760 px、底栏高 80 px 横贯视口。`P/js/app.js:10`、`P/css/shell.css:223`、`P/css/shell.css:229`；`K/ui/phone/PhoneShell.kt:153`、`K/ui/phone/PhoneShell.kt:223`、`K/ui/phone/PhoneComponents.kt:397`。原型 `P/js/pages.js:60`、`P/js/assist.js:76`、`P/js/page-servers.js:97` 的「可控设备／远程协助／服务器」在正式共同用 `K/ui/phone/PhoneComponents.kt:412` 的 `heading()`，正式 24/24 组第 1 行均为同名 `heading`，原型快照另显式列 `[level=2]`；「我的」两侧均无独立大标题。卡片标题与底栏地标见 UI-01／02。 |
| 我的设备与分页 | `P/js/pages.js:37`、`P/js/pages.js:57`、`K/ui/phone/PhoneDevicesPage.kt:48`、`K/ui/phone/PhoneDevicesPage.kt:159`：深色竖屏在线／离线各 2 台、来源及平台角标一致，租约过期归离线；八组 ARIA 均无刷新／更多按钮，未登录空态与「去登录」一致。原型直接用列表（`P/js/pages.js:75`），正式在设备页触底追加（`K/ui/phone/PhoneDevicesPage.kt:52`、`K/ui/integration/DeviceListLoading.kt:19`、`K/domain/AccountStore.kt:289`）。`W/interactions.jsonl:1` 滚 `deltaY=480`，第 2 行是 `(422,226)` 的可信 CANVAS `wheel`；`W/demo-dto.json:1` 仅一次带游标请求：`demo-official` 原样 `demo page/2+` 返回「演示平板」。`W/preview-state-history.json:1` 的序号 19／22／23 为 `[4,4] → [4,5] → [5,5]`；`W/preview-state.json:1` 序号 29 仍各 5 台、新 ID 各一次。`R/.github/ui-parity/parity-pagination.spec.mjs:21` 与 `Q/results.json:3522` 还证新增设备入树，无追加后的配对图。 |
| 远程协助主页 | 发起／接收两卡和最近／收藏入口齐，四组已登录空输入的「开始远控」禁用；未登录能去登录，不露接收开关和审批入口。正式登录关闭态有具名设备 ID 复制、开关及「由本机批准」。`P/js/assist.js:48`、`P/js/assist.js:75` 对 `K/ui/phone/PhoneAssistPage.kt:30`、`K/ui/phone/PhoneAssistPage.kt:57`、`K/ui/phone/PhoneAssistPage.kt:81`；实看 `M(phone-Light-success-assist)-pair.png`，双侧 ARIA 的对应入口见原型第 6 行、正式第 4 行。发起及接收模型异同见 D3／D4；不把注入原型的长演示 ID 溢出算正式实差。 |
| 服务器主页 | 八组 ARIA 均有默认线路、官服／TS 登录、自建区域及两处添加入口；未登录空卡「去登录」，已登录零候选「查看」。正式已改为「连接设备前，可在设备页查询并选择线路」，无旧设备的不可用提示；自建「待测速」在行尾。`P/js/page-servers.js:31`、`P/js/page-servers.js:59`、`P/js/page-servers.js:83` 对 `K/ui/phone/PhoneServersPage.kt:37`、`K/ui/phone/PhoneServersPage.kt:75`、`K/ui/phone/PhoneServersPage.kt:234`、`K/ui/integration/UiProjection.kt:87`；见四组成功成片及 `M(landscape-Light-success-servers)-{reference,app}.aria.yml:3`、`:8`。 |
| 我的 | 八组 ARIA 中，未登录「点击登录」；成功态头部为官服演示名与身份标记，未显示密码，扫一扫是独立具名正式按钮；六项菜单和开源页脚齐全。`P/注意事项.md:13`、`P/注意事项.md:22`、`P/js/pages.js:80` 对 `K/ui/phone/PhoneMinePage.kt:27`、`K/ui/phone/PhoneMinePage.kt:69`、`K/ui/phone/PhoneMinePage.kt:76`。例 `M(phone-Dark-success-mine)-{reference,app}.aria.yml:1`；其他身份的取名及回退仅有 `K/ui/integration/UiModelProjection.kt:68`、`K/ui/phone/PhoneModel.kt:459` 源码。 |
| 设置／许可真实弹窗 | `P/js/app.js:118`、`P/js/modal-misc.js:97`、`P/js/modal-misc.js:116`：原型各为单个 `dialog`，有可见窗名，快照中的 role 本身无名称。正式由 `K/ui/phone/PhoneComponents.kt:529` 上报标题、`K/ui/phone/business/PhoneBusinessDialog.kt:12` 嵌入、`K/ui/theme/PrototypeModal.kt:100` 将遮罩／空白改为指针处理，经 `:117` 暴露单个具名 `dialog`。`O(settings)-app.aria.yml:14`、`O(licenses)-app.aria.yml:14` 均仅一个，原型对照均第 16 行；旧版两层汇总按钮消失。设置树按外观、显示身份、三行信息、关闭的视觉顺序；许可说明及五项的 `AGPL-3.0／GPLv3／GPLv3／Apache-2.0／BSD-3-Clause` 和关闭匹配（`O(licenses)-app.aria.yml:15`、`O(licenses)-reference.aria.yml:17`）。设置三行左强右弱、右缘对齐，保持 52 dp 节奏（`P/css/components.css:374`、`K/ui/phone/business/PhoneSettingsModals.kt:73`、`K/ui/phone/business/PhoneSettingsModals.kt:85`）。 |
| 弹窗点击边界 | `P/js/pages.js:91`、`P/js/modal-misc.js:146`、`K/ui/phone/PhoneMinePage.kt:92` 的两个入口均有真实点击：`Q/parity-overlays-phone-settings-dialogs/interactions.jsonl:4`、`Q/parity-overlays-phone-licenses-dialogs/interactions.jsonl:4`；各第 5 行为 `(195,491)`／`(195,425)` 的可信 CANVAS `pointerdown`，随后对照图和具名树已落盘。`R/.github/ui-parity/parity-overlays.spec.mjs:68` 只等待弹窗挂载并取证（`Q/results.json:3334`、`:3379`），未点关闭。共享同宿主另有窗内空白不关、点遮罩关闭的已通过用例（`P/js/app.js:319`、`K/ui/theme/PrototypeModal.kt:102`、`R/.github/ui-parity/parity-overlays.spec.mjs:11`、`Q/results.json:3149`，`Q/parity-overlays-phone-moda-43922--only-outside-taps-close-it/interactions.jsonl:4` 与 `:5`）；该动作走未登录的通用窗，不替代设置／许可各自的关闭验证。 |
| 最近／收藏（源码） | 原型最近以中性底＋主色图标，收藏以金底白星（`P/js/assist.js:154`、`P/js/assist.js:168`、`P/css/tokens.css:15`、`P/css/tokens.css:65`）。正式 `K/ui/phone/business/PhoneAssistModals.kt:64` 改为 `surface3`＋`onSurface`，收藏 `#F5A524`＋白色；`K/ui/theme/OreachTheme.kt:61`、`K/ui/theme/OreachTheme.kt:94` 确认两个主题的最近底色／前景与原型一致。最近取时间及已记录路径、倒序按 ID 去重最多 8 条（`K/ui/integration/UiModelProjection.kt:89`）。已有有效来源的伙伴最近／收藏点击回填 ID 与来源，当前目录命中的自有最近转到设备；此处理不发查询，需随后明确发起（`P/js/assist.js:218`、`P/js/assist.js:234`；`K/ui/phone/business/PhoneAssistModals.kt:81`、`K/ui/phone/PhoneModel.kt:536`）。本次证据只到入口，详见 G1。 |

## A54 旧灰带复量

以单侧 PNG 左上为原点，用 Pillow `L` 灰度，取避开正文和行尾按钮的中央像素列，计算每列相邻行差 `L(y+1)-L(y)` 的中位数。两侧分别在内层玻璃区扫 `y=235…256`；圆角边框和底图的外围不属于检测区。原型定位 `P/js/page-servers.js:31`、`P/css/route.css:88`、`P/css/route.css:107`；正式定位 `K/ui/phone/PhoneServersPage.kt:82`、`K/ui/theme/PrototypeRouteBackground.kt:101`、`K/ui/theme/PrototypeRouteGlass.kt:74`，正式阴影只在圆角面板外画。下列数值来自各 `M(<横竖>-<主题>-<状态>-servers)-{reference,app}.png`。

| 视口／主题 | 抽样 x（左闭右开） | `248→249`，原型／正式（未登录＋成功） | 区间最大中位绝对差，原型／正式 |
| --- | --- | --- | --- |
| 横屏浅色 | `[315,600)` | `0／0`，`0／0` | `1／1` |
| 横屏深色 | `[315,600)` | `0／0`，`0／0` | `1／1` |
| 竖屏浅色 | `[130,264)` | `0／0`，`0／0` | `1／0.5` |
| 竖屏深色 | `[130,264)` | `0／0`，`0／0` | `1／0.5` |

四张成功态并排均只见圆角外沿，无旧版内缩直角边或横贯灰带；四张未登录图只做上述静态量化。旧版断层在本轮空卡判修复；面内亮度仍有 UI-03，不能推及有线彩卡、连续动效或原生渲染。

## UI 实差

以下均可单改 UI；前五有同版视觉或语义实证，第六只有源码。P2 为读屏结构／导航，P3 为可见样式或局部操作差。

| 项目 | 双侧定位、影响与复现证据 |
| --- | --- |
| UI-01 · P2 底栏导航地标 | `P/js/app.js:26` 的 `<nav>` 在 32/32 组树标成 `navigation`；`K/ui/phone/PhoneShell.kt:223` 仅普通 `Row` 和按钮，正式为 0/32。有名按钮仍可定位，按地标跳到四页底栏不可用。示例 `M(landscape-Light-success-servers)-reference.aria.yml:10`／`M(landscape-Light-success-servers)-app.aria.yml:10`。 |
| UI-02 · P2 协助卡片标题 | 原型 `P/js/assist.js:78`、`P/js/assist.js:89` 为两个 `h3`。正式 `K/ui/phone/PhoneAssistPage.kt:43`、`K/ui/phone/PhoneAssistPage.kt:82` 为普通 `PText`；八组均少两个卡片 heading，不能按标题跳到发起／接收区，允许远控开关仍有名称。`M(phone-Light-success-assist)-reference.aria.yml:2`、`:9` 对 `M(phone-Light-success-assist)-app.aria.yml:2`、`:7`。 |
| UI-03 · P3 空卡玻璃明暗 | `P/css/route.css:88`、`P/css/route.css:107` 的原型上半区更亮；正式 `K/ui/theme/PrototypeRouteBackground.kt:124`、`K/ui/theme/PrototypeRouteGlass.kt:53` 的本版成片上半面更暗。开服务器成功态看四张配对；同一抽样列，`y=130` 横屏原型／正式像素亮度中位数 `51／38`、竖屏 `48.5／34`，深浅相同。是大片玻璃调子差，不是旧灰带。 |
| UI-04 · P3 服务器竖屏名单偏密 | `P/js/page-servers.js:101`、`P/css/components.css:62`、`P/css/components.css:131` 的双行组与正式 `K/ui/phone/PhoneServersPage.kt:56`、`K/ui/phone/PhoneServersPage.kt:208`、`K/ui/phone/PhoneServersPage.kt:245`、`K/ui/phone/PhoneComponents.kt:365` 对照。两色成功态均相同：由无字底色及组内分隔线量出「登录」边界上沿／分隔／下沿 `322/392/460 → 326/392/458`（原型 70＋68 px，正式 66＋66 px）；「我的服务器」`507/577/647 → 507/573/639`（70＋70 → 66＋66 px）。原来的偏高已消失，本版第二组卡底反而高 8 px，正式第一组顶下移 4 px。见 `M(phone-Light-success-servers)-pair.png`、`M(phone-Dark-success-servers)-pair.png`。调行节奏即可，保留实际测量和右侧状态。横屏首屏底栏前只能见分组标题，横屏名单密度未取成片。 |
| UI-05 · P3 设置选中态外晕 | `P/js/modal-misc.js:103` 与 `P/css/motion.css:278` 的蓝色 glide 有扩散外晕；正式 `K/ui/phone/business/PhoneSettingsModals.kt:48` 只有选中填色，外晕缺失。`O(settings)-pair.png` 的深色按钮仍易辨认，但两侧质感不同；同组单侧 `(320,524)` 像素为原型 `(43,56,76)`、正式中性 `(42,42,42)`。只计手机这一个已实看状态。 |
| UI-06 · P3 添加收藏确认（仅源码） | `P/js/assist.js:168`、`P/js/assist.js:182`：带星标的「收藏 …」按钮自身给出目标 ID。正式 `K/ui/phone/business/PhoneAssistModals.kt:99`、`K/ui/phone/business/PhoneAssistModals.kt:109` 把 ID 另放详情行，按钮只叫「收藏」；有效来源＋有可收藏输入时，目标与提交需跨行核对。保留真实长 ID／来源选择可独立调表达。当前 `M(phone-Light-success-assist)-app.aria.yml:5` 只有入口，无此状态图。 |

## 数据、引擎与平台协同

| 项目 | 双侧差异、证据及修复边界 |
| --- | --- |
| D1 · P2 默认线路的作用域与测量 | `P/js/core.js:35`、`P/js/core.js:58`、`P/注意事项.md:83` 登录即有全局候选、无效手选回自动，原型曲线为演示采样（`P/js/app.js:370`）。正式 `K/ui/integration/UiProjection.kt:33`、`:56` 和 `K/ui/phone/PhoneModel.kt:452` 只把绑定目标、时效和远控授权有效的候选用于选线，只直接比较同测量对象；`K/ui/phone/PhoneServersPage.kt:133` 按最近样本／待测速画卡。`M(landscape-Light-success-servers)-{reference,app}.aria.yml:3` 与 DTO 只证登录后未选目标时的两种引导。要对齐全局来源偏好，应与目标候选／授权分开，不能把服务器 HTTPS 当设备 RTT。非单改 UI。 |
| D2 · P3 服务器名单状态值 | `P/js/page-servers.js:69`、`:83` 有 Tailnet 名和「中继可用／仅打洞」；正式 `K/ui/phone/PhoneServersPage.kt:202`、`:237` 的 TS 已登录只用显示名，自建能力未给出时显示「已登录」、无新鲜样本则「待测速」。实拍自建副题及状态，树例 `M(phone-Light-success-servers)-{reference,app}.aria.yml:8`；TS 已登录为源码。`K/ui/integration/UiModelProjection.kt:9`、`K/domain/AccountControl.kt:23`、`K/domain/TailscaleState.kt:12` 表明目录 DTO 不填中继能力、TS 状态无网络名。需可靠能力／Tailnet 名投影，不能把未知显示成仅打洞。非单改 UI。 |
| D3 · P2 发起协助的寻址 | `P/js/assist.js:13`、`:30`、`:75`、`:193`、`P/注意事项.md:222` 采用原型短号、码和异服转交分支。`K/ui/phone/PhoneAssistPage.kt:45`、`K/ui/phone/business/PhoneAssistModals.kt:17`、`K/ui/phone/business/PhoneBusinessContract.kt:21` 先选有效非 TS 来源再查询；异服给添加入口并核对信任，后续需对方批准。`M(phone-Light-success-assist)-pair.png` 与双侧 ARIA 第 2 行起证主页文案，异服分支仅源码；短号、可信来源及双向转交需控制面／引擎，保留确认和证书校验。非单改 UI。 |
| D4 · P2 接收、审批与授权 | `P/js/assist.js:57`、`P/注意事项.md:95` 的总开关＋验证码对比正式 `K/ui/phone/PhoneAssistPage.kt:81`、`:129` 的某来源监听及独立 TS 监听，`K/domain/AccountStore.kt:501` 是 120 秒新请求窗口，`K/ui/phone/business/PhoneApprovalModal.kt:20` 明确批准，Android 另须系统共享授权（`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidCaptureControls.kt:35`）。同版 `M(phone-Light-success-assist)-pair.png`、`M(phone-Light-success-assist)-app.aria.yml:7` 仅证关闭态、复制及请求入口。非单改 UI。 |
| D5 · P2 历史归类及来源隔离（源码） | 原型用保存的 `r.device` 决定跳设备或回填，找不到自有设备时提示（`P/js/assist.js:219`）；正式 `K/domain/DeviceLibrary.kt:20`、`:52` 以来源＋ID 存储时间／路径，未存自有类型；`K/ui/integration/UiRuntime.kt:92`、`:109` 有写入；`K/ui/phone/business/PhoneAssistModals.kt:64`、`:81` 依赖当前目录判定。来源仍登录但历史自有设备在未载入的续页或已移除时，点击会按伙伴回填，而非导航／提示。需本地设备库保留归类并确认目录状态，来源隔离应保留。非单改 UI。 |
| D6 · P2 设备目录来源及刷新（源码） | `P/js/pages.js:20`、`:25`、`:37` 基于同设备的 `via` 渲染多个来源标记和被控／预览状态；正式 `K/ui/integration/UiProjection.kt:20`、`K/ui/integration/UiModelProjection.kt:25` 按可信来源分别投影，目录无相应他端会话／真实缩略图，TS 平台为 `unknown`。另 `K/ui/integration/UiRuntime.kt:122` 后台刷新经 `K/domain/AccountStore.kt:440`、`:461`，续页异常会用空 `ServerSnapshot` 替换该来源，已载设备可消失。主矩阵未给相同设备跨来源或该失败；`W` 仅证追加成功。跨来源及缩略图需可信身份与会话／授权；续页失败保留已读列表可单修 store，均非布局修复。 |
| D7 · P2 设置功能 | `P/js/modal-misc.js:109`、`:149` 有开机自启开关与「每 4 秒自动刷新」；`K/ui/phone/business/PhoneSettingsModals.kt:73`、`K/ui/phone/PhoneModel.kt:253`、`:473` 只读「当前不可用」及「按需测量，显示实际结果」。`O(settings)-pair.png` 和 `O(settings)-app.aria.yml:19` 可见。需平台自启／偏好和真实测量调度，非单改 UI。 |

## 缺证与补证

| 项目 | 本轮缺项与可验收的最小证据 |
| --- | --- |
| G1 · P1 最近／收藏列表和实际回填 | 手机／横屏包无对应列表取证组，日志无实际点「最近连接／收藏设备／取消收藏」，`M(phone-Light-success-assist)-{reference,app}.aria.yml` 只有入口（原型第 7 行、正式第 5 行）。补有记录的深浅成片、伙伴最近及收藏回填前后 ID／来源并证明未提前查询、自有最近导航、失效来源提示、空态和收藏增删。`P/js/assist.js:154`、`:218`、`:234` 对 `K/ui/phone/business/PhoneAssistModals.kt:57`、`:81`、`:94`。 |
| G2 · P1 其他服务器主页状态 | 八组均零线路（例 `M(landscape-Light-success-servers)-comparison.json:166`、`:391`），缺查询中、目标无候选与手选失效的主页结果、三来源有线彩卡／有效历史曲线，以及自建离线或有有效 HTTPS 样本、TS 已登录的行；横屏还要给滚到名单后的配对。`P/js/page-servers.js:31`、`:83`、`P/css/route.css:36` 对 `K/ui/phone/PhoneServersPage.kt:42`、`:113`、`:237`、`K/ui/phone/PhoneModel.kt:452`。补主页截图／ARIA 和对应的状态及测量 DTO；静帧不能证 24 秒平移、扫光等连续动效（`K/ui/theme/PrototypeRouteBackground.kt:92`、`K/ui/theme/PrototypeRouteGlass.kt:48`）。 |
| G3 · P2 设置／许可与我的操作链 | `R/.github/ui-parity/parity-overlays.spec.mjs:68` 两组只点开；缺在两窗各自点关闭／点遮罩或系统返回、浅色／横屏、切主题重入、从设置选自建或 TS 身份并回到「我的」、失效后回自动的可信动作＋状态。`P/js/app.js:319`、`P/js/modal-misc.js:97`、`P/js/core.js:108` 对 `K/ui/phone/business/PhoneSettingsModals.kt:42`、`:106`、`K/ui/phone/business/PhoneAccountModals.kt:105`、`K/ui/phone/PhoneShell.kt:135`。许可内容与具名打开已经证实，补证针对后续动作。 |
| G4 · P2 设备页的筛选与保留 | 主矩阵未切筛选／折叠，`W` 只滚一次并成功追加。缺登录后全空、筛空、折叠、离页再返回的滚动保存、续页后的视觉及失败重试。`P/js/app.js:69`、`P/js/pages.js:50`、`:75` 对 `K/ui/phone/PhoneShell.kt:174`、`K/ui/phone/PhoneDevicesPage.kt:52`、`K/ui/phone/business/PhoneAccountModals.kt:130`；补对应操作时的树及两 slot 快照。 |
| G5 · P2 监听、系统授权与原生容器 | 协助矩阵仅未登录或已登记但关闭；缺未登记／仅 TS／混登、监听启停与过期、批准／拒绝、实机屏幕共享授权。Android 安全区／IME、换主题后的系统栏、系统权限提示的触发／关闭／跳设置和 TalkBack 也没有实机证据。`P/注意事项.md:95`、`P/css/shell.css:205`、`P/css/components.css:396` 对 `K/ui/phone/PhoneAssistPage.kt:90`、`K/ui/phone/business/PhoneApprovalModal.kt:20`、`K/ui/phone/PhoneShell.kt:92`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:80`、`:115`、`:139`。主矩阵元数据 `M(phone-Light-success-assist)-app.metadata.json:22` 是 `prototype_demo`、`real_media_evidence: false`，只证 Web，未证真媒体、相机、原生授权或连续动效；扫一扫只验主页入口。 |

FAIL
