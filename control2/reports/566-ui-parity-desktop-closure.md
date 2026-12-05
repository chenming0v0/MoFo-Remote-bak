# 566 · 桌面窗口外壳、侧栏、业务主页、设置与收藏复核

24 项中，**12 项已对齐，5 项仍有实差，5 项待实证，2 项依赖平台或后端**。优先修服务器行把未测速显示成「超时」、窄窗口截断侧栏入口，以及首屏已落在「全部设备」后突然切到新出现的设备。

实现以 `git show` 读取提交 `43f934d993a0825e2827e6f5b668e91a64619af4`。云端第 1 次运行的 8 个分片均已取得。核验了 22 组 PNG、场景元信息、ARIA 和轨迹的对应关系，19 个实现文件的 Git 内容与构建摘要一致，36 个原型依赖与云端参考清单逐字节一致。云端配对图使用共享 `DesktopRoot` 的 Compose/Wasm 演示数据，桌面视口为 1440×900 和 960×640。Windows 原生窗口尺寸、系统设置和真实后端结果的证据边界见各项。 [固定提交](https://github.com/chenming0v0/Chenova-Oreach/commit/43f934d993a0825e2827e6f5b668e91a64619af4) · [云端运行 46921280343/1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46921280343/attempts/1)

表中的原型 `js/`、`css/` 和《注意事项》均相对于 `C:/Users/HEI/Desktop/MoFo-Remote(3)`。实现的 `ui/`、`domain/` 相对于指定提交中的 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/`。用例 `parity-*.spec.mjs` 位于指定提交的 `.github/ui-parity/`。场景名可在[产物目录](<C:/Users/HEI/.codex/visualizations/2026/12/02/01a2370d-d6b4-7852-aa58-ed1ad573a6d4/ui-parity-review-46921280343>)查找，同名 `-pair.png` 左为原型、右为实现，`-comparison.json` 记录构建、参考源和视口，轨迹在该用例的 `interactions.jsonl`。第 1 片的目录名为 `verified-shard-1`。

| 编号 | 状态 | 当前依据 | 最小修法或缺失证据 |
| --- | --- | --- | --- |
| D01 | 仍有实差 | 原型保留完整侧栏和工具栏，再缩放外框（`css/desktop.css:91`、`:360`、`js/app.js:350`）。实现已有侧栏、页边距和工具栏断点（`ui/desktop/DesktopShell.kt:114`、`ui/desktop/DesktopComponents.kt:554`、`ui/desktop/DesktopDevicePage.kt:83`、`:172`）。第 4 片 `compact-Dark-success-servers` 的点击轨迹与图中，「线路与登录」字形宽 72px、「待选设备」宽 48px。把这组字形代入 650dp 的布局，侧栏为 170dp，主标签最多分到 42dp，会被省略。此时工具栏内宽仍为 380dp，具体瓶颈在侧栏。原生 `desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:84`、`:111` 设的是初始尺寸。 | 在 `DesktopShell.kt:301`、`:455` 给有行尾状态的侧栏行增加窄宽排布，入口占第一行，状态放第二行。复用 `parity-matrix.spec.mjs:7` 的 `compact Dark success servers`，补 650dp 等效视口，断言两段文案都能读全。用 `parity-overlays.spec.mjs:28` 的设备首屏扫一遍工具标签；原生窗口缩放仍待同版 Windows 取证。 |
| D02 | 已对齐 | 原型铃铛常绘 7px 红点（`js/desktop-shell.js:42`、`css/desktop.css:52`），实现同样直接绘制 7dp 红点（`ui/desktop/DesktopShell.kt:214`）。第 3、4 片深浅色未登录两对图均测到红点。第 7 片 `desktop-notices` 有点击「通知」的轨迹，打开后显示「远程协助请求 0」，红点仍在。 | 保持标题栏红点与真实待审批计数各自显示。 |
| D04 | 仍有实差 | 已有设备时，在线优先、全离线回落到首台，以及显式导航锁定均已写入 `ui/desktop/DesktopModel.kt:297`、`:415`。第 5 片 `desktop-initial-device` 两图均进入演示工作站，随后有切「全部设备」的轨迹。剩余分支是首次稳定为空。原型把 `all` 写入 `S.dview`，后续数据更新沿用该页（`js/desktop-shell.js:18`、`js/modal-auth.js:162`）。实现仅在 `first != null` 时写 `view`，所以空页停留期间，第一次刷新或登录补进设备会自动跳页（`domain/AccountStore.kt:200`、`ui/desktop/DesktopModel.kt:556`）。该分支已静态复现。 | 在 `DesktopModel.kt:415` 明确处理首轮设备加载确认完成后的空列表，解析一次 `All` 并锁定。账号目录与 Tailnet 在启动时并行恢复（`ui/integration/UiRuntime.kt:60`、`:66`），要等适用来源的首轮结果。扩展 `parity-overlays.spec.mjs:28`，让首屏稳定为空、随后同页收到第一条设备，断言保留「全部设备」。 |
| D05 | 已对齐 | 原型以屏幕底部居中留 36px（`js/core.js:152`、`css/components.css:397`、`:416`）。实现根容器在 `BottomCenter` 放提示，提示本身距底 36dp（`ui/desktop/DesktopShell.kt:152`、`ui/desktop/DesktopComponents.kt:538`）。第 1 片 `compact-library-recent-empty` 的轨迹点了「清除记录」，同用例 ARIA 含「最近连接记录已清除」，实现图可见底部居中的提示。 | 可复用 `parity-library.spec.mjs:80` 的清除记录步骤校验。 |
| D06 | 待实证 | 原型先收弹层，再执行普通菜单项（`js/app.js:319`）。实现的主菜单统一在分发前清空弹层，设备「刷新」、账号菜单「退出全部登录」也显式收起（`ui/desktop/DesktopPopovers.kt:230`、`:246`、`:263`）。第 7 片 `desktop-menu` 只记录打开和点外部关闭。设备菜单有点击打开其他界面的轨迹，覆盖不了「只反馈或刷新」的分支。 | 复用 `parity-scenes.spec.mjs:230` 的菜单和 `:212` 的设备入口，分别点「帮助与反馈」和设备「刷新」，记录弹层消失与动作结果。退出全部登录沿用同一关闭断言。 |
| D07 | 待实证 | 原型四个标题栏按钮使用原生 `title`（`js/desktop-shell.js:38`）。实现 `TitleHint` 给四个按钮提供 360ms 悬停提示，已有弹层时隐藏提示（`ui/desktop/DesktopShell.kt:213`、`:243`、`:256`）。第 7 片通知、主菜单和副屏轨迹能证实按钮的语义入口，目前没有悬停 360ms 后的画面。 | 复用 `parity-scenes.spec.mjs:230`，在点击前加入四个入口的指针悬停与移出，核对「手机作副屏」「通知」「账号」「菜单」。 |
| D08 | 已对齐 | 原型使用 20px 无底人形和 24px 无来源外圈头像（`js/desktop-shell.js:39`、`css/desktop.css:62`）。实现标题栏分别调用 `DIcon("me", 20.dp, ...)` 和无 `ring` 的 `DCatAvatar(24.dp)`（`ui/desktop/DesktopShell.kt:218`、`ui/theme/PrototypeImages.kt:76`）。第 3 片 `desktop-Dark-signed-out-devices` 与第 4 片 `desktop-Light-success-devices` 分别可见这两种状态。 | 标题栏入口已覆盖。 |
| D09 | 已对齐 | 原型锚点菜单有圆角、描边和按主题区分的外投影（`css/desktop.css:813`、`:825`）。实现共用 `DesktopPopoverHost` 给标题栏和设备菜单加上 26dp 深色、16dp 浅色投影和 1dp 描边（`ui/desktop/DesktopPopovers.kt:67`）。第 7 片 `desktop-menu` 对照图及打开轨迹证实深色主菜单。 | 浅色和设备锚点使用已核对的共用样式。若补画面，可将 `parity-scenes.spec.mjs:230` 的菜单截图复用到浅色及 `:212` 的设备菜单。 |
| D10 | 待实证 | 原型按页键保存、恢复 `scrollTop`（`js/app.js:54`、`:69`）。实现以 `view.toString()` 挂 `SaveableStateProvider`，页滚动使用 Compose 可保存的 `rememberScrollState`（`ui/desktop/DesktopShell.kt:75`、`:125`、`ui/desktop/DesktopComponents.kt:554`、`ui/desktop/DesktopDevicesPage.kt:59`）。第 1 片 `compact-library` 的轨迹有真实滚轮和切页，缺切回后的首个可见条目或坐标。 | 扩展 `parity-library.spec.mjs:66` 的滚轮操作，切设置后返回已滚动页，比较同一条目的位置。首页设备长列表也可用同一断言。 |
| D41 | 已对齐 | 原型分组图标和设备名称继承正文色，离线圆点没有填色（`js/desktop-shell.js:60`、`:78`、`css/desktop.css:106`、`:171`）。实现分组图标和离线名称都用 `onSurface`，状态仍由圆点和方形图标区分（`ui/desktop/DesktopShell.kt:357`、`:391`、`:405`）。第 3 片深色、第 4 片浅色 `success-devices` 对照图均能核对分组标题和离线手机、租约过期设备。 | 两个主题的现有设备列表场景可回归。 |
| D13 | 待实证 | 原型空分支只看可见设备数，直接给「去登录」（`js/desktop-pages.js:86`、《注意事项》:185）。实现 `EmptyHero` 也直接显示同段文案和按钮，登录状态只决定是否挂首引导标记（`ui/desktop/DesktopDevicesPage.kt:62`、`:214`、`:240`）。第 3、4 片的空图均为未登录。扫描本次桌面配对元信息，没有已登录且桌面设备数为零的场景。 | 给 `parity-matrix.spec.mjs:7` 的 `devices` 用例增加「有效身份、空设备列表」，核对「去登录」可见并能触发入口。 |
| D15 | 已对齐 | 原型本机行显示「本机」和绿色「在线」（`js/desktop-pages.js:101`）。实现 `LocalRow` 也显示「本机 在线」，没有引擎就绪字样（`ui/desktop/DesktopDevicesPage.kt:136`、`:151`）。第 3、4 片深浅 `success-devices` 图和 ARIA 对应同一行。实现仍按 `snapshot.connection.info` 判断本机可用，无信息显示「离线」（`ui/desktop/DesktopModel.kt:376`）。 | 云端场景验证引擎信息存在时的行样式与文案。 |
| D16 | 待实证 | 原型一次渲染列表，没有「加载更多设备」（`js/desktop-pages.js:101`）。实现也移除了按钮，桌面页将自己的 `ScrollState` 交给 `LoadDevicePages`，完成排版且到达底部时用当前游标合并真实下一页，首屏未铺满也算到达底部（`ui/desktop/DesktopDevicesPage.kt:59`、`ui/integration/DeviceListLoading.kt:19`、`:29`、`domain/AccountStore.kt:289`）。第 6 片现有分页轨迹是手机横屏，实际只发了一次 `demo page/2+` 游标请求。 | 把 `parity-pagination.spec.mjs:6` 的现有游标夹具接到桌面「全部设备」，使首批设备超过视口。滚动前零续页请求，滚到底发一次，确认新增设备可见且没有按钮。 |
| D22 | 仍有实差 | 原型「更多」紧跟设备名，账户数量与标签可换行（`js/desktop-pages.js:52`、`css/desktop.css:296`）。实现已把「更多」拉回标题旁，第 5 片 `desktop-initial-device` 两边都是「绑定了 1 个账号 官方」。账户行仍是嵌套 `Row`（`ui/desktop/DesktopDevicePage.kt:71`、`:77`、`ui/desktop/DesktopDevicesPage.kt:40`）。当前真实投影每个条目只有一个来源（`ui/integration/UiModelProjection.kt:39`），单个合法长服务器名也可触发问题。650dp 时，按现有字号估算 30 个汉字的标签连数量需约 443dp，内容只有 392dp，标签单独一行可容纳。 | 只给 `DeviceTags(showCount = true)` 使用 `FlowRow`，让数量和来源作为可独立换行的内容。保留设备列表行的排布。复用 `parity-overlays.spec.mjs:28`，用自建服务器长名称和窄宽度补图，核对完整标签以及「更多」贴标题。 |
| D23 | 依赖平台或后端 | 原型菜单里的重命名、删除只弹提示（`js/desktop-shell.js:169`）。实现保留刷新、设备详情、重命名、删除四个入口。重命名需要有可用来源账号，删除需要从该账号的真实设备注册解析可撤销目标，Tailnet 两项保持禁用（`ui/desktop/DesktopPopovers.kt:261`、`ui/integration/UiDeviceRevocation.kt:24`、`domain/AccountStore.kt:299`）。第 7 片 `desktop-device-official-workstation` 记录点开设备菜单，未提交重命名或撤销。 | 保留真实权限判断和确认。菜单显示可复用 `parity-scenes.spec.mjs:212` 补注册设备与 Tailnet 的启用状态。撤销权限及真实列表结果已有 `DeviceRevocationTest.kt:15`、`:34`、`:51` 可复用。 |
| D25 | 已对齐 | 原型是七行、最小行高 66px、相邻行有分隔（`js/desktop-pages.js:215`、`css/components.css:62`、`:78`）。实现为七行、每行 66dp，从第二行加左侧缩进分隔（`ui/desktop/business/DesktopDeviceDialogs.kt:106`、`:111`）。第 5 片 `desktop-device-more-tools` 有点击、对照图和关闭轨迹，两图的七项与分隔均可辨认。 | 用 `parity-overlays.spec.mjs:41` 回归列表密度。 |
| D27 | 仍有实差 | 原型将 ID、验证码、分享直接排在接收卡正文内（`js/desktop-pages.js:119`、`css/desktop.css:606`）。实现已将复制按钮移到 ID 同行，但 ID 仍在一块有底色、16dp 圆角和内边距的子卡内，下面另有独立「接收设置」（`ui/desktop/DesktopAssistPage.kt:81`、`:94`、`:161`）。第 3 片 `desktop-Dark-success-assist` 对照图能直接看到嵌套卡和正文排版。实现可换行展示真实 64 位 ID。 | 在 `DesktopAssistPage.kt:83`、`:210` 去掉 ID 的二次底色和多余内边距，保留长 ID 折行、复制原 ID 和下方审批与每来源监听。复用 `parity-matrix.spec.mjs:7` 的 `desktop/compact Dark success assist` 对照状态。 |
| D28 | 已对齐 | 原型胶囊用 `flex-wrap`（`js/desktop-pages.js:143`、`css/desktop.css:675`），实现改为 `FlowRow`，每个胶囊内仍有收藏、ID 和删除（`ui/desktop/DesktopAssistPage.kt:150`、`:181`）。第 1 片 `compact-library-recent` 的实现图在 960×640 下直接显示两个 64 位 ID 各占一行。原型夹具用较短的 9 位 ID，参考图的两枚可以同排。 | 复用 `parity-library.spec.mjs:66` 的双条目夹具，按各自 ID 长度校验换行能力。 |
| D29 | 已对齐 | 原型点击最近 ID 只写伙伴输入（`js/desktop-pages.js:303`）。实现官方和自建来源只写 `partnerId` 与来源账号，发送动作仍在「连接」。Tailnet 条目提示去「全部设备」（`ui/desktop/DesktopAssistPage.kt:124`、`:190`）。第 1 片 `compact-library` 轨迹第 7 行点 ID，第 10 行控件树已含完整回填值，清空记录后输入框截图仍有内容，该用例 `connect` DTO 为 0。 | 现有 `parity-library.spec.mjs:72` 同时断言两边回填，保留 Tailnet 的真实入口。 |
| D30 | 已对齐 | 原型「添加收藏设备」前有加号（`js/desktop-pages.js:168`），实现页头现在也有 16dp 加号（`ui/desktop/DesktopDevicesPage.kt:264`、`:281`）。第 1 片 `compact-library-favorites` 和 `compact-library-favorites-empty` 图可核对有收藏与空态，移除的点击轨迹也在。 | 用 `parity-library.spec.mjs:85` 的前后截图校验。 |
| D34 | 已对齐 | 原型共用模板有「TUI 输出」和「或扫码」，桌面规则只要求 TUI 来源（`js/page-servers.js:106`、《注意事项》:91）。实现行副标题为「粘贴 TUI 输出的地址和证书指纹」（`ui/desktop/DesktopServersPage.kt:292`）。第 3、4 片 `success-servers` 图和 ARIA 均可核对。 | 云端服务器页矩阵可直接复用。 |
| D42 | 仍有实差 | 原型有线路样本时绘信号格和数值，对演示离线线路绘灰色「超时」（`js/page-servers.js:83`、`js/core.js:85`）。实现已经绘制新鲜 HTTPS 样本的信号格，第 3、4 片 `success-servers` 的自建行无样本，显示「待测速」。剩余实差在 `ui/desktop/DesktopServersPage.kt:234`、`:259`，`!s.online` 会直接显示「超时」，即使样本为 null。`s.online` 来自本机注册有效且无服务提示（`ui/integration/UiModelProjection.kt:9`），静态代入「账号有效、本机注册不可用、未探测」得到「离线 / 超时」。 | 把 `ServerRow` 行尾判定改用 `LatencySample`。无样本显示「待测速」，新鲜值画信号格和 `HTTPS`，失败或过期按真实样本文案。复用 `parity-server-actions.spec.mjs:31` 已有的「测量到服务器」入口，返回首页拍行尾，补「仍登录但注册失效且无样本」和「新鲜 HTTPS 样本」两种。 |
| D37 | 依赖平台或后端 | 原型开关是示例偏好（`js/desktop-pages.js:176`、`:185`）。实现正常状态显示「开／关」和开关，异步读写或异常时显示处理中、未确认或不可用及刷新（`ui/desktop/DesktopSettingsPage.kt:55`、`:106`、`ui/desktop/DesktopSystemSettings.kt:66`）。第 4 片 `desktop-Dark-success-mine` 的两项不可用来自 Wasm 默认端口。正常 Windows 启动才注入自启动注册表和防空闲休眠请求（`DesktopWindow.kt:123`、`desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/settings/WindowsSystemSettings.kt:39`、`:106`）。手动休眠和电池策略仍由 Windows 决定。 | 用同版正常 Windows 启动验证真实状态。可复用 `.github/workflows/windows-control2.yml:181` 启用的 `WindowsSystemSettingsNativeCloudTest.kt:59` 注册表读写、`:106` 电源请求获取与释放，以及 `DesktopSystemSettingsTest.kt:27` 的默认端口断言。 |
| D38 | 已对齐 | 原型关于页显示产品版本和许可证（`js/desktop-pages.js:204`）。实现用 `APP_VERSION` 渲染产品版本及 AGPL-3.0（`ui/desktop/DesktopSettingsPage.kt:90`、`domain/Preferences.kt:7`）。第 5 片 `desktop-settings-about` 有点「关于」的轨迹，图与 ARIA 显示「辰夕易达 0.1.0-control2.1 · AGPL-3.0」。 | 复用 `parity-overlays.spec.mjs:52` 验证字段语义，可与构建版本比对。 |

## 外部依赖的当前表现

以下是原清单第二部分中与本区有关的条目，统计仍以上表 24 项为准。

| 条目 | 当前表现与所需能力 |
| --- | --- |
| D03 · 通知 | 第 7 片 `desktop-notices` 可见独立的真实协助请求计数 `0` 与「暂无新通知」。已有运行提示只去重并显示消息文本（`ui/desktop/DesktopPopovers.kt:190`）。原型的类别、时间和历史通知列表需要通用通知事件源，示例的三条消息是固定模板（`js/desktop-shell.js:118`）。 |
| D19 · 快速启动 | `desktop-initial-device` 画面可见「添加应用」。真实入口打开说明弹层，文案为「远程应用列表与启动接口当前尚未接入」，因此没有可选目录和动作接线（`ui/desktop/DesktopDevicePage.kt:268`、`ui/desktop/business/DesktopDeviceDialogs.kt:144`）。原型参数能本地入列（`js/desktop-pages.js:237`、`:287`），正式功能需要远端应用目录和启动接口。 |
| D33 · 自建服务器在线状态 | `success-servers` 的实现行显示「已登录 · 待测速」分布在副标题和行尾。行副标题可为「未登录／离线／中继可用／已登录」，取自身份、注册和服务提示（`ui/desktop/DesktopServersPage.kt:234`、`ui/integration/UiModelProjection.kt:9`）。独立的服务健康判断需要独立探测结果。D42 的行尾显示可以先直接用已有 HTTPS 样本。 |
| D35 · 自动更新、自动测速、失败自动中继 | `desktop-Dark-success-mine` 和 `desktop-settings-route` 显示三项「当前不可用」，测速明确写可手动测速（`ui/desktop/DesktopSettingsPage.kt:59`、`:75`）。分别需要更新器、调度测速和基于用户偏好的引擎线路策略。 |
| D36 · 被控端策略 | `desktop-settings-safe` 显示锁屏、静音、防窥三项当前不可用，证书指纹变化提醒为「始终开启」（`ui/desktop/DesktopSettingsPage.kt:82`）。前三项的开关取决于被控端平台策略。 |
| D39 · 手机作副屏 | 第 7 片 `desktop-secondary-screen` 显示尚未接入，轨迹打开了菜单，夹具中的 Android 手机离线。源码的在线设备和「布局方向」点击也都给尚未接入反馈（`ui/desktop/DesktopPopovers.kt:144`、`:167`、`:171`）。正式能力需要 Windows 扩展显示、终端连接和触控回传。 |

## 静态复核与修复顺序

临时脚本扫描任务、报告、固定 Git 内容、PNG、ARIA、场景 JSON 和交互轨迹。最关键的结果是 D01 侧栏在 650dp 只有 42dp 可供 72px 的入口文案，D04 的空列表后到设备触发跳页，D42 的空探测样本触发「超时」。该脚本还核对了 D05 的底部提示与 D29 的真实点击回填，以及 D16 现有横屏用例的一次游标请求。 [静态脚本](<C:/Users/HEI/.fastctx/world/conversations/codex-7fe5a326/scratch/566-desktop-static.py>) · [校验输出与 22 组截图 SHA-256](<C:/Users/HEI/.fastctx/world/conversations/codex-7fe5a326/scratch/566-desktop-static.log>)

| 关键场景 | 分片 | 配对图 `-pair.png` 的 SHA-256 |
| --- | --- | --- |
| `compact-Dark-success-servers` | 4 | `e0bd2436dcfb0cfdc6f3677761d6ee9876714308827035c7ae661a490e8e9df3` |
| `desktop-initial-device` | 5 | `7fff095d3129bfcd0246a5e5ed5284c3950afce37b2660427bb83624563d948b` |
| `compact-library-recent-empty` | 1 | `3928226129f9765f2fdf11929995eabbf9a5e2e9896298049e518a7f0397ec10` |
| `desktop-Dark-success-assist` | 3 | `ef5131292a866875b400e4fb9c996febc746a26e7cd3d556f75a8dd668418a6c` |
| `desktop-Dark-success-servers` | 3 | `7ed2da4a0e0eb9187f68e36e471018454ddf1d73613b0e34ee1ead8729137dd9` |

1. 先修 D42 行尾状态。误报「超时」会把注册或状态读取问题误导成网络测量失败，修复点限于服务器首页的显示判断。
2. 接着修 D01 和 D22。给窄窗的侧栏入口留出文字空间，设备页的长来源标签换行，分别复用服务器矩阵和首屏设备对照。
3. 修 D04 时保留已有设备优先和手动导航，补上稳定空列表后的场景。D27 可独立收紧 ID 卡布局，维持长 ID 可读及真实审批机制。
