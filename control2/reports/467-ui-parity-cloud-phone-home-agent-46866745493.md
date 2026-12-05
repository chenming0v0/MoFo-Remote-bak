# 467 · 手机四个主页面独立复验

**裁决为 FAIL。** 默认线路空卡的静态亮带已恢复，旧横向断层未复现。底栏的 Web 导航地标仍缺失，非空默认线路、非空最近连接和收藏、横屏下两段服务器名单的实际滚动操作仍缺同版证据。

## 基准与覆盖

- 正式提交固定为 `41ab0a76f890284e7281dba07aa6411c3575a1cb`，Actions `46866745493` attempt 1。复核 `build/dist/wasmJs/productionExecutable/BUILD-INFO.json:5`、32 份 `*-comparison.json` 及对应 `*-app.metadata.json`。本地原型的 36 个清单文件和固定提交的 14 个相关 Kotlin 文件逐字节 SHA-256 一致。核得原型 `注意事项.md` 散列 `55a7ddd471cc7cda83db38b35511b218e39660c01de95775f93e8e97f04f35c2`。
- `P/` 指 `C:/Users/HEI/Desktop/MoFo-Remote(3)`。`F/` 指从 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 用 `git show` 读取的固定提交内 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`，`R/` 指该提交的仓库根。证据路径相对本报告旁的 `qa/test-results/`。
- 32/32 组完整，覆盖 390×844 竖屏、844×390 横屏、深浅两色、未登录和成功场景的四页。128 张 PNG 的尺寸与并排图左右拼接关系均已核对，左原型、右正式。`results.json` 中 32 个手机矩阵用例均为 `expected`。实看主矩阵 13 组及设置、许可、账号入口、默认线路入口 4 组补图，具体图组见各项。

## 默认线路空卡与两段名单

**静态亮带已对齐，旧断层未复现。** 原型的 `.glass::after` 宽为玻璃的 34%，中心白色透明度为 16%，关闭装饰动效后保留静态层。正式在动效关闭分支绘制同样宽度和透明度的水平渐变。实看 `phone-Light-signed-out-servers`、`phone-Dark-success-servers`、`landscape-Dark-signed-out-servers`、`landscape-Light-success-servers` 对图。左侧明暗重心和中央上区一致，下中区正式图略亮，细看可辨，空态说明与操作均清晰。该轻微材质差可以在 UI 层调整。依据 `P/js/page-servers.js:31`、`P/css/route.css:88`、`P/css/motion.css:397`、`P/css/motion.css:557`、`F/phone/PhoneServersPage.kt:75`、`F/theme/PrototypeRouteGlass.kt:58`、`F/theme/PrototypeRouteBackground.kt:101`。

| 视口 | 左上近边 | 左上亮带 | 上中 | 左下亮带 | 下中 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 390×844 | 83.88 → 86.24 | 91.04 → 90.57 | 47.96 → 48.44 | 112.88 → 113.95 | 87.42 → 93.14 |
| 844×390 | 99.82 → 102.76 | 106.80 → 107.21 | 53.35 → 53.61 | 107.51 → 108.73 | 83.86 → 87.78 |

- 复量 8 个服务器矩阵的两侧原始 PNG。表中为 Pillow `L` 的 0–255 灰阶均值，原型 → 正式。同视口四种主题与登录组合取样一致。玻璃上边 `y=121`、`123`，左边按视口为 `x=28`、`54`。半开区间内，左上近边取左边内 `[7,15)`，上中取视口中心 `±18 px`，两者相对上边均取 `[12,27)`。左上与左下亮带在竖屏取 `x=[80,104)`、横屏取 `x=[154,178)`，相对上边分别取 `[10,21)`、`[102,114)`。下中取中心 `±18 px` 和相对上边 `[106,122)`。取样避开标题、说明和操作。
- 在玻璃左侧 34% 内逐像素平移采样窗，窗宽竖屏 12 px、横屏 24 px。上区峰值竖屏 `95.39 → 95.14`，横屏 `106.89 → 107.32`。下区峰值竖屏 `114.81 → 115.69`，横屏 `108.79 → 109.80`。旧断层在绝对 `y=248→249` 的正式图左带、中央行中位值分别为竖屏 `126→127`、`96→97`，横屏 `111→111.5`、`93→93.5`。同两段扫描 `y=228…257`，各组相邻行最大变化为 2 灰阶。这里验证静态卡面，扫光过程需要连续帧。
- 未登录空卡同样显示「去登录」，登录后同样显示「查看」。`parity-scenes-phone-default-route-before-choosing-a-target/phone-default-route-pair.png` 两侧进入「默认线路」，正式 `interactions.jsonl:4` 与 `:5` 对证 `(195,175)` 的可见 Canvas 命中和可信指针。成功态正式说明「连接设备前，可在设备页查询并选择线路」，原型仍说明登录或添加服务器后可选。该处是全局目录与按目标查询的业务差异。未登录空卡的登录路由见双方源码，同版可信「去登录」取自设备空页。依据 `P/js/page-servers.js:34`、`F/phone/PhoneServersPage.kt:75`、`F/integration/UiProjection.kt:90`。

**竖屏两段名单层级、密度和入口基本对齐。** 「登录」内为官方服务器、Tailscale，「我的服务器 1」内为自建服务器和添加。以单侧 PNG 的 `x=70` 连续同色区间量卡高，以 `x=[114,240)` 的 1 px 同色线核内分隔。四个竖屏矩阵的结果如下。几像素的差距未改变分组、可读性和点击区域。依据 `P/js/page-servers.js:59`、`P/js/page-servers.js:94`、`P/css/components.css:35`、`P/css/components.css:62`、`F/phone/PhoneServersPage.kt:37`、`F/phone/PhoneServersPage.kt:200`、`F/phone/PhoneComponents.kt:348`。

| 名单 | 原型 y 范围、总高、分隔 y | 正式 y 范围、总高、分隔 y |
| --- | --- | --- |
| 登录 | `322–459`，138 px，`392` | `326–461`，136 px，`395` |
| 我的服务器 | `507–646`，140 px，`577` | 未登录 `511–645`，135 px，`577`。已登录 `511–648`，138 px，`580`。 |

- 竖屏可信点按覆盖官方登录与已登录详情、Tailscale 登录、自建详情、右上「添加」与名单「添加服务器」。各自的 `interactions.jsonl:4` 和 `:5` 对证入口与可信事件。图证位于 `parity-scenes-phone-official-login`、`parity-scenes-phone-official-authenticated-details`、`parity-scenes-phone-tailscale-login`、`parity-overlays-phone-auth-394ea--self-hosted-server-details`、`parity-scenes-phone-adds-a-65fe1-dress-without-a-custom-name`、`parity-scenes-phone-server-add`。
- **自建名单少了明确的「仅打洞」。信息差，细看，需能力投影与 UI 协同。** 成功图的演示家庭服务器副标题及同组 ARIA 第 8 行，原型为地址加「仅打洞」，正式为地址加「已登录」，行尾另显示「待测速」。用户在名单内无法判断该服务能否中继。原型渲染已知的 `relay` 能力，正式将能力未取得与不支持都落到同一布尔分支。测速是独立状态。依据 `P/js/page-servers.js:83`、`F/phone/PhoneServersPage.kt:235`、`F/integration/UiModelProjection.kt:9`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Devices.kt:21`。

## 外壳、设备、协助与我的

- **底栏缺导航地标。无障碍差，影响读屏导航，归 UI 与 Compose Web 语义映射。** 双侧 32/32 组均有四个具名按钮。原型 32/32 的 ARIA 有 `navigation`，正式 0/32。正式动作的父节点在 32/32 组均标「底部导航」但无角色，依赖地标列表的用户无法直接跳转。正式底栏在全部竖屏组为 `(0,764,390,80)`，横屏组为 `(0,310,844,80)`。32/32 的目标具名按钮均有可见命中及同坐标 Canvas `pointerdown` 且 `trusted:true`，例如 `parity-matrix-phone-Light-success-servers/interactions.jsonl:1` 的 `(241,797.5)`。选中项以蓝色标出，横屏正文居中且底栏铺满，底栏保留 20 px 底部留白。依据 `P/js/app.js:20`、`P/js/app.js:39`、`P/css/shell.css:205`、`P/css/shell.css:229`、`F/phone/PhoneShell.kt:163`、`F/phone/PhoneShell.kt:227`、`F/phone/PhoneComponents.kt:398`。
- **我的设备。** 实看 `phone-Dark-signed-out-devices`、`phone-Light-success-devices`、`landscape-Light-success-devices`。未登录空卡、说明和「去登录」对齐。4 组成功态两侧均见「全部设备」「在线设备 2」「离线设备 2」，名称、在线标和官方／自有来源可读。租约过期演示设备归离线。8 组设备矩阵两侧都没有「刷新设备」和「加载更多」。`parity-scenes-phone-login-picker` 的可信点击打开登录选择，两张设备入口另有 `parity-scenes-phone-device-official-workstation`、`parity-scenes-phone-device-official-phone` 的点击日志。`parity-pagination-landscap-0430f-page-at-the-scroll-boundary/interactions.jsonl:2` 记录 `(422,226)` 的可信滚轮。该目录 `demo-dto.json` 仅一次游标请求，来源 `demo-official`，游标 `demo page/2+`，`preview-state-history.json` 中双槽由 4 变 5。端内续页已在横屏浏览器夹具内可达。依据 `P/js/pages.js:50`、`P/js/pages.js:57`、`F/phone/PhoneDevicesPage.kt:48`、`F/integration/DeviceListLoading.kt:12`、`R/.github/ui-parity/parity-pagination.spec.mjs:6`。
- **远程协助。** 实看 `phone-Dark-signed-out-assist`、`phone-Light-success-assist`、`landscape-Light-success-assist`。正式 8/8 组具名标题有「远控伙伴设备」「允许远控本机」，最近连接和收藏入口两侧 8/8 组具名。未登录显示登录入口且没有审批按钮，成功态空输入的「开始远控」置灰。正式卡保留可读的换行 ID、复制入口、关态开关和「由本机批准」。本矩阵的「查看协助请求」只在成功态出现。依据 `P/js/assist.js:48`、`P/css/pages.css:266`、`F/phone/PhoneAssistPage.kt:32`、`F/phone/PhoneAssistPage.kt:79`。
- **我的与密码入口。** 实看 `phone-Light-success-mine`、`phone-Dark-success-mine`、`landscape-Dark-signed-out-mine` 和 `phone-account-pair.png`。8/8 组双侧均有独立「扫一扫」，未登录提示点击登录，成功头部仅名称和服务器种类标记，主页 ARIA 无密码、显隐入口。`parity-scenes-phone-accoun-a9f59-r-reveals-saved-credentials/interactions.jsonl:4` 和 `:5` 记录在 `password-visibility` 场景点击官方身份开「我的账号」，同版图及 ARIA 无已存密码入口。官方与自建详情 ARIA 同样无密码字段，未登录官方登录窗仍有 `textbox "密码"`。正式头部三种身份共用同一无密码的渲染分支，身份投影给自有服名称和固定种类标记。账号窗的其余安全验收归 469。依据 `P/注意事项.md:13`、`P/js/pages.js:80`、`F/phone/PhoneMinePage.kt:29`、`F/integration/UiModelProjection.kt:77`、`R/.github/ui-parity/parity-scenes.spec.mjs:155`。
- **设置与许可关闭。** 实看 `phone-settings-dialog-pair.png` 和 `phone-licenses-dialog-pair.png`。设置两段外观、已选深色的蓝底外晕、「我的」页显示行可辨。许可证说明、五项名称和许可证一致。正式两窗均有具名 `dialog`。`parity-overlays-phone-settings-dialogs` 和 `parity-overlays-phone-licenses-dialogs` 各自 `interactions.jsonl:4` 记录正式菜单入口，`:7` 与 `:8` 记录 `(195,781)` 命中「关闭」且 `pointerdown trusted:true`，两条用例均通过关闭后弹窗消失的断言。两张原型弹窗图由取证适配器打开，关闭动作见原型源码。依据 `P/js/modal-misc.js:97`、`P/js/modal-misc.js:116`、`P/css/shell.css:299`、`F/phone/business/PhoneSettingsModals.kt:34`、`F/phone/business/PhoneSettingsModals.kt:99`、`R/.github/ui-parity/parity-overlays.spec.mjs:68`。

## 关键缺证

- **非空默认线路主卡。** 8 份服务器矩阵原型 `reference_state.available_route_count=0`，正式双槽均为 `0`、`effective_route_id=null`。补图 `phone-default-route-measured` 的主卡仍为空，弹窗显示两台服务器的 HTTPS 耗时。演示夹具 `parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device/demo-dto.json` 记录两次服务器 `GET` 响应、零次设备拨号。主卡的线路名、延迟趋势、来源和切换返回仍无同态图及动作。依据 `P/js/page-servers.js:44`、`P/css/route.css:117`、`F/phone/PhoneServersPage.kt:114`、`F/phone/PhoneModel.kt:450`、`R/.github/ui-parity/parity-scenes.spec.mjs:46`。
- **横屏名单下半段与登录后的来源状态。** 四张横屏服务器矩阵的底栏从 `y=310` 开始，「登录」标题以下的名单在首屏之外，ARIA 仍覆盖各行。缺滚动后可见性及真实行命中。全部成功矩阵的 `tailscale_logged_in=false`，已登录 Tailscale 行缺图。静态比较中原型单列账号与 Tailnet，正式副标题仅取 `tsName`，缺独立 Tailnet 字段。自建服明确离线或中继可用的行也未获匹配状态图。依据 `P/js/page-servers.js:59`、`P/js/page-servers.js:83`、`F/phone/PhoneServersPage.kt:200`、`F/phone/PhoneServersPage.kt:235`、`F/phone/PhoneModel.kt:263`。
- **非空最近连接与收藏。** 本包无手机列表配对图、进入弹窗、点击条目、回填及取消收藏的对应轨迹。固定源码中，最近连接的自有设备进入详情，伙伴记录以及已有有效来源的收藏关闭窗口并回填 ID，收藏按钮具名。名称、时间和路径的行内布局以及实际操作结果待同版复验。依据 `P/js/assist.js:154`、`P/js/assist.js:168`、`P/js/assist.js:218`、`F/phone/business/PhoneAssistModals.kt:47`、`F/phone/business/PhoneAssistModals.kt:81`。
- **设备筛选、分组操作和登录后空态。** 成功矩阵固定在全部设备且两组展开，未登录矩阵为空。源码有筛选切换、分组折叠和已登录为空时的「去登录」分支。同包未见对应的手机可信点击、筛选无命中和登录后零设备的双侧图。分页轨迹证实滚动续页。依据 `P/js/pages.js:20`、`P/js/pages.js:50`、`F/phone/business/PhoneAccountModals.kt:130`、`F/phone/PhoneDevicesPage.kt:62`、`F/phone/PhoneDevicesPage.kt:128`。

## 原生与业务能力

- **短 ID、验证码和接收批准。功能流程差，一眼可见，需控制面、引擎与产品协同。** 原型示例为分组九位数字 ID，接收卡可显示和刷新六字符验证码，连接时校验六字符格式。正式用控制面设备 ID、选择已登录的来源查线和本机明确批准。图中可看到接收说明、开关以及批准入口，固定引擎对验证码请求返回尚未接入。跨服归属、官方转交与带访问密钥的直连也依赖实际能力。仅 Tailscale 或混合身份的独立监听、真实复制、接收和批准缺手机端到端证据。依据 `P/注意事项.md:95`、`P/js/data.js:52`、`P/js/assist.js:57`、`P/js/assist.js:193`、`P/js/assist.js:260`、`F/phone/PhoneAssistPage.kt:83`、`F/phone/business/PhoneAssistModals.kt:17`、`F/phone/business/PhoneApprovalModal.kt:22`、`R/engine/core/src/routes.rs:327`。
- **主页全局线路、周期测速与自启。功能差，文字可见，需业务或平台协同。** 原型以登录来源取得全局线路并按平均延迟自动选择，设置写「每 4 秒自动刷新」且有「开机自启」开关。正式远控候选与目标和授权绑定，服务器 HTTPS 测速按需发起。设置显示「按需测量，显示实际结果」及「当前不可用」。这两处设置可见差异对应测速策略和启动能力。依据 `P/js/core.js:35`、`P/js/core.js:58`、`P/js/modal-misc.js:109`、`F/integration/UiProjection.kt:34`、`F/integration/UiProjection.kt:59`、`F/phone/business/PhoneSettingsModals.kt:75`。
- **设备来源与原生外壳。** 原型同设备卡可合并多个来源标签，正式设备投影按带来源的身份键单独保留，跨来源合并需可靠的身份关联。同版浏览器图可确认四页和底栏布局。Android 原生窗口的状态栏、导航栏主题和系统栏／键盘避让在固定宿主源码可达，实机横屏安全区、系统键盘和 TalkBack 仍需原生证据。依据 `P/js/pages.js:37`、`P/js/app.js:20`、`F/integration/UiProjection.kt:21`、`F/integration/UiModelProjection.kt:34`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:115`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:139`。

FAIL
