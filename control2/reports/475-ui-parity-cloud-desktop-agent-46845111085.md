# 475 · 桌面外壳与业务主页复验

固定 `6c9912820133ed1845367f5b26d6410deb61df15`，[Actions 46845111085 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46845111085/attempts/1)。范围为侧栏、标题栏、设备、协助、服务器和设置的桌面界面，不含认证、连接详情或远控窗口。

- 原型源 `P`：`C:/Users/HEI/Desktop/MoFo-Remote(3)`，含 `注意事项.md`。正式源 `K`：`C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，文中 `K/ui/` 指 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`，只取固定 SHA 的 `git show`。
- [BUILD-INFO](build/dist/wasmJs/productionExecutable/BUILD-INFO.json) 的 `oreach_commit`、gitlink、run 与 attempt 一致，核对了 9 个相关 Kotlin 文件的产物 SHA-256；32 组桌面矩阵的 `comparison.json` 中 36 个原型运行依赖的 SHA-256 与本地唯一原型一致，原型在左。`注意事项.md` 是规则源，不在运行依赖清单中。
- 矩阵为 1440×900（`desktop`）、960×640（`compact`）× 深／浅 × 未登录／演示登录 × 四个主页；32 组导航日志均有落在目标框内的 `trusted=true` 指针按下。逐像素使用原始 PNG，实看 8 组对图：4 组未登录服务器空卡、紧凑浅色的已登录协助、已登录默认工作站、浅色的未登录设置常规、已登录通知。图包是同版 `DesktopRoot` 的 Compose/Wasm 演示数据。

## 已确认的 UI 实差

### 1. 无线路玻璃左侧大片偏暗 · 视觉／中显著度／共享 UI 可改

原型 `P/js/page-servers.js:31–42`、`P/css/route.css:24–49,88–114`；正式 `K/ui/desktop/DesktopServersPage.kt:87–130`、`K/ui/theme/PrototypeRouteBackground.kt:49–59,97–118,124–148`、`K/ui/theme/PrototypeRouteGlass.kt:53–82`。本版 `empty` 已叠加 4.8% 白色透光；中部明度接近原型，原型左侧的浅灰散射却仍明显弱在正式版。两档宽度的左上、左下均低 **21.36–23.58** 个灰阶，中区差仅 **−0.11 至 +3.34**。单纯继续调高整层白色会抬高中区，下一步应对齐空态左侧的局部磨砂明度分布，保留圆角合成。

**复算口径：** `Y=(54R+183G+19B)/256`，0–255 灰阶，表中为区域均值。原型／正式玻璃内板分别从 `y=181/184` 起，高 158 px；各自按内板原点取上 `[8,24)`、下 `[100,126)`，避开文字及 CTA。宽版玻璃起点 `x=440`、宽 796，左／中采样列是 `[519,583)`／`[807,869)`；窄版起点 `x=292`、宽 612，列是 `[353,402)`／`[574,622)`。每行的登录前后复算到两位小数相同，双方均无可用线路。

| 视口／主题 | 原型：左上／左下／中上／中下 | 正式：左上／左下／中上／中下 | 正式减原型 |
| --- | --- | --- | --- |
| 1440×900 深 | 105.96 / 105.47 / 52.37 / 78.06 | 83.87 / 83.99 / 52.26 / 79.38 | −22.09 / −21.48 / −0.11 / +1.33 |
| 1440×900 浅 | 105.96 / 105.47 / 52.37 / 78.06 | 83.87 / 83.99 / 52.26 / 79.38 | −22.09 / −21.48 / −0.11 / +1.33 |
| 960×640 深 | 101.30 / 105.63 / 50.02 / 79.48 | 77.72 / 84.27 / 50.65 / 82.82 | −23.58 / −21.36 / +0.63 / +3.34 |
| 960×640 浅 | 101.30 / 105.63 / 50.02 / 79.48 | 77.72 / 84.27 / 50.65 / 82.82 | −23.58 / −21.36 / +0.63 / +3.34 |

证据：`qa/test-results/parity-matrix-{desktop,compact}-{Dark,Light}-{signed-out,success}-servers/` 的 `*-reference.png`、`*-app.png`、`*-comparison.json`；例如[宽深](qa/test-results/parity-matrix-desktop-Dark-signed-out-servers/desktop-Dark-signed-out-servers-pair.png)、[宽浅](qa/test-results/parity-matrix-desktop-Light-signed-out-servers/desktop-Light-signed-out-servers-pair.png)、[窄深](qa/test-results/parity-matrix-compact-Dark-signed-out-servers/compact-Dark-signed-out-servers-pair.png)、[窄浅](qa/test-results/parity-matrix-compact-Light-signed-out-servers/compact-Light-signed-out-servers-pair.png)。

**旧横向硬边未复发。** 旧紧凑坐标 `y=325→326`，在无文案的中右列 `[714,787)` 测相邻行均值，原型 −0.08、正式 −0.15；宽版 `[989,1084)` 同坐标 +0.16、+0.03。再逐行扫各自内板 `y+6…151`，正式相邻行均值最大变化窄版 1.34、宽版 1.19；左／中采样带在旧坐标的逐像素差中位数也不超过 1。深浅及登录前后结果一致，未见旧边平移到别处；剩余问题是区域亮度分布。

### 2. 收藏页的取消收藏图标无名称 · 无障碍／低显著度／桌面 UI 单改

原型 `P/js/desktop-pages.js:157–169` 给收藏列表垃圾桶 `aria-label="取消收藏"`。正式 `K/ui/desktop/DesktopDevicesPage.kt:273–295` 的同一动作调用 `DIconButton("trash", …)`，未传 `label`；`K/ui/desktop/DesktopComponents.kt:282–302` 仅在 `label` 非空时设置名称。键盘／读屏可遇到一个有按钮角色、却不说明会取消收藏的操作。这里是收藏**页**，不等同于协助页最近项的星标：后者已具名。此项由固定源码确认；本包没有非空收藏页 ARIA 可复测。

## 同版已验证

- **标题栏与侧栏。** `P/js/desktop-shell.js:38–51,57–91`、`P/css/desktop.css:20–60,90–169` 对 `K/ui/desktop/DesktopShell.kt:181–250,281–372`。32 组成对 PNG 的通知红点都存在：窄版阈值像素外接框 `x=693–699`、宽版 `x=1173–1179`，`y=14–20`，每侧 37 个红色像素。登录前后的账号图标／头像切换未盖住红点；导航组、底置设置、状态点、标题栏可操作入口保留。红点在两侧源码都固定绘制，此项只验外观，不代表未读状态。
- **设备与主动导航。** `P/js/desktop-shell.js:17–35`、`P/js/desktop-pages.js:24–63,86–109` 对 `K/ui/desktop/DesktopModel.kt:297–301,412–419`、`K/ui/desktop/DesktopDevicesPage.kt:52–80`、`K/ui/desktop/DesktopDevicePage.kt:81–108,117–133,265–295`。未登录矩阵为全部设备空态；[已登录首次落页](qa/test-results/parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation/desktop-initial-device-pair.png) 两侧是首台在线的「演示工作站」，正式 ARIA 第 23、26、31、33 行分别可定位工作站标题、「进入桌面」、「更多工具」及「添加应用」。同目录 `interactions.jsonl:2–8` 的真点击打开工具、关闭、点击「全部设备」；固定 `.github/ui-parity/parity-overlays.spec.mjs:28–49` 检查切走后不跳回。工具条右端分隔保留（原型 `P/css/desktop.css:360–400`／正式 `DesktopDevicePage.kt:94–103`），工具 ARIA 中「远程开机」有禁用态。`parity-scenes-desktop-device-official-phone/` 的日志命中手机行，ARIA 证实离线页；固定代码继续铺满 16:9 区，不另做小竖卡。
- **协助的两处子标题。** `P/js/desktop-pages.js:129–135`、`P/css/desktop.css:574–593` 对 `K/ui/desktop/DesktopAssistPage.kt:53–70,99–112`。「本设备」「远控伙伴设备」在 8 组桌面协助的双侧 ARIA 都是具名标题；[窄浅登录态对图](qa/test-results/parity-matrix-compact-Light-success-assist/compact-Light-success-assist-pair.png) 两标题完整可读，日志第 1–2 行的「开始协助」点按命中 `(118,368)`。已登录 ARIA 的总开关及官方／自建两个接收开关均具名（`DesktopAssistPage.kt:60–66`、`K/ui/desktop/business/DesktopApprovalDialogs.kt:75–92`）；未登录无接收开关。副文案与批准模式的区别另列。
- **服务器与设置入口。** `P/js/page-servers.js:59–111` 对 `K/ui/desktop/DesktopServersPage.kt:46–82,191–216,232–298`：登录行与「我的服务器」分组、两个添加入口保留；桌面添加不写「或扫码」符合 `P/注意事项.md:91`。`P/js/desktop-pages.js:173–211`、`P/css/motion.css:283` 对 `K/ui/desktop/DesktopSettingsPage.kt:42–99,159–187`、`K/ui/theme/PrototypeSegmentGlow.kt:11–26`：浅色常规对图中的蓝色选中外晕可见，`parity-overlays-desktop-settings-secondary-tabs/interactions.jsonl:1–11` 有常规页入口及「线路／安全／关于」可信点按，各有同版 ARIA 和对图。系统能力的不可用提示另列。
- **标题栏弹层。** `P/js/desktop-shell.js:104–129,153–166,178–190`、`P/css/desktop.css:807–831` 对 `K/ui/desktop/DesktopPopovers.kt:55–85,143–199,235–256`。`parity-scenes-desktop-notices-and-menu/interactions.jsonl:4–13` 记录三入口的命中及两次 `(720,868)` 外点；同目录三个 `comparison.json` 与双侧 ARIA 对应通知、菜单、副屏。副屏 ARIA 第 41–42 行有说明、离线手机和「布局方向」，离线项为文本而非可用按钮；只确认入口和受限状态。

## 需协同的差异

- **协助说明及可执行动作（业务、显著）。** 原型 `P/js/desktop-pages.js:119–140`／`P/注意事项.md:207–220` 写设备 ID、验证码及显示／刷新；正式 `K/ui/desktop/DesktopAssistPage.kt:72–95,107–131,161–170` 明示本机批准、按账号接收，展示可复制设备 ID 和接收设置，不展示假验证码。窄浅已登录对图和 ARIA 第 23–38 行可见两种布局。标题已对齐；两套交互不同，需要产品与接收能力共同决定文案和控件，不能单改 UI 恢复验证码入口。
- **通知内容结构（状态与展示、显著）。** `P/js/desktop-shell.js:118–129`、`P/css/desktop.css:902–915` 用三条固定示例展示图标、消息、时间；`K/ui/desktop/DesktopPopovers.kt:189–199` 用远程协助请求计数及快照消息列表，普通消息只以 `PopEmpty(it)` 显示，没有按消息配图标或时间的结构。[通知对图](qa/test-results/parity-scenes-desktop-notices-and-menu/desktop-notices-pair.png) 左三示例、右请求 `0` 和「暂无新通知」（正式 ARIA 第 41–43 行；两个槽的会话计数均为 0）。要验同状态的非空呈现，先补可信通知来源和取证；要还原图标／时间／未读行为还需明确字段与语义，不能靠硬编码示例。
- **功能门槛（平台／业务、可见）。** 原型 `P/js/desktop-shell.js:104–115,201` 的副屏为演示；正式 `K/ui/desktop/DesktopPopovers.kt:147–184` 明示尚未接入。原型设置的模拟开关 `P/js/desktop-pages.js:185–207,341–345` 与正式 `K/ui/desktop/DesktopSettingsPage.kt:54–97,106–125` 有能力差别：本包开机启动、防止休眠显示当前环境不支持（常规 ARIA 第 23–26 行），原生注入口在固定 `K/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:127`；自动更新、自动测速、安全数项显示不可用，证书提醒始终开启。保留真实状态，不能用原型开关外观证明已接通。类似地，登录后的服务器侧栏可显示「待选设备／暂无线路」（`DesktopShell.kt:308–315`），不应把原型无线路时的「未登录」（`desktop-shell.js:82–85`）照搬到该状态。

## 缺证

1. **非空最近／收藏（关键）。** 8 组协助双侧 ARIA 均为「还没有记录」，没有「清除记录」；本次图包也没有实际打开的收藏页。`P/js/desktop-pages.js:142–151,299–317` 对 `K/ui/desktop/DesktopAssistPage.kt:134–156,176–205`、`K/ui/desktop/DesktopModel.kt:339–342,578`：固定源码可确认非空最近项显示设备 ID、星标在「收藏／取消收藏」间切换、具名「删除」，并有清除入口；普通 ID 点按回填，Tailnet 项提示去全部设备。仍需同版双侧非空图与 ARIA、真点击及状态变化，覆盖回填、收藏／取消、单条删除和清除。
2. **正式通知非空（关键）。** 唯一已打开的通知对图中正式为空，标题栏常亮红点、原型示例、其他页出现的文案均不能代替。需要非零请求或真实快照消息进入通知弹层后的图、ARIA 和动作证据；普通消息的布局也须在它实际出现时核对。
3. **非空默认线路卡。** 八个服务器场景的 `comparison.json` 里原型和正式两个槽的 `available_route_count` 均为 0。`P/js/page-servers.js:44–55`／`K/ui/desktop/DesktopServersPage.kt:106–116,132–151` 只读可见有线路分支；本轮可确认 4.8% 只作用在空态，不能用空态或服务器探测窗口确认非空路线卡的磨砂和内容。

空线路卡左侧实差仍在，收藏页取消收藏名称有源码差异，非空最近和正式非空通知仍缺同版证据。

FAIL
