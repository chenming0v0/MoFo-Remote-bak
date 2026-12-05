# 463 · 电脑端外壳与各业务页只读审计

**主要差异：**通知红点从原型的常显标记变成待审批指示；Windows 窄窗口会压缩并截断设备工具栏；远控最小化会收起整个主窗口，无法像原型一样从设备页恢复。另有设备身份归组、默认线路卡和桌面专属入口的差异，详见下表。

- `P`：`C:/Users/HEI/Desktop/MoFo-Remote(3)`。以原型 JS、CSS 和 `注意事项.md` 为唯一对照基准。
- `R`：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`，实现源码固定取自 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`。
- `F`：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`。
- 正式路径为 Windows `Main` → `showDesktopWindow` → `DesktopRoot` → `DesktopApp`；下表按这条已挂载路径判定，不以浏览器评审状态、预览模型或历史批准替代原型。入口见 `R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/Main.kt:43`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:111`、`F/desktop/DesktopApp.kt:20`。

## 外壳、标题栏与侧栏

| 编号 | 页面 / 弹窗 / 状态 | 可见度 | 类型 | 界面 / 协同 | 原型表现 | 正式表现 |
|---|---|---|---|---|---|---|
| D01 | 电脑 · 主窗口／紧凑宽度 | 一眼 | 布局与间距 | 界面 | 桌面以 1200×760 排版，侧栏 236px，内容左右各留 44px；视口收窄时等比缩放，设备工具栏仍保留完整图标和标签。720px 规则只切换评审栏；`P/css/shell.css:153`、`P/css/shell.css:317`、`P/css/desktop.css:91`、`P/css/desktop.css:234`、`P/js/app.js:349`。 | 原生窗口按实际宽度重排，无应用侧最小宽度或紧凑断点；侧栏和内容边距仍固定。以 650dp 为例，业务内容只余约 326dp，Windows 设备的四个带文案工具均分余宽，仍是单行标签，出现截断。弹出菜单另有视口限宽、限高和翻转，不能据此认为页面也做了紧凑适配；`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:84`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:111`、`F/desktop/DesktopShell.kt:227`、`F/desktop/DesktopComponents.kt:517`、`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/DesktopDevicePage.kt:150`、`F/desktop/DesktopPopovers.kt:52`。 |
| D02 | 电脑 · 通知铃／未登录或无待审批 | 一眼 | 状态缺失 | 界面 | 铃铛右上角固定渲染红点，登录前后均有；打开通知也不会清点。7px、右 9px、上 7px，两种主题都用同一红色令牌；`P/js/desktop-shell.js:38`、`P/css/desktop.css:52`、`P/css/tokens.css:32`。 | 只有待审批数大于零时才渲染同位置的红点；计数来自有效的服务器待批请求和 Tailnet 待批请求，普通通知文字不会点亮。这里记录红点的显示条件，审批业务归 460；`F/desktop/DesktopShell.kt:181`、`F/desktop/DesktopModel.kt:548`、`F/desktop/DesktopPopovers.kt:185`。 |
| D03 | 电脑 · 通知弹层／有通知、空态 | 一眼 | 功能模型不同 | 协同（通用通知事件及时间数据源） | 「通知」下是带类别图标、正文和独立时间行的记录列表；`P/js/desktop-shell.js:118`、`P/css/desktop.css:902`。 | 常驻第一行「远程协助请求」及数量，下面是账号、连接、媒体等当前提示的去重纯文本；无记录且无待批才显示「暂无新通知」。没有原型式的类别图标和时间行；`F/desktop/DesktopPopovers.kt:185`。 |
| D04 | 电脑 · 首次进入桌面／已有可见设备 | 一眼 | 交互与动效 | 界面 | 无上次桌面选中项时，先打开第一台在线设备；都离线则打开第一台可见设备；无设备才打开「全部设备」；`P/js/desktop-shell.js:17`、`P/css/desktop.css:156`。 | 桌面模型固定初始化为「全部设备」；已有账号和设备也要再点一台才进设备页；`F/desktop/DesktopModel.kt:281`、`F/desktop/DesktopShell.kt:104`、`F/desktop/DesktopModel.kt:476`。 |
| D05 | 电脑 · 全局操作反馈 | 一眼 | 布局与间距 | 界面 | 提示条贴主窗口底部居中，距底 36px；`P/js/core.js:150`、`P/css/components.css:397`、`P/css/components.css:416`。 | 提示组合由根容器从顶部放置；`DToast` 只填满宽度，其内部底部对齐不等于窗口底部对齐。触发刷新、复制或未接入提示时，反馈出现在窗口顶部；`F/desktop/DesktopShell.kt:80`、`F/desktop/DesktopShell.kt:124`、`F/desktop/DesktopComponents.kt:501`。 |
| D06 | 电脑 · 更多菜单／点击普通操作项 | 细看 | 交互与动效 | 界面 | 除明确保留的项目外，点弹出菜单项先收起，再执行；「帮助与反馈」「检查更新」、设备「刷新」等都遵循此规则；`P/js/app.js:319`、`P/js/desktop-shell.js:153`、`P/js/desktop-shell.js:169`、`P/css/desktop.css:837`。 | 打开弹窗、导航等会清掉弹层；仅报未接入的主菜单项、设备刷新等回调不清弹层，提示或刷新后菜单仍在；`F/desktop/DesktopPopovers.kt:89`、`F/desktop/DesktopPopovers.kt:231`、`F/desktop/DesktopPopovers.kt:255`、`F/desktop/DesktopModel.kt:484`、`F/desktop/DesktopModel.kt:552`。 |
| D07 | 电脑 · 标题栏四个业务按钮／悬停 | 细看 | 状态缺失 | 界面 | 悬停可读「手机作副屏」「通知」「账号」「菜单」；`P/js/desktop-shell.js:38`、`P/css/desktop.css:38`。 | 通用标题按钮收到 `title` 却未渲染提示；独立账号按钮也没有同类提示。悬停无法靠文字识别这些图标；`F/desktop/DesktopShell.kt:181`、`F/desktop/DesktopShell.kt:186`、`F/desktop/DesktopShell.kt:211`。 |
| D08 | 电脑 · 标题栏账号入口／登录前后 | 细看 | 图标 | 界面 | 未登录是无底的 20px 人形线稿；登录后是无来源外圈的 24px 圆头像；`P/js/desktop-shell.js:38`、`P/css/desktop.css:62`。 | 未登录变成灰底圆形占位头像，内侧人形图标缩至 12dp；登录后头像外圈随来源变色。账号菜单内容不在本项；`F/desktop/DesktopShell.kt:151`、`F/desktop/DesktopShell.kt:186`、`F/theme/PrototypeImages.kt:59`。 |
| D09 | 电脑 · 标题栏及设备锚点菜单／深浅主题 | 细看 | 颜色与样式 | 界面 | 菜单用描边加外投影与背景分层，浅色有单独的投影规格；`P/js/desktop-shell.js:187`、`P/css/desktop.css:813`、`P/css/desktop.css:825`。 | 锚点菜单只有底色、圆角和边框，无外投影；这里不含另有投影的居中模态弹窗；`F/desktop/DesktopPopovers.kt:64`、`F/theme/PrototypeModal.kt:95`。 |
| D10 | 电脑 · 侧栏切页／长列表返回 | 细看 | 交互与动效 | 界面 | 按视图记忆内容区滚动位置，切去别页再回来恢复原位；`P/js/app.js:16`、`P/js/app.js:54`、`P/css/shell.css:205`。 | 页面分支各自使用组合内的滚动状态，没有按视图恢复的位置记录；例如从已滚动的设备列表切去设置再返回，列表分支会重建；`F/desktop/DesktopShell.kt:104`、`F/desktop/DesktopComponents.kt:517`。 |

## 全部设备

| 编号 | 页面 / 弹窗 / 状态 | 可见度 | 类型 | 界面 / 协同 | 原型表现 | 正式表现 |
|---|---|---|---|---|---|---|
| D11 | 电脑 · 全部设备／同一设备绑定多个账号 | 一眼 | 功能模型不同 | 协同（跨来源的可信设备身份关联） | 一台物理设备一行，可并列显示已登录来源的标签；设备主页面按同一设备统计绑定账号，详情列出各来源；`P/js/core.js:128`、`P/js/desktop-pages.js:24`、`P/js/desktop-pages.js:67`、`P/css/desktop.css:296`、`P/注意事项.md:183`。 | 按账号来源和设备 ID 投影为独立条目，每条只有一个 `via`；同机在多个来源注册后可出现多行，单行详情只能展示该来源。不能靠同名在界面层安全合并；`F/integration/UiProjection.kt:20`、`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicesPage.kt:36`、`F/desktop/business/DesktopDeviceDialogs.kt:50`。 |
| D12 | 电脑 · 全部设备／Tailnet 设备及移动设备分组 | 一眼 | 状态缺失 | 协同（Tailnet 节点平台类型需要引擎或可信元数据提供） | 设备具有电脑或 Android 归属，手机和平板进「手机与平板」，按设备类型使用相应图标和工具；`P/js/data.js:97`、`P/js/desktop-pages.js:24`、`P/js/desktop-pages.js:104`、`P/css/desktop.css:213`、`P/注意事项.md:15`。 | Tailnet 节点统一投影为未知系统，进入新增的「其他设备」组，用通用图标。即使节点实际是 Android，也会看到非 Android 的工具栏和快速启动；还会被「手机作副屏」的 Android 筛选排除。已明确标注为 Android 的账号设备仍使用正确布局；`F/integration/UiProjection.kt:26`、`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicesPage.kt:85`、`F/desktop/DesktopDevicesPage.kt:195`、`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/DesktopPopovers.kt:139`。 |
| D13 | 电脑 · 全部设备／已登录、列表为空 | 一眼 | 交互与动效 | 界面 | 空态仅按可见设备数量分支，空列表展示「登录后，你名下的设备会出现在这里」和「去登录」；`P/js/desktop-pages.js:86`、`P/css/pages.css:204`、`P/注意事项.md:185`。 | 未登录空态保持相同；已登录空态改成「设备列表暂时为空，可刷新或检查其他设备的登录状态」，主按钮为「刷新设备」并触发刷新；`F/desktop/DesktopDevicesPage.kt:208`、`F/desktop/DesktopDevicesPage.kt:233`。 |
| D14 | 电脑 · 全部设备及详情／离线设备 | 细看 | 状态缺失 | 协同（设备状态源未提供最近在线时间） | 有最近在线时间时，行尾和详情副标题显示相对时间；无时间时才回退「离线」；`P/js/desktop-pages.js:67`、`P/js/page-device.js:128`、`P/css/desktop.css:550`。 | 界面有 `seen` 回退分支，但正式投影未填该字段；当前设备数据只有在线标记和租约截止时间，离线条目实际只写「离线」；`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicesPage.kt:181`、`F/desktop/business/DesktopDeviceDialogs.kt:54`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Devices.kt:7`。 |
| D15 | 电脑 · 全部设备／本机行 | 细看 | 文案 | 界面 | 有可见设备时，本机行有「本机」标签及绿色「在线」；`P/js/desktop-pages.js:101`、`P/css/desktop.css:550`。 | 保留本机标签，行尾用「引擎已就绪／引擎未就绪」，取决于是否有引擎信息。显示语义从设备在线变为引擎就绪；`F/desktop/DesktopDevicesPage.kt:132`、`F/desktop/DesktopDevicesPage.kt:151`、`F/desktop/DesktopModel.kt:364`。 |
| D16 | 电脑 · 全部设备／服务器列表有下一页 | 细看 | 多/少了控件 | 界面 | 展示当前账号下的完整设备分组，没有续页按钮；`P/js/desktop-pages.js:101`、`P/css/desktop.css:515`。 | 对每个带下一页游标的服务器，在列表末尾显示「加载更多设备」；这是接真实分页后新增的可达入口；`F/desktop/DesktopDevicesPage.kt:99`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:289`。 |

## 设备主页面、详情与工具

| 编号 | 页面 / 弹窗 / 状态 | 可见度 | 类型 | 界面 / 协同 | 原型表现 | 正式表现 |
|---|---|---|---|---|---|---|
| D17 | 电脑 · 设备主页面及列表／其他设备正在控制目标 | 一眼 | 状态缺失 | 协同（目标端会话可见性及有权限的断开接口） | 侧栏有连接数角标，列表标「被控中」；设备页可展开查看本机和其他控制方、线路及计时，可逐条或全部断开并二次确认；`P/js/desktop-shell.js:73`、`P/js/desktop-pages.js:67`、`P/js/session.js:144`、`P/js/session.js:304`、`P/css/remote.css:4`。 | 侧栏及列表只从本机匹配的宿主授权投影角标，不能看到另一台设备上的第三方控制方；设备页横幅仅按本机作为客户端的会话渲染，没有其他控制方的明细或断开入口。本机会话回到设备页的窗口路径见 D40；`F/desktop/DesktopModel.kt:468`、`F/desktop/DesktopShell.kt:354`、`F/desktop/DesktopDevicesPage.kt:157`、`F/desktop/DesktopDevicePage.kt:67`、`F/desktop/DesktopDevicePage.kt:166`。 |
| D18 | 电脑 · 设备主页面／有缩略画面 | 一眼 | 状态缺失 | 协同（正式设备缩略图来源及投影） | 区分有桌面预览与无预览：前者用示意桌面，后者用默认图，两者都占同一横向画面；`P/js/pages.js:25`、`P/js/desktop-pages.js:59`、`P/css/pages.css:132`、`P/css/desktop.css:312`。 | `DArt` 有桌面示意画分支，但正式设备投影从不设置 `shot`，产品设备页实际进入默认图分支；`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopModel.kt:41`、`F/desktop/DesktopDevicePage.kt:123`、`F/desktop/DesktopComponents.kt:475`。 |
| D19 | 电脑 · 设备主页面／快速启动与应用管理 | 一眼 | 功能模型不同 | 协同（远程应用目录及启动接口） | 「添加应用」打开可多选的应用列表，确认后会在快速启动区生成卡片；有卡片时还显示「应用管理」。原型展示选择和入列，不等于已能启动远端应用；`P/js/desktop-pages.js:42`、`P/js/desktop-pages.js:237`、`P/js/desktop-pages.js:281`、`P/css/desktop.css:418`。 | 「添加应用」可打开弹层，但只有「远程应用列表与启动接口当前尚未接入」和关闭按钮；正式 `apps` 没有填充入口，应用管理和卡片状态随之不可达；`F/desktop/DesktopDevicePage.kt:236`、`F/desktop/business/DesktopDeviceDialogs.kt:131`、`F/desktop/DesktopModel.kt:333`。 |
| D20 | 电脑 · 设备工具栏及更多工具／在线设备 | 一眼 | 功能模型不同 | 协同（文件传输、终端的正式工作流和引擎接入） | 文件传输、终端与观看模式都有各自的选线路入口；重启、端口映射、远程开关机只做原型提示；`P/js/desktop-pages.js:34`、`P/js/desktop-pages.js:215`、`P/js/desktop-pages.js:271`、`P/css/desktop.css:360`。 | 工具栏和更多工具保留名称，只有观看模式进入选线；文件传输及终端点下后直接报尚未接入。本项只计桌面工具入口分流，选线内容归 461；`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/business/DesktopDeviceDialogs.kt:96`、`F/integration/UiActions.kt:161`。 |
| D21 | 电脑 · 设备主页面／在线但未允许共享 | 一眼 | 状态缺失 | 协同（设备接受会话与屏幕共享权限须分别投影） | 「没有允许屏幕共享」是独立设备状态；点画面及走同一连接入口的工具都先检查离线和共享状态；`P/js/desktop-pages.js:24`、`P/js/page-device.js:155`、`P/css/desktop.css:335`。 | 账号设备用“不接受会话”推导“未允许屏幕共享”，Tailnet 则固定不报无共享；这不是独立的屏幕共享权限。在线账号设备即使因该条件显示无共享遮罩，工具栏「观看模式」仍可打开选线路弹窗；`F/integration/UiProjection.kt:20`、`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/DesktopDevicePage.kt:101`。 |
| D22 | 电脑 · 设备主页面／标题与账号栏 | 一眼 | 布局与间距 | 界面 | 「更多」紧跟设备名；下一行从左到右显示「绑定了 N 个账号」和来源标签，空间不足时可换行；`P/js/desktop-pages.js:52`、`P/css/desktop.css:260`、`P/css/desktop.css:296`。 | 设备名占余宽，把「更多」推到内容右侧；下一行左侧改为设备 ID，标签放在右端，无绑定数量也无换行容器；`F/desktop/DesktopDevicePage.kt:45`、`F/desktop/DesktopDevicePage.kt:62`、`F/desktop/DesktopDevicesPage.kt:36`。 |
| D23 | 电脑 · 设备菜单与详情／重命名、删除 | 细看 | 功能模型不同 | 界面（正式账号操作已接入） | 更多里有刷新、详情、重命名、删除；重命名和删除是提示占位，详情有重命名和完成；`P/js/desktop-shell.js:169`、`P/js/page-device.js:128`、`P/js/modal-misc.js:145`、`P/css/desktop.css:837`。 | 源账号适用时可进真实重命名表单；可撤销注册时，菜单及详情额外提供删除确认，列设备、来源、账号及撤销影响。Tailnet 不允许重命名或撤销此类账号注册；`F/desktop/DesktopPopovers.kt:255`、`F/desktop/business/DesktopDeviceDialogs.kt:67`、`F/desktop/business/DesktopDeviceRevocation.kt:42`、`F/integration/UiDeviceRevocation.kt:26`。 |
| D24 | 电脑 · 设备详情／ID 或 Tailnet IP | 细看 | 多/少了控件 | 界面 | ID 是静态信息行；IP 形态的 ID 标签切为「Tailnet IP」，其他为「设备 ID」；`P/js/page-device.js:128`、`P/css/components.css:374`。 | 固定标「设备 ID」，有值时在信息行下额外显示「复制设备 ID」，接系统剪贴板；`F/desktop/business/DesktopDeviceDialogs.kt:50`、`F/desktop/business/DesktopServerDialogs.kt:18`。 |
| D25 | 电脑 · 更多工具弹窗／列表密度 | 细看 | 布局与间距 | 界面 | 七项使用最小 66px 的列表行，行间有细分隔；`P/js/desktop-pages.js:215`、`P/css/components.css:61`、`P/css/components.css:78`。 | 七项固定为 52dp，未绘制相邻工具分隔线，列表整体更短、更密；`F/desktop/business/DesktopDeviceDialogs.kt:103`。 |
| D26 | 电脑 · 设备主页面／离线画面 | 细看 | 颜色与样式 | 界面 | 离线图同时降饱和与压暗，叠加状态遮罩；`P/js/desktop-pages.js:30`、`P/css/desktop.css:330`、`P/css/desktop.css:355`。 | 正式默认图只叠黑色压暗层，再叠状态遮罩，没有降饱和处理；`F/desktop/DesktopDevicePage.kt:123`、`F/theme/PrototypeImages.kt:39`。 |

## 远程协助与收藏设备

| 编号 | 页面 / 弹窗 / 状态 | 可见度 | 类型 | 界面 / 协同 | 原型表现 | 正式表现 |
|---|---|---|---|---|---|---|
| D27 | 电脑 · 远程协助／本设备已注册 | 一眼 | 布局与间距 | 界面 | 上方「本设备」卡正文为横排三列：本设备 ID、验证码及图标操作、「复制并分享」，下方一句状态说明；`P/js/desktop-pages.js:119`、`P/css/desktop.css:566`、`P/css/desktop.css:606`。 | 改成整宽的 ID 子卡，下一行左侧说明、右侧「复制设备 ID」；再向下挂载来源开关、ID 和请求入口，明显拉高本设备卡。这项仅计桌面排布；验证码、监听分账号、复制内容和审批模型由 460 计；`F/desktop/DesktopAssistPage.kt:44`、`F/desktop/DesktopAssistPage.kt:70`、`F/desktop/DesktopAssistPage.kt:97`、`F/desktop/business/DesktopApprovalDialogs.kt:73`。 |
| D28 | 电脑 · 远程协助／多条最近连接 | 一眼 | 布局与间距 | 界面 | ID 胶囊在内容区内自动换行，星标、ID、删除同在一枚胶囊内；`P/js/desktop-pages.js:142`、`P/css/desktop.css:675`。 | 胶囊只有一个横向滚动行，缩窄窗口或积累多条记录后，后面的条目要横向滚动才能看到；`F/desktop/DesktopAssistPage.kt:133`、`F/desktop/DesktopAssistPage.kt:149`、`F/desktop/DesktopComponents.kt:603`。 |
| D29 | 电脑 · 远程协助／点击最近连接 ID | 细看 | 交互与动效 | 界面 | 点胶囊中间的 ID 只回填伙伴输入框，仍需再点连接；`P/js/desktop-pages.js:143`、`P/js/desktop-pages.js:303`、`P/css/desktop.css:681`。 | 点 ID 跳过回填，直接弹出该设备的选线路界面。这里计桌面点击结果，不重复计收藏数据模型或选线弹窗；`F/desktop/DesktopAssistPage.kt:165`、`F/desktop/DesktopAssistPage.kt:179`。 |
| D30 | 电脑 · 收藏设备／页头添加入口 | 细看 | 图标 | 界面 | 页头「添加收藏设备」带加号；`P/js/desktop-pages.js:157`、`P/css/desktop.css:252`。 | 专页、空态和添加按钮都在，页头按钮为纯文字。添加弹窗中验证码与账号字段的变化属于 460 的共用收藏模型，不再计一项；`F/desktop/DesktopDevicesPage.kt:254`、`F/desktop/business/DesktopLibraryDialogs.kt:29`。 |

## 服务器页

| 编号 | 页面 / 弹窗 / 状态 | 可见度 | 类型 | 界面 / 协同 | 原型表现 | 正式表现 |
|---|---|---|---|---|---|---|
| D31 | 电脑 · 服务器首页及侧栏／未登录、引擎已就绪 | 一眼 | 状态缺失 | 界面 | 未登录且没有可用账号线路时，首页显示「暂无可用线路／去登录」，侧栏「线路与登录」行末是「未登录」；`P/js/page-servers.js:31`、`P/js/desktop-shell.js:82`、`P/css/route.css:221`、`P/css/desktop.css:203`。 | 原生引擎的 `direct_udp` 能力会生成可用的手动邀请直连项，`currentLine()` 把它送进首页和侧栏。首页可显示「Ornova 直连」，且来源标签把非官方、非自建的项兜底标成 **Tailscale**；侧栏也会用「超时」代替「未登录」。这项只计首页和侧栏显示，不计线路选择规则；`R/engine/core/src/lib.rs:179`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Routes.kt:31`、`F/desktop/DesktopModel.kt:434`、`F/desktop/DesktopServersPage.kt:83`、`F/desktop/DesktopServersPage.kt:127`、`F/desktop/DesktopShell.kt:246`、`F/desktop/DesktopComponents.kt:318`。 |
| D32 | 电脑 · 服务器首页／默认线路卡显示线路时 | 一眼 | 状态缺失 | 协同（真实延迟采样历史） | 卡上有「实时」、延迟数字及「流畅／一般／较差」，卡底有按线路更新的延迟趋势；`P/js/page-servers.js:10`、`P/js/page-servers.js:26`、`P/js/page-servers.js:44`、`P/css/route.css:72`、`P/css/route.css:118`。 | 卡仍有背景、玻璃层、延迟位置和切换入口；右上及数字旁改为测量状态标签，没有趋势折线。数据投影取最新匹配样本，没有给首页提供采样序列；`F/desktop/DesktopServersPage.kt:96`、`F/desktop/DesktopServersPage.kt:127`、`F/desktop/DesktopServersPage.kt:151`、`F/integration/UiProjection.kt:33`。 |
| D33 | 电脑 · 服务器首页／我的服务器在线与异常 | 细看 | 状态缺失 | 协同（明确的服务健康状态；行尾样式可独立） | 已登录服务器用「中继可用／仅打洞／离线」和行尾信号格＋延迟；离线固定显示「超时」；`P/js/page-servers.js:83`、`P/js/core.js:85`、`P/css/route.css:235`。 | 已登录但 `online` 未确认时写「状态待确认」，行尾统一为「HTTPS · 测速状态」或「HTTPS · 待测速」，无信号格。现有 `online` 投影基于注册仍可用且没有服务提示，不等于独立的探活结论；`F/desktop/DesktopServersPage.kt:224`、`F/desktop/DesktopServersPage.kt:251`、`F/integration/UiModelProjection.kt:9`。 |
| D34 | 电脑 · 服务器首页／添加服务器行 | 细看 | 文案 | 界面 | 说明指出地址和证书指纹由部署 TUI 输出；共用页面模板还带「或扫码」，但桌面引导和实际添加弹窗无扫码入口；`P/js/page-servers.js:94`、`P/js/modal-auth.js:67`、`P/css/components.css:138`、`P/注意事项.md:83`。 | 行副标题简化成「粘贴服务器地址和证书指纹」，不再告诉用户从哪里取得凭证。本项只计 TUI 来源提示，不把无扫码算作桌面缺口；`F/desktop/DesktopServersPage.kt:264`。 |

## 设置页与桌面专属入口

| 编号 | 页面 / 弹窗 / 状态 | 可见度 | 类型 | 界面 / 协同 | 原型表现 | 正式表现 |
|---|---|---|---|---|---|---|
| D35 | 电脑 · 设置／常规、线路开关 | 一眼 | 功能模型不同 | 协同（产品更新器、定时测速、按偏好控制引擎中继） | 自动更新、自动测速、自动改走中继均切换可见开关状态；自动测速介绍「每 4 秒测一次各线路延迟」；`P/js/desktop-pages.js:173`、`P/js/desktop-pages.js:185`、`P/js/desktop-pages.js:341`、`P/css/desktop.css:749`、`P/注意事项.md:256`。 | 三项仍显示可点开关，但点击不会保存或翻转，运行时返回「此平台设置当前尚未接入」；测速行也明写尚未接入。这里计设置页开关，不重复记 461 的线路弹窗及测速；`F/desktop/DesktopSettingsPage.kt:55`、`F/desktop/DesktopSettingsPage.kt:68`、`F/desktop/DesktopModel.kt:333`、`F/integration/UiActions.kt:161`。 |
| D36 | 电脑 · 设置／安全开关 | 一眼 | 功能模型不同 | 协同（被控端锁屏、静音与显示隐私的策略接入） | 自动锁屏、被控端静音、防窥模式可分别切换；证书指纹提醒是始终开启项；`P/js/desktop-pages.js:198`、`P/js/desktop-pages.js:341`、`P/css/components.css:319`。 | 前三项看似可用，点击后状态不变并回报未接入；自动锁屏也不再默认显示开启。指纹提醒仍锁定为开启。这里计设置页全局开关，不计 464 的会话内安全控件；`F/desktop/DesktopSettingsPage.kt:82`、`F/desktop/DesktopModel.kt:333`、`F/integration/UiActions.kt:161`。 |
| D37 | 电脑 · 设置／开机启动和防休眠 | 细看 | 多/少了控件 | 界面（Windows 系统设置已接入） | 两行始终是简单的「开／关」和开关；防休眠解释「休眠后无法被远控，建议开启」；`P/js/desktop-pages.js:185`、`P/css/desktop.css:749`。 | 两行由 Windows 实际状态驱动，增加「处理中…」「不可用」「未确认」、错误说明和「刷新」；防休眠明确是应用运行期间阻止空闲休眠，仍可手动休眠。正式正常启动注入平台实现，不能拿诊断或预览的默认不可用状态代替；`F/desktop/DesktopSettingsPage.kt:55`、`F/desktop/DesktopSettingsPage.kt:103`、`F/desktop/DesktopSystemSettings.kt:66`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/settings/WindowsSystemSettings.kt:39`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/settings/WindowsSystemSettings.kt:106`。 |
| D38 | 电脑 · 设置／关于版本 | 细看 | 文案 | 界面 | 「版本」显示辰夕易达应用版本及许可证，右侧「检查更新」；`P/js/desktop-pages.js:204`、`P/css/desktop.css:749`。 | 「版本」改为引擎版本或「引擎未加载」；平台窗口标题已有产品版本来源，但关于页未展示。本项比较版本对象，不比较样例数字；`F/desktop/DesktopSettingsPage.kt:88`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:114`。 |
| D39 | 电脑 · 手机作副屏／有可见在线 Android 设备 | 一眼 | 功能模型不同 | 协同（Windows 扩展显示、终端连接与触控回传接入） | 标题下解释同账号手机或平板可作为触控副屏；在线组叫「可连接设备」，行尾「可连接」，点击给出演示成功反馈；离线留在「其他设备」；`P/js/desktop-shell.js:104`、`P/js/desktop-shell.js:201`、`P/css/desktop.css:874`。 | 开场说明改为「副屏连接当前尚未接入」；在线组及行尾只写「在线」，点在线设备报未接入，无副屏启动接线。空列表、离线分组和「布局方向」入口均保留；Tailnet 设备类型问题已计 D12；`F/desktop/DesktopPopovers.kt:139`、`F/desktop/DesktopPopovers.kt:165`、`F/integration/UiActions.kt:161`。 |

## 窗口状态与恢复入口

| 编号 | 页面 / 弹窗 / 状态 | 可见度 | 类型 | 界面 / 协同 | 原型表现 | 正式表现 |
|---|---|---|---|---|---|---|
| D40 | 电脑 · 主窗口／远控最小化后的恢复 | 一眼 | 功能模型不同 | 协同（平台须区分主窗口可见性与会话呈现状态） | 最小化只隐藏远控层，主窗口保留；可见的自有设备会跳回设备页，画面覆层显示「已建立远程连接／显示远控窗口」，点击恢复原会话。没有设备页可落的伙伴会话留在原页，没有桌面底部恢复卡；`P/js/session.js:69`、`P/js/session.js:243`、`P/js/desktop-pages.js:24`、`P/css/remote.css:146`、`P/注意事项.md:113`。 | 正式远控挂载在同一个 Windows 主窗口内。远控最小化调用平台 `WindowState.isMinimized`，整个主窗口一起最小化；没有调用桌面模型那条“隐藏会话、露出设备页”的分支。从系统任务栏恢复的是原窗口及其会话层。源码里的 `RemotePipCard` 也在被收起的同一窗口里，不是主页面底部可点击的小窗；设备页的恢复覆层虽有代码，没有这条正式最小化路径可达；`F/desktop/DesktopShell.kt:121`、`F/desktop/DesktopModel.kt:586`、`F/desktop/DesktopRemoteWindow.kt:44`、`F/desktop/DesktopRemoteWindow.kt:85`、`F/integration/UiFormalRemoteMount.kt:117`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:10`。 |

## 已检查覆盖与去重

- **外壳和主题：**标题标识、右侧四按钮顺序、窗口按钮、三组树形侧栏、底部设置、点击外部及 Escape 退出弹层均已核对。深浅主题的侧栏和内容底色一致；正常桌面设置入口提供浅色、深色。正式主窗口的最小化、最大化／还原和关闭接原生窗口；原型主窗这三个是示意控件。锚点菜单会在正式窗口尺寸变化时收起，重开按可见视口定位；`P/js/desktop-shell.js:47`、`P/css/desktop.css:3`、`F/desktop/DesktopComponents.kt:95`、`F/desktop/DesktopShell.kt:80`、`F/desktop/DesktopShell.kt:198`、`F/desktop/business/DesktopBusinessRules.kt:26`。
- **设备和右键：**核对了未登录、已登录空列表、在线、离线、无共享、分组折叠、行尾详情、引导条关闭及「如何添加设备」。原型账号筛选只在手机「我的设备」挂载；桌面两边都没有账号筛选或单独的业务右键菜单，「更多」是设备页锚点。明确识别为 Android 的手机和平板与电脑同宽、同为 16:9，竖图裁进横向画面，不是窄竖卡；`P/js/pages.js:57`、`P/js/desktop-pages.js:52`、`P/js/desktop-pages.js:86`、`P/css/desktop.css:312`、`F/desktop/DesktopDevicesPage.kt:52`、`F/desktop/DesktopDevicePage.kt:62`、`F/desktop/DesktopDevicePage.kt:101`。
- **协助和收藏：**核对了未登录、账号已登录但未注册、已注册、监听关闭、仅 Tailnet、最近连接空／非空及收藏添加／取消。伙伴说明从「通过伙伴设备的【设备 ID】及【验证码】发起远程控制」变为「选择伙伴所在账号，通过设备 ID 发起请求」；仅 Tailnet 从“没有设备 ID”提示变为节点身份和监听说明；添加收藏从可选验证码改为选已登录账号。这些是 460 的验证码、监听、审批及最近／收藏业务的桌面佐证，不另编号；`P/js/desktop-pages.js:119`、`P/js/desktop-pages.js:251`、`P/注意事项.md:205`、`F/desktop/DesktopAssistPage.kt:62`、`F/desktop/DesktopAssistPage.kt:110`、`F/desktop/DesktopAssistModal.kt:17`、`F/desktop/business/DesktopLibraryDialogs.kt:29`。
- **服务器、设置和弹层：**核对默认卡空／有线路、官方和 Tailscale 登录行、自建服务器分支、设置四标签及各入口。「如何添加设备」保留三步和底部说明，「开源与许可」保留正文和关闭入口。登录、账号菜单内容、显示身份及服务器详情归 462；默认线路和设备选线、连接进度、失败和重选归 461；首次引导、重看流程及纯动效归 465；`P/js/desktop-pages.js:173`、`P/js/desktop-pages.js:259`、`P/js/modal-misc.js:116`、`F/desktop/DesktopModals.kt:49`、`F/desktop/DesktopModals.kt:236`、`F/desktop/DesktopModals.kt:262`。
- **底部小窗：**原型右下角 `.ps-pip` 只由手机渲染器挂载；桌面控制中心的「小窗模式」只切换选中值，没有桌面小窗渲染分支。正式 Windows 也未提供 `enterPip`。因此不计“缺底部小窗”一项；D40 只计主窗口与设备页的恢复路径，远控窗内部控件及会话能力归 464；`P/js/phone-session.js:399`、`P/js/phone-session.js:410`、`P/js/session.js:69`、`P/js/session.js:218`、`P/js/session.js:269`、`P/css/remote.css:1026`、`F/integration/UiRemotePlatform.kt:21`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:10`。

## 不能静态确认

- 不同 Windows DPI、字体和系统最小跟踪尺寸下，具体从多窄开始截字，以及弹层在极小窗口中的实测边界。D01 的 650dp 是源码尺寸推算，不是截图测量。
- 窗口最小化期间媒体是否持续送帧、任务栏还原的焦点时序，以及真实服务或硬件上延迟、通知、权限和系统设置状态出现的频率。本文确认的是显示条件、动作去向和平台挂载。

全程使用只读源码与 Git 查询；未运行应用、媒体或测试，未写本地报告。
