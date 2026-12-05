# 辰夕易达 · 477 区云端复验：首次引导、扫一扫、按键映射与动效

双端首次欢迎引导的步骤和完成态通过场景复验；服务器码预览双按钮、确认交接、编辑条居中和组合键双空槽已对齐。桌面聚光边缘、双端气泡排版、方向轮盘编辑轮廓、组合键禁用态仍有可见实差。其他逐页引导、原生扫码与连续动效仍缺关键证据，本区不通过。

## 取证与覆盖

- 正式提交 `fe3dc896d866cdfae92e14efce1d28958d0a492e`；[Actions 46814309988 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46814309988/attempts/1)；构建根提交 `8d6875ebaee43e66a879401dad22181ebe5d245f`。仅使用 `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46814309988`。`BUILD-INFO.json` 第 4 行起及 21 份 `*-comparison.json` 的 SHA、run、attempt 一致；构建前清单、构建清单和图组的共享源码摘要均为 `bedf287c63d4970c604efc6bc183b80e999c4d2ff52d988d6d9fedf42bb3f850`。逐字节核对原型清单 36 文件和 `git show` 取出的 183 个 `commonMain` 文件；`注意事项.md` 不在图片依赖清单内，按原文等同原型 JS/CSS 执行。
- `P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`R` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`。下文 `R`、`F` 行号一律对应上述正式提交。证据文件位于图包 `qa/test-results/parity-states-*` 下，以表中组名为前缀。
- 21 组全部核对场景、平台、视口、正式根；原型图、正式图、差异图与并排图尺寸均正确，双侧语义快照齐备。实际看完 **21 张**并排图（左原型、右实现），并与双侧快照、点击命中记录交叉核对。正式侧 `motion=still`、原型截图禁用动画。引导走共享正式应用根；扫码走正式手机根但相机输入为合成凭证；键位走 `PhoneRemoteScreen` 无媒体、无实际输入的组件夹具。见 `R/.github/ui-parity/parity-states.spec.mjs:16`、`:43`、`:77`、`:176`，`R/.github/ui-parity/ParityFixtures.kt:25`、`:38`。

| 区域 | 实看图组 | 单侧 → 并排 | 状态 |
|---|---|---|---|
| 手机首次引导 · 5 | `phone-guide-01`、`phone-guide-02`、`phone-guide-03`、`phone-guide-04`、`phone-guide-completed` | 390×844 → 780×844 | 深色、未登录、`PhoneApp` |
| 电脑首次引导 · 9 | `desktop-guide-01`、`desktop-guide-02`、`desktop-guide-03`、`desktop-guide-04`、`desktop-guide-05`、`desktop-guide-06`、`desktop-guide-07`、`desktop-guide-08`、`desktop-guide-completed` | 1440×900 → 2880×900 | 深色、未登录、`DesktopRoot` |
| 手机扫一扫 · 3 | `phone-scan-finder`、`phone-scan-server`、`phone-scan-review-fingerprint` | 390×844 → 780×844 | 深色、未登录、取景／服务器预览／确认交接 |
| 手机按键映射 · 4 | `landscape-remote-operation-base`、`landscape-remote-operation`、`landscape-keymap-edit`、`landscape-keymap-combo-empty` | 844×390 → 1688×390 | 深色横屏；进入操作面板前后、已注入启用状态后的编辑与空组合页 |

## 已对齐与逐步核对

**双端欢迎引导。** 两端每一步都有气泡、正确目标及进度。首步无返回，非末步有「跳过」，末步为「知道了」，进入官方账号步时自动打开登录选择。下表给出全部捕获步骤的正文核对；相同项为逐字一致，差异项的业务归属见「需协同」。原型 `P/注意事项.md:43`、`:61`，`P/js/guide.js:36`、`:52`、`:114`；正式 `F/guide/GuideRegistry.kt:128`、`:199`、`:488`。

| 手机／电脑进度 | 焦点／标题 | 正文核对 |
|---|---|---|
| —／1/8 | 侧栏设备组（未登录仅「全部设备」）／我的设备 | 两侧均为「你名下的设备都在这里，绿点表示在线，点一台看它的画面。」原台账 F12 的在线点说明已恢复。 |
| —／2/8 | 侧栏开始协助 | 原型「帮别人或让别人帮你时来这里，用设备 ID 和验证码连接。」；正式「帮别人或让别人帮你时来这里，选择账号来源、输入设备 ID，再由对方明确批准。」 |
| —／3/8 | 侧栏线路与登录 | 两侧均为「默认线路和三种账号的登录都在这里。」 |
| —／4/8 | 标题栏四个业务图标／右上角 | 两侧均为「手机作副屏、通知、账号和菜单都在这里。」圈到副屏、通知、账号、菜单，不含系统窗口按钮。 |
| 1/4／5/8 | 去登录／从登录开始 | 两侧均为「有三种登录方式，用一种就行，也可以都登录。」断行仍有差异。 |
| 2/4／6/8 | 登录选择中的官方账号 | 原型「永久免费的公益服务，只负责打洞，打不通时不会中转。」；正式「公益服务提供账号、设备和连接请求；连接使用实际可用的线路，官方不提供中继。」 |
| 3/4／7/8 | 登录选择中的自己的服务器 | 原型「自己部署的服务器自带中继，打洞失败会自动改走中转。」；正式「使用自己部署的服务器，直连和中继以服务器公布的能力及实际线路为准。」 |
| 4/4／8/8 | 登录选择中的 Tailscale | 两侧均为「在应用里直接接入你的 Tailnet，不用另装 Tailscale 客户端。」 |

- **完成态补齐：** 手机点「知道了 4/4」、电脑点「知道了 8/8」，点击坐标均命中 Canvas；两张 `*-guide-completed` 及双侧快照均证实气泡和聚光消失，三种方式的登录选择留在原页。两组 DTO 没有连接或提交动作。原型 `P/注意事项.md:50`、`P/js/guide.js:312`、`:335`；正式 `F/guide/GuideOverlay.kt:158`、`:178`，手机 `F/phone/PhoneGuide.kt:24`、`:47`，电脑 `F/desktop/DesktopGuide.kt:61`、`:89`。退回「去登录」和中途跳过时，源码只关闭引导打开且仍归它所有的层；这两条退出路径没有本轮操作证据。
- **聚光修正：** 「去登录」在手机第 1 步、电脑第 5 步都已变成真正的圆角挖孔，旧矩形漏亮四角消失；三条方法卡的聚光已有约 6 px 外扩，手机不再圈进整行外留白，电脑也不再贴着卡片零留边。两端都仍圈对方法，手机气泡依次在卡下、卡下、卡上，电脑在各卡下。依据 `P/js/guide.js:251`、`P/css/guide.css:20`，`F/guide/GuideOverlay.kt:280`、`:319`、`:411`、`F/phone/business/PhoneModalParts.kt:38`。余下屏幕坐标、桌面外壳轮廓见残差表。
- **扫码取景与预览：** 「我的」页右上角入口不依赖登录；实际点击证据为未登录。取景框、返回、手电筒、相册位置及取景／结果两态对上；背景光心已回到视口中间，线条已有外光，绿勾已有外圈。结果图中不再画扫描线、工具隐藏；信息卡亮度层级恢复，同名、同地址可读，50 px「重新扫描／添加服务器」文字均居中。原型 `P/js/scan.js:30`、`:47`、`P/css/scan.css:3`、`:86`、`:104`、`P/css/pages.css:539`、`P/css/components.css:181`；正式 `F/phone/PhoneMinePage.kt:69`、`F/scan/ScanScreen.kt:48`、`:80`、`F/scan/ScanViewfinder.kt:78`、`:107`、`F/scan/ScanResultSheet.kt:144`、`:173`。扫描线在静帧中的位置不用于判时序。
- **服务器码确认交接（F28）：** `phone-scan-server` 有名称和地址，未直接跳转；合成输入经解析后，点「添加服务器」才离开扫一扫进入 `phone-scan-review-fingerprint`。两侧同为第 2 步「核对证书指纹」和同一演示主机，正式 DTO 未提交添加或登录。`P/注意事项.md:21`、`:26`、`P/js/scan.js:87`；`F/phone/PhoneScanPage.kt:19`、`:34`，`R/.github/ui-parity/parity-states.spec.mjs:29`。指纹弹窗内部及后续认证归认证区。
- **键位编辑与组合页：** 两张操作入口图的映射均默认关闭；映射开启是编辑夹具的初始条件，随后确有「操作 → 编辑键位 → 组合键」命中。编辑态默认方案 13 个键的顺序、类型与百分比坐标对应；普通单键、滚轮、鼠标键轮廓已恢复虚线，编辑条各项及保存垂直居中。组合页标题以整屏为中心，两格均有「请添加」、首格蓝色虚线，`+`、主键盘和鼠标按键标签可见，两侧快照均标记「保存」禁用。`P/js/keymap.js:10`、`:132`、`:172`、`P/css/keymap.css:588`、`:662`、`:751`、`:824`；`F/keymap/KeymapModels.kt:54`、`F/keymap/KeymapLayer.kt:207`、`:267`、`F/keymap/KeymapPanel.kt:181`、`:218`、`:275`、`F/keymap/KeymapPicker.kt:61`、`:97`、`:144`。轮盘、按钮禁用样式和次槽对比度仍有实差；选中、实拖及输入不由以上静帧判定。

## 只改界面的实差

| 位置 | 原型表现／定位 | 固定提交表现／定位 | 图组／复现 | 类型 | 显著度 | 归属 |
|---|---|---|---|---|---|---|
| 电脑外壳的设备组与标题栏聚光 | 取目标自身圆角加 6 px；`.side-group`、`.tb-acts` 没有单独圆角；外框内缩 2 px。`P/js/guide.js:259`、`P/css/desktop.css:32`、`:132` | 两个组都用默认 `12+6` dp，轮廓明显更圆；标题栏聚光最上缘落在 `y=0`，描边贴边并被裁去外半线，原型在 `y≈2`。设备组圈到正确行，但比原型向下多圈约 7 px。`F/guide/GuideOverlay.kt:280`、`:295`、`:319`、`F/desktop/DesktopShell.kt:209`、`:360` | `desktop-guide-01`、`desktop-guide-04` | 样式、定位 | 一眼 | 只改界面：引导目标几何 |
| 手机欢迎第 2–4 步聚光纵向位置 | 轮廓跟随底部登录层里的目标卡，气泡随轮廓换位。`P/js/guide.js:251`、`:273`、`P/css/pages.css:539` | 相对目标的留边已对齐，但整组卡位随正式登录层向上，导致聚光和气泡同步偏上；第 2、3 步边框上缘约 `485/569` px，原型约 `506/586` px。登录层的高度差从完成态也能看到；此处只计对引导的直接影响。`F/guide/GuideOverlay.kt:281`、`:369`、`F/phone/business/PhoneModalParts.kt:38`、`F/theme/PrototypeModal.kt:91` | `phone-guide-02/03/04`、`phone-guide-completed` | 定位、间距 | 细看 | 界面：引导与登录层锚点协作，认证区不重复报 |
| 双端气泡断行、按钮与短句容器 | 正文按停顿分行，首句后半段「也可以都登录」在一行；短句容器按内容定宽；下一步及进度在 32 px 按钮内居中。`P/css/guide.css:51`、`:94`、`:139` | 「登／录。」被拆行；桌面「线路与登录」短句气泡也撑到最大宽度。蓝色按钮内的文字和进度仍偏上；`phone-guide-01` 取样约 5 px，按钮中的 `Row` 未填满高度。`F/guide/GuideOverlay.kt:470`、`:524`、`:538`、`:552` | `phone-guide-01/04`、`desktop-guide-03/05` | 排版、对齐 | 细看 | 只改界面 |
| 引导、扫码及键位的操作语义 | 上一步、扫码返回、组合选键返回、编辑条收起及启用开关都有可读名称。`P/js/guide.js:224`、`P/js/scan.js:52`、`P/js/keymap.js:105`、`:145`、`:185` | 对应图标按钮仍进入树但无名；「启用按键映射」行只暴露文案，没有对应可操作开关节点。指针点击入口存在。`F/guide/GuideOverlay.kt:539`、`F/scan/ScanScreen.kt:64`、`F/keymap/KeymapPicker.kt:68`、`F/keymap/KeymapPanel.kt:236`、`:69`、`F/session/Controls.kt:75` | `phone-guide-02`、`phone-scan-finder`、`landscape-keymap-edit`、`landscape-keymap-combo-empty`、`landscape-remote-operation` 的双侧 ARIA | 无障碍语义 | 一眼（读屏操作） | 只改界面 |
| 默认方向轮盘的未选中轮廓 | WASD 与其他默认键一样，编辑未选中时只有外层蓝虚线，选中时该外线变实并高亮。`P/css/keymap.css:551`、`:588`、`:594` | 公共轮廓已改虚线，`JoypadGlyph` 又在同一外缘画独立白色实线，外沿在图中明显仍像实线，掩盖未选中的提示；普通键不受影响。`F/keymap/KeymapLayer.kt:241`、`:260`、`:372`、`:380` | `landscape-keymap-edit` | 样式、状态反馈 | 一眼 | 只改界面 |
| 组合页空槽与「保存」禁用反馈 | 当前空槽较亮且有虚线，另一格提示较暗；不足两键时整枚保存按钮降至 35% 不透明度。`P/js/keymap.js:179`、`:189`、`P/css/keymap.css:804`、`:824`、`:836` | 双槽和首格虚线已修；次槽字仍与首格同为 80% 白。保存虽确为禁用，只降低文字透明度，底色仍是全亮蓝；取样底色正式 `#3482FF`、原型 `#193462`，容易被读成可保存。`F/keymap/KeymapPicker.kt:97`、`:119`、`:162`、`:190` | `landscape-keymap-combo-empty` | 颜色、禁用反馈 | 一眼（保存）／细看（次槽） | 只改界面 |
| 服务器页引导首步的空态说明（F19 的 UI 部分） | 「默认线路」只说一句，并区分有线路／未登录。`P/注意事项.md:7`、`:85`、`:93`、`P/js/guide.js:75` | 本提交已不再把「已登录但未选目标」说成已有当前线路；改为选设备后显示。但正文用句号分成两句，仍超出每步一句的规则。`F/guide/GuideRegistry.kt:287` | 源码；两端已登录、未选目标首次开服务器页，0 组 | 文案 | 细看 | 只改界面；线路口径另见协同 |

## 需协同的实差与能力边界

| 位置 | 原型表现／定位 | 固定提交表现／定位 | 图组／复现 | 类型 | 显著度 | 归属 |
|---|---|---|---|---|---|---|
| 两端欢迎官方／自建（F10）、电脑开始协助及手机设备首页第 4 步（F11） | 官方永久免费、只打洞；自建失败自动中转；协助用设备 ID 和验证码。`P/注意事项.md:46`、`:57`、`:64`、`P/js/guide.js:38`、`:47`、`:54` | 文案按连接候选和批准流程收敛，具体字句见步骤表。官方不提供中继这一点一致；自建不能把能力差异写成必然中转，协助不能复用未接通的验证码。`F/guide/GuideRegistry.kt:137`、`:144`、`:180`、`:207` | `phone-guide-02/03`、`desktop-guide-02/06/07`；已登录手机第 4 步仅源码 | 文案、功能模型 | 细看 | 协同：服务承诺、中继与协助批准 |
| 逐页引导的真实状态口径（F16/F19/F21–22/F26） | 设备页讲默认选线、直连时序和工具；服务器页讲最低延迟自动选、自建自动中转；协助讲同 ID 跨服、验证码和关闭；电脑会中引导讲实时数据、不断画面换线、画质预设和设备页恢复。`P/注意事项.md:71`、`:85`、`:97`、`:115`；`P/js/guide.js:66`、`:75`、`:87`、`:104` | 设备页按候选、查询、无候选及明确确认说话；服务器依据有效候选，新选项不改已建会话；跨服先添加并登录对应源，接收需明确批准，关闭只停止新请求；电脑统计缺项显示待采集，换线用于下次，画质按能力，最小化从任务栏恢复。`F/guide/GuideRegistry.kt:237`、`:287`、`:349`、`:445`、`F/integration/UiRemoteProjection.kt:50` | 0 组，各场景首进 | 文案、功能模型 | 细看（源码） | 协同：候选、批准、真实统计、线路及窗口能力 |
| 手机操控指南第 1 步（F06） | 默认指针；演示按住拖动、双指缩放、双指滚动，接着讲三热区及按键映射。`P/注意事项.md:124`、`P/js/phone-session.js:21`、`:372` | 当前默认指针取决于相对指针及鼠标键能力，无能力走屏幕触控，保留用户主动选择；指南仍展示三句原话。原生指针拖动约 350 ms 才进入按住态，双指缩放需在设置开启且受能力约束；该触屏分支未把双指上下滑转换成滚轮。`F/integration/UiFormalRemoteMount.kt:152`、`:158`、`F/session/RemoteSessionModels.kt:185`、`F/keymap/KeymapModels.kt:90`、`F/session/RemoteOperationGuide.kt:127`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/ClientInputMapper.kt:125`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/AndroidMediaView.kt:135` | 0 组；有／无指针能力、开／关缩放下首次控制 | 文案、手势能力 | 一眼（照说明操作） | 说明可单改；手势需 Android 输入协同 |
| 手机扫码识别后取景连续性（F48） | 停线并定格识别内容，绿勾和预览升起时背景连续。`P/js/scan.js:50`、`P/css/scan.css:118` | 图上勾后由夹具色块变为纯底；源码中有效结果卸载 `cameraContent`，Android 暂停并移除预览 View，没有保留最后一帧。应保留停止重复识别，补取景定格；不要求正式端画原型假二维码。`F/phone/PhoneScanPage.kt:19`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:160`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanCamera.kt:90` | `phone-scan-finder`、`phone-scan-server` 的夹具切换＋原生源码 | 状态、取景样式 | 一眼 | 协同：原生相机交接 |
| 电脑快速登录码（F27） | 同一手机入口还可扫电脑码；已登录看电脑名和将用账号，可「取消／确认登录」；未登录可「取消／去登录」。规范明说原型只演示手机确认，未做电脑显示码。`P/注意事项.md:18`、`:27`、`:29`、`P/js/scan.js:41`、`:87` | 取景已诚实改为「将服务器登录码放入框内」，「我的」引导也说清先预览名址、再核指纹（F25 旧误导已改）；实际相机、相册都只进服务器凭证解析。`ScanResult.Desktop` 组件分支存在，正式确认只有未提供授权提示；未找到桌面正式出码入口。不能把未发布的出码页单算作视觉缺页。`F/scan/ScanScreen.kt:73`、`F/guide/GuideRegistry.kt:425`、`F/phone/PhoneScanPage.kt:22`、`:41`、`F/scan/ScanResultSheet.kt:110`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:149` | 取景提示有图；两种电脑码预览 0/2 且不可达 | 文案、状态缺失 | 一眼 | 协同：桌面码签发、手机分发与明确授权 |
| 映射设置、3D 与配置范围（F32/F34/F36/F50） | 原型按横屏排选键盘，显示「全屏／右半屏」、游戏锁鼠时的自动隐藏及禁点，震动开关只改演示状态；保存仅提交本次会话方案。`P/注意事项.md:133`、`P/js/keymap.js:116`、`:197`、`:317`、`P/js/phone-session.js:45` | 正式选键页仍有固定 168 dp 侧区，竖屏下主区窄；正式 3D 依赖本机捕获、可控授权与对端输入能力，右半区只限制映射手势，原生指针通路整体切换，不能据文案理解为远端游戏锁鼠时屏蔽所有点击。震动已接本机回调。正式当前同为 `sessionOnly`，不是跨会话配置库。`F/keymap/KeymapPicker.kt:327`、`:361`、`F/keymap/KeymapPanel.kt:420`、`F/keymap/KeymapLayer.kt:69`、`:147`、`F/session/RemoteSessionScreen.kt:378`、`F/integration/UiFormalRemoteMount.kt:102`、`:174` | 0 组真实设置、竖持或 3D 使用 | 布局、功能模型 | 一眼（竖持）／细看（能力条件） | 协同：方向、原生捕获、输入；按真实能力写说明 |

## 动效：源码比较与待验

**可判连续时序的证据为 0 组。** 下列是源码挂载、参数及已确认的实现缺口。操作日志的点击时间包含采集等待，不能当作动画时长。

| 位置 | 原型依据 | 固定提交依据 | 类型／显著度／归属 |
|---|---|---|---|
| 引导进、换步、退场 | 整层淡入，聚光位置、尺寸、圆角过渡且可呼吸；气泡延后 120/400 ms，退场全层淡出 240 ms。`P/css/guide.css:3`、`:15`、`:20`、`:63`、`P/js/guide.js:335` | 挖孔、描边有圆角移动、脉冲，气泡已有淡升及双档延时；结束时直接置空引导，没走 240 ms 淡出。普通弹窗自身已有入退场，和引导遮罩的寿命分开。`F/guide/GuideOverlay.kt:158`、`:276`、`:311`、`:356`、`F/theme/PrototypeModal.kt:51` | 动效／细看（源码）／界面 |
| 手机三步操控示意 | 拖动轨迹、捏合指点、滚动；热区错峰及引线；「操作」聚光入场并外扩呼吸。`P/js/phone-session.js:376`、`P/css/keymap.css:201`、`:273`、`:327`、`:349`、`:382` | 源码已有移动指点、热区错峰及动态线、操作聚光入场与脉冲；不把旧台账 F45 的「固定不动」沿用为当前结论，仍待真实首进／手动重看的录屏。`F/session/RemoteOperationGuide.kt:153`、`:190`、`:272`、`:324` | 动效待验／细看／界面，真首帧协同 |
| 扫码入场、停线、结果升起 | 300 ms 淡入，2.2 s 扫描线首尾淡去，扫中停线、绿勾弹入、预览 620 ms 升起。`P/css/scan.css:3`、`:86`、`:118`、`:173` | 有入场和同周期的首尾透明度；不再用旧 F29 的「只等速移动」描述。结果时停线，勾和 Sheet 是各自弹簧，支持共享 reduced；识别、停线、出勾、升起、重扫的相对时序无连续证据。`F/scan/ScanScreen.kt:48`、`F/scan/ScanViewfinder.kt:60`、`:84`、`F/scan/ScanResultSheet.kt:66` | 动效／细看／界面；原生取景衔接协同 |
| 键位、编辑条、分段与空槽 | 键位每组 0/40/80 ms、500 ms 弹入；编辑条收放弹簧；分段滑块 620 ms，空槽呼吸 1.6 s，新槽弹入。`P/css/keymap.css:502`、`:627`、`:836`、`:849`、`P/js/motion.js:35` | 键位 420 ms、20 ms 逐键错峰；编辑条 260 ms 上下滑；选键的指示器已滑动宽度和位置，使用 280 ms；空槽呼吸 1.4 s，已填槽接 Pop。都是源码参数，未用静帧判断体感。`F/keymap/KeymapLayer.kt:87`、`F/keymap/KeymapPanel.kt:165`、`F/keymap/KeymapPicker.kt:164`、`F/theme/PrototypeIndicator.kt:34` | 动效／细看（参数）／界面 |
| 共享换页、导航、弹窗与装饰 | 前进／后退方向、页面子项错峰、Tab 图标弹跳和侧栏选中、指示器、弹窗升缩、背景慢推与扫光。`P/js/app.js:38`、`:69`、`:87`、`P/css/motion.css:100`、`:138`、`:309`、`:386`、`:453`、`:483` | 两端共享换页和普通弹窗有转场，手机按进退分向并接 Tab 图标 Pop，桌面列表按索引错峰；背景、玻璃扫光、在线点和真实数值滚入已有实现。操作面板内通往映射设置的内容整块推入／退出，原型是子项错峰。`F/phone/PhoneShell.kt:155`、`:243`、`F/desktop/DesktopShell.kt:127`、`F/desktop/DesktopDevicesPage.kt:157`、`F/theme/PrototypeModal.kt:63`、`F/theme/PrototypeRouteBackground.kt:78`、`F/theme/PrototypeRouteGlass.kt:40`、`:69`、`:91`、`F/session/RemoteOperationPanel.kt:68` | 动效／细看（源码）／界面 |
| 系统减少动态（F37） | `prefers-reduced-motion` 全局压缩时长和循环次数，选中滑块 JS 也读取；评审「动态背景」仅控制装饰。`P/css/tokens.css:134`、`P/js/motion.js:11`、`:40`、`P/css/motion.css:556` | 引导、扫码及多个共享部件读 `LocalPrototypeMotion`；Android／Windows 根未给该共享策略传系统值，默认 `reduced=false, decorations=true`，部分局部弹簧也没有读取。Compose 和原生系统实际上缩短哪些路径待实录。`F/theme/OreachMotion.kt:44`、`F/phone/PhoneShell.kt:93`、`F/desktop/DesktopApp.kt:31`、`F/session/Motion.kt:41`、`F/keymap/KeymapLayer.kt:202` | 状态缺失／一眼（系统开启后全局受影响）／协同：平台偏好与共享策略 |

## 缺证清单与复拍顺序

| 区域 | 缺证及本次能确认的边界 | 建议复拍 |
|---|---|---|
| 欢迎的其他退出路径与状态 | 两端各 1 张完成态已补；点聚光、上一步、跳过、离开中断、重启保持、手动重看均 0 组。已登录空列表不播欢迎，后注册目标可重新出计划，桌面 Esc 接跳过，两端已读接 SecretStore，均是源码结论。`P/注意事项.md:35`、`:39`、`P/js/guide.js:383`、`:401`、`F/guide/GuideRegistry.kt:501`、`F/guide/GuideOverlay.kt:241`、`F/desktop/DesktopShell.kt:98`、`F/desktop/DesktopApp.kt:23`、`F/phone/PhoneShell.kt:88`。手机原型应用内重看按钮先回主页，而规范要求有计划时就地播；补拍按规范区分有／无当前计划。 | 两端各走完成、回到去登录、跳过、点聚光、中断重启及手动重看；加浅色、手机横屏、窄桌面／125%–150% DPI，并记录边缘和滚动目标。 |
| 其他逐页引导 | **0 组**。手机登录后主页 6 步、电脑全部设备首个可见非本机行、两端设备页 6 步及不可控／有候选／等待／空或过期分支、服务器未登录 3 步／有账号最多 7 步（含无目标）、协助未登录／控制面／纯 Tailscale、手机「我的」未登录 3 步／已登录 5 步、手机操控 3 步和电脑远控 6 步均待取证。源码已见手机目标移到电源键、Android 设备详情入口不再误作观看工具；电脑首行跳过折叠组，两端协助指向真实请求，电脑第 1 步圈输入＋按钮整行。`P/js/guide.js:43`、`:59`、`:73`、`:86`、`:95`、`F/phone/PhoneDevicePage.kt:161`、`:196`、`F/desktop/DesktopDevicesPage.kt:90`、`F/phone/PhoneAssistPage.kt:136`、`F/desktop/DesktopAssistPage.kt:109`、`:153`。手机远控已改用共同已读登记且第一步显示即记（F05/F49）；桌面远控可由引导展开真控制中心（F01）。`F/session/RemoteSessionScreen.kt:244`、`F/integration/UiFormalRemoteMount.kt:176`、`F/desktop/DesktopGuide.kt:42`、`:74`、`F/desktop/DesktopRemoteWindow.kt:100`。 | 用正式根从各真实入口开始，抓有效目标、缺目标跳步与过程弹层收放；远控双端从实际首帧开始，手机另核手势和热区。 |
| 手机扫一扫 | **0 组原生相机／相册证据**。缺已登录入口、许可／拒绝后恢复、无摄像头、无效码、相册选取及取消、手电筒、重扫和返回。权限拒绝旧提示在授权恢复时清除已见接线，未用真机确认。`P/注意事项.md:22`、`:29`、`P/js/scan.js:59`、`:83`、`F/phone/PhoneScanPage.kt:10`、`:31`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:96`、`:112`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidQrCamera.kt:31`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanToolsProvider.kt:18`。电脑码两种登录态都缺且不可达。 | 用真实部署 TUI 码录取景→预览→主动确认，补拒绝及恢复、失效输入和重扫；电脑链路接通后再补两种状态、取消与真实授权。 |
| 按键映射 | **0 组选中／拖动／删除；0 组单键、其他设置、3D；0 组已填槽与真实送键**。缺实际开启后的默认层、Toast 与工具条、折叠、清空确认／取消恢复／保存、单键分类、组合 1–4 键及第五键限制、键鼠混组、禁用能力及真实震动。启用按隐藏策略收面板与 Toast（F33）、其他设置退出不入编辑（F31）、关闭 3D 时禁用基础项（F35）已见源码，夹具不覆盖这些操作。`P/js/keymap.js:116`、`:207`、`:230`、`:272`、`:304`、`F/session/RemoteOperationPanel.kt:96`、`:212`、`F/keymap/KeymapPanel.kt:260`、`:420`、`F/keymap/KeymapModels.kt:143`、`:222`、`F/session/RemoteInput.kt:144`。两侧没有多方案管理／切换／导入导出，名称铅笔是占位；不计单侧缺页。 | 先补选中、保存禁用与启用、取消恢复、各设置 UI；随后用真会话核键鼠按下／逆序释放、失焦释放、旋转、3D 区域及会话重入。 |
| 动效 | **0 组连续时序证据**；不能核启动时间、缓动、回弹、停线与收起、错峰、循环周期、系统减少动态是否生效。`P/css/guide.css:15`、`P/css/scan.css:86`、`P/css/keymap.css:502`、`P/css/tokens.css:134`；`F/guide/GuideOverlay.kt:158`、`:356`、`F/scan/ScanViewfinder.kt:60`、`F/keymap/KeymapLayer.kt:87`、`F/theme/OreachMotion.kt:44`。 | 同视口同操作，从输入前录到稳定并保留帧时间；分别录引导、扫码、键位和共享换页／弹层。扫码至少两周期再扫中；单录 Android／Windows 开启系统减少动态后的对应动作。 |

双端欢迎完成、服务器码确认交接及组合键空槽这三项新增证据有效；桌面聚光贴边、气泡排版、WASD 外沿与组合键禁用反馈仍需改 UI。即使暂不计扫码授权、原生输入等协同项，当前也未达到本区验收条件。

FAIL
