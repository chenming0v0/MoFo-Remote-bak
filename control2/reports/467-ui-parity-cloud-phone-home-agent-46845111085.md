# 467 · 手机四个主页面独立复验

固定提交 `6c9912820133ed1845367f5b26d6410deb61df15`，GitHub Actions `46845111085` attempt 1。`build/dist/wasmJs/productionExecutable/BUILD-INFO.json:5` 的提交、运行号和 attempt 与 32 份手机对图元数据一致。独立复算的 10 个原型 JS/CSS 和 10 个正式 Kotlin 文件的 SHA-256 均与清单一致。原型文件路径以 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 为根，正式 `ui/` 路径以隔离工作树中该提交的 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/` 为根，证据文件以本报告旁的 `qa/test-results/` 为根。

核对 `phone` 390×844 和 `landscape` 844×390 各 16 组，覆盖深浅色、未登录和成功场景、四个主页面。32 组均有双侧 PNG、ARIA、同版本元数据，`results.json` 中 32 个矩阵用例均为 `expected`。实看四张服务器对图（`phone-Light-signed-out-servers`、`phone-Dark-success-servers`、`landscape-Dark-signed-out-servers`、`landscape-Light-success-servers`），以及 `landscape-Light-success-devices`、`phone-Light-success-assist`、`phone-Light-success-mine` 和 `phone-settings-dialog`。对图左原型、右正式。其余组合用同包 PNG 测量、ARIA 和动作日志复核。

## 已确认实差

**1. 服务器默认线路空卡左部仍显著偏暗，中央下部略亮。视觉，中等，UI 可单改。** 浅色竖屏和深色横屏的代表图均可见原型左下较亮的磨砂区域在正式图中缩弱，卡内明暗重心右移。「暂无可用线路」和右下操作仍可读。原型 `js/page-servers.js:31`、`css/route.css:37`、`:88` 以背景裁切、26 px `backdrop-filter` 与白色透光层合成。正式 `ui/phone/PhoneServersPage.kt:75`、`ui/theme/PrototypeRouteBackground.kt:97`、`:124` 和 `ui/theme/PrototypeRouteGlass.kt:46` 使用圆角裁切的模糊层与仅空态生效的 `.048f` 白色透光补偿，余差落在玻璃背景与透光的空间分布。

| 视口 | 左上近边 | 上部中央 | 左下亮斑 | 下部中央 |
| --- | ---: | ---: | ---: | ---: |
| 390×844 | 83.9 → 80.8 | 48.0 → 48.4 | 112.9 → 91.4 | 87.4 → 93.1 |
| 844×390 | 99.8 → 100.6 | 53.4 → 53.6 | 107.5 → 84.1 | 83.9 → 87.8 |

数值为原型→正式的 0–255 灰度均值，由 8 组 `parity-matrix-*-servers` 的两侧 PNG 分别计算。玻璃上边原型 `y=121`、正式 `y=123`，左边竖屏 `x=28`、横屏 `x=54`。矩形为半开区间。左上取距玻璃左边 `[7,15)`、距上边 `[12,27)`，上中取屏幕中心 `±18 px`、`[12,27)`。左下取竖屏 `x=[80,104)`、横屏 `x=[154,178)`、距上边 `[102,114)`，下中取中心 `±18 px`、`[106,122)`，均避开文字和按钮。同一视口两种主题、两种登录状态结果一致。旧横带位置 `y=248→249` 在正式横屏左段行中位值 `91→91`、中央 `93→94`，正式竖屏为 `99→99`、`96→97`。扫描 `y=228..257`，两段正式图相邻行变化横屏最大 1、竖屏最大 2 个灰阶，旧直边未复现。

**2. 手机底栏缺少导航地标。无障碍，中等，归 UI 与 Compose Web 语义映射。** 原型 `js/app.js:20`、`:39` 用 `<nav>` 包住四个按钮，`css/shell.css:229` 规定底栏。正式 `ui/phone/PhoneShell.kt:227` 的 `Row` 仅设 `isTraversalGroup` 和 `contentDescription`，再逐项创建 `Pressable`。32/32 原型 ARIA 有 `navigation`，0/32 正式 ARIA 有该角色。正式四按钮在 32/32 组均具名，实际点击日志的祖先有「底部导航」，仍缺读屏可按地标直接跳转的入口。全部 32 组日志核到该页目的按钮的可见命中和同点 `trusted:true` Canvas `pointerdown`。例如 `parity-matrix-phone-Dark-success-servers/interactions.jsonl:1` 的 `(241,797.5)`，以及 `parity-matrix-landscape-Light-success-devices/interactions.jsonl:1` 的 `(111.5,343.5)`。设备标签包含默认已选页面的点按。证据确认浏览器指针路径和按钮名称。

**3. 已登录自建服务器行失去「仅打洞」能力提示。信息，中等，需确认能力投影再改 UI。** `phone-Dark-success-servers-pair.png` 的正式行尾出现「待测速」，原型副题含「仅打洞」。该组双侧 ARIA 第 8 行保留完整行名，正式将能力位置写成「已登录」，用户从名单无法分辨该服务器是否仅支持打洞。原型 `js/page-servers.js:83` 直接用示例 `s.relay` 二分，正式 `ui/phone/PhoneServersPage.kt:235` 将缺少正向中继值的分支归为「已登录」，`ui/integration/UiModelProjection.kt:9` 用 `server?.relaySupported == true` 将能力未知与明确不支持都投影成 `false`。能力确定后可在列表呈现，待测速是独立的真实状态。

## 四页与动作回归

- **服务器**。官方和 Tailscale 组成「登录」卡，演示家庭服务器及「添加服务器」组成「我的服务器 1」。竖屏两色以 `x=70` 的卡片底色连续区间和分隔线复量。登录卡原型 `y=322..459`（138 px，分隔 `392`），正式 `326..461`（136 px，分隔 `395`）。我的服务器卡原型 `507..646`（140 px，分隔 `577`），正式未登录 `511..645`（135 px，分隔 `577`）、已登录 `511..648`（138 px，分隔 `580`）。间距差集中在 2–5 px，四行结构、主次和行尾方向在代表图保留。原型 `js/page-servers.js:59`、`:94`、`css/components.css:35`、`:62`，正式 `ui/phone/PhoneServersPage.kt:37`、`:200`、`:235`、`ui/phone/PhoneComponents.kt:348`。正式竖屏的官方未登录行、官方已登录行、自建已登录行均有可信点按和相应弹窗。登录后空卡「查看」有双侧真实点击和「默认线路」弹窗，正式 Canvas 命中 `(195,175)`。证据为 `parity-scenes-phone-official-login`、`parity-scenes-phone-official-authenticated-details`、`parity-overlays-phone-auth-394ea--self-hosted-server-details`、`parity-scenes-phone-default-route-before-choosing-a-target`，以及固定 `.github/ui-parity/parity-scenes.spec.mjs:31`、`:71`、`:81`、`.github/ui-parity/parity-overlays.spec.mjs:83`。
- **我的设备**。未登录有空设备说明和「去登录」，`parity-scenes-phone-login-picker` 记录正式点按后进入登录选择。成功态双侧有「全部设备」「在线设备 2」「离线设备 2」，横屏代表图中两张在线卡保留名称、状态和来源；工作站、手机入详情有 `parity-scenes-phone-device-official-workstation`、`parity-scenes-phone-device-official-phone` 的正式可信点按。独立横屏分页用例通过，滚轮触底后夹具收到一次 `demo-official`、游标 `demo page/2+` 的请求，两个正式快照设备数均从 4 变 5。原型 `js/pages.js:37`、`:50`、`:57`、`css/pages.css:21`，正式 `ui/phone/PhoneDevicesPage.kt:48`、`:128`、`:159`，云端断言 `.github/ui-parity/parity-pagination.spec.mjs:6`。
- **远程协助**。8 组正式 ARIA 保留「远控伙伴设备」「允许远控本机」两个具名标题，以及「最近连接」「收藏设备」入口。未登录显示「登录后开始远控」，登录后空 ID 下「开始远控」置灰。成功态代表图中正式长本机 ID 换行，复制入口具名。用户流程存在可见差别，原型显示验证码及显示/刷新按钮，正式显示「由本机批准」并有「查看协助请求」。这影响来访者发起与本机接收方式，显著度高，归协助审批契约，需产品和控制面协同。原型 `注意事项.md:95`、`js/assist.js:48`、`css/pages.css:266`，正式 `ui/phone/PhoneAssistPage.kt:45`、`:83`、`:108`、`:138`。
- **我的与密码**。成功态头部为名字和来源标记，未登录头部为点击登录，双态「扫一扫」独立具名。密码规则见 `注意事项.md:11`、原型 `js/pages.js:80`、`js/modal-auth.js:132`，正式 `ui/phone/PhoneMinePage.kt:23`、`ui/phone/business/PhoneAccountModals.kt:28`。`parity-scenes-phone-accoun-a9f59-r-reveals-saved-credentials` 的 `password-visibility` 场景真实进入「我的账号」，双侧 ARIA 只有身份、来源和显示状态等账号内容，已存密码和显隐入口均未出现。官方与自建详情的同包 ARIA 同样未暴露已存密码，未登录的官方登录弹窗保留密码输入。固定 `.github/ui-parity/parity-scenes.spec.mjs:129` 对主页和账号窗分别断言显隐入口为零。
- **设置与许可**。深色设置对图中外观选中项均有蓝底和外晕。两组正式 ARIA 各有具名 `dialog` 和「关闭」，许可文本及五条项目与原型一致。`parity-overlays-phone-settings-dialogs/interactions.jsonl:4`、`parity-overlays-phone-licenses-dialogs/interactions.jsonl:4` 分别记录原入口，`7–8` 行均是在 `(195,781)` 命中「关闭」且 `pointerdown trusted:true`。固定 `.github/ui-parity/parity-overlays.spec.mjs:68` 还断言点击后对话框消失。原型弹窗取图由云端适配器打开。双侧实现为 `js/pages.js:91`、`js/modal-misc.js:97`、`:116`、`css/shell.css:299` 和 `ui/phone/PhoneMinePage.kt:76`、`ui/phone/business/PhoneSettingsModals.kt:34`、`:99`。设置仍有两处可见产品能力差异，原型为「每 4 秒自动刷新」与「开机自启」开关，正式为「按需测量，显示实际结果」与「当前不可用」（原型 `js/modal-misc.js:109`，正式 `ui/phone/business/PhoneSettingsModals.kt:75`）。前者归测速策略，后者归平台启动能力，显著度中，UI 单改无法提供这些能力。

## 关键缺证

- **非空默认线路主卡**。8 份服务器比对元数据中 `reference_state.available_route_count=0`，正式双槽同为 0 且无 `effective_route_id`。登录成功空卡的解释与原型有可见差别，正式指向设备页查询，与当前按目标取候选的状态相符（`js/page-servers.js:34`、正式 `ui/phone/PhoneServersPage.kt:75`、`ui/phone/PhoneModel.kt:453`）。`phone-default-route-measured` 是弹窗内服务器 HTTPS 测速夹具，可证该入口的测速展示，主卡的非空玻璃、延迟曲线和线路切换返回状态仍缺双侧图与动作。对应 `js/page-servers.js:44`、`css/route.css:117`、`ui/phone/PhoneServersPage.kt:114`。未登录空卡「去登录」的分支由两侧源码核定，现有可信「去登录」日志来自设备首页。
- **横屏滚动后的服务器名单及已登录 Tailscale 行**。四张横屏服务器矩阵卡的首屏在 `y=310` 进入底栏，下方名单只有 ARIA 和源码，缺滚动到底后的图及对相应行的真实命中。成功矩阵中 Tailscale 行仍为未登录，Tailscale 登录窗不能验已登录行副题。对应 `css/shell.css:205`、`js/page-servers.js:59`、`:94`、`ui/phone/PhoneComponents.kt:398`、`ui/phone/PhoneServersPage.kt:200`。正式已登录分支只读 `tsName`（`ui/phone/PhoneModel.kt:264`），原型渲染名称及 Tailnet，仍需带已登录数据确认正式文案和实际换行。
- **非空最近连接与收藏设备**。手机矩阵和现有动作只证主页入口，缺双方非空列表、条目名及层次、选中后设备 ID 回填的同版图与可信动作。对应 `注意事项.md:95`、`js/assist.js:154`、`:168`、`:219`、`ui/phone/PhoneAssistPage.kt:68`、`ui/phone/business/PhoneAssistModals.kt:41`。

空卡左侧偏暗及导航地标缺失仍可复现，非空线路和非空历史操作仍缺证。

FAIL
