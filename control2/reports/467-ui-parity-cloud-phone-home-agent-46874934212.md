# 467 · 手机四主页独立复验

手机最近连接的真点回填、取消收藏及空态均已复现。近期条目的线路来源在画面中被截去，取消收藏后的面板构图和底栏读屏地标仍与原型有差异。默认线路空卡的静态左亮带与中央上部已接近原型，同版证据缺少服务器主页有可用线路时的卡片及选择动作。

## 版本和证据

- 固定正式提交 `e5f490122b56011a79d12943fbe6a6659926ddca`、[Actions 46874934212 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46874934212/attempts/1)。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:3` 至第 10 行与 QA 构建标识一致。核对了原型 31 个渲染 JS/CSS 的 SHA-256，以及报告所用主要 Kotlin 的固定 Git blob 与构建清单。44 组对照的 `comparison`、`metadata`、参考清单与单侧 PNG 一致，拼图左原型、右正式。其中 32 组主页图覆盖四页、390×844 与 844×390、深浅色及登录前后。
- 原型路径相对于 `C:/Users/HEI/Desktop/MoFo-Remote(3)`。正式 Kotlin 路径相对于 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 下固定提交的 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/`。证据文件相对于本报告所在图包根。右图及状态为 Android 布局的 `PhoneApp` Compose/Wasm 演示取证。

## 非空近期、回填与取消收藏

三组同一链路的对照图为 `phone-library-recent-pair.png`、`phone-library-favorites-pair.png`、`phone-library-favorites-empty-pair.png`，位于 `qa/test-results/parity-library-phone-fills-5539b-cent-and-removes-a-favorite/`。同目录保存 ARIA、`interactions.jsonl` 和 `demo-dto.json`。

| 步骤 | 同版动作与结果 | 源码 |
| --- | --- | --- |
| 打开非空最近 | 正式先真点底栏「远程协助」`(147.5,797.5)`，再点「最近连接」`(147.5,348)`。日志第 1、2、4、5 行确认命中 Canvas 与可信 `pointerdown`。双方显示演示伙伴设备和演示备用伙伴，分别是 1、2 分钟前。此时输入为空，「开始远控」禁用。 | 原型 `js/assist.js:75`、`js/assist.js:154`；正式 `ui/phone/PhoneAssistPage.kt:49`、`ui/phone/business/PhoneAssistModals.kt:57`。 |
| 最近条目回填 | 正式真点第一行 `演示伙伴设备` 的 `(195,636.5)`，日志第 7、8 行，目标名称含完整 `6a` 重复 32 次的 64 位 ID 和「官方服务器」。最近窗关闭，输入由空变为该 ID，「开始远控」可用。随后收藏图的底层输入保留该值，空态的 `待收藏的设备 ID` ARIA 给出全值，来源为已选中的官方演示服务。原型回填 `246 813 579`。 | 原型 `js/assist.js:13`、`js/assist.js:219`；正式 `ui/phone/business/PhoneAssistModals.kt:81`、`ui/phone/PhoneModel.kt:536`。 |
| 真点取消收藏 | 正式先点「收藏设备」`(243.5,348)`，再点同一演示伙伴行的具名垃圾桶 `取消收藏`，命中框为 `34×34`、中心 `(345,582)`。日志第 10、11、13、14 行有对应可信 `pointerdown`。双方原收藏行和垃圾桶消失，弹窗继续显示「还没有收藏」，保留已回填 ID 与重新收藏入口。 | 原型 `js/assist.js:168`、`js/assist.js:247`；正式 `ui/phone/business/PhoneAssistModals.kt:94`、`domain/DeviceLibrary.kt:45`。 |

`qa/playwright-report/index.html` 的手机记录用例为 `passed`。内嵌步骤记录原型实际点击 `recent-open` 首行和 `取消收藏`，并断言原型输入值、正式 `contenteditable` 文本、近期窗关闭及两侧空态，位置为 `parity-library.spec.mjs:34`、`:35`、`:48`、`:49`、`:59` 至 `:63`。回填后的 PNG 在打开收藏时拍摄，完整文本与关闭近期窗由步骤断言补足。静态检查该链路 54 个演示 DTO 请求，无 `connect` 或 `routes` 操作。正式回填写入设备 ID 和所属 `profileId`，正式收藏按二者构成的 `trustKey` 保存，九位与 64 位样本按各自协议核对。源码见 `ui/phone/business/PhoneAssistModals.kt:89`、`ui/phone/business/PhoneBusinessContract.kt:21`、`domain/DeviceLibrary.kt:20`。

- **最近条目的来源不可见，中等，UI。** 原型两行均能读到分组 ID 后的「· 官方服务器」，而正式两行只露出长 ID 前缀和省略号，时间仍在右端。正式 ARIA 第 20、21 行保留来源，画面使用者却无法从列表确认走过哪个来源。正式把整段 ID 与来源拼进同一个单行省略副标题，根因位于 `js/assist.js:157`、`css/components.css:139` 对照 `ui/phone/business/PhoneAssistModals.kt:65`、`ui/phone/PhoneComponents.kt:381`。
- **收藏移除后的提示位置，中等，UI。** 原型「还没有收藏」居中。正式在弹窗左缘排出短提示，`center = true` 只居中窄文本节点，调用处没有给它全宽。证据为 `phone-library-favorites-empty-pair.png`，源码为 `js/assist.js:179` 对照 `ui/phone/business/PhoneAssistModals.kt:60`、`ui/phone/PhoneComponents.kt:449`。
- **收藏页在双账号场景明显增高，中等，涉及来源选择。** 原型收藏前后面板上缘为 `y=577→608`，重新收藏的九位 ID 在按钮中。正式为 `y=445→395`，移除前已占两行账号选择，移除后再增加独立的长 ID 信息行，按键仅称「收藏」。实际多遮住约 213 px 的协助主页，也让用户能明确选择该收藏所属账号。原型 `js/assist.js:168`、`js/assist.js:241` 按 ID 记账，正式 `ui/phone/business/PhoneAssistModals.kt:51`、`ui/phone/business/PhoneAssistModals.kt:99` 按账号生成候选。视觉密度可在 UI 调整，来源选择的显示条件要与按账号区分同 ID 的业务规则一并核定。

## 服务器主页

**静态默认线路玻璃。** 实看竖屏深色登录、浅色未登录及横屏浅色登录、深色未登录。复核 `qa/test-results/parity-matrix-{phone,landscape}-{Dark,Light}-{signed-out,success}-servers/` 的八组单侧 PNG。原型 `css/route.css:88` 为斜向白渐变、26 px 背景模糊、细边和纹理，`css/motion.css:397`、`css/motion.css:557` 在停动画时仍保留左侧 34% 的静态亮带。正式 `ui/theme/PrototypeRouteGlass.kt:58`、`ui/theme/PrototypeRouteGlass.kt:75` 同样绘制，`ui/theme/PrototypeRouteBackground.kt:101`、`ui/theme/PrototypeRouteBackground.kt:127` 做玻璃范围的模糊合成。主页空卡入口在 `js/page-servers.js:31`、`ui/phone/PhoneServersPage.kt:75`。

以 PNG 的 8 位灰度均值取样，玻璃内左缘竖屏 `x=28`、横屏 `x=54`，宽分别 `334`、`736`，玻璃顶原型 `y=121`、正式 `y=123`。左带采宽的 15%–20%，中部采 48%–54%。上方采相对顶缘 `[12,22)`，下方采 `[97,106)`，近底采 `[121,131)`。深、浅及登录前后在这些区间的结果一致。

| 视口 | 上方左带／中央，原型→正式 | 下方左带／中央，原型→正式 | 近底左带／中央，原型→正式 |
| --- | --- | --- | --- |
| 390×844 | 94.1→93.9 ／ 47.5→47.6 | 111.8→111.8 ／ 81.2→86.8 | 119.5→126.9 ／ 91.1→95.5 |
| 844×390 | 104.5→104.6 ／ 52.7→53.0 | 107.5→108.2 ／ 78.1→80.0 | 109.1→111.9 ／ 88.6→93.7 |

左亮带可见，上部亮度相差小于 1。正式下半部略亮，近底差约 3–7 灰阶，属低显著度的合成差。在中央相对顶缘 `y=83` 到 `129` 逐行检查，两视口正式最大相邻行变化分别约 1.70、1.36 灰阶，原型为 2.15、1.64。实图和采样均未见旧的横向硬断层。

**两段名单。** 竖屏实图中「登录」依次为官方、Tailscale，「我的服务器 1」依次为演示家庭服务器、添加服务器。两段的分隔线、行序、入口都在。深色登录 PNG 用 `x=253…281` 的行灰度中位数读卡边界，「登录」段原型／正式分别约 138／136 px，「我的服务器」段约 140／138 px。正式首段下移约 4 px，四行仍完整可见。登录后的家庭服务器副标题从原型「仅打洞」变成正式「已登录」，正式右端「待测速」占位使竖屏副标题更早出现省略号。状态用语和有无真实延迟由业务数据决定，列宽和文字截断是 UI 表现。原型 `js/page-servers.js:59`、`js/page-servers.js:83`、`js/page-servers.js:94`、`css/components.css:62`，正式 `ui/phone/PhoneServersPage.kt:46`、`ui/phone/PhoneServersPage.kt:200`、`ui/phone/PhoneServersPage.kt:235`、`ui/phone/PhoneComponents.kt:366`。

**默认线路入口与测速。** 未登录图两侧都显示「去登录」，已登录无候选时都显示「查看」。原型继续提示三种登录，正式提示「连接设备前，可在设备页查询并选择线路」。正式真点 `默认线路 (195,175)` 打开弹窗，真点「重新测速」`(112.5,781)` 后出现「演示家庭服务器 352.3 ms」「官方服务器 352.4 ms」，为演示的 HTTPS 服务器读数。原型弹窗的灰色自建行、按延迟自动选择示例，与正式的实际候选及单列 HTTPS 测速在用途上有差异。证据 `qa/test-results/parity-scenes-phone-default-route-before-choosing-a-target/phone-default-route-pair.png`、`qa/test-results/parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device/phone-default-route-measured-pair.png` 和后者同目录 `interactions.jsonl:12`、`:13`、`:15`、`:16`。原型 `js/page-servers.js:35`、`js/modal-route.js:34`，正式 `ui/phone/PhoneModel.kt:450`、`ui/integration/UiProjection.kt:90`、`ui/phone/business/PhoneRouteModals.kt:18`、`ui/phone/business/PhoneRouteModals.kt:56`。

## 四页规则回归

- **我的设备。** 登录前有「可控设备」、插画玻璃、「还没有可控设备」及竖屏「去登录」。登录后两侧都显示「全部设备」筛选、在线 2／离线 2、平台及账号标记。横屏首帧两侧都需要滚动到内容下部，底栏保持可见。依据 `parity-matrix-phone-{Dark-signed-out,Light-success}-devices` 及 `parity-matrix-landscape-{Light-signed-out,Dark-success}-devices` 的 PNG/ARIA，原型 `注意事项.md:185`、`js/pages.js:37`、`js/pages.js:50`、`js/pages.js:57`、`css/pages.css:204`，正式 `ui/phone/PhoneDevicesPage.kt:48`、`ui/phone/PhoneDevicesPage.kt:86`、`ui/phone/PhoneDevicesPage.kt:128`。
- **远程协助。** 两段标题「远控伙伴设备」「允许远控本机」和两处记录入口均可见，正式两标题也为 heading。登录前按钮为「登录后开始远控」，登录后空 ID 时为禁用的「开始远控」。原型写设备 ID 加验证码，正式写选择来源、请求对方批准，登录成功图的本机卡以「由本机批准」与「查看协助请求」代替验证码显示、刷新及关闭说明。正式把本机长 ID 分组换行，复制入口可见。协议和权限流程差异需业务协同，验收仅有演示页状态。证据 `parity-matrix-phone-{Dark-signed-out,Light-success}-assist` PNG/ARIA，原型 `注意事项.md:95`、`注意事项.md:205`、`js/assist.js:48`，正式 `ui/phone/PhoneAssistPage.kt:34`、`ui/phone/PhoneAssistPage.kt:83`、`ui/phone/PhoneAssistPage.kt:138`。
- **我的与密码。** 登录后头部为名称和当前服务器类别标记，未登录为「未登录／点击登录」，两种状态均有具名「扫一扫」。`parity-scenes-phone-accoun-a9f59-r-reveals-saved-credentials/` 的日志第 10、11 行真点自有身份，第 13、14 行真点「确定」；`phone-display-identity-selected-pair.png` 两侧都把「显示中」和头部切到演示家庭服务器，正式两个观测槽的 `display_identity_id` 均为 `1`。「我的」、我的账号、官方详情及自有详情 PNG 与 ARIA 均未展示已保存密码。原型 `注意事项.md:11`、`注意事项.md:22`、`js/pages.js:80`、`js/modal-auth.js:26`、`js/modal-auth.js:95`、`js/modal-auth.js:131`；正式 `ui/phone/PhoneMinePage.kt:30`、`ui/phone/business/PhoneAccountModals.kt:34`、`ui/phone/business/PhoneAccountModals.kt:111`、`ui/phone/business/PhoneAuthModals.kt:139`、`ui/phone/business/PhoneServerModals.kt:115`。
- **设置与开源许可。** `parity-overlays-phone-settings-dialogs`、`parity-overlays-phone-licenses-dialogs` 的对照图显示设置的深色选中蓝底及外晕，许可正文与五项组件一致。两用例分别真点入口 `(195,491)`、`(195,425)`，各自日志第 7、8 行真点「关闭」`(195,781)`，报告的关闭后对话框数量断言通过。原型 `js/modal-misc.js:97`、`js/modal-misc.js:116`、`css/shell.css:299`；正式 `ui/phone/business/PhoneSettingsModals.kt:34`、`ui/phone/business/PhoneSettingsModals.kt:99`、`ui/theme/PrototypeSegmentGlow.kt:11`。设置中原型显示每 4 秒刷新及开机自启开关，正式显示按需测速和开机自启当前不可用。自动测量策略及开机启动能力需业务／平台协同，版本值随构建。
- **底栏读屏地标，中等，UI 语义。** 四按钮的名称、顺序及选中蓝色可见，导航点击有真实切页。32 份原型主页 ARIA 都有 `navigation`，32 份正式 ARIA 都只列四个按钮。正式日志可定位名为「底部导航」的 DOM 容器，源码提供遍历分组及名称。当前浏览器读屏地标列表无法按 `navigation` 跳转到底栏。原型 `js/app.js:39`、`css/shell.css:228`，正式 `ui/phone/PhoneShell.kt:227`、`ui/phone/PhoneShell.kt:232`。原生读屏行为尚待相应平台证据。

## 缺证与裁决依据

- 八组服务器主页对照的原型及正式 `available_route_count` 均为 0，正式 `effective_route_id` 均为空。已打开的默认线路窗与测速后截图也是这个状态。缺服务器主页可用线路卡的名称、来源、数值、曲线及实际切换真点。原型 `js/page-servers.js:44`，正式 `ui/phone/PhoneServersPage.kt:114`。八组为静态 `motion=still`，扫光连续时序仅核到源码 `css/motion.css:77` 和 `ui/theme/PrototypeRouteGlass.kt:78`。
- 最近回填及取消收藏的真点链路为 390×844 深色双账号夹具。首页矩阵也覆盖其他视口和主题，记录弹窗的同版真点图仅有这一套。Tailnet 单独登录后的协助和服务器主页缺同版图，本轮相关认证／连接用例在 `.compose-backing-field` 的元素类型检查处中断。原型 `js/assist.js:57`、`js/page-servers.js:69`，正式 `ui/phone/PhoneAssistPage.kt:92`、`ui/phone/PhoneServersPage.kt:200`。
- 转交能力与本机权限要由真实服务／平台验收。原型手机自有详情提供官方转交开关，正式同版 `phone-self-hosted-detail-pair.png` 写「此功能暂不可用」。原型 `js/modal-auth.js:103`，正式 `ui/phone/business/PhoneServerModals.kt:130`。收藏真点、按需 HTTPS 读数及显示身份状态来自演示取证，真实批准、互连及原生权限没有这份图包的端到端证据。

近期来源截断、收藏空态左偏及底栏浏览器地标差异已由本版图／ARIA 证实，服务器有可用线路的主页仍缺关键证据。

FAIL
