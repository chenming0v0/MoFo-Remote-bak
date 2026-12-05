# 467 · 手机四主页及设置／许可独立复验

**结论：FAIL。** 默认线路空卡的旧横灰带已消失，玻璃仍明显偏暗；浏览器读屏仍无法按导航地标跳到底栏。竖屏服务器两段名单有小幅行距残差，非空线路卡、非空最近／收藏及横屏滚动后的名单仍缺同版证据。设置与许可均已分别验证明确关闭；「我的」首屏及取证范围内的已登录详情不显示已存密码。

## 证据归属

- 正式提交 `3ec11ab5f4b1baa1cf15e7665ca8da2adfff1188`；[Actions 46840470007，attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46840470007/attempts/1)。证据根 `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46840470007`。下文图组与操作日志相对于该根的 `qa/test-results/`。
- `P/` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`，规则见 `P/注意事项.md`。`R/` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 的固定对象，`F/` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`；`R/`、`F/` 行号均取自 `git show 3ec11ab5f4b1baa1cf15e7665ca8da2adfff1188:<路径>`。
- `build/dist/wasmJs/productionExecutable/BUILD-INFO.json:4` 的正式 SHA、gitlink、run、attempt 和 `results.json:13` 的 CI 归属相符；64 份矩阵 `comparison.json`、`app.metadata.json` 均为同一 SHA／run／attempt 和预览根提交 `d6d8ecd96b1045d3d3dbcef00a86877731c4cdb3`。原型 manifest 的 36 个文件在唯一基准目录逐字节复算 SHA-256 全匹配；另核对 `注意事项.md`。所取 30 份相关 Kotlin blob 与构建来源散列一致。
- **64/64 主页组齐**：`phone` 390×844、`landscape` 844×390、`compact` 960×640、`desktop` 1440×900，各 16 组。逐组核对两幅原图、对图和差分 PNG 的解码与尺寸、双侧 ARIA；对图左右与各自原图像素一致。467 复核其中 32 组手机主页：各页 8 组，横竖、深浅、登录前后齐。两侧 `signed-out` 为 0 设备，`success` 为 4 设备、正式有 2 登录身份；本区主矩阵的两侧可用候选数均为 0。
- 实看八组对图，左原型右正式：`phone-Light-signed-out-servers`、`phone-Dark-success-servers`、`landscape-Dark-signed-out-servers`、`landscape-Light-success-servers`、`phone-Light-success-mine`、`landscape-Dark-signed-out-mine`、`phone-Dark-success-assist`、`landscape-Light-signed-out-assist`。其余组合以原 PNG 的定点读数、ARIA、状态及动作互验。32 份矩阵日志均可将有名底栏按钮的坐标匹配到 `trusted: true` 的 Canvas `pointerdown` 和对应页面快照。只解析已有截图及记录。

## 确认的界面残差

| 编号／位置 | 原型 | 正式及同版证据 | 类型／显著度／归属 |
| --- | --- | --- | --- |
| 467-U1 · 服务器，默认线路空卡 | 灰度图经 `.7` 亮度滤镜；图上叠 135° 白色渐变、背景模糊和边缘阴影。`P/js/page-servers.js:31`、`P/css/route.css:37`、`P/css/route.css:88` | `F/phone/PhoneServersPage.kt:75`、`F/theme/PrototypeRouteBackground.kt:100`、`F/theme/PrototypeRouteBackground.kt:146`、`F/theme/PrototypeRouteGlass.kt:46`。手机横竖、中部玻璃上区都偏暗约 10 个灰阶；下区偏暗约 3 至 6。四个实看服务器图及全部八组取样一致，见下表。 | 颜色／并排一眼可见／仅 UI；校准空卡合成，保留已消除的断边。 |
| 467-U2 · 服务器，竖屏两段名单 | 「登录」及「我的服务器」各自有段标题、独立圆角卡、两行及内缩分隔。`P/js/page-servers.js:94`、`P/css/components.css:35`、`P/css/components.css:62` | `F/phone/PhoneServersPage.kt:46`、`F/phone/PhoneServersPage.kt:199`、`F/phone/PhoneServersPage.kt:234`、`F/phone/PhoneComponents.kt:348`、`F/phone/PhoneComponents.kt:436`。分组、顺序、分隔保留；两段卡顶稳定下移 4 px，登录卡两行各少 1 px。自建／添加卡高也较短，读数按登录状态分列；同一「添加服务器」行只短 1 px。 | 布局／细看、低显著度／仅 UI；对齐标题后间距和同内容的行节奏。 |
| 467-U3 · 底栏，读屏导航 | `<nav>` 下四个有名按钮；32/32 原型快照出现 `navigation`。`P/js/app.js:10`、`P/js/app.js:26`、`P/js/app.js:39`、`P/css/shell.css:228` | `F/phone/PhoneShell.kt:226` 设 `isTraversalGroup` 及「底部导航」描述；32/32 动作的父容器有该标签而 `role` 为空，32/32 正式 ARIA 都只有四个按钮，无 `navigation`。四个入口真点命中，缺的是按地标跳转的能力。 | 无障碍／读屏用户可感知／UI 与 Web 语义映射，无业务依赖；不加空地标。 |

### 空线路卡：对应区域取样

以各自卡内玻璃左上为基准，不把整页的 2 px 垂直偏移当作亮度差异。两边外卡均高 204 px、玻璃均为上 50／左右与底 12 px；外卡左缘竖屏 16、横屏 42 px，玻璃顶原型／正式分别为 `121/123`。原 PNG 每侧坐标独立计数，上区相对玻璃顶 `+10..18`、下区 `+100..120`，横向避开文案及按钮，取灰度均值（8 位）。

| 视口（深浅、登录前后各取） | 取样 x（含端点） | 上区原型／正式（正式−原型） | 下区原型／正式（正式−原型） |
| --- | ---: | ---: | ---: |
| 390×844 竖屏 | 153–236 | 47.93／37.89（−10.04） | 86.29／83.31（−2.98） |
| 844×390 横屏 | 292–551 | 53.38／43.24（−10.14） | 82.91／77.35（−5.56） |

用历史记录的 `y=248→249` 只定位横屏旧断点，数值全部取本次图：中段横带原型 `88.22→88.40`（+0.18），正式 `83.83→84.23`（+0.40）。玻璃下区相对高度 `+100..135` 的相邻行均值最大步进分别为 `1.00/0.91`。实看两张横屏卡无横贯硬灰线；残差是连续亮度，不是断层移位。

### 名单：量卡顶、行分隔和卡底

下表为竖屏 CSS 对应区域的原图像素 y 坐标，`起点→分隔→底边（两行高度）`，深浅同值。用卡面和 1 px 内缩分隔定位，不用不同文本的字宽、高度或读数占位定位。

| 状态 | 「登录」原型 → 正式 | 「我的服务器」原型 → 正式 |
| --- | --- | --- |
| 未登录 | `322→392→460（70/68）` → `326→395→462（69/67）` | `507→577→647（70/70）` → `511→577→646（66/69）` |
| 已登录 | `322→392→460（70/68）` → `326→395→462（69/67）` | `507→577→647（70/70）` → `511→580→649（69/69）` |

服务器行保留真实状态：已登录例中原型为「仅打洞」且无路线数值，正式显示「已登录／待测速」；自建详情的同版 ARIA 进一步注明「中继能力未确认」。这是状态来源差异（`P/js/page-servers.js:83`、`F/phone/PhoneServersPage.kt:234`、`F/phone/business/PhoneServerModals.kt:123`），不把尾部字样、不同截断点当几何差。`parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device` 的「重新测速」有可信命中 `(112.5, 781)`、两个 `/v0/capabilities` GET、零 `connect`；截图是合成 HTTPS 耗时，与设备候选延迟不同，亦未激活非空默认线路卡。四张横屏服务器图均在 `y=310` 进入底栏，仅显示到「登录」段标题，不从竖屏外推横屏名单读数。

## 逐页及交互复验

| 位置 | 同版结果和证据 | 双侧实现位置 |
| --- | --- | --- |
| 外壳／四入口 | 横竖两侧底栏均占最下 80 px，入口顺序一致；`y=764`／`310` 为主页内容下边界。矩阵是去掉评审外框的浏览器演示；Android 源码另通过系统栏和 IME inset 加内边距。 | `P/js/app.js:20`、`P/css/shell.css:205`、`P/css/shell.css:228`；`F/phone/PhoneShell.kt:162`、`F/phone/PhoneShell.kt:226`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:139`。 |
| 我的设备 · 空态和两组设备 | 8 组的空态文案、去登录、全部设备及 `在线 2／离线 2`、卡片账号标签一致。竖屏空图为 470 px 高；设备卡高 96 px，同组间距 12 px。首张卡 `y=114/119`，竖屏离线首卡 `y=361/369`；是起点小偏移，不少卡。横屏都需滚动才能看完整名单。登录入口的真点见 `parity-overlays-phone-moda-43922--only-outside-taps-close-it`；筛选和折叠的分支已读码，默认全量图未覆盖切换。 | `P/js/pages.js:20`、`P/js/pages.js:37`、`P/js/pages.js:50`、`P/js/modal-route.js:103`、`P/css/pages.css:4`、`P/css/pages.css:203`；`F/phone/PhoneDevicesPage.kt:48`、`F/phone/PhoneDevicesPage.kt:85`、`F/phone/PhoneDevicesPage.kt:127`、`F/phone/business/PhoneAccountModals.kt:130`。 |
| 我的设备 · 刷新与分页 | 手机设备矩阵未出现「刷新设备／加载更多设备」额外按钮。`parity-pagination-landscap-0430f-page-at-the-scroll-boundary` 的 Canvas 滚轮 `(422,226)` 可信；滚到边界恰好一次 `list` cursor `demo page/2+`，状态槽 `[4,4]→[5,5]`，该案断言「演示平板」挂载且无加载按钮。已证夹具下端内分页可达。 | `P/js/pages.js:57`、`P/js/core.js:128`；`F/phone/PhoneDevicesPage.kt:48`、`F/integration/DeviceListLoading.kt:19`、`R/.github/ui-parity/parity-pagination.spec.mjs:6`。 |
| 服务器 · 空卡入口 | 未登录的「去登录」、已登录的「查看」均在对应图和 ARIA；已登录「查看」同版真点 `(195,175)` 打开「默认线路」，出现「自动选择」（`parity-scenes-phone-default-route-before-choosing-a-target`）。已登录提示改成「连接设备前，可在设备页查询并选择线路」，符合正式先按目标查询；未登录提示仍列三种登录途径，空卡到登录选择是静态路由核对。 | `P/js/page-servers.js:31`；`F/phone/PhoneServersPage.kt:75`、`F/integration/UiProjection.kt:87`。 |
| 我的 · 头部／密码 | 8 组中未登录是「未登录／点击登录」，已登录是名字及「官方服务器」标记；均有单独可定位的「扫一扫」，六个菜单入口和页脚齐。`parity-scenes-phone-accoun-a9f59-r-reveals-saved-credentials` 的 `password-visibility` 场景有两身份，真点 `(195,63)` 打开「我的账号」、再真点 `(195,677)` 打开显示身份选择。首屏和账号对话框的保存密码标签无命中、同版双侧 ARIA 无密码字段；官方及自建详情的同版 ARIA 也无密码，固定渲染仅取名字／来源及服务器字段。登录输入继续走遮蔽控件。 | `P/注意事项.md:13`、`P/js/pages.js:80`、`P/js/core.js:95`、`P/js/modal-auth.js:92`、`P/js/modal-auth.js:131`；`F/phone/PhoneMinePage.kt:23`、`F/phone/PhoneModel.kt:459`、`F/phone/business/PhoneAccountModals.kt:27`、`F/phone/business/PhoneAuthModals.kt:142`、`F/phone/business/PhoneServerModals.kt:115`、`F/phone/PhoneComponents.kt:487`。 |
| 远程协助 · 页内标题与入口 | 8 组正式 ARIA 均有「远控伙伴设备」「允许远控本机」两个 heading；原型已登录组合的后者会连读内部同名按钮，正式把标题和 `switch` 分开。两入口「最近连接」「收藏设备」保留；登录前显示可点登录按钮、登录后空输入禁用「开始远控」。横屏首帧下半内容需滚动，ARIA 标题挂载不等于两卡都在首屏。 | `P/js/assist.js:48`、`P/css/pages.css:266`；`F/phone/PhoneAssistPage.kt:32`、`F/phone/PhoneAssistPage.kt:68`、`F/phone/PhoneAssistPage.kt:83`。 |
| 设置 · 打开、外观和独立关闭 | `parity-overlays-phone-settings-dialogs/interactions.jsonl:4` 真点「设置」`(195,491)`；同文件第 7 行的「关闭」定位在名为「设置」的 dialog 内，`(195,781)` 与后续可信指针吻合。该案截图与 ARIA 在关闭前，云端对同一 dialog 执行关闭后归零断言。暗色竖屏的选中项蓝块两边均为 28 px 高且有外晕；相对蓝块底边下 7 px 的蓝通道原型 66、正式 71，确认正式保留外晕。 | `P/js/modal-misc.js:97`、`P/css/motion.css:278`、`P/js/core.js:132`；`F/phone/PhoneMinePage.kt:92`、`F/phone/business/PhoneSettingsModals.kt:39`、`F/theme/PrototypeSegmentGlow.kt:11`、`F/phone/PhoneModel.kt:385`、`R/.github/ui-parity/parity-overlays.spec.mjs:68`。 |
| 开源与许可 · 独立关闭 | `parity-overlays-phone-licenses-dialogs/interactions.jsonl:4` 真点「开源与许可」`(195,425)`；同文件第 7 行独立命中该 dialog 的「关闭」`(195,781)`，本案自身关闭后归零的断言成立。双侧 ARIA 的说明、五项许可和关闭按钮齐。两个用例的动作附件均与各自 `interactions.jsonl` 字节一致。 | `P/js/modal-misc.js:116`、`P/js/modal-misc.js:146`、`P/js/modal-route.js:133`；`F/phone/PhoneMinePage.kt:92`、`F/phone/PhoneModals.kt:49`、`F/phone/business/PhoneSettingsModals.kt:99`、`F/phone/business/PhoneBusinessDialog.kt:12`、`R/.github/ui-parity/parity-overlays.spec.mjs:68`。 |

## 用户可见、需协同的差异

| 位置 | 原型 → 正式及证据 | 类型／显著度／依赖 |
| --- | --- | --- |
| 远程协助 · 如何发起、接收 | 原型提示发设备 ID 和验证码，含显示／刷新验证码，示例短 ID，验证码校验为六位 `\w`、刷新由本地生成：`P/js/assist.js:13`、`P/js/assist.js:48`、`P/js/assist.js:193`、`P/js/assist.js:256`、`P/注意事项.md:207`。正式提示输入 ID、选来源、由本机批准，新增「查看协助请求」，提供完整 ID 的换行和复制；`F/phone/PhoneAssistPage.kt:45`、`F/phone/PhoneAssistPage.kt:83`、`F/phone/PhoneAssistPage.kt:138`、`F/phone/PhoneModel.kt:536`、`F/phone/business/PhoneApprovalModal.kt:19`。`phone-Dark-success-assist` 及 `landscape-Dark-success-assist` 两侧 ARIA 可核对；同一演示 ID 在竖屏原型长串溢出、正式换行保全，长度不当作几何偏差。 | 功能模型／一眼，改变用户步骤／产品与协议、审批链路协同；不拿假短 ID、验证码或模拟批准补界面。 |
| 设置 · 测速与开机自启 | 原型「每 4 秒自动刷新」及可切换自启，分别来自示例计时器和本地状态（`P/js/app.js:370`、`P/js/modal-misc.js:109`、`P/js/modal-misc.js:149`）。正式同版 ARIA 为「按需测量，显示实际结果」「当前不可用」，无自启开关（`F/phone/business/PhoneSettingsModals.kt:75`、`F/phone/PhoneModel.kt:473`、`F/integration/UiActions.kt:77`）。版本号取各自实际文本。 | 功能可用性／一眼／测速策略和平台自启需协同；不加定时假读数或空开关。 |

## 同版缺证

- **非空默认线路**：32 组手机主页中可用候选均为 0；已登录「查看」和合成 HTTPS 测速无替代效力。待取按目标找到有效候选后返回主页的非空卡、来源、质量／延迟及再切换。`P/js/page-servers.js:44`；`F/phone/PhoneServersPage.kt:113`、`F/phone/PhoneModel.kt:450`。
- **最近／收藏的非空动作**：本包手机／横屏 ARIA 与动作日志无这两个弹窗的开启证据，更无非空条目图与回填、删除、重进结果。源码可见最近自有设备进详情，外部伙伴依来源回填，收藏可增／删；正式还区分已退出来源和 Tailnet。`P/js/assist.js:153`、`P/js/assist.js:218`；`F/phone/business/PhoneAssistModals.kt:40`、`F/phone/business/PhoneAssistModals.kt:81`、`F/phone/business/PhoneAssistModals.kt:99`。
- **横屏下半页及账号分支**：四组横屏服务器首屏均未拍到名单；设备筛选／折叠、已登录无设备、未共享设备、仅 Tailscale 及协助接收开关打开后的主页状态无对应同版实拍／动作。`P/js/pages.js:57`、`P/js/assist.js:57`；`F/phone/PhoneDevicesPage.kt:56`、`F/phone/PhoneAssistPage.kt:92`、`F/phone/PhoneAssistPage.kt:131`。设置和许可的独立关闭证据为暗色竖屏；原生安全区及原生读屏仍需实机证据。

FAIL
