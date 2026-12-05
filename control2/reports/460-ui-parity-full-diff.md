# 460 · 辰夕易达界面原型与正式实现差异总清单

| 审计区域 | 差异合计 | 只改界面 | 需要后端／引擎／平台配合 |
| --- | ---: | ---: | ---: |
| A · 手机主页四页／共用协助 | 47 | 34 | 13 |
| B · 设备详情／共用线路与连接 | 42 | 28 | 14 |
| C · 登录、服务器信任与账号 | 43 | 30 | 13 |
| D · 电脑端外壳与业务页 | 30 | 24 | 6 |
| E · 手机与电脑远控中界面 | 39 | 13 | 26 |
| F · 首次引导、扫一扫、按键映射与动效 | 47 | 35 | 12 |
| **合计** | **248** | **164** | **84** |

**基准**：原型 HTML/CSS/JS 与《注意事项》共同作为准绳；正式源码固定在 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`，沿 Android `MainActivity → PhoneApp → PhoneShell` 和 Windows `DesktopWindow → DesktopRoot → DesktopApp` 的已挂载路径查证。

**计数**：一条对应一个可独立核对的用户差异。同一业务缺口在多页或双端的表现合并，保留各处证据；不同控件入口、状态或逐步引导文案在可独立验收时分列。严重程度是用户察觉度，不是安全等级。记录正式版新增的可达功能，不把旧报告的「已批准」当成对齐。

**分类**：「只改界面」能在现有可信数据、动作或端内 UI 状态上完成，不需改协议或引擎；「协同」表示完整还原需调整后端、引擎、共享业务契约或系统能力，表中写明依赖。涉及真实授权、认证或资源释放时，不把原型里的模拟成功当成正式成功。

**重点：远程协助的协议差异（A15–A25）**。原型展示九位分组数字 ID 加六字符验证码；正式是与公钥绑定的 64 个十六进制字符（32 字节设备身份），按来源查询并由接收方明确批准。桌面增加每来源监听、单独「复制设备 ID」与「协助请求 · N」；手机保留 ID 复制图标并新增「查看协助请求」。这套授权模型不能靠替换控件或截短 ID 对齐；文案和无操作的刷新键另列为界面项。

### 路径前缀

每条的 `前缀/路径:行号` 按下列绝对根展开；实现列优先列可见 Kotlin 渲染，再列必要的数据或引擎依据。

- `P`：`C:/Users/HEI/Desktop/MoFo-Remote(3)`
- `F`：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`
- `R`：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`
- `D`：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain`
- `A`：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android`
- `W`：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop`

## 一、只改界面就能修

### A · 手机主页四页／共用协助

#### 手机外壳

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | 手机 · 外壳／横屏与紧凑窗口 | 一眼能看出来 | 布局与间距 | 界面：按正式视口调整首页布局；远控必须自动横屏的方向策略另见 E21。 | 四页主页维持竖构图，窄视口等比缩放；手机横构图只用于前台远控；`P/js/app.js:19`、`P/js/app.js:349`、`P/css/shell.css:99`、`P/css/remote.css:192` | Android 可横屏、可调窗口；主页仍是单列加全宽底栏，内容按窗口展宽至最多 760 dp。紧凑时保留控件尺寸、缩小可滚动区域，不等比收拢；`F/phone/PhoneShell.kt:126`、`F/phone/PhoneShell.kt:187`、`F/phone/PhoneComponents.kt:389`、`R/androidApp/src/main/AndroidManifest.xml:23` |
| A02 | 手机 · 外壳／权限或服务提示 | 一眼能看出来 | 布局与间距 | 界面：在 Android 界面壳调整提示位置、关闭与设置入口，保留系统授权动作。 | 普通提示以叠加提示条呈现，不挤占页面高度；`P/js/core.js:150`、`P/css/components.css:396` | 例如拒绝通知权限后，主页上方出现另占高度的原生提示和系统设置按钮；该提示没有就地关闭入口，紧凑横屏也会压缩页面区域；`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/permissions/SessionPermissions.kt:38`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:58`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:98`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:120` |
| A03 | 手机 · 外壳／切页返回 | 仔细看才发现 | 交互与动效 | 界面（按页保存滚动位置） | 按页面键记住 `scrollTop`，切去另一页再回来恢复原位置；`P/js/app.js:16`、`P/js/app.js:69` | 滚动状态属于各页的组合，外壳没有按页保存、恢复；页面离场后再切回会重建滚动状态；`F/phone/PhoneShell.kt:133`、`F/phone/PhoneComponents.kt:391` |
| A04 | 手机 · 外壳／浅深主题与系统栏 | 仔细看才发现 | 颜色与样式 | 界面：Android 界面壳同步应用主题，保留系统状态栏和手势区。 | 主题同时作用于页顶背景、状态区文字、导航和底部指示；`P/js/app.js:20`、`P/js/app.js:143`、`P/css/shell.css:108`、`P/css/shell.css:139`、`P/css/tokens.css:55` | 应用内主题只包住 Compose 内容；系统栏由 Android 单独配置，宿主把系统栏和输入法留白排在 Compose 外，切换应用外观没有同步设置系统栏明暗。这里比对主题联动，不要求绘制模拟时钟或手势条；`F/phone/PhoneShell.kt:81`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:41`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:107`、`R/androidApp/src/main/res/values/styles.xml:4` |

#### 我的设备

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| A08 | 手机 · 我的设备／已有设备的页尾 | 一眼能看出来 | 多/少了控件 | 界面（去掉或迁移显式入口可单做；保留现有设备同步） | 有设备时只显示筛选、在线／离线分组；筛选无命中只显示提示；`P/js/pages.js:57`、`P/js/pages.js:75`、`P/css/pages.css:4` | 一旦已登录且总列表非空，页尾多出「刷新设备」，选中来源无命中时也出现。动作刷新服务器账号与设备列表，不直接刷新 Tailnet；`F/phone/PhoneDevicesPage.kt:64`、`F/integration/UiActions.kt:29`、`F/integration/UiRuntime.kt:121` |
| A09 | 手机 · 我的设备／登录后全空的按钮 | 一眼能看出来 | 多/少了控件 | 界面（空态 CTA 独立于 A08） | 总设备数为零就显示白色「去登录」，仍可添加另一来源；没有已登录专属刷新按钮；`P/js/pages.js:63`、`P/css/pages.css:225`、`P/css/pages.css:259` | 登录后全空时，同一位置改成「刷新设备」，账号忙时禁用；点击刷新而非打开登录选择；`F/phone/PhoneDevicesPage.kt:83`、`F/phone/PhoneDevicesPage.kt:111` |
| A10 | 手机 · 我的设备／有下一页 | 一眼能看出来 | 多/少了控件 | 界面（可改为随滚动续载；仍需消费现有服务端游标） | 主页没有按账号排列的分页按钮；`P/js/pages.js:75`、`P/css/pages.css:21` | 每个 `nextCursor` 非空的配置都追加「加载更多 · 服务器名」，未跟随当前来源筛选。按钮对应真实翻页，不能连分页能力一起删除；`F/phone/PhoneDevicesPage.kt:71`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:289` |
| A11 | 手机 · 我的设备／登录后全空的说明 | 仔细看才发现 | 文案 | 界面（独立于空态按钮） | 空态统一为「登录后，你名下的设备会出现在这里。」；`P/js/pages.js:68`、`P/css/pages.css:252`、`P/注意事项.md:185` | 未登录文案相同；已登录改为「设备列表暂时为空，可刷新或检查其他设备的登录状态。」；`F/phone/PhoneDevicesPage.kt:101` |
| A14 | 手机 · 我的设备／在线角标底面 | 几乎看不出来 | 颜色与样式 | 界面（角标背景） | 缩略图上的半透明黑底角标带背景模糊；`P/js/pages.js:41`、`P/css/pages.css:107` | 角标尺寸、白字和圆点位置对应，底面只叠半透明黑色，没有模糊；`F/phone/PhoneDevicesPage.kt:173` |

#### 远程协助与手机／电脑共用模型

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| A26 | 手机 · 远程协助／无效的刷新图标 | 一眼能看出来 | 多/少了控件 | 界面（可立即移除空操作；恢复真刷新另见 A16） | 刷新图标在验证码行，点击换码、显码并提示已刷新；`P/js/assist.js:68`、`P/js/assist.js:260`、`P/css/pages.css:316` | 「批准方式」行还保留刷新图标；点击只提示当前批准流程尚未接入验证码刷新，不产生状态变化；`F/phone/PhoneAssistPage.kt:113`、`F/phone/PhoneModel.kt:436`、`F/phone/PhoneModel.kt:532` |
| A27 | 手机 · 远程协助／完全未登录的审批入口 | 一眼能看出来 | 多/少了控件 | 界面（仅调整未登录可见性，不影响已登录审批） | 未登录时是登录 CTA 和接收说明，没有「查看协助请求」；`P/js/assist.js:48`、`P/js/assist.js:75`、`P/css/pages.css:265` | 即使无身份、无监听，页尾也能打开审批弹窗；空态让用户开启监听，此时页面没有可开启的接收开关；`F/phone/PhoneAssistPage.kt:81`、`F/phone/PhoneAssistPage.kt:139`、`F/phone/business/PhoneApprovalModal.kt:14`、`F/phone/business/PhoneApprovalModal.kt:72` |
| A28 | 手机 · 远程协助／最近连接点击 | 一眼能看出来 | 交互与动效 | 界面（可沿用已保存的来源键；已退出来源另给明确反馈） | 自有设备记录回到设备详情，绑定账号均退出时提示；伙伴记录只回填 ID，让用户重新发起；`P/js/assist.js:154`、`P/js/assist.js:218`、`P/css/components.css:61` | 两种记录都在当前弹窗上直接打开 `ConnectRoute` 并尝试查询，来源不可用时由选线流程报错；不按自有设备／伙伴回到各自入口；`F/phone/business/PhoneAssistModals.kt:44`、`F/phone/business/PhoneAssistModals.kt:52`、`F/phone/PhoneModel.kt:367` |
| A29 | 手机 · 远程协助／收藏点击 | 一眼能看出来 | 交互与动效 | 界面（恢复回填时可同时保留所存来源） | 说明是「点一下把设备 ID 填进远程协助」；点击关闭弹窗、回填 ID，不开始查线；`P/js/assist.js:168`、`P/js/assist.js:234`、`P/css/components.css:359` | 与最近连接共用弹窗动作，点击即叠加选线并查询；说明也改成「点击后重新查询线路」；`F/phone/business/PhoneAssistModals.kt:38`、`F/phone/business/PhoneAssistModals.kt:47` |
| A30 | 手机 · 远程协助／首次添加收藏 | 一眼能看出来 | 功能模型不同 | 界面（可在收藏弹窗内选已有来源；若要恢复无来源短号收藏，依赖 A15） | 当前 ID 去空白满六字符且未收藏，就可直接添加；不用先成功或尝试连接；`P/js/assist.js:168`、`P/js/assist.js:241` | 候选要从此前查线留下的 `assistProfileId` 和当前输入生成。首次只填 ID 就开收藏时没有添加入口；候选已存在时则按来源键阻止重复；`F/phone/business/PhoneAssistModals.kt:44`、`F/phone/business/PhoneAssistModals.kt:68`、`F/phone/business/PhoneBusinessContract.kt:21`、`F/phone/PhoneModel.kt:520` 桌面添加收藏弹窗也由原型的可选验证码，改为选择已登录账号来确定目标归属；这部分与 A15–A16 的模型关联，不是桌面页头加号差异。`P/js/desktop-pages.js:251`、`F/desktop/business/DesktopLibraryDialogs.kt:29`。 |
| A31 | 手机 · 远程协助／最近连接的单条删除 | 仔细看才发现 | 多/少了控件 | 界面（单条删除入口可独立调整） | 手机每行只用于打开记录；删除单条是电脑上的动作，未放进手机弹窗；`P/js/assist.js:154`、`P/js/desktop-pages.js:143`、`P/css/components.css:61` | 手机最近连接的每行都多出叉号，实际删除这一条最近记录，若已收藏则保留收藏；`F/phone/business/PhoneAssistModals.kt:52`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/DeviceLibrary.kt:61` |
| A32 | 手机 · 远程协助／最近连接的清空 | 仔细看才发现 | 多/少了控件 | 界面（批量清空入口独立于 A31） | 手机弹窗页脚只有「关闭」；`P/js/assist.js:163`、`P/css/components.css:223` | 有记录时新增「清除最近」，清空历史但保留收藏；`F/phone/business/PhoneAssistModals.kt:64`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/DeviceLibrary.kt:68` |
| A33 | 手机 · 远程协助／接收端批准方向文案 | 仔细看才发现 | 文案 | 界面（按当前协议可直接写清「由本机批准」） | 接收卡明确是把本机信息告诉伙伴，由伙伴连过来；`P/js/assist.js:65`、`P/css/pages.css:353`、`P/注意事项.md:207` | 本机接收区写「批准方式／由对方明确批准」，与实际由当前设备用户核对确认的方向相反；`F/phone/PhoneAssistPage.kt:113`、`F/phone/business/PhoneApprovalModal.kt:22`、`F/phone/business/PhoneApprovalModal.kt:43` |
| A34 | 手机 · 远程协助／未登记与仅 TS 的接收说明 | 仔细看才发现 | 文案 | 界面（区分未登录、已登录待登记、仅 TS，沿用真实状态） | 未登录说明登录后如何接收；仅 TS 明写需官方账号或自有服务器分配设备 ID；`P/js/assist.js:57`、`P/css/pages.css:360`、`P/注意事项.md:212` | 已登录官方／自建但尚未登记，和完全未登录共用「登录并注册本机后」；仅 TS 文案改为「没有控制面设备 ID，可在我的设备中连接伙伴」，没指出需哪两种来源开启 ID 协助；`F/phone/PhoneAssistPage.kt:89`、`F/phone/PhoneModel.kt:460`、`F/integration/UiProjection.kt:49` |
| A35 | 手机 · 远程协助／最近连接时间 | 仔细看才发现 | 状态缺失 | 界面（已有 `lastConnectedAt`，仅缺呈现） | 最近记录行尾显示连接时间；新增记录显示「刚刚」；`P/js/assist.js:154`、`P/js/modal-misc.js:92`、`P/css/components.css:148` | 正式已有时间、并据此排序，行里没有时间字段；`F/phone/business/PhoneAssistModals.kt:44`、`F/phone/business/PhoneAssistModals.kt:52`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/DeviceLibrary.kt:50` |
| A36 | 手机 · 远程协助／最近连接的线路记录 | 仔细看才发现 | 功能模型不同 | 界面（共享端内设备库补存实际完成路径；不需要新增后端查询） | 最近行的副标题显示上一次路径，可区分线路及中转；`P/js/assist.js:154`、`P/js/modal-misc.js:70`、`P/css/components.css:139` | 副标题显示 ID 和来源账号，不记录上一次实际路径。库只持久化设备、来源、收藏和时间；连通状态与媒体首帧都有写入历史的入口；`F/phone/business/PhoneAssistModals.kt:54`、`F/integration/UiRuntime.kt:90`、`F/integration/UiRuntime.kt:107`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/DeviceLibrary.kt:72` |
| A37 | 手机 · 远程协助／最近与收藏的保留口径 | 仔细看才发现 | 功能模型不同 | 界面（双端共享的端内设备库；保留来源隔离） | 最近按设备或伙伴 ID 去重并最多保留八条；收藏按伙伴 ID 匹配，最近和收藏都仅存在原型当次状态里；`P/js/core.js:17`、`P/js/assist.js:168`、`P/js/modal-misc.js:92` | 两端共享的是「设备 ID＋来源」的数据模型，各自本地持久化；同 ID 不同来源可各有记录，保留全部收藏和最多 30 个非收藏条目。没有证据表明两台机器的库互相同步；`F/phone/business/PhoneAssistModals.kt:44`、`F/integration/UiRuntime.kt:26`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/DeviceLibrary.kt:20`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/DeviceLibrary.kt:72` |
| A38 | 手机 · 远程协助／最近、收藏列表的行首 | 仔细看才发现 | 图标 | 界面（共享列表按类别恢复行首图标） | 最近区分自有设备图标和伙伴协助图标；收藏行有金色星标，行尾有取消收藏；`P/js/assist.js:154`、`P/js/assist.js:168`、`P/css/components.css:101` | 两个弹窗都没有行首图标；收藏行保留删除按钮；`F/phone/business/PhoneAssistModals.kt:52`、`F/phone/PhoneComponents.kt:342` |
| A39 | 手机 · 远程协助／收藏当前输入的按钮 | 仔细看才发现 | 文案 | 界面（独立于 A30 的出现条件） | 有可添加项时按钮显示「收藏」加待收藏的分组 ID，打开弹窗就能核对目标；`P/js/assist.js:179`、`P/css/components.css:223` | 满足添加条件后只有通用「收藏当前设备」，弹窗中不指明将添加哪个 ID；`F/phone/business/PhoneAssistModals.kt:64` |

#### 服务器

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| A48 | 手机 · 服务器／自建行的延迟布局 | 仔细看才发现 | 布局与间距 | 界面（已有真实测速样本；在右侧独立呈现并标明测量对象） | 自建服务器已登录时，延迟在右侧用三格信号加数值、按档着色；副标题只放地址及状态；`P/js/page-servers.js:83`、`P/js/core.js:79`、`P/css/route.css:235`、`P/css/route.css:270` | 延迟连同测量对象塞进地址和状态后的单行副标题，窄屏更容易被省略；右侧没有信号格或独立延迟；`F/phone/PhoneServersPage.kt:243`、`F/phone/business/PhoneBusinessContract.kt:54`、`F/phone/PhoneComponents.kt:372` |
| A49 | 手机 · 服务器／自建服离线反馈 | 仔细看才发现 | 文案 | 界面（显式区分离线、无样本与实际测量不可达） | 已登录离线时，副标题是「地址 · 离线」，右侧显示灰色「超时」；未登录时才显示登录按钮；`P/js/page-servers.js:83`、`P/js/core.js:85`、`P/css/route.css:235` | 有「离线」及暗灰来源图标，但延迟仍来自独立样本，没样本就为「到服务器 · 待测速」，不会随离线得到原型的独立反馈；`F/phone/PhoneServersPage.kt:243`、`F/phone/business/PhoneBusinessContract.kt:54` |
| A50 | 手机 · 服务器／未登录自建服点击入口 | 仔细看才发现 | 交互与动效 | 界面（只调整列表路由；详情与登录弹窗由 462） | 「登录」只是整行里的徽标，点徽标或行都先打开服务器详情，再点「登录这台服务器」；`P/js/page-servers.js:83`、`P/js/modal-auth.js:108`、`P/js/modal-auth.js:226`、`P/css/components.css:234` | 点行进详情，点行尾「登录」则直接进该服务器的登录弹窗，形成两个不同入口；`F/phone/PhoneServersPage.kt:253`、`F/phone/PhoneServersPage.kt:260` |
| A51 | 手机 · 服务器／默认卡的来源说明 | 仔细看才发现 | 文案 | 界面（把已有路径和能力转为用户语言；未知能力沿用 A46） | 官方、自建、TS 分别用打洞直连、是否中继、WireGuard／DERP 等短句，并带端到端加密说明；`P/js/core.js:73`、`P/js/page-servers.js:49`、`P/css/route.css:158` | 卡片直接拼接 `path`、候选原因和延迟标签；可见原始路径名、候选有效期和测量对象，未映射为原型的来源说明。保留真实有效期可独立于文字映射；`F/phone/PhoneServersPage.kt:155`、`F/phone/PhoneModel.kt:453`、`F/integration/UiModelProjection.kt:34`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/RouteDiscovery.kt:62` |
| A52 | 手机 · 服务器／TS 未登录副标题 | 仔细看才发现 | 文案 | 界面 | 「未登录 · 登录后数秒接入 Tailnet」；`P/js/page-servers.js:70`、`P/css/components.css:139` | 「未登录 · 授权后接入 Tailnet」；去掉了原型的时间承诺，登录入口仍在；`F/phone/PhoneServersPage.kt:207` |
| A53 | 手机 · 服务器／默认卡顶栏状态位置 | 仔细看才发现 | 布局与间距 | 界面（位置独立于 A44 的实时业务） | 绿点状态紧随「默认线路／自动」标题；`P/js/page-servers.js:44`、`P/css/route.css:60` | 标题与绿点之间用弹性空白撑开，状态移到右端；`F/phone/PhoneServersPage.kt:129` |
| A54 | 手机 · 服务器／线路卡玻璃质感 | 几乎看不出来 | 颜色与样式 | 界面（静态材质；不含纯动效） | 各来源共享带噪点和内高光、投影的磨砂卡面；`P/js/page-servers.js:33`、`P/css/route.css:88`、`P/css/route.css:106` | 有来源滤色、背景模糊、渐变和边框，卡面没有噪点层与 CSS 的内外阴影；`F/phone/PhoneServersPage.kt:88`、`F/phone/PhoneServersPage.kt:142`、`F/theme/PrototypeRouteBackground.kt:70` |

#### 我的

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| A55 | 手机 · 我的／官方或自建身份的头部下方 | 一眼能看出来 | 多/少了控件 | 界面（移除本页渲染和读密入口；不影响登录输入与已保存会话） | 头部只展示名字和服务器种类标记；登录后任何界面都不显示账号密码；`P/js/pages.js:80`、`P/css/pages.css:419`、`P/注意事项.md:13` | 未开弹窗、当前展示官方或自建身份时，头部和菜单之间多了「账号密码」一行。默认遮罩，点眼睛会真实读取并可明文呈现已保存密码；未登录或只显示 TS 时不出现。此项只计主页这一处；`F/phone/PhoneMinePage.kt:76`、`F/phone/business/PhonePasswordRow.kt:10`、`F/phone/business/PhonePasswordRow.kt:25`、`F/integration/UiPasswordState.kt:17`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:396` |
| A57 | 手机 · 我的／设置／外观选择 | 一眼能看出来 | 多/少了控件 | 界面（可独立调整手机的选项和布局；正式默认同为深色） | 150 px 两段式仅有「浅色／深色」，原型首次默认深色；`P/js/core.js:5`、`P/js/modal-misc.js:101`、`P/css/shell.css:46`、`P/css/shell.css:299` | 固定 220 dp 的三段式多了「跟随系统」，窄弹窗留给「外观」标签的空间更少；已选跟随系统时才读取系统主题；`F/phone/business/PhoneSettingsModals.kt:42`、`F/phone/PhoneModel.kt:244`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Preferences.kt:6` |
| A58 | 手机 · 我的／自有服务器身份的主名称 | 仔细看才发现 | 文案 | 界面（已有服务器名和账号名，可独立修正头部取值） | 自有身份的头部主名称取服务器名；`P/js/core.js:96`、`P/js/pages.js:80`、`P/css/pages.css:467` | 所有身份主名称都取 `username`；自有身份因此显示账号名，不显示原型要求的服务器名作为主名称；`F/phone/PhoneMinePage.kt:49`、`F/integration/UiModelProjection.kt:44`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:192` |
| A61 | 手机 · 我的／设置／显示身份设置行 | 仔细看才发现 | 布局与间距 | 界面（仅设置行；选择器本身沿用） | 设置弹窗里是 52 px 紧凑说明行，与相邻信息行同一节奏；`P/js/modal-misc.js:97`、`P/js/modal-misc.js:106`、`P/css/components.css:374` | 改用至少 66 dp 的普通列表行，文字起点也换成普通行的缩进；在紧凑弹窗中这行占用更多纵向空间；`F/phone/business/PhoneSettingsModals.kt:64`、`F/phone/PhoneComponents.kt:342` |

### B · 设备详情／共用线路与连接

#### 手机 · 设备二级页

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B07 | 两端 · 设备详情／观看模式忽略「未允许共享」 | 一眼能看出来 | 交互与动效 | 界面 | 观看模式与电源键走同一守卫：离线或无共享先提示，不进选线；`P/js/page-device.js:69`、`P/js/page-device.js:156`、`P/css/device.css:145` 补充证据：`P/js/desktop-pages.js:24`、`P/js/page-device.js:155`、`P/css/desktop.css:335`。 | 离线时工具正确置灰，但在线且 `noShare` 的 Windows 条目仍能通过「观看模式」打开选线，只有电源路径拦截。可统一现有入口守卫，不改授权判断；`F/phone/PhoneDevicePage.kt:78`、`F/phone/PhoneDevicePage.kt:93` Windows 也可从工具栏对在线但标为无共享的目标打开「观看模式」选线；可统一画面和观看按钮的前端守卫，不变更授权规则。 补充证据：`F/integration/UiProjection.kt:20`、`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/DesktopDevicePage.kt:101`。 |
| B08 | 手机 · 详情／当前设备从目录消失 | 一眼能看出来 | 状态缺失 | 界面 | 若刷新后当前选择不可见，清掉详情 ID 并回设备列表；`P/js/app.js:64`、`P/js/app.js:83`、`P/css/device.css:220` | 目录刷新移除当前设备时，壳找不到设备便不绘内容，`detailId` 仍在且底栏继续隐藏，需要手动返回。通过本机「删除设备」成功后已有显式退出，缺的是目录异步变化这条路径；`F/phone/PhoneShell.kt:132`、`F/phone/PhoneShell.kt:148`、`F/phone/business/PhoneDeviceRevocation.kt:23` |
| B09 | 手机 · 详情／竖版页脚 | 仔细看才发现 | 布局与间距 | 界面 | 「设备详情」全宽，图标在文字上方；`P/js/page-device.js:81`、`P/css/device.css:206` | 同一个入口与弹窗已接通，图标和文字改为水平居中并排；`F/phone/PhoneDevicePage.kt:168` |
| B10 | 两端 · 设备详情／离线预览去饱和 | 仔细看才发现 | 颜色与样式 | 界面 | 离线画面同时去饱和、降低亮度，电源键变灰；`P/js/page-device.js:55`、`P/css/device.css:83`、`P/css/device.css:109` 补充证据：`P/js/desktop-pages.js:30`、`P/css/desktop.css:330`、`P/css/desktop.css:355`。 | 灰色电源键和变暗都有，预览只加黑色蒙层，保留默认图饱和度；`F/phone/PhoneDevicePage.kt:191` 补充证据：`F/desktop/DesktopDevicePage.kt:123`、`F/theme/PrototypeImages.kt:39`。 |
| B11 | 手机 · 设备详情／按压预览 | 仔细看才发现 | 交互与动效 | 界面 | 压设备画面时，中央电源键缩小作为触觉式反馈；`P/js/page-device.js:55`、`P/css/device.css:102`。 | 预览可点，但中央电源图层不跟随预览按压缩放；`F/phone/PhoneDevicePage.kt:192`。页面推入／返回的差异独立列于 F38。 |

#### 手机 · 更多与设备信息

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B12 | 手机 · 设备信息／来源身份 | 一眼能看出来 | 多/少了控件 | 界面 | 「绑定账号 N」分节，按官方／自有／TS 彩色标签逐行显示账号或未登录；`P/js/page-device.js:127`、`P/js/core.js:121`、`P/css/components.css:161`、`P/css/components.css:367` | 只有一行「来源」，值是服务器名或 Tailscale，没有来源标签和账号名。正式快照已经有单来源类别和登录名，可先恢复该行；多来源合并见 B28；`F/phone/business/PhoneRouteModals.kt:131`、`F/phone/business/PhoneBusinessContract.kt:59`、`F/phone/PhoneModel.kt:448` |
| B13 | 手机 · 设备信息／当前在线状态 | 一眼能看出来 | 状态缺失 | 界面 | 设备名下显示系统及在线／离线状态；`P/js/page-device.js:136`、`P/css/components.css:359` | 副标题只显示 Windows、Android 或「系统未提供」。当前 `online` 已用于详情页头，可直接带入弹窗；历史在线时间另见 B18；`F/phone/business/PhoneRouteModals.kt:127`、`F/phone/PhoneDevicePage.kt:56` |
| B15 | 手机 · 设备信息／删除与撤销确认 | 一眼能看出来 | 多/少了控件 | 界面 | 信息窗只有「重命名／完成」，没有删除入口；`P/js/page-device.js:138`、`P/css/components.css:223` | 对有有效账号注册且仍可撤销的目标，多出「删除设备」。确认窗列名称、ID、来源服务器、账号和影响；动作实际撤销该来源注册及授权，成功退出对应详情，不是隐藏列表项；Tailnet 不显示入口；`F/phone/business/PhoneRouteModals.kt:140`、`F/phone/business/PhoneDeviceRevocation.kt:17`、`F/phone/business/PhoneDeviceRevocation.kt:34`、`F/integration/UiDeviceRevocation.kt:24` |
| B14 | 两端 · 设备信息／Tailnet IP 与设备 ID | 仔细看才发现 | 多/少了控件 | 界面 | Tailnet 地址按「Tailnet IP」展示，其他目标写「设备 ID」；`P/js/page-device.js:139`、`P/css/components.css:374` 补充证据：`P/js/page-device.js:128`。 | 一律展示、复制 `saved.id`；Tailnet 节点 ID 和地址在快照中是不同字段。可按来源展示实际地址，继续用节点 ID 作连接标识；`F/phone/business/PhoneRouteModals.kt:134`、`F/integration/UiProjection.kt:26`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/TailscaleState.kt:9`、`R/engine/native/tsnet/internal/bridge/node.go:190` 电脑同样固定标「设备 ID」；不把用于拨号的节点标识替换成未经确认的连接参数。 补充证据：`F/desktop/business/DesktopDeviceDialogs.kt:50`、`F/desktop/business/DesktopServerDialogs.kt:18`。 |
| B16 | 手机 · 设备信息／重命名 | 仔细看才发现 | 功能模型不同 | 界面 | 「重命名」所有样例都显示，点后只报原型未展开；`P/js/page-device.js:143`、`P/js/modal-misc.js:145`、`P/css/components.css:223` | 只有非 Tailnet 的账号设备显示，进入真实编辑弹窗，保存服务器名称并同步本地收藏／最近记录；`F/phone/business/PhoneRouteModals.kt:149`、`F/phone/business/PhoneRouteModals.kt:158`、`F/integration/UiActions.kt:35` |
| B17 | 两端 · 设备信息／复制入口；手机增收藏行 | 仔细看才发现 | 多/少了控件 | 界面 | ID 为只读展示，没有复制按钮和收藏行；`P/js/page-device.js:138`、`P/css/components.css:374` 补充证据：`P/js/page-device.js:128`。 | 多了复制按钮、复制反馈和可切换的收藏行；操作已接剪贴板和真实设备库；`F/phone/business/PhoneRouteModals.kt:134`、`F/integration/UiActions.kt:157` 电脑也在信息行下多出「复制设备 ID」。 补充证据：`F/desktop/business/DesktopDeviceDialogs.kt:50`、`F/desktop/business/DesktopServerDialogs.kt:18`。 |

#### 双端 · 服务器默认线路

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B23 | 两端 · 服务器首页与电脑侧栏／未登录时误显示诊断直连 | 一眼能看出来 | 状态缺失 | 界面 | 无可用线路时显示空卡；未登录点「去登录」，已登录点「查看」；`P/js/page-servers.js:31`、`P/css/route.css:221` 补充证据：`P/js/core.js:35`、`P/js/core.js:59`、`P/css/route.css:20`、`P/js/desktop-shell.js:82`、`P/css/desktop.css:203`。 | 查询前的 Ornova 邀请直连占位可被 `currentLine()` 当成当前线路，尽管它不是授权远控候选。手机因此可跳过空卡的登录分流，直接打开默认线路；Windows 点击仍检查登录，但卡片也可显示占位并误标 Tailscale。可在卡片层排除这种占位；`F/phone/PhoneModel.kt:439`、`F/phone/PhoneServersPage.kt:73`、`F/phone/PhoneServersPage.kt:113`、`F/desktop/DesktopServersPage.kt:83`、`F/desktop/DesktopServersPage.kt:128`、`F/integration/UiProjection.kt:33`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Routes.kt:30` 冷启动引擎就绪而未登录时，桌面侧栏也可显示「超时」而不是「未登录」。此处只过滤诊断占位的展示，不改引擎诊断能力。 补充证据：`F/phone/PhoneModel.kt:437`、`F/phone/PhoneServersPage.kt:41`、`F/phone/PhoneServersPage.kt:122`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/ConnectionStore.kt:59`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Routes.kt:19`、`R/engine/core/src/lib.rs:175`、`R/engine/core/src/lib.rs:179`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Routes.kt:31`、`F/desktop/DesktopModel.kt:434`、`F/desktop/DesktopServersPage.kt:127`、`F/desktop/DesktopShell.kt:246`、`F/desktop/DesktopComponents.kt:318`。 |
| B25 | 双端 · 默认线路及设备选线／延迟读数 | 一眼能看出来 | 颜色与样式 | 界面 | 每条可用线路以三格信号、分档色和毫秒数展示；离线走灰色／超时样式；`P/js/core.js:79`、`P/js/modal-route.js:17`、`P/js/page-device.js:89`、`P/css/route.css:235` | 两端弹窗实际只画灰色 `latencyLabel`，包含测量口径或未测／过期状态，未接同仓的信号格组件。可用已有有效样本做分档，同时保留口径和过期信息；`F/phone/business/PhoneModalParts.kt:166`、`F/phone/PhoneComponents.kt:208`、`F/desktop/business/DesktopRouteDialogs.kt:162`、`F/desktop/DesktopConnectModals.kt:135`、`F/desktop/DesktopComponents.kt:318` |
| B24 | 双端 · 默认线路／身份分组与补登录 | 仔细看才发现 | 多/少了控件 | 界面 | 三组右侧显示账号／自建台数，未登录用「去登录」、无自建用「添加」直接打开相应弹窗；`P/js/modal-route.js:26`、`P/js/modal-route.js:49`、`P/css/route.css:289` | 手机组头右侧总为空，按候选是否为空显示泛化「暂无目标候选／管理登录」；自建分支回服务器页，不直接开添加，另可能出现「直连」占位组。Windows 保留三组账号和添加动作，但补登录行没有原型的来源图标，已登录无候选时组内可空；已有账号快照和弹窗可直接接；`F/phone/business/PhoneRouteModals.kt:28`、`F/desktop/business/DesktopRouteDialogs.kt:59`、`F/desktop/business/DesktopRouteDialogs.kt:169` |
| B26 | 两端 · 服务器默认线路卡／实时状态、读数与趋势 | 仔细看才发现 | 状态缺失 | 界面 | 卡上有「实时」点标、大延迟数字和近期折线；`P/js/page-servers.js:10`、`P/js/page-servers.js:45`、`P/css/route.css:72`、`P/css/route.css:117` 补充证据：`P/js/page-servers.js:48`、`P/js/app.js:159`、`P/js/page-servers.js:26`、`P/js/page-servers.js:44`、`P/css/route.css:118`。 | 手机把点标文案改为「候选有效／需刷新」，折线读未被正式采样填充的 `histories`；Windows 顶部显示延迟文本且不挂折线。已有实测样本可积累后绘线，四秒全线路实测不属于绘图改动；`F/phone/PhoneServersPage.kt:133`、`F/phone/PhoneServersPage.kt:149`、`F/phone/PhoneModel.kt:301`、`F/phone/PhoneModel.kt:454`、`F/desktop/DesktopServersPage.kt:102` 正式桌面无趋势折线并用测量状态替代原型分档字样。可以用已有同口径样本恢复分档与趋势，定时采样覆盖另见 B22。 补充证据：`F/phone/PhoneModel.kt:450`、`F/phone/PhoneComponents.kt:674`、`F/desktop/DesktopServersPage.kt:96`、`F/desktop/DesktopServersPage.kt:127`、`F/desktop/DesktopServersPage.kt:151`、`F/integration/UiProjection.kt:33`。 |

#### 双端 · 按设备选线

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B29 | 双端 · 设备选线／真实候选不可用 | 一眼能看出来 | 状态缺失 | 界面 | 不可用线路保留在组里、置灰且不可点，给离线／超时说明；`P/js/page-device.js:89`、`P/js/modal-route.js:13`、`P/css/route.css:365` | 引擎的失败候选有不可用原因但没有 `grant`，会被手机的候选过滤直接丢掉，只剩泛化空态；Windows 对匹配来源可显示禁用行。另有官方失败候选的原始 `source` 被写成 `self_hosted`；已有 `profileId` 可用于正确归组。展示失败原因可与拨号授权门控分离，禁用行仍不可连接；`F/phone/business/PhoneBusinessContract.kt:10`、`F/phone/business/PhoneRouteModals.kt:85`、`F/desktop/DesktopConnectModals.kt:66`、`R/engine/core/src/routes.rs:249`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/RouteDiscovery.kt:62` |
| B30 | 双端 · 设备选线／已选路线过期 | 一眼能看出来 | 交互与动效 | 界面 | 原选择不再可用时重算默认，仍须用户点「连接」；`P/js/page-device.js:25`、`P/js/page-device.js:100`、`P/css/route.css:352` | 手机只在 `pick == null` 时重算；到期可出现旧行仍带勾、连接却变灰，且没有专属的失效说明。Windows 已有「所选线路已失效，请刷新后重新选择」。手机可复用到期判断和重查入口，不绕过新候选确认；`F/phone/PhoneModel.kt:335`、`F/phone/business/PhoneRouteModals.kt:78`、`F/phone/business/PhoneRouteModals.kt:103`、`F/desktop/DesktopConnectModals.kt:70`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/RouteDiscovery.kt:46` |
| B32 | 双端 · 设备选线及失败／预连接画质 | 一眼能看出来 | 多/少了控件 | 界面 | 选线只有线路和「取消／连接」，失败只有原因、关闭、换线，没有预连接画质区；`P/js/page-device.js:118`、`P/js/modal-misc.js:43`、`P/css/components.css:223` | 双端多出可展开的「画质设置 · 下次连接」，含帧率／画质预设、2–20 Mbps 码率、恢复默认与保存反馈；失败页也挂载，可显示仍属于本次尝试的能力限制。保存是真实下次偏好，不自动连接；`F/phone/business/PhoneRouteModals.kt:101`、`F/phone/business/PhoneRouteModals.kt:199`、`F/desktop/DesktopConnectModals.kt:84`、`F/desktop/DesktopConnectModals.kt:187`、`F/session/PreconnectStreamConfiguration.kt:33`、`F/session/PreconnectStreamConfigurationState.kt:14`、`F/session/PreconnectStreamConfigurationState.kt:82` |
| B33 | 双端 · 设备选线／刷新；手机默认线路／停旧会话 | 一眼能看出来 | 多/少了控件 | 界面 | 设备选线直接列候选，底部只有「取消／连接」；默认线路有重测但没有停旧会话按钮；`P/js/page-device.js:118`、`P/js/modal-route.js:64`、`P/css/components.css:223` | 双端多真实查询等待和手动刷新：手机另起一排「重新查询」，Windows「刷新」夹在两主按钮间。手机设备选线在媒体占用时改为「断开并重新选线」，默认线路窗在目标和资源都存在时也加同名按钮；两处走实际释放与重查；`F/phone/business/PhoneRouteModals.kt:63`、`F/phone/business/PhoneRouteModals.kt:85`、`F/phone/business/PhoneRouteModals.kt:113`、`F/desktop/DesktopConnectModals.kt:69`、`F/desktop/DesktopConnectModals.kt:85`、`F/integration/UiActions.kt:125` |
| B34 | Windows · 设备选线／取消尚未发起的连接 | 一眼能看出来 | 交互与动效 | 界面 | 「取消」只关选线窗，直到点「连接」才开始连接动作；`P/js/page-device.js:121`、`P/js/page-device.js:163`、`P/js/core.js:137`、`P/css/components.css:223` | Windows 选线的「取消」及外点关闭进 `closeModal`，即使还没确认连接也向共享运行时派发 `Stop`，会进入关闭连接／监听和媒体的路径；手机普通选线关闭不发 `Stop`。应区分取消选线与取消已发起连接；`F/desktop/DesktopConnectModals.kt:85`、`F/desktop/DesktopModals.kt:49`、`F/desktop/DesktopModel.kt:493`、`F/phone/PhoneModel.kt:378`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/ConnectionStore.kt:424` |
| B31 | 双端 · 设备选线／最快标签 | 仔细看才发现 | 多/少了控件 | 界面 | 最快线路有绿色「最快」，与当前选中的勾分开；`P/js/page-device.js:89`、`P/css/components.css:161`、`P/css/route.css:346` | 手机有 `tag` 槽但此处未传；Windows 行组件也支持，正式调用写死 `fastest = false`。有可比实测值时可独立接回；未测和不同口径不能评为最快；`F/phone/business/PhoneRouteModals.kt:89`、`F/phone/business/PhoneModalParts.kt:121`、`F/desktop/DesktopConnectModals.kt:76`、`F/desktop/DesktopConnectModals.kt:128` |
| B35 | 电脑 · 连接进度窗／宽度 | 仔细看才发现 | 布局与间距 | 界面 | 只有线路、设备选线和协助使用 460px 宽模态；进度／失败是普通 420px。`P/js/app.js:114`、`P/css/shell.css:272`、`P/css/shell.css:285`。 | 正式电脑把 ConnectModal 也纳入 460dp 宽模态；`F/desktop/DesktopModals.kt:49`、`F/theme/PrototypeModal.kt:95`。共用滚动容器差异见 C42。 |

#### 双端 · 连接进度、失败与重选

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B38 | 双端 · 连接失败／官方线路提示 | 一眼能看出来 | 文案 | 界面 | 官方打洞失败时用一条警告说明「官方线路只打洞、不中转，换自有服务器或 Tailscale 再试」；`P/js/modal-misc.js:43`、`P/注意事项.md:200`、`P/css/pages.css:639` | 手机显示真实错误文本，Windows 有警告卡及通用兜底，但均无官方不中转及替代线路提示。可用已选来源补充这条事实，并保留真实错误；不能把审批或媒体超时直接写成打洞失败；`F/phone/business/PhoneRouteModals.kt:181`、`F/phone/business/PhoneRouteModals.kt:197`、`F/desktop/DesktopConnectModals.kt:186`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/EngineJson.kt:53` |
| B39 | 双端 · 连接进度／取消与停止中 | 一眼能看出来 | 交互与动效 | 界面 | 「取消」关当前窗，后续定时步骤因弹窗已退出而停止；失败左键改「关闭」；`P/js/modal-misc.js:43`、`P/js/modal-misc.js:59`、`P/css/components.css:223` | 手机点窗内取消会显示「正在停止连接」并等资源释放，失败左键仍写「取消」；Windows 发送真实 `Stop` 后先关窗。Android 已授权但未出首帧时，系统返回优先 `closeSession`，绕过 `pop()` 的 `cancelling` 收尾状态，正常停止可留下旧进度窗。已有停止动作，可统一入口与收尾；`F/phone/business/PhoneRouteModals.kt:185`、`F/phone/business/PhoneRouteModals.kt:200`、`F/phone/PhoneModel.kt:340`、`F/phone/PhoneModel.kt:378`、`F/phone/PhoneShell.kt:116`、`F/desktop/DesktopModel.kt:493` |
| B40 | 双端 · 连接失败／切换线路 | 一眼能看出来 | 交互与动效 | 界面 | 「切换线路」回同一设备和原模式的选线窗，关闭失败层并重新给起始选择，不直接重连；`P/js/modal-misc.js:45`、`P/js/modal-misc.js:129`、`P/css/components.css:223` | 双端已接 `PrepareReconnect`，先停止释放、再发现、再显式选线。手机在旧窗等处理完成后打开新选线，按钮改「重新选线」；Windows 先开选线窗，在里面显示忙碌／错误。是有实际生命周期的重选，保留用户确认即可，不需要另做一套重连协议；`F/phone/business/PhoneRouteModals.kt:203`、`F/phone/PhoneModel.kt:488`、`F/desktop/DesktopConnectModals.kt:191`、`F/desktop/DesktopModel.kt:540`、`F/integration/UiActions.kt:125` |
| B41 | 手机 · 连接／线路来源与末步文案 | 仔细看才发现 | 文案 | 界面 | 副标题带「目标 · 经线路（来源）」，最后一行按发起模式写「进入远控画面／进入观看模式」等；`P/js/modal-misc.js:29`、`P/js/modal-misc.js:51`、`P/js/page-device.js:12`、`P/css/components.css:359` | 手机副标题只带目标和线路名，步骤固定写「首帧已呈现」，尚未呈现时也显示同一文案；Windows 保留来源，并在未完成时写「等待首帧呈现」。手机可直接使用现有 `path.label`、模式和首帧态；`F/phone/business/PhoneRouteModals.kt:185`、`F/phone/PhoneModel.kt:471`、`F/desktop/DesktopConnectModals.kt:148` |
| B42 | 双端 · 连接／阶段着色与历史成功标记 | 仔细看才发现 | 颜色与样式 | 界面 | 未开始行灰、当前行亮、失败行红，失败前已完成的步骤仍有绿勾；`P/js/modal-misc.js:34`、`P/css/pages.css:578`、`P/css/pages.css:597`、`P/css/pages.css:616` | 手机圆点已有待办／旋转／完成／失败，文字没有对应的灰／红状态色；Windows 文字有分色，但失败条件会撤掉之前步骤的完成标记。阶段数据缺口见 B37，此项只涉及已有阶段如何画；`F/phone/business/PhoneRouteModals.kt:189`、`F/phone/business/PhoneModalParts.kt:203`、`F/desktop/DesktopConnectModals.kt:154` |
| B43 | 两端 · 连接进度／已经选定或确认中继的路径文案 | 仔细看才发现 | 状态缺失 | 界面：呈现当前已有中继选择／状态；自动回退仍归 B36，候选解析归 B27。 | 自建连接演示会在进度行显示已改走中继，并按路径更新说明；`P/js/modal-misc.js:29`、`P/js/modal-misc.js:57`。 | 手机连接模型已有路径信息，进度体不消费 `relay` 分支；电脑预留进度替换分支，但正式更新没有给 `m.relay` 回填，替换文案未工作。可显示已证实中继，不将候选或失败假写成已经切换；`F/phone/PhoneModel.kt:340`、`F/phone/business/PhoneRouteModals.kt:189`、`F/desktop/DesktopModel.kt:554`、`F/desktop/DesktopModel.kt:574`、`F/desktop/DesktopConnectModals.kt:148`。 |

### C · 登录、服务器信任与账号

#### 三种登录入口、官方登录与注册

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C04 | 两端 · 三种登录方式 / 副标题 | 仔细看才发现 | 文案 | 界面 | 官方强调「永不收费，只做打洞」，自有强调「自建默认带中继」；`P/js/modal-auth.js:123`、`P/注意事项.md:165`。 | 官方改为「公益 HTTPS 控制面，不提供中继」；自有在手机是「使用部署端的地址和证书指纹」，电脑是「使用自己的账号和服务器」。三项顺序、来源方块图标及「稍后再说」保留；`F/phone/business/PhoneAuthModals.kt:16`、`F/desktop/business/DesktopAuthDialogs.kt:18`。 |
| C05 | 两端 · 官方登录 / 简短说明 | 仔细看才发现 | 文案 | 界面 | 一句说明「永不收费的公益后端，只做打洞，不提供中转。」；`P/js/modal-auth.js:19`、`P/注意事项.md:170`。 | 两端改为「公益 HTTPS 控制面，不承载媒体与中继。」；仍是一句，但免费与打洞两个要点不再出现在登录表单；`F/phone/business/PhoneAuthModals.kt:33`、`F/desktop/business/DesktopAuthDialogs.kt:32`。 |
| C06 | 电脑 · 官方登录 / 错误位置 | 仔细看才发现 | 布局与间距 | 界面 | 红色错误在密码栏下、取消和登录按钮上方；注册链接在按钮之后；`P/js/modal-auth.js:20`、`P/css/components.css:306`。 | 通用宿主把错误和通用处理中提示追加到弹窗内容末尾，官方登录错误落在按钮及注册链接之后；手机仍把错误放在表单内；`F/desktop/business/DesktopAuthDialogs.kt:35`、`F/desktop/DesktopModals.kt:84`、`F/phone/business/PhoneAuthModals.kt:34`。 |

#### Tailscale 登录

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C07 | 两端 · 等待授权 / 进度与失败呈现 | 一眼能看出来 | 布局与间距 | 界面 | 浏览器方式进入「等待授权」；一个圆角等待块内同时显示旋转图标、授权地址及「正在接入 Tailnet…」，底部只留取消；`P/js/modal-auth.js:37`、`P/css/pages.css:555`。 | 手机有等待卡及「重新打开授权页」，请求尚在提交时另叠一块「正在接入 Tailnet…」，错误时可出现「重新请求授权」。电脑把旋转图标和后端状态、可复制授权地址拆成不同的行；浏览器打不开时显示复制提示，授权操作失败后回到方式选择并保留错误。电脑用 Auth Key 提交时也进这套等待界面，但不显示浏览器地址；`F/phone/business/PhoneAuthModals.kt:159`、`F/phone/business/PhoneAuthModals.kt:171`、`F/desktop/business/DesktopAuthDialogs.kt:114`、`F/desktop/business/DesktopAuthDialogs.kt:131`。 |
| C09 | 两端 · Auth Key / 校验失败 | 仔细看才发现 | 状态缺失 | 界面 | 错误前缀在输入框下报「Auth Key 应以 tskey- 开头」；`P/js/modal-auth.js:49`、`P/js/modal-auth.js:205`。 | 两端本地只提示空项，其他错误来自 Tailnet 操作；手机在表单状态显示错误，电脑从等待退回选择界面，由宿主在底部显示错误。可以补输入提示或调整错误位置，授权结果仍以运行时为准；`F/phone/business/PhoneAuthModals.kt:184`、`F/phone/business/PhoneAuthModals.kt:195`、`F/desktop/business/DesktopAuthDialogs.kt:114`、`F/desktop/business/DesktopAuthDialogs.kt:151`、`F/desktop/DesktopModals.kt:84`。 |
| C10 | 两端 · Auth Key / 输入样式 | 仔细看才发现 | 颜色与样式 | 界面 | Auth Key 是等宽普通文本框；`P/js/modal-auth.js:51`、`P/css/components.css:301`。 | 两端把 Auth Key 当作凭据掩码输入，无显示按钮；电脑保留等宽，手机未启用等宽。这是输入保护差异，不是已保存账号密码的显示入口；`F/phone/business/PhoneAuthModals.kt:185`、`F/desktop/business/DesktopAuthDialogs.kt:151`、`F/phone/PhoneComponents.kt:475`、`F/desktop/DesktopComponents.kt:375`。 |
| C11 | 手机 · Tailscale 登录 / 方法副标题 | 几乎看不出来 | 文案 | 界面 | 两条副标题分别说明打开 Tailscale 登录页完成授权、粘贴管理后台生成的密钥；`P/js/modal-auth.js:47`。 | 手机改为「打开实际授权页」和「输入管理后台生成的密钥」；电脑保留原型措辞。地球、钥匙及右箭头都在；`F/phone/business/PhoneAuthModals.kt:183`、`F/desktop/business/DesktopAuthDialogs.kt:146`。 |

#### 添加服务器、信任与登录

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C12 | 手机 · 扫码确认 / 进入添加流程 | 一眼能看出来 | 交互与动效 | 界面 | 确认服务器码后直接从第 2 步核对指纹，再进密码步骤；`P/js/scan.js:87`、`P/注意事项.md:26`。 补充证据：`P/注意事项.md:21`、`P/js/scan.js:36`、`P/js/scan.js:83`。 | 确认后只把已解析的地址、指纹和名称填进新的添加弹窗；初始仍是第 1 步，需再点「下一步」。直接进入核对可以复用现有已解析字段，仍保留显式信任和登录；`F/phone/PhoneScanPage.kt:34`、`F/phone/PhoneModel.kt:172`、`F/phone/business/PhoneServerModals.kt:58`。 补充证据：`F/phone/PhoneScanPage.kt:31`、`F/phone/business/PhoneServerModals.kt:19`、`F/phone/business/PhoneServerModals.kt:56`。 |
| C13 | 两端 · 第 1 步 / 凭证表单 | 一眼能看出来 | 多/少了控件 | 界面 | 只有 HTTPS 地址和 SHA-256 指纹两项，附一句部署 TUI 指引；`P/js/modal-auth.js:69`。 | 手机同时放服务器名称、地址、指纹、可选 PEM 和「粘贴证书 PEM」，名称要在下一步前填好；电脑在地址和指纹之外加入可选 PEM，不在此步填名称。现有模型可保留 PEM 支持并把它与两项主凭证分层；`F/phone/business/PhoneServerModals.kt:20`、`F/phone/business/PhoneServerModals.kt:59`、`F/desktop/business/DesktopServerDialogs.kt:35`。 |
| C15 | 两端 · 已固定指纹 / 证书变化后的恢复 | 一眼能看出来 | 状态缺失 | 界面 | 注意事项要求以后指纹变化再次请求确认；原型弹窗展示了核对样式，但没有模拟证书轮换事件；`P/注意事项.md:178`、`P/js/modal-auth.js:77`。 | 已固定指纹不匹配时底层拒绝连接，界面得到证书验证错误，未接到专用的「重新核对」路径。手机详情可手动「编辑地址与信任」；电脑详情无此入口，可从添加流程重填同一地址。可用现有错误状态引导重录部署端指纹并明确确认，保留底层校验与改信任后的重新登录；`R/engine/core/src/trust.rs:48`、`R/engine/core/src/backend.rs:171`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/EngineJson.kt:73`、`F/phone/business/PhoneServerModals.kt:100`、`F/desktop/business/DesktopServerDialogs.kt:119`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:80`。 |
| C16 | 电脑 · 第 2 步 / 确认控件 | 一眼能看出来 | 多/少了控件 | 界面 | 对照指纹后点「信任并继续」本身即为显式确认；`P/js/modal-auth.js:77`。 | 多出「我已核对指纹」复选行，未勾选时主按钮不可用；编辑凭证或退回第 1 步会重置。流程可统一显式确认手势，不能跳过确认；`F/desktop/business/DesktopServerDialogs.kt:38`、`F/desktop/business/DesktopServerDialogs.kt:60`。 |
| C19 | 两端 · 粘贴凭证 / 导入结果 | 仔细看才发现 | 状态缺失 | 界面 | 「粘贴凭证」演示填入两项字段并清除错误，没有空剪贴板或格式错误状态；`P/js/modal-auth.js:75`、`P/js/modal-auth.js:208`。 | 两端能读部署端两行文本及公开字段 JSON，无有效凭证时给出错误。手机带入名称并清空 PEM 框，另设 PEM 粘贴入口；电脑可同时从 JSON 取可选 PEM，名称未填时后续从主机名带入；`F/scan/ScanPayload.kt:25`、`F/phone/business/PhoneBusinessContract.kt:46`、`F/desktop/business/DesktopBusinessRules.kt:12`、`F/desktop/business/DesktopServerDialogs.kt:42`。 |
| C20 | 两端 · 第 1、2 步 / 粘贴与主机图标 | 仔细看才发现 | 图标 | 界面 | 「粘贴凭证」带粘贴图标；核对页的四列指纹块下居中放盾牌与主机名；`P/js/modal-auth.js:75`、`P/js/modal-auth.js:80`、`P/css/pages.css:520`。 | 粘贴按钮只有文字；四列指纹块保留，但两端都用「地址」键值行显示完整地址、不带盾牌，手机再加「名称」行；`F/phone/business/PhoneServerModals.kt:33`、`F/phone/business/PhoneServerModals.kt:48`、`F/desktop/business/DesktopServerDialogs.kt:41`、`F/desktop/business/DesktopServerDialogs.kt:60`。 |

#### 官方服务器详情

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C22 | 两端 · 官方详情 / 公益与能力措辞 | 仔细看才发现 | 文案 | 界面 | 副标题写「公益后端 · 日本 · 永不收费」；「提供」注明打洞判定、不提供中继；`P/js/modal-auth.js:28`、`P/注意事项.md:168`。 | 手机改称「公益 HTTPS 控制面」，电脑保留「公益后端」，两端均保留「永不收费」但不列地域。「提供」改为「账号、设备、信令与候选交换」，详情不再直接说明不提供中继；`F/phone/business/PhoneAuthModals.kt:135`、`F/desktop/business/DesktopAuthDialogs.kt:93`。 |
| C45 | 两端 · 官方详情／额外地址和测量信息 | 仔细看才发现 | 多/少了控件 | 界面：现有地址、测量字段和内容顺序可独立调整。 | 官方详情用「账号 → 线路 → 提供」，无地址、HTTPS 诊断或单独「延迟」行；`P/js/modal-auth.js:26`。 | 两端均增「地址」；手机在「提供」后另列「延迟」，电脑在原账号／线路信息之外显示 HTTPS 状态。字段已有；原型的线路目录另见 C21。`F/phone/business/PhoneAuthModals.kt:131`、`F/desktop/business/DesktopAuthDialogs.kt:91`、`F/desktop/business/DesktopServerDialogs.kt:111`。 |

#### 自有服务器详情、复登录与移除

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C26 | 两端 · 自有详情 / 单服务器退出 | 一眼能看出来 | 多/少了控件 | 界面 | 自有服务器详情只有删除与关闭，没有保留这条配置的单独退出按钮；`P/js/modal-auth.js:108`、`P/js/modal-auth.js:115`。 | 已登录的自有服务器可单独「退出登录」并保留配置，详情随后切换为未登录；删除仍是独立动作；`F/phone/business/PhoneServerModals.kt:112`、`F/desktop/business/DesktopServerDialogs.kt:143`、`F/integration/UiActions.kt:10`。 |
| C27 | 电脑 · 自有详情 / 删除确认 | 仔细看才发现 | 交互与动效 | 界面 | 一次点击「删除服务器」即移除并关窗；`P/js/modal-auth.js:115`、`P/js/modal-auth.js:238`。 | 电脑先在同一个详情里显示「确认移除…的配置及登录信息？」并把按钮改成「确认删除」，再次点击才提交；手机第一次点击即提交，确认配置消失后关闭；`F/desktop/business/DesktopServerDialogs.kt:149`、`F/phone/business/PhoneServerModals.kt:121`。 |
| C29 | 两端 · 自有详情 / 能力和指纹呈现 | 仔细看才发现 | 布局与间距 | 界面 | 副标题先标「打洞 + 中继」或「仅打洞」，未登录才追加状态；「证书指纹」是带标签的分组等宽行；`P/js/modal-auth.js:96`、`P/js/modal-auth.js:101`。 | 两端副标题都改成已登录或未登录。手机另设「中继能力」行并区分支持、不支持、尚未取得，指纹显示存储值而不做四位分组；电脑不列中继能力，把指纹改成单独的四列卡片。现有状态能补能力及指纹标签，同时保留未知状态；`F/phone/business/PhoneServerModals.kt:91`、`F/desktop/business/DesktopServerDialogs.kt:126`、`F/desktop/DesktopComponents.kt:449`、`F/integration/UiModelProjection.kt:9`。 |
| C30 | 两端 · 自有详情 / 辅助操作 | 仔细看才发现 | 多/少了控件 | 界面 | 地址、延迟及指纹是阅读项，没有复制、编辑和测量入口；`P/js/modal-auth.js:98`。 | 地址可复制：手机同行图标，电脑另起链接。手机新增「编辑地址与信任」「测量到服务器」「查看候选线路」；电脑已登录详情新增「测服务器延迟」。手机编辑复用三步弹窗并预填原档案；`F/phone/business/PhoneServerModals.kt:95`、`F/phone/business/PhoneServerModals.kt:100`、`F/desktop/business/DesktopServerDialogs.kt:18`、`F/desktop/business/DesktopServerDialogs.kt:143`。 |

#### Tailscale 详情与操作反馈

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C32 | 两端 · Tailscale 详情 / 本机信息与线路说明 | 仔细看才发现 | 多/少了控件 | 界面 | Tailnet 后依次有「本机名」「线路」，用一句话解释直连优先、失败走 DERP；没有本机地址行；`P/js/modal-auth.js:59`、`P/注意事项.md:89`。 | 手机省掉本机名，显示本机地址；电脑保留取自本机设备配置的名称，新增本机地址及复制链接。两端都不显示原型的线路说明；`F/phone/business/PhoneAuthModals.kt:214`、`F/phone/PhoneModel.kt:263`、`F/desktop/business/DesktopAuthDialogs.kt:167`、`F/desktop/DesktopModel.kt:304`。 |
| C33 | 两端 · 官方/自有/Tailscale 详情 / 危险动作 | 仔细看才发现 | 颜色与样式 | 界面 | 官方及 Tailscale 的「退出登录」、自有的「删除服务器」使用红字浅红底，「关闭」为次按钮；`P/js/modal-auth.js:34`、`P/js/modal-auth.js:64`、`P/js/modal-auth.js:115`、`P/css/components.css:218`。 | 对应退出或删除使用中性次按钮。手机关闭仍是次按钮，电脑官方及 Tailscale 详情把关闭提升为蓝色主按钮；`F/phone/business/PhoneAuthModals.kt:145`、`F/phone/business/PhoneAuthModals.kt:220`、`F/phone/business/PhoneServerModals.kt:121`、`F/desktop/business/DesktopAuthDialogs.kt:100`、`F/desktop/business/DesktopAuthDialogs.kt:172`、`F/desktop/business/DesktopServerDialogs.kt:150`。 |
| C34 | 两端 · 登录、退出与移除 / 成功提示 | 仔细看才发现 | 状态缺失 | 界面 | 登录、接入 Tailnet、添加/复登/删除服务器及退出有专用成功提示条；`P/js/modal-auth.js:162`、`P/js/modal-auth.js:171`、`P/js/modal-auth.js:178`、`P/js/modal-auth.js:195`、`P/js/modal-auth.js:221`、`P/js/modal-auth.js:226`、`P/js/modal-auth.js:238`。 | 这些弹窗动作成功时主要靠关窗或状态刷新；手机公共提交只对失败出提示条，电脑弹窗提交关闭了通用提示条。电脑账号菜单的「退出全部登录」走会播报结果的入口，不在此缺失内；新注册也有专用成功提示；`F/phone/PhoneModel.kt:311`、`F/phone/PhoneModel.kt:414`、`F/desktop/DesktopModel.kt:371`、`F/desktop/DesktopModel.kt:387`、`F/desktop/DesktopModel.kt:513`、`F/desktop/DesktopModel.kt:589`。 |

#### 账号菜单、「我的账号」与显示身份

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C35 | 两端 · 「我的账号」 / 已登录密码（共用读取合并） | 一眼能看出来 | 多/少了控件 | 界面 | 禁止在任何已登录界面显示账号密码；「我的账号」只列名字、来源和当前显示状态，没有密码行；`P/注意事项.md:14`、`P/js/modal-auth.js:131`。 | **手机**点「我的」页头部进弹窗，当前显示身份为有效官方或自有账号时才画密码行，默认八点掩码，眼睛可显示或隐藏；当前显示 Tailscale 或无身份时不画。**电脑**从账号菜单进「我的账号」，正式运行时显示「已保存的密码」及「显示」按钮，默认没有密码值或掩码；仅 Tailscale 时这颗按钮也在，点击返回无密码。两端点击后都经共用读取状态读取当前展示身份，仅安全存储返回 `Saved` 时展示明文，未保存或不可读显示状态，切换身份、密码版本变化或离场会隐藏。两处都不是只能看掩码；`F/phone/PhoneMinePage.kt:28`、`F/phone/business/PhoneAccountModals.kt:57`、`F/phone/business/PhonePasswordRow.kt:10`、`F/desktop/DesktopPopovers.kt:223`、`F/desktop/business/DesktopAccountDialogs.kt:76`、`F/desktop/business/DesktopAccountDialogs.kt:106`、`F/integration/UiPasswordState.kt:16`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:397`。 |
| C36 | 电脑 · 显示身份弹窗 / 点选后 | 一眼能看出来 | 交互与动效 | 界面 | 点选立即更新勾选和展示身份，弹窗留在前台，按「确定」才关；`P/js/modal-route.js:73`、`P/js/modal-route.js:122`。 | 电脑保存成功即关闭选择弹窗，底部「确定」只用于手动关闭；失败才留在原弹窗。手机保存后保留弹窗，与原型相同；`F/desktop/DesktopModals.kt:196`、`F/phone/business/PhoneAccountModals.kt:98`。 |
| C38 | 两端 · 账号列表、显示选择、电脑菜单及手机「我的」头部／来源标签 | 仔细看才发现 | 文案 | 界面 | 固定来源名为「官方服务器 / 自有服务器 / Tailscale」；自有和 Tailscale 的账号列表补主机或 Tailnet，电脑菜单使用固定来源标记；`P/js/core.js:95`、`P/js/modal-auth.js:135`、`P/js/modal-route.js:87`、`P/js/desktop-shell.js:142`。 补充证据：`P/js/core.js:96`、`P/js/pages.js:80`、`P/css/pages.css:475`、`P/注意事项.md:13`。 | 共用投影把 `sourceName` 同时填入来源名与附注，账号列表会重复同一名称；显示选择及电脑菜单标记也用实例来源名而非固定来源类别。自有主机可用现有档案补齐，真实 Tailnet 名受 C31 的字段限制；`F/integration/UiModelProjection.kt:44`、`F/phone/business/PhoneAccountModals.kt:45`、`F/phone/business/PhoneAccountModals.kt:106`、`F/desktop/business/DesktopAccountDialogs.kt:68`、`F/desktop/DesktopModals.kt:207`、`F/desktop/DesktopPopovers.kt:214`。 手机「我的」头部同样可显示「官方服务」、具体自有服务器名或「内置 Tailscale」，而不是三个固定类型标记。 补充证据：`F/phone/PhoneMinePage.kt:56`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/AndroidPlatformConfiguration.kt:18`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/TailscaleState.kt:17`。 |
| C39 | 两端 · 「我的」头部、账号与显示选择／自有身份自动顺序 | 仔细看才发现 | 功能模型不同 | 界面：统一端内展示顺序及选择器，沿用已有身份和配置，不移除手选持久化。 | 官方 > 自有 > Tailscale；有多个自有服务器时自动取服务器列表第一项，手选身份失效后回自动。`P/js/core.js:95`、`P/js/modal-route.js:87`、`P/注意事项.md:134`。 | 大类优先级一致，同类按最近登录倒序，会展示另一台自有服务器；手机头部和显示身份里的自动预告都受影响。正式手选还会跨启动保存，退出或失效撤销，原型不持久化；不用为调整排序废掉已有持久化。`F/phone/PhoneModel.kt:442`、`F/phone/business/PhoneAccountModals.kt:89`、`F/integration/UiProjection.kt:46`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Identities.kt:21`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:63`。 |
| C40 | 电脑 · 显示身份弹窗 / 选项布局 | 仔细看才发现 | 布局与间距 | 界面 | 每个选项最小高 62，右侧始终预留勾选位；选中时主副标题同为蓝色；`P/js/modal-route.js:76`、`P/css/route.css:301`、`P/css/route.css:346`。 | 电脑单行项没有最小高度，未选行也没有预留勾选宽度；选中「自动」时副标题仍为灰色，深色选中底色更淡。手机组件保留了最小高度、勾选位和副标题选中色；`F/desktop/DesktopModals.kt:217`、`F/phone/business/PhoneModalParts.kt:79`。 |
| C41 | 电脑 · 未登录账号菜单 / 登录按钮区 | 几乎看不出来 | 布局与间距 | 界面 | 头像区上 10、下 8，按钮槽上 6、下 4；登录按钮高 40，使用 14.5 的字级；`P/js/desktop-shell.js:136`、`P/css/desktop.css:917`、`P/css/desktop.css:946`。 | 头像区上下各 10，按钮槽上下各 6；按钮同高但用通用主按钮的 16 字级。未登录标题、副标题、头像及登录动作顺序一致；`F/desktop/DesktopPopovers.kt:201`、`F/desktop/DesktopComponents.kt:192`。 |

#### 共用弹窗布局与样式

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C42 | 电脑 · 账号详情、显示身份、连接选线等／内容溢出 | 仔细看才发现 | 布局与间距 | 界面 | `.dialog-body` 单独滚动，标题及操作区留在外面；普通详情行最小高 52，并有键值间距；`P/css/shell.css:289`、`P/css/components.css:374`、`P/js/modal-auth.js:143`。 设备选线的标题与按钮也在候选滚动区之外；`P/js/page-device.js:118`。 | 电脑宿主滚动整个内容列，窗口较矮或列表较长时标题、正文和按钮一起滚；通用详情行只有上下内边距，无 52 最小高，也无单独键值间距。手机已单独滚动正文，并保留详情行最小高度及间距；`F/desktop/DesktopModals.kt:49`、`F/desktop/DesktopModals.kt:136`、`F/phone/PhoneComponents.kt:541`、`F/phone/PhoneComponents.kt:558`。 默认线路和设备选线也用此宿主；候选过多或展开连接前画质设置时，底部按钮跟着内容滚动。`F/desktop/DesktopConnectModals.kt:84`、`F/desktop/business/DesktopRouteDialogs.kt:82`。 |
| C43 | 两端 · 浅色主题 / 方法卡、表单与核对块 | 仔细看才发现 | 颜色与样式 | 界面 | 浅色时将方法卡、弹窗输入、指纹块和等待块切到较浅的 `surface-2`；`P/css/components.css:285`、`P/css/pages.css:535`、`P/css/pages.css:551`、`P/css/pages.css:567`。 | 两端方法卡、默认弹窗输入、指纹块，以及手机等待卡仍用较深的 `surface3`；两档颜色已在浅色主题定义中，区别在组件取值；`F/phone/business/PhoneModalParts.kt:38`、`F/phone/PhoneComponents.kt:485`、`F/phone/PhoneComponents.kt:597`、`F/phone/PhoneComponents.kt:639`、`F/desktop/DesktopModals.kt:161`、`F/desktop/DesktopComponents.kt:353`、`F/desktop/DesktopComponents.kt:449`、`F/theme/OreachTheme.kt:85`。 |

### D · 电脑端外壳与业务页

#### 外壳、标题栏与侧栏

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D01 | 电脑 · 主窗口／紧凑宽度 | 一眼能看出来 | 布局与间距 | 界面 | 桌面以 1200×760 排版，侧栏 236px，内容左右各留 44px；视口收窄时等比缩放，设备工具栏仍保留完整图标和标签。720px 规则只切换评审栏；`P/css/shell.css:153`、`P/css/shell.css:317`、`P/css/desktop.css:91`、`P/css/desktop.css:234`、`P/js/app.js:349`。 | 原生窗口按实际宽度重排，无应用侧最小宽度或紧凑断点；侧栏和内容边距仍固定。以 650dp 为例，业务内容只余约 326dp，Windows 设备的四个带文案工具均分余宽，仍是单行标签，出现截断。弹出菜单另有视口限宽、限高和翻转，不能据此认为页面也做了紧凑适配；`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:84`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:111`、`F/desktop/DesktopShell.kt:227`、`F/desktop/DesktopComponents.kt:517`、`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/DesktopDevicePage.kt:150`、`F/desktop/DesktopPopovers.kt:52`。 |
| D02 | 电脑 · 通知铃／未登录或无待审批 | 一眼能看出来 | 状态缺失 | 界面 | 铃铛右上角固定渲染红点，登录前后均有；打开通知也不会清点。7px、右 9px、上 7px，两种主题都用同一红色令牌；`P/js/desktop-shell.js:38`、`P/css/desktop.css:52`、`P/css/tokens.css:32`。 | 只有待审批数大于零时才渲染同位置的红点；计数来自有效的服务器待批请求和 Tailnet 待批请求，普通通知文字不会点亮。这里记录红点的显示条件，审批业务归 460；`F/desktop/DesktopShell.kt:181`、`F/desktop/DesktopModel.kt:548`、`F/desktop/DesktopPopovers.kt:185`。 |
| D04 | 电脑 · 首次进入桌面／已有可见设备 | 一眼能看出来 | 交互与动效 | 界面 | 无上次桌面选中项时，先打开第一台在线设备；都离线则打开第一台可见设备；无设备才打开「全部设备」；`P/js/desktop-shell.js:17`、`P/css/desktop.css:156`。 | 桌面模型固定初始化为「全部设备」；已有账号和设备也要再点一台才进设备页；`F/desktop/DesktopModel.kt:281`、`F/desktop/DesktopShell.kt:104`、`F/desktop/DesktopModel.kt:476`。 |
| D05 | 电脑 · 全局操作反馈 | 一眼能看出来 | 布局与间距 | 界面 | 提示条贴主窗口底部居中，距底 36px；`P/js/core.js:150`、`P/css/components.css:397`、`P/css/components.css:416`。 | 提示组合由根容器从顶部放置；`DToast` 只填满宽度，其内部底部对齐不等于窗口底部对齐。触发刷新、复制或未接入提示时，反馈出现在窗口顶部；`F/desktop/DesktopShell.kt:80`、`F/desktop/DesktopShell.kt:124`、`F/desktop/DesktopComponents.kt:501`。 |
| D06 | 电脑 · 更多菜单／点击普通操作项 | 仔细看才发现 | 交互与动效 | 界面 | 除明确保留的项目外，点弹出菜单项先收起，再执行；「帮助与反馈」「检查更新」、设备「刷新」等都遵循此规则；`P/js/app.js:319`、`P/js/desktop-shell.js:153`、`P/js/desktop-shell.js:169`、`P/css/desktop.css:837`。 补充证据：`P/js/desktop-shell.js:149`、`P/js/app.js:324`。 | 打开弹窗、导航等会清掉弹层；仅报未接入的主菜单项、设备刷新等回调不清弹层，提示或刷新后菜单仍在；`F/desktop/DesktopPopovers.kt:89`、`F/desktop/DesktopPopovers.kt:231`、`F/desktop/DesktopPopovers.kt:255`、`F/desktop/DesktopModel.kt:484`、`F/desktop/DesktopModel.kt:552`。 账号菜单的「退出全部登录」也可能只更新菜单内容不收起，尤其从线路与登录页操作时。 补充证据：`F/desktop/DesktopPopovers.kt:198`、`F/desktop/DesktopPopovers.kt:223`、`F/desktop/DesktopModel.kt:589`、`F/desktop/DesktopShell.kt:78`。 |
| D07 | 电脑 · 标题栏四个业务按钮／悬停 | 仔细看才发现 | 状态缺失 | 界面 | 悬停可读「手机作副屏」「通知」「账号」「菜单」；`P/js/desktop-shell.js:38`、`P/css/desktop.css:38`。 | 通用标题按钮收到 `title` 却未渲染提示；独立账号按钮也没有同类提示。悬停无法靠文字识别这些图标；`F/desktop/DesktopShell.kt:181`、`F/desktop/DesktopShell.kt:186`、`F/desktop/DesktopShell.kt:211`。 |
| D08 | 电脑 · 标题栏账号入口／登录前后 | 仔细看才发现 | 图标 | 界面 | 未登录是无底的 20px 人形线稿；登录后是无来源外圈的 24px 圆头像；`P/js/desktop-shell.js:38`、`P/css/desktop.css:62`。 | 未登录变成灰底圆形占位头像，内侧人形图标缩至 12dp；登录后头像外圈随来源变色。账号菜单内容不在本项；`F/desktop/DesktopShell.kt:151`、`F/desktop/DesktopShell.kt:186`、`F/theme/PrototypeImages.kt:59`。 |
| D09 | 电脑 · 标题栏及设备锚点菜单／深浅主题 | 仔细看才发现 | 颜色与样式 | 界面 | 菜单用描边加外投影与背景分层，浅色有单独的投影规格；`P/js/desktop-shell.js:187`、`P/css/desktop.css:813`、`P/css/desktop.css:825`。 | 锚点菜单只有底色、圆角和边框，无外投影；这里不含另有投影的居中模态弹窗；`F/desktop/DesktopPopovers.kt:64`、`F/theme/PrototypeModal.kt:95`。 |
| D10 | 电脑 · 侧栏切页／长列表返回 | 仔细看才发现 | 交互与动效 | 界面 | 按视图记忆内容区滚动位置，切去别页再回来恢复原位；`P/js/app.js:16`、`P/js/app.js:54`、`P/css/shell.css:205`。 | 页面分支各自使用组合内的滚动状态，没有按视图恢复的位置记录；例如从已滚动的设备列表切去设置再返回，列表分支会重建；`F/desktop/DesktopShell.kt:104`、`F/desktop/DesktopComponents.kt:517`。 |
| D41 | 电脑 · 左侧栏／分组图标与离线设备名 | 仔细看才发现 | 颜色与样式 | 界面：侧栏颜色令牌。 | 三组标题为正常正文色的线框图标，设备行前有状态圆点或方形图标，离线名称仍用侧栏正文色；`P/js/desktop-shell.js:56`、`P/js/desktop-shell.js:78`、`P/css/desktop.css:91`。 | 三个分组头图标直接使用高亮蓝色；离线设备的名称使用次要文字色，深浅色均适用；`F/desktop/DesktopShell.kt:285`、`F/desktop/DesktopShell.kt:346`。 |

#### 全部设备

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D13 | 电脑 · 全部设备／已登录、列表为空 | 一眼能看出来 | 交互与动效 | 界面 | 空态仅按可见设备数量分支，空列表展示「登录后，你名下的设备会出现在这里」和「去登录」；`P/js/desktop-pages.js:86`、`P/css/pages.css:204`、`P/注意事项.md:185`。 | 未登录空态保持相同；已登录空态改成「设备列表暂时为空，可刷新或检查其他设备的登录状态」，主按钮为「刷新设备」并触发刷新；`F/desktop/DesktopDevicesPage.kt:208`、`F/desktop/DesktopDevicesPage.kt:233`。 |
| D15 | 电脑 · 全部设备／本机行 | 仔细看才发现 | 文案 | 界面 | 有可见设备时，本机行有「本机」标签及绿色「在线」；`P/js/desktop-pages.js:101`、`P/css/desktop.css:550`。 | 保留本机标签，行尾用「引擎已就绪／引擎未就绪」，取决于是否有引擎信息。显示语义从设备在线变为引擎就绪；`F/desktop/DesktopDevicesPage.kt:132`、`F/desktop/DesktopDevicesPage.kt:151`、`F/desktop/DesktopModel.kt:364`。 |
| D16 | 电脑 · 全部设备／服务器列表有下一页 | 仔细看才发现 | 多/少了控件 | 界面 | 展示当前账号下的完整设备分组，没有续页按钮；`P/js/desktop-pages.js:101`、`P/css/desktop.css:515`。 | 对每个带下一页游标的服务器，在列表末尾显示「加载更多设备」；这是接真实分页后新增的可达入口；`F/desktop/DesktopDevicesPage.kt:99`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:289`。 |

#### 设备主页面、详情与工具

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D22 | 电脑 · 设备主页面／标题与账号栏 | 一眼能看出来 | 布局与间距 | 界面 | 「更多」紧跟设备名；下一行从左到右显示「绑定了 N 个账号」和来源标签，空间不足时可换行；`P/js/desktop-pages.js:52`、`P/css/desktop.css:260`、`P/css/desktop.css:296`。 | 设备名占余宽，把「更多」推到内容右侧；下一行左侧改为设备 ID，标签放在右端，无绑定数量也无换行容器；`F/desktop/DesktopDevicePage.kt:45`、`F/desktop/DesktopDevicePage.kt:62`、`F/desktop/DesktopDevicesPage.kt:36`。 |
| D23 | 电脑 · 设备菜单与详情／重命名、删除 | 仔细看才发现 | 功能模型不同 | 界面（正式账号操作已接入） | 更多里有刷新、详情、重命名、删除；重命名和删除是提示占位，详情有重命名和完成；`P/js/desktop-shell.js:169`、`P/js/page-device.js:128`、`P/js/modal-misc.js:145`、`P/css/desktop.css:837`。 | 源账号适用时可进真实重命名表单；可撤销注册时，菜单及详情额外提供删除确认，列设备、来源、账号及撤销影响。Tailnet 不允许重命名或撤销此类账号注册；`F/desktop/DesktopPopovers.kt:255`、`F/desktop/business/DesktopDeviceDialogs.kt:67`、`F/desktop/business/DesktopDeviceRevocation.kt:42`、`F/integration/UiDeviceRevocation.kt:26`。 |
| D25 | 电脑 · 更多工具弹窗／列表密度 | 仔细看才发现 | 布局与间距 | 界面 | 七项使用最小 66px 的列表行，行间有细分隔；`P/js/desktop-pages.js:215`、`P/css/components.css:61`、`P/css/components.css:78`。 | 七项固定为 52dp，未绘制相邻工具分隔线，列表整体更短、更密；`F/desktop/business/DesktopDeviceDialogs.kt:103`。 |

#### 远程协助与收藏设备

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D27 | 电脑 · 远程协助／本设备已注册 | 一眼能看出来 | 布局与间距 | 界面：仅处理整宽 ID 子卡等可独立调整的排布；恢复验证码、复制分享内容及每账号开关行为见 A15–A24。 | 上方「本设备」卡正文为横排三列：本设备 ID、验证码及图标操作、「复制并分享」，下方一句状态说明；`P/js/desktop-pages.js:119`、`P/css/desktop.css:566`、`P/css/desktop.css:606`。 | 改成整宽的 ID 子卡，下一行左侧说明、右侧「复制设备 ID」；再向下挂载来源开关、ID 和请求入口，明显拉高本设备卡。这项仅计桌面排布；验证码、监听分账号、复制内容和审批模型由 460 计；`F/desktop/DesktopAssistPage.kt:44`、`F/desktop/DesktopAssistPage.kt:70`、`F/desktop/DesktopAssistPage.kt:97`、`F/desktop/business/DesktopApprovalDialogs.kt:73`。 |
| D28 | 电脑 · 远程协助／多条最近连接 | 一眼能看出来 | 布局与间距 | 界面 | ID 胶囊在内容区内自动换行，星标、ID、删除同在一枚胶囊内；`P/js/desktop-pages.js:142`、`P/css/desktop.css:675`。 | 胶囊只有一个横向滚动行，缩窄窗口或积累多条记录后，后面的条目要横向滚动才能看到；`F/desktop/DesktopAssistPage.kt:133`、`F/desktop/DesktopAssistPage.kt:149`、`F/desktop/DesktopComponents.kt:603`。 |
| D29 | 电脑 · 远程协助／点击最近连接 ID | 仔细看才发现 | 交互与动效 | 界面 | 点胶囊中间的 ID 只回填伙伴输入框，仍需再点连接；`P/js/desktop-pages.js:143`、`P/js/desktop-pages.js:303`、`P/css/desktop.css:681`。 | 点 ID 跳过回填，直接弹出该设备的选线路界面。这里计桌面点击结果，不重复计收藏数据模型或选线弹窗；`F/desktop/DesktopAssistPage.kt:165`、`F/desktop/DesktopAssistPage.kt:179`。 |
| D30 | 电脑 · 收藏设备／页头添加入口 | 仔细看才发现 | 图标 | 界面 | 页头「添加收藏设备」带加号；`P/js/desktop-pages.js:157`、`P/css/desktop.css:252`。 | 专页、空态和添加按钮都在，页头按钮为纯文字。添加弹窗中验证码与账号字段的变化属于 460 的共用收藏模型，不再计一项；`F/desktop/DesktopDevicesPage.kt:254`、`F/desktop/business/DesktopLibraryDialogs.kt:29`。 |

#### 服务器页

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D34 | 电脑 · 服务器首页／添加服务器行 | 仔细看才发现 | 文案 | 界面 | 说明指出地址和证书指纹由部署 TUI 输出；共用页面模板还带「或扫码」，但桌面引导和实际添加弹窗无扫码入口；`P/js/page-servers.js:94`、`P/js/modal-auth.js:67`、`P/css/components.css:138`、`P/注意事项.md:83`。 | 行副标题简化成「粘贴服务器地址和证书指纹」，不再告诉用户从哪里取得凭证。本项只计 TUI 来源提示，不把无扫码算作桌面缺口；`F/desktop/DesktopServersPage.kt:264`。 |
| D42 | 电脑 · 服务器首页／自建服务器行的延迟样式 | 仔细看才发现 | 颜色与样式 | 界面：已有样本可以单独绘信号格并保留测量口径；不伪造无样本时的超时。 | 自建服务器行尾用信号格和延迟值，线路离线时为灰色「超时」；`P/js/page-servers.js:83`、`P/js/core.js:85`、`P/css/route.css:235`。 | 行尾统一文字「HTTPS · 测速状态」或「HTTPS · 待测速」，未接信号格；服务健康口径另见 D33。`F/desktop/DesktopServersPage.kt:251`、`F/desktop/DesktopComponents.kt:318`。 |

#### 设置页与桌面专属入口

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D37 | 电脑 · 设置／开机启动和防休眠 | 仔细看才发现 | 多/少了控件 | 界面（Windows 系统设置已接入） | 两行始终是简单的「开／关」和开关；防休眠解释「休眠后无法被远控，建议开启」；`P/js/desktop-pages.js:185`、`P/css/desktop.css:749`。 | 两行由 Windows 实际状态驱动，增加「处理中…」「不可用」「未确认」、错误说明和「刷新」；防休眠明确是应用运行期间阻止空闲休眠，仍可手动休眠。正式正常启动注入平台实现，不能拿诊断或预览的默认不可用状态代替；`F/desktop/DesktopSettingsPage.kt:55`、`F/desktop/DesktopSettingsPage.kt:103`、`F/desktop/DesktopSystemSettings.kt:66`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/settings/WindowsSystemSettings.kt:39`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/settings/WindowsSystemSettings.kt:106`。 |
| D38 | 电脑 · 设置／关于版本 | 仔细看才发现 | 文案 | 界面 | 「版本」显示辰夕易达应用版本及许可证，右侧「检查更新」；`P/js/desktop-pages.js:204`、`P/css/desktop.css:749`。 | 「版本」改为引擎版本或「引擎未加载」；平台窗口标题已有产品版本来源，但关于页未展示。本项比较版本对象，不比较样例数字；`F/desktop/DesktopSettingsPage.kt:88`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:114`。 |

### E · 手机与电脑远控中界面

#### 两端共用：线路、画质、统计与会话状态

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E05 | 两端 · 会话内线路列表／当前和下次选中反馈 | 一眼能看出来 | 状态缺失 | 界面：用已有快照区分「当前在用」和「下次选择」、呈现选择结果；在线换线与查询能力见 E01。 | 当前线路打勾；候选有来源和延迟信号，手机有来源图标。换线成功更新勾选并给提示；伙伴会话只给一条路径说明。`P/js/session.js:204`、`P/js/session.js:265`、`P/js/phone-session.js:210`、`P/js/core.js:79` | 候选按已授权对象及远控用途投影；文本区分到设备／服务器、待测／失败／过期。勾选只认当前 `auth.routeId`，不显示已选的下次候选；桥只转发失败提示，不显示 `SelectRoute` 成功结果。普通候选限时，Tailnet 本次候选还会被消费；页面不能就地刷新。手机空列表会接着再显示一条路径说明。`F/integration/UiRemoteProjection.kt:20`、`F/session/RemoteSessionModels.kt:18`、`F/session/RemoteControlCenter.kt:238`、`F/session/RemoteOperationPanel.kt:297`、`F/integration/UiRemoteInputBridge.kt:38`、`D/RouteDiscovery.kt:46`、`D/ConnectionStore.kt:197` |
| E09 | 两端 · 会话结果提示〔低 · 静〕 | 一眼能看出来 | 布局与间距 | 界面：在全屏宿主底部对齐，使用与文字有对比的 toast 色，桌面和手机分别定边距。 | 深底白字居中浮在屏幕下方；桌面更靠底。`P/css/components.css:396` | 挂载把 toast 放在默认顶部对齐的根 `Box`；toast 自己仅填宽，加的是内部底部 padding，没有把它锚到窗口底部。浅色主题又以白色 `surface` 配白字。提示包括保存／应用结果、输入拒绝和 PiP 失败。`F/integration/UiFormalRemoteMount.kt:147`、`F/integration/UiFormalRemoteMount.kt:169`、`F/session/Controls.kt:434`、`F/theme/OreachTheme.kt:91` |
| E07 | 两端 · 连续拖动码率〔中 · 静→验〕 | 仔细看才发现 | 交互与动效 | 界面：拖动用本地草稿显示，提交合并或在结束时保存；同步真实版本和失败结果。 | 拖动只原地改读数、估算或当前菜单勾选，保持面板不重绘。`P/js/session.js:275`、`P/js/phone-session.js:601` | 每次按下、移动会用当前快照版本提交保存，显示值依赖提交回填；同一旧版本的第二次保存会被拒绝为「配置已更新，请重新选择」。可静态确认每次提交和版本拒绝条件，拖动表现未实机测。`F/session/Controls.kt:120`、`F/session/RemoteNextStreamControls.kt:60`、`F/session/RemoteStreamConfiguration.kt:32`、`F/integration/UiFormalRemoteMount.kt:86`、`D/StreamConfigurationOwner.kt:12`。 |

#### Windows：远控窗口与控制中心

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E14 | Windows · 控制中心弹出、子菜单和退出菜单〔中 · 静〕 | 一眼能看出来 | 交互与动效 | 界面：锚到控制中心按钮，统一子菜单定位、鼠标／键盘打开方式与关闭状态；另保留码率拖动不关菜单。 | 主菜单锚在按钮下；子菜单随各自父项悬停在左侧展开，普通选择后关闭，点空白或 `Esc` 收起。`P/js/desktop-shell.js:178`、`P/css/desktop.css:983`、`P/js/app.js:318` | 主菜单固定贴窗口右上，左侧子菜单与主菜单顶部对齐，需点击打开；普通选择不关闭，关闭只改 `expanded`，重开可沿用原 `section`。外壳 `Esc` 只处理 `model.modals/popover`，不处理正式控制中心的本地状态。`F/session/RemoteControlCenter.kt:50`、`F/session/RemoteControlCenter.kt:105`、`F/desktop/DesktopRemoteWindow.kt:85`、`F/desktop/DesktopShell.kt:79` |
| E20 | Windows · 标题栏、菜单表面与新建标签〔低 · 静〕 | 仔细看才发现 | 颜色与样式 | 界面：复用主题和锚定菜单样式，区分一级导航与直接动作；新标签仍按占位处理。 | 标签贴标题栏底部；菜单随主题，箭头只给有子菜单的项目。新建标签点后显示原型占位。`P/css/desktop.css:813`、`P/css/desktop.css:1064`、`P/js/session.js:82`、`P/js/session.js:202` | 标签在标题栏中线对齐；控制中心固定深灰白字，浅色主题也不变。通用行给全屏、最小化、退出同样的右箭头，虽然它们不是子页。新建标签仍只有提示。`F/desktop/DesktopRemoteWindow.kt:51`、`F/session/RemoteControlCenter.kt:131`、`F/session/RemoteControlCenter.kt:158`、`F/session/RemoteControlCenter.kt:197` |

#### Android：横屏、操作首页、PiP 与热区

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E22 | Android · 退出远控、系统返回〔高 · 静〕 | 一眼能看出来 | 交互与动效 | 界面：恢复退出确认；返回优先收键盘、弹窗或操作子页，再处理退出。沿用释放输入和真正停止链。 | 「操作 → 退出远控」先打开底部确认框，可取消；网页 `Escape` 可收当前弹层。`P/js/phone-session.js:515`、`P/js/session.js:182`、`P/css/shell.css:254`、`P/js/app.js:330` | 退出砖直接释放输入并请求停止，无确认。系统返回一旦交给应用，`PhoneShell` 只要有 `session` 就先 `closeSession()`，不会先收正式远控根内的操作页或键盘。`F/session/RemoteOperationPanel.kt:157`、`F/session/RemoteSessionScreen.kt:63`、`F/phone/PhoneShell.kt:115`、`F/phone/PhoneModel.kt:487`、`A/MainActivity.kt:100` |
| E28 | Android · 操作首页声音砖〔中 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 界面：在现有可用音轨和音量回调上调整按钮反馈与禁用原因，保留真实能力判定。 | 默认亮起；开／关只改模拟布尔值并提示「已打开声音／已静音」。`P/js/phone-session.js:25`、`P/js/phone-session.js:181`、`P/js/phone-session.js:489` | 砖按实际播放能力启用，亮态读真实百分比，开关发 `0/100`，没有原型的成功 toast。无立体声播放能力时禁用。这是本机播放控制，不是向被控端送麦克风或设置被控端静音。`F/session/RemoteOperationPanel.kt:157`、`F/session/RemoteSessionModels.kt:138`、`F/session/RemoteSessionModels.kt:188`、`A/media/AndroidMediaPort.kt:241`、`A/media/ClientPlaybackVolume.kt:54` |
| E27 | Android · 左侧热区的右键态、预留态〔中 · 静〕 | 仔细看才发现 | 状态缺失 | 界面：保留原生右键能力门控和释放，修现有热区的徽标及无须打开操作面板的预留反馈。 | 非全屏左侧三段；第一段按住时显示蓝底右键徽标，另两段立即回显「敬请期待」。`P/js/phone-session.js:145`、`P/js/phone-session.js:587`、`P/css/keymap.css:3` | 三段仍在，第一段只在可控制且满足平台的右键／绝对鼠标条件时进入，按触点释放并清理；徽标沿用黑底。后两段改写 `state.notice`，但该字段只在「操作」面板绘制，正常画面点击时没有即时提示。`F/session/RemoteSessionScreen.kt:310`、`F/session/RemoteSessionScreen.kt:364`、`F/session/RemoteSessionScreen.kt:428`、`F/session/RemoteOperationPanel.kt:64`、`A/media/AndroidRemotePlatform.kt:43` |
| E30 | Android · 操作面板／玻璃底、滚动与工具条小圆钮 | 仔细看才发现 | 交互与动效 | 界面：调整面板自身材料、每页滚动与小圆钮反馈，不能为此重建画面。 | 操作侧板用磨砂背景；只在同一子页重绘时记滚动，工具轨收起后小圆钮有描边、阴影和入场。`P/js/phone-session.js:406`、`P/css/remote.css:492`、`P/css/keymap.css:27`。 | 正式面板用半透明实色，普通子页共用滚动状态；三种隐藏模式、小圆钮入口已接，小圆钮主要有按压反馈。面板换页动效另见 F44。`F/session/RemoteOperationPanel.kt:64`、`F/session/RemoteOperationPanel.kt:100`、`F/session/RemoteOperationPanel.kt:575`、`F/session/RemoteToolbar.kt:108`。 |

#### Android：「显示／外设／更多／系统快捷操作」子页

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E37 | Android · 显示 → 流量估算〔低 · 静〕 | 一眼能看出来 | 多/少了控件 | 界面：如保留提示，用明确标为预算估算的值，注明依据下次配置还是已提交的当前配置。 | 显示「预计每分钟约」，随预设、自定义码率和帧率更新。`P/js/phone-session.js:91`、`P/js/phone-session.js:228`、`P/js/phone-session.js:601` | 正式「下次连接」编辑器没有估算；旧分支也只提示配置不代表实时吞吐。实时统计的缺项见 E04。`F/session/RemoteNextStreamControls.kt:24`、`F/session/RemoteOperationPanel.kt:454` |

#### Android：键盘、快捷键与组合键

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E39 | Android · 重开键盘、PC 两页与组合键〔中 · 静〕 | 仔细看才发现 | 交互与动效 | 界面：可独立记忆上次标签页；保留真实输入的按下／抬起、失焦释放与关闭清修饰键。 | 再打开记住上次「输入法／快捷键／电脑键盘」标签；PC 两页、`Ctrl/Shift/Alt/Win` 与组合模式可高亮。普通模式下一键后清选中，组合模式保留；切标签／收起不清原型修饰键。`P/js/phone-session.js:339`、`P/js/phone-session.js:460`、`P/js/phone-session.js:543` | 两套 PC 键位、页点和组合模式都在。工具轨重开固定从 PC 开始；切标签及卸载面板都会清修饰键。普通键真实成对发送，组合模式保留的是后续按键的修饰键选择，不意味着把修饰键一直按在对端。`F/session/RemoteSessionScreen.kt:130`、`F/session/RemoteKeyboardPanel.kt:96`、`F/session/RemoteKeyboardPanel.kt:437`、`F/session/RemoteKeyboardPanel.kt:552`、`F/session/RemoteInputGestures.kt:15` |
| E40 | Android · 键盘、快捷键与鼠标／按键短回显 | 仔细看才发现 | 交互与动效 | 界面：可补局部进退动画及已提交提示；不能拿回显证明对端完成了快捷操作。 | 快捷键、普通键及鼠标动作有短暂顶中回显；`P/js/phone-session.js:442`、`P/js/phone-session.js:551`。 | 正常输入成功不弹原型式按键提示，失败由输入桥报；真实画面才表示对端执行结果。面板进场、换页过场另归 F44；`F/session/RemoteKeyboardPanel.kt:104`、`F/integration/UiRemoteInputBridge.kt:38`、`F/integration/UiInputSender.kt:58`。 |
| E41 | Android · 快捷键 → 编辑〔低 · 静〕 | 仔细看才发现 | 状态缺失 | 界面：无编辑模型时明确禁用或提示，避免可点但无响应。 | 五列快捷键含虚线「编辑」砖；点击会说明原型未展开。`P/js/phone-session.js:57`、`P/js/phone-session.js:333`、`P/js/modal-misc.js:145` | 五列及同组预置快捷键保留，普通砖走真实组合键；「编辑」砖仍可点击，但 `key=null`，回调没有任何动作或提示。`F/session/RemoteKeyboardPanel.kt:55`、`F/session/RemoteKeyboardPanel.kt:349`、`F/session/RemoteKeyboardPanel.kt:410` |

### F · 首次引导、扫一扫、按键映射与动效

#### 首次引导

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| F01 | Windows · 首次远控第 4–6 步整个控制中心场景漏播 | 一眼能看出来 | 状态缺失 | 界面：让正式控制中心及行锚点接到引导宿主。恢复原型中换线、当前流配置和设备页恢复的能力承诺另见 E01、E03、E13。 | 引导主动打开真菜单：④圈「线路」：「远控中也能随时换线路，画面不会中断。」⑤圈「画质」：「预设画质、自定义码率和帧率都在这里调。」⑥圈「最小化到后台」：「最小化后远控继续进行，设备页会显示‘被控中’。」；`P/注意事项.md:118`、`P/js/guide.js:108`。 | 前 3 步可登记目标；第 4 步只打开「请在远控窗口内打开控制中心」的外壳占位弹层。真正菜单的 `ui.expanded` 和行目标未接入引导，第 4–6 步的气泡都不会播。登记但未展示的文案为④「选择的线路用于下次连接；要立即切换，请先断开再重新连接。」⑤「这里展示当前平台支持的画质选项，按可用能力调整。」⑥「最小化后会话继续保留，可从当前会话入口返回远控画面。」；`F/desktop/DesktopGuide.kt:47`、`F/desktop/DesktopPopovers.kt:45`、`F/desktop/DesktopRemoteWindow.kt:85`、`F/desktop/DesktopRemoteWindow.kt:104`、`F/session/RemoteControlCenter.kt:119`、`F/integration/UiFormalRemoteMount.kt:160`、`F/guide/GuideRegistry.kt:438`。 |
| F02 | 两端 · 已登录但没有设备时误播未登录欢迎引导 | 一眼能看出来 | 状态缺失 | 界面 | 欢迎四步限定「没登录时的主页」；第 1 步圈「去登录」，第 2 步起打开登录选择；`P/注意事项.md:43`、`P/js/guide.js:36` | 已登录空列表的实际按钮是「刷新设备」，仍注册 `WELCOME_LOGIN`。首次未读或重看时，欢迎段只检查按钮锚点，不检查未登录，会圈住刷新按钮讲三种登录方式，再替已登录用户打开登录弹窗；`F/phone/PhoneDevicesPage.kt:111`、`F/desktop/DesktopDevicesPage.kt:239`、`F/guide/GuideRegistry.kt:117`、`F/guide/GuideOverlay.kt:188` |
| F03 | Android · 离线／未允许屏幕共享的设备仍播连接引导 | 一眼能看出来 | 状态缺失 | 界面 | 离线、无屏幕共享、本机正在控的设备先不播，等进入可连设备；手机目标为非 `off` 的电源键；`P/注意事项.md:77`、`P/js/guide.js:59`、`P/js/page-device.js:55` | 手机整块 `DeviceScreen` 无条件登记连接目标；离线和无共享的点击本来只提示不能连，引导仍可圈画面并打开选线路弹窗。看完可提前消耗设备页引导。Windows 使用 `online && !noShare && !mine` 正确控制锚点；`F/phone/PhoneDevicePage.kt:78`、`F/phone/PhoneDevicePage.kt:161`、`F/phone/PhoneDevicePage.kt:192`、`F/phone/PhoneGuide.kt:34`、`F/desktop/DesktopDevicePage.kt:101` |
| F04 | 两端 · 引导缺目标时黑屏等待、计数虚增，尾步缺失还会重播 | 一眼能看出来 | 交互与动效 | 界面 | 起播前过滤不在场的页面步骤；弹层内找不到则直接跨过；看完／跳过按段记已读。未登录协助页实际只有前两步；`P/js/guide.js:166`、`P/js/guide.js:311`、`P/js/guide.js:334`、`P/js/assist.js:57` | 起播只预检标了 `need` 的首步，其他缺目标步骤仍入总数。典型例：未登录协助页第 2 步仍显示「下一步」；随后 3–5 无本机 ID、批准／刷新、监听开关锚点，每步全屏压暗、无气泡／跳过，等 1.4 秒；从最后一个缺失目标退出不会记已读。F01 的 4–6 也走此路径；`F/guide/GuideOverlay.kt:170`、`F/guide/GuideOverlay.kt:188`、`F/guide/GuideOverlay.kt:247`、`F/guide/GuideOverlay.kt:298`、`F/guide/GuideRegistry.kt:344`、`F/phone/PhoneAssistPage.kt:81`、`F/desktop/DesktopAssistPage.kt:47` |
| F05 | Android · 操控指南看完后，访问新的普通引导可抹掉远控已读 | 一眼能看出来 | 功能模型不同 | 界面（统一已读状态的读写与按键合并） | 普通引导和远控用同一个 `seen` 对象及存储；普通页面完成时不会清掉远控已读；`P/js/guide.js:128`、`P/js/guide.js:334`、`P/js/guide.js:377`、`P/js/phone-session.js:45` | 手机壳长期持有 `GuideRegistry` 的旧 `seenKeys`；远控完成时另一实例向同一个 SecretStore 键独立写入 `remote`，没有更新壳内集合。首次远控看完后，在同一应用进程首次看完「我的」等另一段引导，壳会以旧集合加该页键整条覆盖，下一次远控可再播三步；`F/phone/PhoneShell.kt:82`、`F/guide/GuideRegistry.kt:508`、`F/guide/SecretGuideSeenStore.kt:16`、`F/integration/UiFormalRemoteMount.kt:51`、`F/integration/UiFormalRemoteMount.kt:150` |
| F07 | 两端 · 首次进入后较晚才出现目标 | 仔细看才发现 | 状态缺失 | 界面 | 重绘会重新评估当前页面；第一张卡／可连接目标没到就等，出现以后可在同页起播；`P/js/guide.js:166`、`P/js/guide.js:351` | 自动起播的 effect 依赖页面、弹层可用性与登录状态，700 ms 后检查一次。账号已加载、设备还在加载时若该次未组成引导，后来同页注册首卡／设备行不会触发再检查，需重进页面等状态变化；`F/guide/GuideOverlay.kt:87`、`F/guide/GuideOverlay.kt:183`、`F/guide/GuideOverlay.kt:209` |
| F08 | 两端 · 引导目标在卷动区外／弹层边缘 | 仔细看才发现 | 交互与动效 | 界面 | 会把不完整的目标滚进视区，并把高亮裁在滚动区、弹窗或菜单边界内；`P/js/guide.js:202`、`P/js/guide.js:261` | 登记布局边界，气泡会夹在画面内，但没有滚动拉入目标或把高亮裁在所属弹层内的路径。小屏长账号列表、线路分组或设备页下方控件可只圈到被裁切的部分；空矩形也没有与有效目标区分；`F/guide/GuideOverlay.kt:87`、`F/guide/GuideOverlay.kt:247`、`F/guide/GuideOverlay.kt:258`、`F/phone/business/PhoneAccountModals.kt:36` |
| F09 | Windows · `Esc` 跳过 | 仔细看才发现 | 交互与动效 | 界面 | `Esc` 与跳过一样结束并记已读；`P/js/guide.js:399`、`P/js/guide.js:408` | 引导有「跳过」按钮，但外壳 `Esc` 只关弹窗或菜单，无弹层时不响应引导；关了引导所用弹层也不等同记已读的跳过；`F/desktop/DesktopShell.kt:81`、`F/guide/GuideOverlay.kt:378` |
| F12 | 电脑 · 外壳第 1 步／在线绿点 | 仔细看才发现 | 文案 | 界面：现有在线点的说明。 | 「你名下的设备都在这里，绿点表示在线，点一台看它的画面。」；`P/注意事项.md:63`、`P/js/guide.js:52`。 | 「你名下的设备都在这里，点一台查看详情，再选择线路并确认连接。」在线绿点仍在，但不再说明。第 2 步已合入 F11。`F/guide/GuideRegistry.kt:187`、`F/desktop/DesktopShell.kt:334`。 |
| F13 | Android · 设备页第 1 步圈得过大 | 仔细看才发现 | 布局与间距 | 界面 | 圈画面中央的连接键；“点这里连接这台设备，连接前先选一条线路。”；`P/注意事项.md:70`、`P/js/guide.js:60` | 文字同原型，但锚点放在整块设备预览，而非内层中央电源键。Windows 圈整个设备画面符合基准；`F/guide/GuideRegistry.kt:217`、`F/phone/PhoneDevicePage.kt:192`、`F/desktop/DesktopDevicePage.kt:107` |
| F14 | 两端 · 设备页第 2、3 步的实际选线路场景 | 仔细看才发现 | 状态缺失 | 界面：用查询、无候选、已有分组及选中状态分别登记可见锚点；跨来源数据另见 B28。 | 第 2 步打开选线路弹窗并圈第一组账号标题及其线路；第 3 步圈已选线路；`P/注意事项.md:71`、`P/js/guide.js:24`、`P/js/guide.js:66` | Android 有候选时能圈第一组及选中项；无真实候选时两个目标都不登记。Windows 第 2 步圈整个候选容器（也可仅有查询提示或空状态），不含首组账号标题；引导打开弹窗后，内容的 effect 仍会走真实查询分支，重置当前选项，第 3 步要等候选及默认选择回来。无需把真实空状态替换为样例；应为不同状态提供可讲的目标；`F/phone/business/PhoneRouteModals.kt:76`、`F/phone/business/PhoneRouteModals.kt:86`、`F/desktop/DesktopGuide.kt:40`、`F/desktop/DesktopConnectModals.kt:59`、`F/desktop/DesktopConnectModals.kt:71`、`F/desktop/DesktopModel.kt:530` |
| F15 | Android · 查看安卓设备时第 5 步圈错控件 | 仔细看才发现 | 交互与动效 | 界面 | 第 5 步圈画面下工具栏；手机原型的 Windows 设备有文件／观看等工具，目标为 `.dd-actions`；安卓设备只有「设备详情」时无该目标，跳过该步；`P/注意事项.md:74`、`P/js/guide.js:69`、`P/js/page-device.js:59`、`P/js/page-device.js:77` | 非 Windows 设备的「设备详情」单按钮也登记为 `DEVICE_TOOLS`，因此在没有观看模式入口的控件上讲“可以直接选择观看模式；其他工具按当前平台支持情况开放。”；`F/phone/PhoneDevicePage.kt:168`、`F/guide/GuideRegistry.kt:246` |
| F17 | Windows · 设备页第 6 步 | 仔细看才发现 | 文案 | 界面（按设备来源说明重命名资格） | “刷新、重命名和设备详情在这里。”；`P/注意事项.md:75`、`P/js/guide.js:70` | “刷新和设备详情在这里，其他操作会说明当前支持情况。”菜单仍有「重命名」，对具备对应来源的非 Tailscale 设备启用；`F/guide/GuideRegistry.kt:253`、`F/desktop/DesktopPopovers.kt:255` |
| F18 | Windows · 全部设备第 1 步，首分组折叠 | 仔细看才发现 | 状态缺失 | 界面 | 圈第一行可进入的可见设备，不圈本机；先折叠电脑组，有手机行时可以圈下一组；`P/注意事项.md:81`、`P/js/guide.js:73`、`P/js/guide.js:149`、`P/js/desktop-pages.js:80` | 先从电脑、手机、其他的原始列表挑固定首设备，再看分组是否渲染。电脑首组折叠、手机有可见行时，手机行仍不登记 `ALL_DEVICE_ROW`，导致重看或首次进入时缺少列表这一步；`F/desktop/DesktopDevicesPage.kt:85`、`F/desktop/DesktopDevicesPage.kt:110`、`F/desktop/DesktopDevicesPage.kt:124`、`F/guide/GuideRegistry.kt:260` |
| F20 | Windows · 默认线路弹窗第 3–5 步，无候选时的高亮目标 | 仔细看才发现 | 状态缺失 | 界面（已有分组标题／空态即可作目标） | 分别圈官方、自建、Tailscale 对应路线行，选择器也能匹配各自的登录／添加入口；`P/js/guide.js:78` | Windows 把锚点放在分组标题下的行容器。③已登录官方但无候选、④有自建配置但无候选、⑤已登录 Tailscale 但无候选时，对应容器没有行，登记空容器不能等同有可高亮目标。Android 三组空时各有「暂无目标候选」行；`F/desktop/business/DesktopRouteDialogs.kt:59`、`F/desktop/business/DesktopRouteDialogs.kt:94`、`F/phone/business/PhoneRouteModals.kt:29` |
| F23 | 两端 · 远程协助引导第 4 步／圈错或漏播 | 仔细看才发现 | 交互与动效 | 界面（把批准说明和实际请求入口对齐） | ④圈「刷新验证码」并说明刷新；`P/注意事项.md:100`、`P/js/guide.js:90`、`P/js/assist.js:68` 补充证据：`P/js/desktop-pages.js:120`。 | ④的气泡已经讲「连接批准」，目标仍是刷新图标；实际按它只报「验证码刷新；当前使用明确批准的协助会话」不可用。真正的「查看协助请求」在下方，没有被此步圈到；`F/guide/GuideRegistry.kt:351`、`F/phone/PhoneAssistPage.kt:114`、`F/phone/PhoneAssistPage.kt:139`、`F/phone/PhoneModel.kt:532` Windows 有「协助请求」按钮但没登记第 4 步锚点，于是跨过此步，先发生缺目标等待。 补充证据：`F/desktop/DesktopAssistPage.kt:71`、`F/desktop/DesktopAssistPage.kt:96`、`F/guide/GuideOverlay.kt:247`。 |
| F25 | Android · 我的第 4 步「扫一扫」 | 仔细看才发现 | 文案 | 界面：使文案与当前能扫的码和真实预览字段一致；恢复原型两类码的能力归 F27。 | “服务器登录码、电脑上的登录码都在这里扫，扫到后会先给你预览。”；`P/注意事项.md:110`、`P/js/guide.js:100` | “扫描服务器凭证后先预览地址和证书指纹，核对可信来源再保存。”删除电脑码说明符合当前能力，但服务器首张预览也没有指纹，只显示名称和地址；指纹在后面的添加流程出现；`F/guide/GuideRegistry.kt:404`、`F/scan/ScanResultSheet.kt:100`、`F/phone/business/PhoneServerModals.kt:23` |
| F49 | Android · 操控指南首次显示后中途退出 | 仔细看才发现 | 交互与动效 | 界面：调整开播、读完和退出时的已读策略；覆盖写入缺口 F05 另列。 | 首次进非观看会话即标「已读」，再开始第 1 步；中途离开不会因未读自动再播。`P/js/phone-session.js:45`、`P/注意事项.md:122`。 | 正式到第 3 步点「知道了」才写入已读；在前两步离开后，下一次符合条件会再播。`F/session/RemoteOperationGuide.kt:79`、`F/session/RemoteSessionScreen.kt:205`、`F/integration/UiFormalRemoteMount.kt:150`。 |
| F51 | 电脑 · 远程协助引导第 1 步／聚焦范围 | 仔细看才发现 | 布局与间距 | 界面：a11y／引导目标覆盖实际「输入＋连接」行。 | 首步在桌面圈伙伴输入框和连接按钮的一整行；`P/js/guide.js:87`、`P/js/desktop-pages.js:139`。 | 引导目标只挂在 `DTextField` 上，右侧「连接」不在高亮内；手机本来就圈输入框。文案另见 F21；`F/desktop/DesktopAssistPage.kt:117`、`F/guide/GuideRegistry.kt:330`。 |

#### 扫一扫

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| F29 | Android · 扫一扫／入场与扫描线 | 仔细看才发现 | 交互与动效 | 界面：扫码页入场、扫描线首尾透明度。 | 扫码整屏淡入，扫描线在行程首尾渐隐，中途识别出码即停；`P/css/scan.css:3`、`P/css/scan.css:86`、`P/css/scan.css:118`。 | 扫码页直接挂载；扫描线等速循环，没有首尾透明度过渡。有效结果会停线，绿勾和结果 Sheet 动效已接；取景连续性独立列于 F48。`F/phone/PhoneShell.kt:163`、`F/scan/ScanViewfinder.kt:57`、`F/scan/ScanResultSheet.kt:64`。 |
| F30 | Android · 拒绝相机权限后在同页重新允许 | 仔细看才发现 | 状态缺失 | 界面：已有相机授权成功、恢复回调，补清除旧错误的状态，不调整 Android 权限机制。 | 原型只有取景和结果，权限由平台新增；持续取景时提示与当前状态一致；`P/注意事项.md:29`、`P/js/scan.js:47` | 拒绝会写入「没有相机权限…」。同页重新允许或由系统设置返回时，只更新 `granted` 并挂回相机，没有通知页面清除旧错误；取景已经恢复仍会显示拒绝提示，直到其他结果覆盖或离开页面。权限本身不算差异；`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidQrCamera.kt:31`、`F/phone/PhoneScanPage.kt:10`、`F/phone/PhoneScanPage.kt:22`、`F/scan/ScanScreen.kt:55` |

#### 按键映射

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| F31 | Android ·「其他设置」从标题返回或点面板外 | 一眼能看出来 | 交互与动效 | 界面（把设置草稿与画布编辑的出入口分开） | 「其他设置」是操作面板的子页，滑块即时改会话状态；返回主面板或点外部收起，不进入编辑画布；`P/js/keymap.js:116`、`P/js/keymap.js:336`、`P/js/phone-session.js:301`、`P/js/phone-session.js:313`、`P/js/phone-session.js:479` | 「其他设置」先执行 `beginEdit`。用新增的「取消／保存」能正常退出；但标题返回和面板外点击只改面板路由／开关，不结束编辑。即使没改过数值，也会跳出全屏键位编辑条、隐藏常规工具条并阻断远端输入，需再取消或保存；`F/keymap/KeymapPanel.kt:70`、`F/keymap/KeymapPanel.kt:302`、`F/session/RemoteOperationPanel.kt:71`、`F/session/RemoteSessionScreen.kt:66`、`F/session/RemoteSessionScreen.kt:114`、`F/session/RemoteSessionScreen.kt:146`、`F/session/RemoteSessionScreen.kt:199` |
| F33 | Android · 默认「按键映射启用时隐藏」下打开映射 | 仔细看才发现 | 交互与动效 | 界面 | 启用后主动收起「操作」面板，显示键位和右上小圆钮，Toast 告知工具条收在哪里；不隐藏模式保留工具条；`P/js/keymap.js:230`、`P/js/phone-session.js:418` | 开关只更新 `keymap.on`、名称和数量，面板保持展开，无启用反馈。用户自己关闭后才走浮钮分支；映射和浮钮并未缺失；`F/keymap/KeymapPanel.kt:60`、`F/keymap/KeymapModels.kt:131`、`F/session/RemoteSessionScreen.kt:84`、`F/session/RemoteSessionScreen.kt:115` |
| F35 | Android · 关闭 3D 后的基础设置 | 仔细看才发现 | 交互与动效 | 界面 | 关闭 3D 后，模式、控制区域、X／Y 灵敏度整块变灰且拒绝操作；`P/js/keymap.js:207`、`P/css/keymap.css:95` | 只有模式选择检查 `v.on`；控制区域和 X／Y 滑块仍可写入并随编辑保存，视觉上却是同一块灰掉的设置；`F/keymap/KeymapPanel.kt:417`、`F/keymap/KeymapPanel.kt:440`、`F/keymap/KeymapPanel.kt:457` |
| F36 | Android · 按键震动开关 | 仔细看才发现 | 状态缺失 | 界面：Android UI 有系统触觉反馈，可给现成 `haptic` 槽接本地回调，不改远端输入协议。 | 「点击按键时震动」可切换原型状态；原型没有实际震动；`P/js/keymap.js:121`、`P/js/keymap.js:323` | 安卓正式挂载没有填 `haptic`，所以设置显示「按键震动 · 当前不可用」、开关禁用。键位层支持可选回调，但用户路径没有提供；`F/session/RemoteSessionContract.kt:48`、`F/integration/UiFormalRemoteMount.kt:79`、`F/session/RemoteOperationPanel.kt:90`、`F/keymap/KeymapPanel.kt:327`、`F/keymap/KeymapLayer.kt:95` |
| F50 | Android · 按键映射／保存后开启新会话 | 仔细看才发现 | 功能模型不同 | 界面：端内存储策略，已有保存与加载；这是正式增强，用户确认前不回退。 | 保存用于当前会话的键位方案；每次新开手机远控时重置为默认方案，原型没有跨会话方案管理。`P/js/keymap.js:317`、`P/js/phone-session.js:45`。 | 保存把编辑后的方案写到本地 `phone` 槽，下次会话读取同一份配置；读失败或写失败有反馈，不能把这理解成已有方案库或导入导出。`F/integration/UiFormalRemoteMount.kt:46`、`F/integration/UiFormalRemoteMount.kt:56`、`F/keymap/KeymapModels.kt:162`、`F/integration/SecretKeymapStorage.kt:12`。 |

#### 动效

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| F38 | Android · 主 Tab、设备详情进出 | 仔细看才发现 | 交互与动效 | 界面 | 普通换页从下方分批升起；进详情为右侧推入，返回时新页元素从左进来；仅换页触发；`P/js/app.js:69`、`P/css/motion.css:100` | 主壳走整页淡入淡出和详情进入的右滑；退详情时是旧详情向右退出，新页仅淡入。部分页面块有自己的 `prototypeEnter`，没有接全页统一的反向逐项入场，滚动位置另见 A03；`F/phone/PhoneShell.kt:133`、`F/phone/PhoneDevicePage.kt:85`、`F/phone/PhoneComponents.kt:391` |
| F39 | Windows · 侧栏换页、全部设备错峰 | 仔细看才发现 | 交互与动效 | 界面 | Windows 换主页面用 `enter`，设备行和卡片分批升起；`P/js/app.js:60`、`P/js/app.js:69`、`P/css/motion.css:101`、`P/css/motion.css:116` | 视图直接 `when` 切换，仅个别内容块挂入场；设备详情卡改为横推，全部设备的 `DeviceRow` 未传索引，行均用默认零延迟。滚动位置另见 D10；`F/desktop/DesktopShell.kt:104`、`F/desktop/DesktopDevicePage.kt:72`、`F/desktop/DesktopDevicesPage.kt:157`、`F/theme/PrototypeTransitions.kt:19`、`F/desktop/DesktopComponents.kt:516` |
| F40 | 两端 · 导航选中反馈及桌面设备悬停 | 仔细看才发现 | 交互与动效 | 界面 | 手机只在切 Tab 时弹一下图标；Windows 选中短条生长，侧栏悬停放大图标、设备行抬升带阴影，预览图轻微放大；`P/js/app.js:38`、`P/js/desktop-shell.js:68`、`P/css/motion.css:309`、`P/css/motion.css:341` | 手机保留按压和选中颜色，换 Tab 无图标弹跳。Windows 侧栏短条直接显示，行悬停主要过渡底色；设备画面根据 `hovered` 显示提示层，没有预览缩放／淡入的对应过程；`F/phone/PhoneShell.kt:195`、`F/desktop/DesktopShell.kt:323`、`F/desktop/DesktopShell.kt:393`、`F/desktop/DesktopComponents.kt:125`、`F/desktop/DesktopComponents.kt:157`、`F/desktop/DesktopDevicePage.kt:123` |
| F41 | 两端 · 分段控件与标签指示器 | 仔细看才发现 | 交互与动效 | 界面 | 已选底板或下划线从旧位置、旧宽度滑到新位置，适用于远控分段、键盘标签、加键标签、桌面设置标签；`P/js/motion.js:6`、`P/js/motion.js:35`、`P/css/motion.css:258` | `OreachSegmented` 是各段分别变底色；远控键盘、键位选择和 Windows 设置直接让新选项显示自己的下划线，未移动同一指示器；`F/session/Controls.kt:165`、`F/session/RemoteKeyboardPanel.kt:117`、`F/keymap/KeymapPicker.kt:195`、`F/desktop/DesktopSettingsPage.kt:37` |
| F42 | 两端 · 弹窗内行入场与引导弹窗收起 | 仔细看才发现 | 交互与动效 | 界面 | 手机弹窗底升、Windows 居中缩放，合上时下沉淡出；新弹窗中选项、登录方式、账号行、连接进度项按序入场；`P/js/app.js:87`、`P/css/motion.css:138` 补充证据：`P/css/motion.css:160`、`P/js/app.js:114`。 | 普通弹窗的外层曲线和位移已接；内部错峰只在部分行接上，例如 Android 登录选择有，Windows 登录选择以及 Android 账号列表的普通行未用相同入场。引导离开场景又直接移除其弹窗，绕过普通弹窗的离场等待；`F/theme/PrototypeModal.kt:40`、`F/phone/business/PhoneAuthModals.kt:20`、`F/desktop/business/DesktopAuthDialogs.kt:22`、`F/phone/business/PhoneAccountModals.kt:38`、`F/phone/PhoneGuide.kt:47`、`F/desktop/DesktopGuide.kt:60` 两端身份选项、Tailscale 方法，以及部分账号行也缺相同的逐行入场；每类证据保留在这里。 补充证据：`F/theme/PrototypeModal.kt:74`、`F/phone/business/PhoneAuthModals.kt:16`、`F/phone/business/PhoneAuthModals.kt:182`、`F/desktop/business/DesktopAuthDialogs.kt:18`、`F/desktop/business/DesktopAuthDialogs.kt:145`、`F/phone/business/PhoneAccountModals.kt:98`、`F/desktop/business/DesktopAccountDialogs.kt:57`、`F/desktop/DesktopModals.kt:203`。 |
| F43 | 两端 · 空态与线路卡背景、数字和在线点 | 仔细看才发现 | 交互与动效 | 界面 | 空态图慢推近，线路图持续平移；玻璃扫光、延迟数字滚入、在线点呼吸；`P/css/route.css:44`、`P/css/motion.css:386`、`P/css/motion.css:413`、`P/css/motion.css:452` | 两端线路背景确有 24 秒往返平移；空主页走静态封面／玻璃，线路玻璃无扫光，数字直接用最新文本，Windows 侧栏在线点静态。不是用原型每 4 秒抖动样例值作为要求；只比较有真实更新时怎么呈现；`F/theme/PrototypeRouteBackground.kt:70`、`F/phone/PhoneComponents.kt:664`、`F/phone/PhoneDevicesPage.kt:83`、`F/desktop/DesktopDevicesPage.kt:217`、`F/desktop/DesktopServersPage.kt:111`、`F/desktop/DesktopComponents.kt:318`、`F/desktop/DesktopShell.kt:333` |
| F44 | 两端 · 正式远控开窗、操作／键盘面板、控制中心 | 仔细看才发现 | 交互与动效 | 界面（过场应保留当前媒体 Surface） | Windows 远控入场缩放；手机首进画面、鼠标和统计分段入场；「操作」从右入，往返二级页方向相反，键盘从底部入，换键盘页有过场；控制中心菜单有缩放入场；`P/js/phone-session.js:406`、`P/css/motion.css:181`、`P/css/motion.css:461` | 正式壳直接切内容；手机操作面板、子页、键盘以条件分支替换，没有上述滑入和层级切换；Windows 的正式控制中心也直接挂载。普通桌面菜单的 `prototypeEnter(Popup)` 已接，不能用它代表正式控制中心；`F/integration/UiFormalRemoteMount.kt:147`、`F/session/RemoteSessionScreen.kt:146`、`F/session/RemoteSessionScreen.kt:187`、`F/session/RemoteOperationPanel.kt:64`、`F/session/RemoteKeyboardPanel.kt:164`、`F/session/RemoteControlCenter.kt:48`、`F/desktop/DesktopPopovers.kt:66` |
| F45 | 两端 · 聚光引导与手机三步的提示动效 | 仔细看才发现 | 交互与动效 | 界面 | 普通气泡每步淡升并随聚光换位；操控指南①拖动有轨迹、捏合两个指点同步移动、滚动有示意；②三块热区错峰滑入，并画出指引线；③聚光入场并呼吸；`P/css/guide.css:20`、`P/css/guide.css:63`、`P/css/keymap.css:201`、`P/css/keymap.css:273`、`P/css/keymap.css:327`、`P/css/keymap.css:349`、`P/css/keymap.css:382` | 普通聚光有位置弹簧和呼吸，气泡等 120／400 ms 后直接出现。手机①拖动和滚动确有循环；捏合只有中间窗口缩放，两指点固定。②热区直接出现、没有连向文案的线；③固定描边，没有示范聚光的呼吸和入场；`F/guide/GuideOverlay.kt:238`、`F/guide/GuideOverlay.kt:267`、`F/guide/GuideOverlay.kt:352`、`F/session/RemoteOperationGuide.kt:151`、`F/session/RemoteOperationGuide.kt:170`、`F/session/RemoteOperationGuide.kt:249`、`F/session/RemoteOperationGuide.kt:283` |
| F46 | Android · 键位层、编辑条、选键页及组合槽 | 仔细看才发现 | 交互与动效 | 界面 | 启用后键位错峰弹入；编辑条上下收放；加键页底升、鼠标／功能键卡分批入场；组合键候位呼吸、新填槽弹一下；`P/js/keymap.js:48`、`P/js/keymap.js:172`、`P/css/keymap.css:502`、`P/css/keymap.css:648`、`P/css/keymap.css:747`、`P/css/keymap.css:836`、`P/css/keymap.css:981` | 键位视图的 `intro` 固定为 `1f`，保留按压弹簧。编辑条按 `barUp` 增删，选键页直接换内容，组合槽直接变色／填充，以上入场与候位提示未接；`F/keymap/KeymapLayer.kt:127`、`F/keymap/KeymapLayer.kt:184`、`F/keymap/KeymapPanel.kt:132`、`F/keymap/KeymapPanel.kt:157`、`F/keymap/KeymapPicker.kt:48`、`F/keymap/KeymapPicker.kt:141`、`F/keymap/KeymapPicker.kt:551` |

## 二、需要后端／引擎／平台配合

### A · 手机主页四页／共用协助

#### 远程协助与手机／电脑共用模型

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| A15 | 两端 · 远程协助／本机与伙伴设备 ID | 一眼能看出来 | 功能模型不同 | 协同（后端分配或解析短号，引擎把短号绑定到正式设备身份；再改输入与复制） | 可见协助 ID 是九位数字、每三位分组；输入框提示数字键盘，但实际只去空白、满六字符就可开始，不强验九位或纯数字；`P/js/core.js:17`、`P/js/data.js:52`、`P/js/assist.js:13`、`P/js/assist.js:48`、`P/js/assist.js:80`、`P/js/app.js:338` | 控制面登记的是与公钥绑定的 64 位十六进制 ID，同一个 ID 原样复制；伙伴框默认文本键盘、非空就可提交、只修整首尾空白。短号不能进正式控制面寻址，只改键盘或截短显示会破坏连接；`F/phone/PhoneAssistPage.kt:30`、`F/phone/PhoneAssistPage.kt:102`、`F/phone/PhoneComponents.kt:455`、`F/phone/PhoneModel.kt:516`、`R/engine/core/src/control_plane/profile.rs:296`、`R/engine/core/src/routes.rs:200`、`R/engine/core/src/routes.rs:228` Windows 同样显示并按原值复制长 ID，其伙伴输入不是九位数字格式；`F/desktop/DesktopAssistPage.kt:80`、`F/desktop/DesktopAssistPage.kt:89`、`F/desktop/DesktopAssistPage.kt:118`。 |
| A16 | 两端 · 远程协助／六字符验证码与复制方式 | 一眼能看出来 | 功能模型不同 | 协同（后端验证码生命周期与授权语义、引擎支持、双端 UI） | 发起说明要求 ID 加验证码；接收卡有六点遮罩、显隐和刷新。输入用 `maxlength=6` 和 JS `^\w{6}$`，即接受 ASCII 大小写字母、数字、下划线；刷新从 36 进制字符串截取六字符，生成字符是小写字母和数字。原型提交只验格式；`P/js/assist.js:65`、`P/js/assist.js:78`、`P/js/assist.js:143`、`P/js/assist.js:193`、`P/js/assist.js:256`、`P/注意事项.md:207` 手机 ID 有复制图标（原型提示）；桌面把信息放在「复制并分享」入口；`P/js/assist.js:65`、`P/js/desktop-pages.js:119`、`P/js/desktop-pages.js:298`。 | 发起文案改为选来源并请求批准，正式弹窗不收验证码，本机 `code` 恒空；引擎显式拒绝 `verification_code`。手机的真实 ID 复制已经接通，不是缺复制入口；`F/phone/PhoneAssistPage.kt:43`、`F/phone/PhoneAssistPage.kt:102`、`F/phone/PhoneModel.kt:135`、`F/phone/business/PhoneAssistModals.kt:12`、`F/desktop/DesktopAssistModal.kt:18`、`R/engine/core/src/routes.rs:323` 桌面将「复制并分享」替换为实际写剪贴板的「复制设备 ID」，只复制长 ID；`F/desktop/DesktopAssistPage.kt:89`。 |
| A17 | 两端 · 远程协助／发起文案、查找伙伴及同官方 | 一眼能看出来 | 功能模型不同 | 协同（后端伙伴归属目录与引擎；仅已登录来源可复用现有发现结果） | 输入 ID 后先显示正在查伙伴所在服务器，再显示伙伴名或通用标题、分组 ID、归属标记。同官方分支在结果里列官方线路，默认取当前官方线路或最快官方线路；`P/js/assist.js:94`、`P/js/assist.js:108`、`P/js/assist.js:148`、`P/js/assist.js:186`、`P/css/pages.css:555` 桌面短句为「通过伙伴设备的【设备 ID】及【验证码】发起远程控制」；`P/js/desktop-pages.js:132`、`P/注意事项.md:217`。 | 「查找伙伴设备」先要求用户选已登录的非 TS 来源，点「查询线路」后才进入通用选线，那里才等待真实候选。可查询同官方来源，但没有先识别伙伴归属、再给伙伴结果的步骤；`F/phone/business/PhoneAssistModals.kt:12`、`F/phone/PhoneModel.kt:516`、`F/phone/business/PhoneRouteModals.kt:81`、`F/phone/business/PhoneBusinessContract.kt:11`、`R/engine/core/src/routes.rs:181` 手机写「输入伙伴设备 ID，选择来源并请求对方批准」；桌面写「选择伙伴所在账号，通过设备 ID 发起请求」，并有自己的来源选择（可列出适用的 Tailnet）；`F/phone/PhoneAssistPage.kt:43`、`F/desktop/DesktopAssistPage.kt:112`、`F/desktop/DesktopAssistModal.kt:17`。 |
| A18 | 手机 · 远程协助／官方 → 对方开启转交的自建服 | 一眼能看出来 | 功能模型不同 | 协同（官方转交目录、对端自建服、引擎与证书信任） | 展示「你 → 官方仅转交 → 对方服务器打洞／中转 → 伙伴」，并展示对方服务器指纹供首次核对；`P/js/assist.js:31`、`P/js/assist.js:116`、`P/js/assist.js:207`、`P/css/pages.css:371`、`P/css/pages.css:520`、`P/注意事项.md:224` | 手机没有该结果或指纹确认分支；对方在另一台服务器只提供「添加」，要求导入、核对信任并登录。引擎从已登记来源查询目标，不从官方来源下发对方自建服的可信候选；`F/phone/business/PhoneAssistModals.kt:19`、`F/phone/business/PhoneServerModals.kt:99`、`R/engine/core/src/routes.rs:181`、`R/engine/core/src/routes.rs:215` |
| A19 | 手机 · 远程协助／己方开启转交的自建服 → 官方 | 一眼能看出来 | 功能模型不同 | 协同（本方自建服的转交能力、官方协调、引擎） | 仅登录自建服且有在线、开启转交的己方服务器时，可借官方转交找到官方伙伴；由己方自建服打洞和中转；`P/js/assist.js:25`、`P/js/assist.js:31`、`P/js/assist.js:122`、`P/js/assist.js:208`、`P/css/pages.css:371`、`P/注意事项.md:227` | 自建服投影 `fed` 固定为 `false`，没有选本方转交服的分支；选择自己的自建来源仍按该来源查询目标，不能等价于查询官方伙伴并转交；`F/integration/UiModelProjection.kt:9`、`F/phone/business/PhoneAssistModals.kt:19`、`F/phone/business/PhoneBusinessContract.kt:11`、`R/engine/core/src/routes.rs:215` |
| A20 | 手机 · 远程协助／直连对方自建服 | 一眼能看出来 | 功能模型不同 | 协同（后端会话访问密钥、证书信任、引擎授权与临时路由） | 对方开转交但本机未登官方，或对方没开转交，分别解释原因；弹窗直接收 HTTPS 地址、访问密钥和验证码，有粘贴凭证入口，不先走账户登录。开转交的子分支另给登录官方入口；`P/js/assist.js:131`、`P/js/assist.js:192`、`P/js/assist.js:209`、`P/css/components.css:257`、`P/注意事项.md:233` | 只可进入通用添加服务器、核对信任并用账号登录，再按来源查询。引擎的手动邀请直连是诊断用途，正式 `UiAction.Connect` 不接受 `Direct` 作为远控线路，不能拿诊断入口替代此流程；`F/phone/business/PhoneAssistModals.kt:24`、`F/phone/business/PhoneServerModals.kt:65`、`F/integration/UiActions.kt:103`、`R/engine/core/src/routes.rs:253` |
| A21 | 手机 · 远程协助／伙伴在官方、本机无转交来源 | 一眼能看出来 | 状态缺失 | 协同（先有可信的伙伴归属／转交能力结果，再接现有登录和服务器导航） | 明确阻断连接、隐藏验证码，给「去开转交」「登录官方账号」两个补救入口；`P/js/assist.js:127`、`P/js/assist.js:143`、`P/js/modal-misc.js:141`、`P/css/pages.css:625`、`P/注意事项.md:230` | 按有没有可选本机账号显示通用登录／添加入口；选错来源后落到通用无候选提示。没有针对「已知伙伴在官方」的阻断和补救分支；`F/phone/business/PhoneAssistModals.kt:13`、`F/phone/business/PhoneAssistModals.kt:24`、`F/phone/business/PhoneRouteModals.kt:98` |
| A22 | 两端 · 远程协助／接收总开关与按来源监听 | 一眼能看出来 | 功能模型不同 | 协同（后端／引擎监听租约和接收策略） | 有 ID 时默认开启；开关改统一允许状态，关闭时凭证行淡化，并说明其他设备无法远控本机；`P/js/core.js:17`、`P/js/assist.js:65`、`P/js/assist.js:88`、`P/js/assist.js:252`、`P/css/pages.css:367`、`P/注意事项.md:99` | 开关只作用于当前优先的已登记控制面配置。开启是两分钟接收窗口，卡片显示剩余秒数；关闭停止该来源的新请求，不是全局阻断或会话终止；`F/phone/PhoneAssistPage.kt:81`、`F/phone/PhoneAssistPage.kt:123`、`F/integration/UiProjection.kt:49`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:488` 桌面总开关也不是跨账号总闸；每个已登记来源下另外显示完整 ID 和独立监听开关，另有 Tailscale 监听；`F/desktop/DesktopAssistPage.kt:44`、`F/desktop/DesktopAssistPage.kt:96`、`F/desktop/business/DesktopApprovalDialogs.kt:73`。 |
| A23 | 两端 · 远程协助／新增协助请求及审批弹窗 | 一眼能看出来 | 功能模型不同 | 协同（后端／引擎和媒体授权；不能只隐藏已登录用户的审批入口） | 接收区交付 ID 和验证码；没有待审批列表、再次确认、拒绝或结束的专属弹窗。发起方提交后进入寻址、打洞、握手等连接阶段；`P/js/assist.js:57`、`P/js/assist.js:193`、`P/js/modal-misc.js:29`、`P/css/pages.css:571` | 「查看协助请求」打开正式列表，有空态、待审批、核对后确认／取消、拒绝、关闭会话、处理中及媒体状态；发起方等待伙伴明确批准，再推进媒体授权和首帧；`F/phone/PhoneAssistPage.kt:139`、`F/phone/business/PhoneApprovalModal.kt:11`、`F/phone/business/PhoneApprovalModal.kt:43`、`F/phone/PhoneModel.kt:471`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/ControlSessionStore.kt:30` 电脑「协助请求 · N」及通知弹层均可进入自己的审批列表；原型没有这些操作。`F/desktop/DesktopAssistPage.kt:97`、`F/desktop/DesktopPopovers.kt:185`、`F/desktop/business/DesktopApprovalDialogs.kt:19`。 |
| A24 | 手机 · 远程协助／仅 TS 与混合身份 | 一眼能看出来 | 功能模型不同 | 协同（Tailnet 监听／审批保留独立授权；界面可单做入口归位） | 仅 TS 时本机卡无 ID、验证码及控制面开关，引导同 Tailnet 的设备去「我的设备」；混合登录也不另外画 Tailnet 接收卡；`P/js/assist.js:18`、`P/js/assist.js:57`、`P/js/assist.js:88`、`P/css/pages.css:360`、`P/注意事项.md:103` | TS 登录就多出「允许 Tailnet 伙伴请求远控」卡及独立开关，可能显示监听地址；混合登录时关闭上方控制面监听不关闭 Tailnet。手机伙伴输入弹窗不把 TS 列作来源，仍可从「我的设备」走 Tailnet；`F/phone/PhoneAssistPage.kt:89`、`F/phone/PhoneAssistPage.kt:132`、`F/phone/business/PhoneAssistModals.kt:13`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/TailnetApprovalStore.kt:51` |
| A25 | 手机 · 远程协助／批准后等待本机共享授权 | 一眼能看出来 | 多/少了控件 | 协同（Android 屏幕捕获、音频和无障碍授权；可改面板位置，不移除授权） | 接收区没有批准后出现的屏幕共享授权面板；`P/js/assist.js:57`、`P/css/pages.css:316` | 本机作为被控端且等待权限时，四页上方挂原生面板，显示共享音频、映射输入、无障碍设置及「授权本次屏幕共享」；`F/phone/business/PhoneApprovalModal.kt:76`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/MainActivity.kt:69`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidCaptureControls.kt:24`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidCaptureControls.kt:57` |

#### 服务器

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| A46 | 手机 · 服务器／自建服在线与中继能力 | 一眼能看出来 | 状态缺失 | 协同（账号快照接入已有后端／引擎能力；区分未读取与明确不支持） | 在线自建服按能力标「中继可用／仅打洞」，与离线和未登录分别呈现；`P/js/page-servers.js:83`、`P/css/components.css:101`、`P/注意事项.md:140` | 页面有「中继可用」条件，但正式列表快照没有把已知中继能力填入 `relaySupported`；默认 `false`，在线时无中继分支又写「已登录」。即便引擎能够给该自建服返回中继线路，列表也不呈现原型的能力状态；`F/phone/PhoneServersPage.kt:243`、`F/integration/UiModelProjection.kt:9`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Devices.kt:21`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountControl.kt:23`、`R/engine/core/src/routes.rs:240` |

#### 我的

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| A56 | 手机 · 我的／设置／开机自启 | 一眼能看出来 | 功能模型不同 | 协同（若恢复开关需 Android 启动能力与偏好落地；可先独立收掉不可用链接） | 「开机自启」显示开关，点击切换原型状态；`P/js/modal-misc.js:97`、`P/js/modal-misc.js:149`、`P/css/components.css:319` | 变成「当前不可用」链接，点击只分发 `Unsupported`，没有开关或系统动作；`F/phone/business/PhoneSettingsModals.kt:71`、`F/phone/PhoneModel.kt:248`、`F/integration/UiActions.kt:160` |

### B · 设备详情／共用线路与连接

#### 手机 · 设备二级页

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B02 | 两端 · 我的设备／列表、侧栏和详情／其他设备在控制 | 一眼能看出来 | 状态缺失 | 协同：设备目录、会话在途状态及管理授权 | 横幅显示其他控制者，可看线路、计时，并授权确认单断／全断；只有本机控制才覆盖预览；`P/js/session.js:145`、`P/js/session.js:153`、`P/js/session.js:304`、`P/js/page-device.js:55`、`P/css/remote.css:81` 手机设备卡由绿点「在线」改为蓝点「被控中」；电脑侧栏有会话数、列表有状态。 补充证据：`P/js/pages.js:37`、`P/js/session.js:144`、`P/css/remote.css:188`、`P/js/desktop-shell.js:73`、`P/js/desktop-pages.js:67`、`P/css/remote.css:4`。 | 详情没有远端控制者信息。正式「协助请求」可关闭本机参与的会话；会话快照限定本机为参与者，「已批准」也不等于媒体正在传输。Windows 的 `controllers` 同样只认本机作为被控端的实际授权，不能拿来显示任意远端设备的控制者；`F/phone/PhoneDevicePage.kt:48`、`F/phone/business/PhoneApprovalModal.kt:43`、`F/desktop/DesktopModel.kt:468`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/ControlPlaneModels.kt:32`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/ControlPlaneModels.kt:88` 正式手机设备卡只对本机会话做匹配；电脑侧栏／列表只认本机参与的宿主授权，任意目标的第三方控制状态、会话明细和可授权断开均未提供。 补充证据：`F/phone/PhoneDevicesPage.kt:160`、`F/integration/UiProjection.kt:7`、`F/integration/UiProjection.kt:20`、`F/desktop/DesktopShell.kt:354`、`F/desktop/DesktopDevicesPage.kt:157`、`F/desktop/DesktopDevicePage.kt:67`、`F/desktop/DesktopDevicePage.kt:166`。 |
| B03 | 两端 · 设备列表与详情／可用的桌面缩略图 | 一眼能看出来 | 状态缺失 | 协同：授权缩略图的数据来源与传递 | 有截图时显示桌面示意；没有截图时用横版／竖版默认图；`P/js/pages.js:25`、`P/js/data.js:98`、`P/css/pages.css:132`、`P/css/device.css:75` 补充证据：`P/css/pages.css:131`、`P/js/desktop-pages.js:59`、`P/css/desktop.css:312`。 | `DeviceThumb` 有 `shot` 画法，但正式设备投影始终用默认 `false`，目录与 Tailnet 快照没有缩略图字段。默认图可达，有图分支不可达；`F/phone/PhoneComponents.kt:734`、`F/phone/PhoneModel.kt:40`、`F/integration/UiModelProjection.kt:25`、`F/integration/UiProjection.kt:20` 同一投影缺口也作用于手机设备卡和电脑详情，都会回退默认素材。 补充证据：`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopModel.kt:41`、`F/desktop/DesktopDevicePage.kt:123`、`F/desktop/DesktopComponents.kt:475`。 |
| B04 | 两端 · 设备详情／未允许共享 | 一眼能看出来 | 功能模型不同 | 协同：对端共享能力、监听状态和本次授权需分开 | 「没有允许屏幕共享」是独立状态，无电源键；竖版预览上方有说明，可与离线并存；`P/js/page-device.js:55`、`P/js/page-device.js:77`、`P/js/data.js:103`、`P/css/device.css:179` 补充证据：`P/js/desktop-pages.js:24`、`P/js/page-device.js:155`、`P/css/desktop.css:335`。 | 服务器设备把 `!acceptingSessions` 直接当作 `noShare`，没开协助窗口也会被说成没开屏幕共享；Tailnet 则一律当作可接受。Android 实际画面授权是逐会话的。现成字段可先改成如实提示「未开启协助」，真实「未允许共享」仍缺独立状态；`F/integration/UiProjection.kt:20`、`F/integration/UiModelProjection.kt:25`、`F/phone/PhoneDevicePage.kt:145`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidCaptureControls.kt:28` 共享投影也进电脑设备页；把接收开关当作共享许可的问题相同。观看按钮的 UI 守卫独立记录为 B07。 补充证据：`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/DesktopDevicePage.kt:101`。 |
| B05 | 两端 · 设备列表、详情／Tailnet 手机或平板 | 一眼能看出来 | 功能模型不同 | 协同：Tailnet 设备类型数据 | 手机和平板用竖图和底部「设备详情」，电脑才有横图、工具条和快速启动；`P/js/page-device.js:59`、`P/js/page-device.js:77`、`P/css/device.css:51`、`P/css/device.css:61` 补充证据：`P/js/data.js:97`、`P/js/pages.js:25`、`P/js/pages.js:44`、`P/css/pages.css:87`、`P/js/desktop-pages.js:24`、`P/js/desktop-pages.js:104`、`P/css/desktop.css:213`、`P/注意事项.md:15`。 | Tailnet 投影保留 `unknown`，但 `PhoneDevice` 把非 `android` 一律落入 Windows 详情，实际手机也会显示横图和电脑工具。界面可先用中性布局；准确分形态仍需设备类型；`F/integration/UiProjection.kt:26`、`F/integration/UiModelProjection.kt:25`、`F/phone/PhoneDevicePage.kt:71`、`R/engine/native/tsnet/internal/bridge/node.go:190` 手机列表同时用通用设备徽标与横版默认图；电脑放进「其他设备」，工具栏和「手机作副屏」筛选也认不出它是 Android。已明确标记 Android 的账号设备未出现这个问题。 补充证据：`F/phone/PhoneDevicesPage.kt:195`、`F/phone/PhoneComponents.kt:734`、`R/engine/native/tsnet/internal/bridge/types.go:100`、`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicesPage.kt:85`、`F/desktop/DesktopDevicesPage.kt:195`、`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/DesktopPopovers.kt:139`。 |
| B06 | 两端 · 设备详情、更多工具／文件传输和终端 | 一眼能看出来 | 交互与动效 | 协同：对应的选线用途、文件传输／终端工作流及引擎接线；入口提示本身可独立调整。 | 两个按钮都进入各自模式的选线和连接演示，成功停在演示弹窗；`P/js/page-device.js:59`、`P/js/page-device.js:156`、`P/js/modal-misc.js:71`、`P/css/device.css:118` 补充证据：`P/js/desktop-pages.js:34`、`P/js/desktop-pages.js:215`、`P/js/desktop-pages.js:271`、`P/css/desktop.css:360`。 | 两个按钮直接报「当前尚未接入」，不进选线；Windows 的同类入口也是如此。可独立调整入口反馈和选线呈现，现有连接动作只有控制／观看，不能把这两项接到远控动作上充当实现；`F/phone/PhoneDevicePage.kt:88`、`F/phone/PhoneModel.kt:473`、`F/desktop/DesktopDevicePage.kt:82`、`F/integration/UiContract.kt:14` 电脑工具栏／更多工具也不进入相应选线。没有产品文件或终端工作流，不能把普通控制或观看会话充当真实支持。 补充证据：`F/desktop/DesktopDevicePage.kt:74`、`F/desktop/business/DesktopDeviceDialogs.kt:96`、`F/integration/UiActions.kt:161`。 |

#### 手机 · 更多与设备信息

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B18 | 两端 · 离线设备列表及详情／最后在线 | 仔细看才发现 | 状态缺失 | 协同：设备目录／Tailnet 最近在线时间 | 离线设备有 `seen` 时显示「几天前在线」；`P/js/page-device.js:137`、`P/js/data.js:102`、`P/css/components.css:359` 补充证据：`P/js/desktop-pages.js:67`、`P/js/page-device.js:128`、`P/css/desktop.css:550`。 | 手机模型留有 `seen`，正式投影不填，当前目录只给 `online`、`acceptingSessions` 和租约截止，Tailnet 也无最近在线字段；租约截止不能当最后在线时间；`F/phone/PhoneModel.kt:40`、`F/integration/UiModelProjection.kt:25`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Devices.kt:8`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/TailscaleState.kt:9` 补充证据：`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicesPage.kt:181`、`F/desktop/business/DesktopDeviceDialogs.kt:54`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Devices.kt:7`。 |

#### 双端 · 服务器默认线路

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B19 | 两端 · 服务器默认线路卡、弹窗／全局默认、目标候选与失效 | 一眼能看出来 | 功能模型不同 | 协同：共享路由策略与限时凭据分离 | 登录后可先选默认线路，不需要先指定设备；对某台设备可临时改选，连接不会改写默认；手选不可用时回自动；`P/js/core.js:35`、`P/js/core.js:65`、`P/js/modal-route.js:111`、`P/js/page-device.js:25`、`P/js/page-device.js:162`、`P/css/route.css:289` 补充证据：`P/js/core.js:58`、`P/js/page-servers.js:31`、`P/css/route.css:3`、`P/注意事项.md:83`、`P/js/page-servers.js:44`、`P/css/route.css:60`。 | 双端把当前目标的限时候选 `selectedId` 当默认设置。一次临时选线只有点「连接」时才写进去，但写入后会让默认变手动；过期或刷新换 ID 后旧 ID 不自动回退。需要稳定的来源／线路偏好与本次授权 ID 分开，继续保留新候选的显式确认；`F/phone/PhoneModel.kt:269`、`F/desktop/DesktopModel.kt:430`、`F/integration/UiActions.kt:103`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Routes.kt:19` 服务器首页在登录后无设备目标时仍没有正式候选；卡片指示先选目标。手选失效时不回自动，即使已有其他候选也可能显示空白。 补充证据：`F/phone/PhoneServersPage.kt:73`、`F/phone/PhoneModel.kt:365`、`F/phone/PhoneModel.kt:439`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/ConnectionStore.kt:150`、`F/phone/PhoneServersPage.kt:41`。 |
| B20 | 双端 · 默认线路／官方节点、指定 DERP | 一眼能看出来 | 功能模型不同 | 协同：官方可选端点目录、tsnet 路径选择接口 | 官方可选不同节点；Tailscale 可选「直连优先」或指定的 DERP；差异在可选择的路径，不在示例城市或条数；`P/js/data.js:19`、`P/js/modal-route.js:49`、`P/css/route.css:301` | 引擎按账号配置生成候选，没有官方区域节点列表；每个 Tailnet peer 只有一个候选。tsnet 可以报告实际直连／DERP 测量结果，当前选线接口不能指定 DERP 区域；`F/integration/UiModelProjection.kt:34`、`R/engine/core/src/routes.rs:181`、`R/engine/core/src/routes.rs:240`、`R/engine/core/src/routes.rs:272`、`R/engine/native/tsnet/internal/bridge/node.go:349` |
| B22 | 两端 · 服务器默认线路卡、弹窗与设置／实时刷新和重新测速 | 一眼能看出来 | 功能模型不同 | 协同：候选预连接测量与刷新策略 | 延迟约四秒刷新；「重新测速」覆盖列表，有测速中和完成反馈；`P/js/app.js:158`、`P/js/app.js:189`、`P/js/app.js:370`、`P/js/modal-route.js:64`、`P/css/route.css:280` 补充证据：`P/js/page-servers.js:26`、`P/js/page-servers.js:44`、`P/js/modal-misc.js:109`、`P/css/route.css:72`。 | 手机无目标时测各账号配置的 HTTPS，有目标时改测设备；Windows 只给「测设备 RTT」，无目标禁用。现有动作支持 HTTPS、Tailnet ping 和已建立匹配加密通路的探测；普通账号设备连接前不能用该 RTT 动作，需重新发现取后端样本。四秒轮询的是控制快照，不是逐线路重测；可先把已有测量入口和指标名接对；`F/phone/business/PhoneRouteModals.kt:57`、`F/phone/PhoneModel.kt:454`、`F/desktop/business/DesktopRouteDialogs.kt:82`、`F/integration/UiActions.kt:72`、`F/integration/UiRuntime.kt:121` 手机设置说明也从「每 4 秒自动刷新」变成「按需测量，显示实际结果」；四秒任务并非原型的逐线路定时测量。 补充证据：`F/phone/PhoneServersPage.kt:133`、`F/phone/business/PhoneSettingsModals.kt:71`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:270`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:440`。 |
| B21 | 双端 · 默认线路／自动排序 | 仔细看才发现 | 功能模型不同 | 协同：要真正恢复自动取最快需让共享路由策略读取同口径、有效的延迟，并解决候选的测量覆盖；界面可先如实显示当下推荐依据。 | 自动按各可用线路的平均延迟选最快，列表标「自动在用」，展示值抖动不使选择来回跳；`P/js/core.js:58`、`P/js/modal-route.js:13`、`P/js/modal-route.js:39`、`P/css/route.css:352` 补充证据：`P/js/modal-route.js:42`、`P/css/route.css:235`、`P/注意事项.md:151`。 | 实际 `effective` 按来源枚举排序，不比延迟；Windows「当前自动候选」取列表第一条可用项，手机用泛化推荐文案。可先在现有候选内按**同口径且未过期**的样本推荐并标明实际选中项；异口径测量与跨设备偏好分别见 B22、B19；`F/phone/business/PhoneRouteModals.kt:25`、`F/desktop/DesktopModel.kt:430`、`F/desktop/business/DesktopRouteDialogs.kt:105`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Routes.kt:19` 补充证据：`F/phone/PhoneModel.kt:439`、`R/engine/core/src/routes.rs:240`。 |

#### 双端 · 按设备选线

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B27 | 双端 · 设备选线／启用中继的自建来源 | 一眼能看出来 | 状态缺失 | 协同：Rust 候选输出与 Kotlin 解码契约 | 已登录且可达的自建来源有可选行，缺少延迟不会把整个来源和其他选择一起抹掉；`P/js/core.js:35`、`P/js/page-device.js:104`、`P/css/route.css:301` | 正式引擎确实创建 `relay-quic`；它的 `latency` 为 `unmeasured`，未附 `target_id`，候选插入层也不补。Kotlin 先读必填 `target_id`，尚未进入跳过未测样本的分支就报 `invalid_response`，导致**整批候选不落地**，双端显示查询错误。修复点是统一无样本契约，不是新增中继能力或伪造测量值；`F/phone/business/PhoneRouteModals.kt:98`、`F/desktop/DesktopConnectModals.kt:80`、`R/engine/core/src/routes.rs:79`、`R/engine/core/src/routes.rs:240`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/RouteDiscovery.kt:53`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/TailscaleState.kt:24` |
| B28 | 两端 · 设备列表、详情及选线／同一设备多账号 | 一眼能看出来 | 功能模型不同 | 协同：设备目录跨来源身份关联及候选授权 | 一台设备列全部绑定账号，按来源分组；已登录可选，已知但未登录的绑定有登录入口；同一组数据也供手机信息窗使用；`P/js/page-device.js:100`、`P/js/page-device.js:127`、`P/注意事项.md:68`、`P/css/route.css:289` 设备列表也是一台设备对应一卡／一行并并列显示来源，筛选仍命中同一设备。 补充证据：`P/js/pages.js:20`、`P/js/pages.js:37`、`P/js/core.js:128`、`P/注意事项.md:183`、`P/js/desktop-pages.js:24`、`P/js/desktop-pages.js:67`、`P/css/desktop.css:296`。 | 正式设备按来源各自投影为一条，`via` 只有一个来源；选择时还要求目标键、来源与授权匹配。手机只能画单来源组，Windows 只画该来源的平铺行；不能靠同名或显示 ID 合并账号，也无从补齐「此设备还绑定了某个未登录账号」；`F/integration/UiModelProjection.kt:20`、`F/phone/business/PhoneRouteModals.kt:83`、`F/phone/business/PhoneBusinessContract.kt:10`、`F/desktop/DesktopConnectModals.kt:66`、`F/integration/UiActions.kt:110` 按来源生成各自设备条目同样影响手机筛选、设备详情来源与电脑列表标签。需要对同源标识做可信关联；Tailnet 等不同标识体系还要另有可信映射。 补充证据：`F/integration/UiProjection.kt:20`、`F/integration/UiModelProjection.kt:25`、`F/phone/PhoneDevicesPage.kt:209`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/DeviceLibrary.kt:20`、`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicesPage.kt:36`、`F/desktop/business/DesktopDeviceDialogs.kt:50`。 |

#### 双端 · 连接进度、失败与重选

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| B36 | 双端 · 连接／自建需要中继 | 一眼能看出来 | 功能模型不同 | 协同：引擎回退策略与真实路径事件 | 选自建后先打洞，失败在**同次连接**改走中继，第二行变为「打洞失败，已改走中继」；官方不中转；`P/js/modal-misc.js:13`、`P/js/modal-misc.js:29`、`P/js/modal-misc.js:57`、`P/注意事项.md:140`、`P/css/pages.css:571` | 正式引擎的直连和中继是不同候选，确认一个 ID 后按该路径二选一；直连失败不会在同次尝试自动切中继。已有手选中继能力先受 B27 影响。手机虽读 `activePath`，进度行不消费 `relay`；Windows 有替换分支，但 `tickConnect` 未更新 `m.relay`，路径替换文案也为空。可先如实呈现已选／已证实的中继，自动回退需引擎协同；`F/phone/PhoneModel.kt:340`、`F/phone/business/PhoneRouteModals.kt:189`、`F/desktop/DesktopModel.kt:206`、`F/desktop/DesktopModel.kt:554`、`F/desktop/DesktopModel.kt:574`、`F/desktop/DesktopConnectModals.kt:148`、`R/engine/core/src/routes.rs:343`、`R/engine/core/src/control_plane/transport.rs:322`、`R/engine/core/src/control_plane/transport.rs:432` |
| B37 | 双端 · 连接／寻址、打洞、握手的阶段 | 一眼能看出来 | 状态缺失 | 协同：引擎阶段事件和失败分类 | 依来源显示官方／自建寻址、打洞或 WireGuard 隧道、握手加密；失败标在出问题的阶段；`P/js/modal-misc.js:12`、`P/js/modal-misc.js:29`、`P/css/pages.css:571` | 正式四行是「查询真实线路／等待伙伴批准／媒体授权与画面准备／首帧已呈现」。`awaiting_approval` 和 `connecting` 归同一个阶段；失败后连接层阶段退到第 0 行，不能据此指认打洞失败。原生又把打洞、握手等超时合并为 `Timeout`。现有审批、媒体和首帧状态是真实的，缺的是更细的传输进度与原因；`F/phone/PhoneModel.kt:471`、`F/desktop/DesktopModel.kt:554`、`F/integration/UiModelProjection.kt:61`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/ConnectionState.kt:88`、`R/engine/mini-backend/src/lib.rs:23` |

### C · 登录、服务器信任与账号

#### 三种登录入口、官方登录与注册

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C01 | 两端 · 新增注册弹窗 | 一眼能看出来 | 功能模型不同 | 协同 | 官方登录里的「注册账号」只弹原型占位提示，没有注册表单或策略状态；`P/js/modal-auth.js:24`、`P/js/modal-misc.js:145`。 | 两端都有正式注册弹窗，读取策略后区分开放、邀请码、关闭、不可用；读取失败可重试，开放或邀请码模式才显示创建按钮。创建成功回填用户名、清空密码并返回登录，不自动登录。自有服务器也接入：手机保存配置后即可注册；电脑添加页要等配置已保存才出现链接，已保存且未登录的服务器详情另有注册入口。依赖服务器能力接口、注册接口与邀请码策略；`F/phone/business/PhoneAuthModals.kt:85`、`F/desktop/business/DesktopAuthDialogs.kt:52`、`F/phone/PhoneModel.kt:414`、`F/desktop/DesktopModel.kt:513`、`F/phone/business/PhoneServerModals.kt:38`、`F/desktop/business/DesktopServerDialogs.kt:100`、`F/desktop/business/DesktopServerDialogs.kt:132`、`F/integration/UiActions.kt:31`。 |
| C02 | 两端 · 官方登录 / 提交与失败 | 仔细看才发现 | 状态缺失 | 协同 | 空项报「请填写账号和密码」；两项非空即结束演示并提示已登录，没有验证中、鉴权失败或未装配状态；`P/js/modal-auth.js:171`。 | 手机显示「正在验证账号…」，电脑按钮变为「登录中…」；空项以外还可呈现运行时错误。官方档案未装配时，手机直接提示并禁用登录，电脑在提交非空表单后报错；两端都不提供注册链接。依赖平台官方档案装配、鉴权结果及账号状态；`F/phone/business/PhoneAuthModals.kt:28`、`F/desktop/business/DesktopAuthDialogs.kt:29`、`F/integration/UiRuntime.kt:137`。 |
| C03 | 两端 · 官方登录 / 账号输入 | 仔细看才发现 | 功能模型不同 | 协同 | 账号占位写「用户名或邮箱」；`P/js/modal-auth.js:20`。 | 两端只提示「用户名」，登录调用提交 `username`，没有单独的邮箱契约。恢复「或邮箱」需官方登录接口明确支持邮箱标识；`F/phone/business/PhoneAuthModals.kt:35`、`F/desktop/business/DesktopAuthDialogs.kt:33`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:181`。 |

#### Tailscale 登录

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C08 | 两端 · 等待授权 / 取消 | 仔细看才发现 | 交互与动效 | 协同 | 取消直接关弹窗，演示回调检测弹窗已不是栈顶后不再完成登录；`P/js/modal-auth.js:43`、`P/js/modal-auth.js:200`。 | 手机提交未结束时点击「取消」不会关闭；就绪后发起退出，并在确认未登录后关窗，失败保留错误。电脑先关闭，再发起退出。依赖 Tailnet 操作串行及退出结果；界面关窗与实际取消授权是不同的完成点；`F/phone/PhoneModel.kt:392`、`F/desktop/DesktopModel.kt:493`、`F/integration/UiRuntime.kt:150`。 |

#### 添加服务器、信任与登录

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C14 | 两端 · 信任后 / 保存、返回与取消 | 一眼能看出来 | 功能模型不同 | 协同 | 「信任并继续」只切到第 3 步；第 3 步可返回核对，完成登录时才加入服务器列表；此前关窗不添加；`P/js/modal-auth.js:82`、`P/js/modal-auth.js:89`、`P/js/modal-auth.js:209`、`P/js/app.js:319`。 | 手机第 2 步是「信任并保存」，保存成功才到第 3 步；此时「稍后登录」直接关闭并保留未登录配置，不能用这颗按钮返回核对。电脑第 2 步只推进，仍可返回；第 3 步按登录才先存档、再鉴权，若存档成功但鉴权失败，配置仍存在并可重试。依赖档案保存与账号登录的事务边界；`F/phone/business/PhoneServerModals.kt:48`、`F/phone/business/PhoneServerModals.kt:64`、`F/desktop/business/DesktopServerDialogs.kt:69`、`F/desktop/business/DesktopServerDialogs.kt:79`、`F/integration/UiActions.kt:24`。 |
| C17 | 两端 · 凭证校验 / HTTPS、空指纹及 PEM | 仔细看才发现 | 功能模型不同 | 协同 | 非 HTTPS 有专门提示；去除非十六进制字符后必须足 64 位才允许核对，没有空指纹分支；`P/js/modal-auth.js:210`、`P/js/core.js:31`、`P/注意事项.md:143`。 | 两端校验 HTTPS 源地址及指纹格式，将地址或非空指纹无效合为一条表单错误。电脑拒绝空指纹；手机手填允许留空，此时第 2 步仍叫「核对证书指纹」但显示「使用系统受信任证书」。底层空指纹使用内置公共 CA 根；导入 PEM 时必须提供匹配的指纹。依赖 URL 与 TLS 信任策略，提示可分别写清空指纹和格式错误；`F/phone/business/PhoneServerModals.kt:33`、`F/phone/business/PhoneServerModals.kt:58`、`F/desktop/business/DesktopServerDialogs.kt:47`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/ServerProfiles.kt:24`、`R/engine/core/src/trust.rs:95`。 |
| C18 | 两端 · 第 3 步 / 登录字段与说明 | 仔细看才发现 | 功能模型不同 | 协同 | 标题使用主机名，说明账号只在自有服务器、数据不经官方后端；仅有「名称」和部署时设置的掩码密码；`P/js/modal-auth.js:84`。 | 手机标题用实例名，说明配置已保存，填写与实例名分开的服务器账号和密码；电脑标题保留主机名，但填「服务器备注」「账号」「密码」，并在存档后的重试态加一条提示。密码仍在信任后才输入。依赖档案名称与服务端登录用户名分离；不能把备注直接当鉴权账号；`F/phone/business/PhoneServerModals.kt:20`、`F/phone/business/PhoneServerModals.kt:38`、`F/desktop/business/DesktopServerDialogs.kt:74`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:181`。 |

#### 官方服务器详情

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C21 | 两端 · 官方详情／独立于目标的官方线路清单 | 一眼能看出来 | 功能模型不同 | 协同 | 官方详情有独立于目标设备的线路清单，先账号后线路和能力；`P/js/modal-auth.js:26`。 | 手机没有线路行；电脑有线路行，但未查询目标候选时写「选择设备后查询」。还原独立可选官方节点需要官方线路目录，详见 B20；`F/phone/business/PhoneAuthModals.kt:131`、`F/desktop/business/DesktopAuthDialogs.kt:91`、`F/integration/UiProjection.kt:33`。 |

#### 自有服务器详情、复登录与移除

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C23 | 两端 · 自有详情 / 接受官方转交 | 一眼能看出来 | 功能模型不同 | 协同 | 有实际可切的开关和一句说明：「开启后，只登录官方账号的伙伴也能连过来。」；切换立即回显；`P/js/modal-auth.js:103`、`P/js/modal-auth.js:232`、`P/注意事项.md:156`。 | 手机是可点的占位行，点后报当前尚未接入；电脑是静态「当前尚未接入」。共用服务器投影的转交值固定为 `false`，没有读写动作。依赖自建服务器的转交配置与状态回读，以及官方申请转交流程；不能只补一个本地开关；`F/phone/business/PhoneServerModals.kt:99`、`F/desktop/business/DesktopServerDialogs.kt:131`、`F/integration/UiModelProjection.kt:9`、`F/integration/UiActions.kt:161`。 |
| C24 | 两端 · 自有详情 / 已登录且在线 | 一眼能看出来 | 功能模型不同 | 协同 | 在线且已登录时有「设为默认线路」，直接将该服务器线路设为手动默认；`P/js/modal-auth.js:108`、`P/js/modal-route.js:116`。 | 两端均无该按钮。当前线路选择需要存在针对目标设备且仍有效的候选，服务器档案不能直接当线路。依赖全局服务器偏好与按设备、按时效授权的候选模型如何衔接；`F/phone/business/PhoneServerModals.kt:106`、`F/desktop/business/DesktopServerDialogs.kt:143`、`F/integration/UiActions.kt:63`、`F/integration/UiProjection.kt:33`。 |
| C25 | 两端 · 自有详情 / 未登录与重新登录 | 一眼能看出来 | 功能模型不同 | 协同 | 未登录详情只有「登录这台服务器」主动作，点击直接改为已登录并关窗，不再输入密码；`P/js/page-servers.js:83`、`P/js/modal-auth.js:108`、`P/js/modal-auth.js:226`。 | 手机打开新增的独立复登录弹窗，列表行尾「登录」也可直达，输入账号及掩码密码；电脑在详情内直接显示这两项，成功后清掉密码并留在详情。依赖账号重新鉴权；真实退出会清本机保存凭据，不能照搬一键修改状态；`F/phone/PhoneServersPage.kt:258`、`F/phone/business/PhoneAuthModals.kt:57`、`F/phone/business/PhoneServerModals.kt:112`、`F/desktop/business/DesktopServerDialogs.kt:132`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:347`。 |
| C28 | 两端 · 自有详情 / 延迟口径 | 仔细看才发现 | 功能模型不同 | 协同 | 延迟行依据该服务器线路显示信号格、毫秒值或超时；无可显示的线路值时用「未登录」；`P/js/modal-auth.js:99`、`P/js/core.js:80`、`P/css/route.css:235`。 | 手机是「延迟」加到服务器的测量状态，电脑是「HTTPS」加测量结果；没有样本时待测速，不用原型的线路信号格。依赖服务器 HTTPS 往返样本与目标连接线路样本分离，不能把前者当成后者；`F/phone/business/PhoneServerModals.kt:96`、`F/phone/business/PhoneBusinessContract.kt:55`、`F/desktop/business/DesktopServerDialogs.kt:111`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountStore.kt:270`。 |

#### Tailscale 详情与操作反馈

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| C31 | 两端 · Tailscale 详情及手机服务器登录行／所属 Tailnet | 一眼能看出来 | 功能模型不同 | 协同 | 「账号」后单列「Tailnet」，展示所属网络；`P/js/modal-auth.js:55`。 补充证据：`P/js/page-servers.js:69`、`P/css/components.css:139`、`P/css/components.css:161`。 | 两端替换为「状态」，值来自 `backendState`，当前快照没有 Tailnet 名称字段。依赖 Tailscale 原生状态接口和 Kotlin 投影提供网络名，不能改标签后把运行状态当成 Tailnet 名；`F/phone/business/PhoneAuthModals.kt:214`、`F/desktop/business/DesktopAuthDialogs.kt:164`、`F/phone/PhoneModel.kt:261`、`F/desktop/DesktopModel.kt:302`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/TailscaleState.kt:12`。 手机服务器首页已登录行也把 `backendState` 当 Tailnet，正常登录时后缀显示 `Running`。可先去掉误用字段；显示真实网络名需要元数据。 补充证据：`F/phone/PhoneServersPage.kt:207`、`F/phone/PhoneModel.kt:258`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/TailscaleState.kt:35`、`R/engine/native/tsnet/internal/bridge/types.go:92`。 |

### D · 电脑端外壳与业务页

#### 外壳、标题栏与侧栏

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D03 | 电脑 · 通知弹层／有通知、空态 | 一眼能看出来 | 功能模型不同 | 协同（通用通知事件及时间数据源） | 「通知」下是带类别图标、正文和独立时间行的记录列表；`P/js/desktop-shell.js:118`、`P/css/desktop.css:902`。 | 常驻第一行「远程协助请求」及数量，下面是账号、连接、媒体等当前提示的去重纯文本；无记录且无待批才显示「暂无新通知」。没有原型式的类别图标和时间行；`F/desktop/DesktopPopovers.kt:185`。 |

#### 设备主页面、详情与工具

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D19 | 电脑 · 设备主页面／快速启动与应用管理 | 一眼能看出来 | 功能模型不同 | 协同（远程应用目录及启动接口） | 「添加应用」打开可多选的应用列表，确认后会在快速启动区生成卡片；有卡片时还显示「应用管理」。原型展示选择和入列，不等于已能启动远端应用；`P/js/desktop-pages.js:42`、`P/js/desktop-pages.js:237`、`P/js/desktop-pages.js:281`、`P/css/desktop.css:418`。 | 「添加应用」可打开弹层，但只有「远程应用列表与启动接口当前尚未接入」和关闭按钮；正式 `apps` 没有填充入口，应用管理和卡片状态随之不可达；`F/desktop/DesktopDevicePage.kt:236`、`F/desktop/business/DesktopDeviceDialogs.kt:131`、`F/desktop/DesktopModel.kt:333`。 |

#### 服务器页

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D33 | 电脑 · 服务器首页／我的服务器在线与异常 | 仔细看才发现 | 功能模型不同 | 协同：已注册且没服务提示不等于独立服务健康；需要可说明在线、离线的状态来源。行尾样式另归 D42。 | 已登录服务器用「中继可用／仅打洞／离线」和行尾信号格＋延迟；离线固定显示「超时」；`P/js/page-servers.js:83`、`P/js/core.js:85`、`P/css/route.css:235`。 | 自建服务器的「在线」基于账号注册有效、且没有服务提示；未确认写「状态待确认」，不等于对服务或线路的真实探活结果。要准确显示离线与不可达须有相应状态来源；`F/desktop/DesktopServersPage.kt:224`、`F/integration/UiModelProjection.kt:9`。 |

#### 设置页与桌面专属入口

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| D35 | 电脑 · 设置／常规、线路开关 | 一眼能看出来 | 功能模型不同 | 协同（产品更新器、定时测速、按偏好控制引擎中继） | 自动更新、自动测速、自动改走中继均切换可见开关状态；自动测速介绍「每 4 秒测一次各线路延迟」；`P/js/desktop-pages.js:173`、`P/js/desktop-pages.js:185`、`P/js/desktop-pages.js:341`、`P/css/desktop.css:749`、`P/注意事项.md:256`。 | 三项仍显示可点开关，但点击不会保存或翻转，运行时返回「此平台设置当前尚未接入」；测速行也明写尚未接入。这里计设置页开关，不重复记 461 的线路弹窗及测速；`F/desktop/DesktopSettingsPage.kt:55`、`F/desktop/DesktopSettingsPage.kt:68`、`F/desktop/DesktopModel.kt:333`、`F/integration/UiActions.kt:161`。 |
| D36 | 电脑 · 设置／安全开关 | 一眼能看出来 | 功能模型不同 | 协同（被控端锁屏、静音与显示隐私的策略接入） | 自动锁屏、被控端静音、防窥模式可分别切换；证书指纹提醒是始终开启项；`P/js/desktop-pages.js:198`、`P/js/desktop-pages.js:341`、`P/css/components.css:319`。 | 前三项看似可用，点击后状态不变并回报未接入；自动锁屏也不再默认显示开启。指纹提醒仍锁定为开启。这里计设置页全局开关，不计 464 的会话内安全控件；`F/desktop/DesktopSettingsPage.kt:82`、`F/desktop/DesktopModel.kt:333`、`F/integration/UiActions.kt:161`。 |
| D39 | 电脑 · 手机作副屏／有可见在线 Android 设备 | 一眼能看出来 | 功能模型不同 | 协同（Windows 扩展显示、终端连接与触控回传接入） | 标题下解释同账号手机或平板可作为触控副屏；在线组叫「可连接设备」，行尾「可连接」，点击给出演示成功反馈；离线留在「其他设备」；`P/js/desktop-shell.js:104`、`P/js/desktop-shell.js:201`、`P/css/desktop.css:874`。 | 开场说明改为「副屏连接当前尚未接入」；在线组及行尾只写「在线」，点在线设备报未接入，无副屏启动接线。空列表、离线分组和「布局方向」入口均保留；Tailnet 设备类型问题已计 B05；`F/desktop/DesktopPopovers.kt:139`、`F/desktop/DesktopPopovers.kt:165`、`F/integration/UiActions.kt:161`。 |

### E · 手机与电脑远控中界面

#### 两端共用：线路、画质、统计与会话状态

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E01 | 两端 · 会话内切换线路〔高 · 静〕 | 一眼能看出来 | 功能模型不同 | 协同：已有下次选线和重新授权流程；要兑现不断画换线，需独立的媒体传输迁移、对端确认和失败保留旧路径。不能用当前流换画质代替。 | 列出设备绑定账号里可用线路；选中后模拟原地换线。困难 NAT 选官方线路时提示打洞失败并保持原线；伙伴会话无候选时说明由服务器决定。`P/js/session.js:40`、`P/js/session.js:204`、`P/js/session.js:259`、`P/js/phone-session.js:210`、`P/注意事项.md:239` | 桌面「控制中心 → 线路」、手机「操作 → 线路」都只调用 `SelectRoute`，更新 `RouteSelection`。当前授权的 `routeId` 与媒体目标不动；真正连接仍需旧会话释放、新候选和明确确认。`F/session/RemoteControlCenter.kt:238`、`F/session/RemoteOperationPanel.kt:297`、`F/integration/UiFormalRemoteMount.kt:79`、`F/integration/UiActions.kt:63`、`F/integration/UiActions.kt:103`、`D/ConnectionStore.kt:139` |
| E02 | 两端 · 自定义码率刻度〔高 · 静〕 | 一眼能看出来 | 功能模型不同 | 协同：先对齐产品网络预算、平台及对端能力、启动参数和当前流校验，再调整滑块；只替换 Compose 刻度会让高值被拒绝。 | 范围 `2–500 Mbps`，对数中位 `√(2×500)≈31.6 Mbps`，显示约 `32 Mbps`；低段调得细，高段逐级放大步长。`P/注意事项.md:16`、`P/js/session.js:28`、`P/js/phone-session.js:233` | 正式挂载有 `streamConfiguration`，走双方能力范围与 `2–20 Mbps` 策略的交集，**线性**滑块；完整区间中位是 `11 Mbps`。旧分支虽有 `2–500` 对数函数，但正式挂载没有注入旧 `setBitrate`。当前流引擎也校验 `2000..=20000`。`F/integration/UiRemoteProjection.kt:40`、`F/session/RemoteNextStreamControls.kt:60`、`F/session/RemoteOperationPanel.kt:646`、`F/integration/UiFormalRemoteMount.kt:79`、`D/StreamConfigurationPolicy.kt:8`、`R/engine/core/src/media_manager/stream_change.rs:347` |
| E03 | 两端 · 下次偏好／应用到当前流〔中 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：保留已存在的保存、流切换和回执链；将下次值、当前应用结果和无能力原因明确分开。 | 选帧率、画质或拖码率直接改当前 `S.session`，演示统计随之改变；进入新会话重新初始化。`P/js/session.js:119`、`P/js/session.js:269`、`P/js/phone-session.js:497`、`P/js/phone-session.js:601` | 修改选项先保存到 `nextPreference`，后续启动冻结该值；另有「将此配置应用到当前流」。Android 与 Windows 正式端均启用控制器，但需先取得当前流及完整启动参数；提交前再核验 V2、当前代次、双方适配器和对端能力。切换释放输入，等待实际编码、解码与新画面回执；支持拒绝、失败、停止反馈，不承诺零中断。`F/session/RemoteCurrentStreamControls.kt:16`、`F/integration/UiFormalRemoteMount.kt:86`、`F/integration/UiCurrentStreamResult.kt:6`、`D/StreamConfigurationOwner.kt:12`、`D/CurrentStreamController.kt:30`、`D/CurrentStreamObservation.kt:73`、`A/media/MediaCoordinator.kt:37`、`W/media/shared/WindowsMediaPlatformPort.kt:44`、`R/engine/core/src/media_manager/stream_features.rs:73` |
| E04 | 两端 · 统计、桌面顶栏信号、手机网络状态〔中 · 静〕 | 一眼能看出来 | 状态缺失 | 协同：保留真实 FPS；应从当前媒体目标补采 RTT、吞吐、传输、丢包、解码尺寸与网络类型。候选测速、编码配置和远端显示尺寸各有用途，不能填充为实时媒体统计。 | 桌面右下、手机左上显示时长、传输、线路、帧率、码率、延迟、丢包和分辨率；手机另有网络类型。桌面信号随示例延迟刷新。`P/js/session.js:48`、`P/js/session.js:100`、`P/js/phone-session.js:144`、`P/js/app.js:158` | 计时真实，以授权会话挂载后的单调时钟计；线路名称取授权／连接投影。媒体统计仅接 **实际呈现 FPS**，无测量或过期则待采集。其余字段未接：桌面信号保持无 RTT 的灰档，手机线路卡与「更多 → 网络状态」保持待测速，网络类型整行省略。`F/integration/UiFormalRemoteMount.kt:67`、`F/integration/UiRemoteProjection.kt:8`、`F/integration/UiRemoteProjection.kt:50`、`F/session/RemoteSessionContract.kt:80`、`F/desktop/DesktopRemoteWindow.kt:46`、`F/session/RemoteOperationPanel.kt:199`、`F/session/RemoteOperationPanel.kt:500`、`D/PresentedFrameRate.kt:25`、`R/engine/media-api/src/events.rs:54` |
| E06 | 两端 · 帧率、画质预设及禁用档〔中 · 静〕 | 一眼能看出来 | 功能模型不同 | 协同：已有两端能力交集和校验原因；保留不可用门槛，让用户看见具体是哪一侧或哪项预算限制。 | 四档 `30/60/90/144` 帧与「自动／高清／超清／原画」可模拟选择；桌面自动项写「自动（高清）」。`P/js/session.js:208`、`P/js/phone-session.js:228` | 正式多 `120` 帧，目前候选是 `720p`、H.264 8-bit；每档按可信 offer 与本机解码证据筛选。「自动」和「高清」都是固定 `8 Mbps` 预算，「超清」`14 Mbps`，「原画」`30 Mbps` 因上限禁用。能力证据不等于实测跑满档位；当前流是否可应用另看 E03。`F/session/RemoteStreamConfiguration.kt:8`、`F/session/RemoteNextStreamControls.kt:24`、`F/session/RemoteControlCenter.kt:304`、`D/StreamConfigurationPolicy.kt:8`、`A/media/AndroidStreamConfiguration.kt:24`、`W/media/shared/WindowsStreamCapabilities.kt:27` |
| E08 | 两端 · 正在结束、异常、重选〔中 · 静→验〕 | 一眼能看出来 | 状态缺失 | 协同：保留真实停止、资源回收和错误重试；若补会话内重选入口，可复用 `PrepareReconnect`，回到新候选确认，不自动重拨。 | 桌面退出直接清空模拟会话并 toast；手机确认后清空。会话内没有媒体故障／释放失败模型；「切换线路」失败页属于连接流程。`P/js/session.js:132`、`P/js/phone-session.js:515`、`P/js/modal-misc.js:43` | 正式有读键位中／失败可重试、未出首帧阶段提示、停止遮罩；媒体错误显示「重试停止」，资源释放后退出远控根。**重试停止不是重连**。两端远控面板没有重新选线操作；已有重选动作在外层默认线路、连接选择／失败流程，先停旧会话、等释放，再查询。`F/integration/UiFormalRemoteMount.kt:147`、`F/session/RemoteSessionScreen.kt:216`、`F/desktop/DesktopRemoteWindow.kt:93`、`D/MediaStore.kt:97`、`F/integration/UiActions.kt:124`、`F/phone/business/PhoneRouteModals.kt:63`、`F/desktop/DesktopModel.kt:530` |

#### Windows：远控窗口与控制中心

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E10 | Windows · 首帧后的画面、标题栏与统计〔高 · 静〕 | 一眼能看出来 | 布局与间距 | 协同：需让真实媒体呈现、控制层和统计共享同一用户窗口，或把控制层附到原生画面窗；保留媒体 Surface 的单一所有者。 | 设备标签、信号、控制中心、画面及右下统计共同组成一扇远控窗。画面与任务栏是示例素材。`P/js/session.js:79`、`P/css/desktop.css:1041`、`P/css/desktop.css:1179` | 标题栏和统计在主 Compose 窗；原应放画面的槽实际显示阶段、独立窗口说明和「显示画面窗口」。视频在单独的 AWT `JFrame`／`Canvas`；观看视频时不会在这扇原生窗里看见 Compose 控制中心和统计。`F/desktop/DesktopShell.kt:121`、`F/desktop/DesktopRemoteWindow.kt:80`、`W/media/shared/WindowsMediaContent.kt:19`、`W/media/shared/SharedMediaSurface.kt:44` |
| E11 | Windows · 普通控制首帧、工具 → 恢复控制〔高 · 静〕 | 一眼能看出来 | 状态缺失 | 协同：已有可信键鼠能力、原生映射和开关；需把已确认的 `Control` 模式及输入许可接到首帧后的闸门。`View` 和对端未许可仍保持关闭。 | 普通远控直接进入窗口；「启用观看模式」在工具里是占位，没有先恢复控制的流程。`P/js/modal-misc.js:74`、`P/js/session.js:69`、`P/js/session.js:231` | Windows `inputEnabled` 初始为 `false`，启动只回填 `inputAvailable`，呈现也只消费现值。**对端有键鼠能力的普通控制会话**首帧后仍不能用原生画面键鼠，要到「控制中心 → 工具 → 恢复控制」才打开；没有同级顶栏状态。Windows 还要求可信 offer 同时具备绝对鼠标、按钮、滚轮与原始键盘。`D/MediaPlatformPort.kt:29`、`W/media/shared/WindowsMediaPlatformPort.kt:197`、`W/media/shared/WindowsMediaPlatformPort.kt:293`、`W/media/shared/WindowsMediaPlatformPort.kt:318`、`W/media/shared/SharedMediaBackend.kt:74`、`F/integration/UiContract.kt:103`、`F/session/RemoteControlCenter.kt:373` |
| E12 | Windows · 显式观看会话的全屏和音量〔高 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：把本地呈现控制与远端输入权限分开；沿用同一目标、未停止和音频就绪检查。 | 全屏是占位；音量为无媒体接线的滑块，调节不会改变会话生命周期。`P/js/session.js:219`、`P/js/session.js:232` | 从「观看模式」建立会话后，UI 按 `canPresent` 放行全屏和可用的立体声音量。Windows 下游两项却都要求 `current.canControl`；观看投影令其为 `false`。因此该路径会被拒绝，`MediaStore` 把错误送入停止流程。这与在普通控制会话内临时关闭键鼠不同。`F/desktop/DesktopModel.kt:556`、`F/integration/UiRuntime.kt:48`、`F/integration/UiFormalRemoteMount.kt:79`、`W/media/shared/WindowsMediaPlatformPort.kt:293`、`W/media/shared/WindowsMediaPlatformPort.kt:306`、`W/media/shared/WindowsMediaPlatformPort.kt:327`、`W/media/shared/WindowsMediaPlatformPort.kt:342`、`D/MediaStore.kt:190` |
| E13 | Windows · 最小化到后台／恢复〔高 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：已有系统最小化和显示原生画面的动作；还需统一控制窗与画面窗的后台／恢复状态，并接设备页恢复入口。设备页视觉交 461／463。 | 标题栏与控制中心的最小化都把远控窗收回应用，聚焦目标页；会话继续，从「显示远控窗口」恢复。`P/js/session.js:242`、`P/js/desktop-pages.js:33` 有对应设备页才跳回设备页，伙伴无可见设备页时留在当前页；原型桌面没有底部小窗。 补充证据：`P/js/session.js:69`、`P/js/session.js:243`、`P/js/desktop-pages.js:24`、`P/css/remote.css:146`、`P/注意事项.md:113`。 | 两个入口都置 **主 Compose 窗** `isMinimized`，不进入应用内设备页，不联动原生画面窗。Compose 的恢复卡片仍在被最小化的窗口里；正常恢复依赖系统还原主窗口。旧 `minimizeSession()` 能改模型视图，但正式按钮不调用它。`F/desktop/DesktopRemoteWindow.kt:44`、`F/desktop/DesktopRemoteWindow.kt:87`、`F/desktop/DesktopModel.kt:586`、`W/DesktopWindow.kt:84`、`W/media/shared/WindowsRemotePlatform.kt:10`、`W/media/shared/SharedMediaSurface.kt:59` 已写的设备页恢复覆层不由这一条正式最小化路径触达。实际控制窗和原生画面窗不同，故只确认最小化动作作用到主 Compose 窗。 补充证据：`F/desktop/DesktopShell.kt:121`、`F/desktop/DesktopRemoteWindow.kt:85`、`F/integration/UiFormalRemoteMount.kt:117`、`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/media/shared/WindowsRemotePlatform.kt:10`。 |
| E16 | Windows · 窗口子菜单、标题栏最大化〔中 · 静〕 | 一眼能看出来 | 状态缺失 | 协同：现有系统最大化只拥有主窗；窗口适配、1:1 与小窗需要媒体呈现端回调和确认状态。 | 「自适应／实际大小 1:1／小窗模式」能变更本地选中值，未改变演示画面布局；标题栏最大化是无动作图标。`P/js/session.js:88`、`P/js/session.js:218`、`P/js/session.js:269` | 三个窗口选项均无正式回调，显示不可用；一级菜单仍显示默认「自适应」。标题栏最大化确有接线，但最大化的是主 Compose 窗，不是独立画面窗。`F/session/RemoteControlCenter.kt:105`、`F/session/RemoteControlCenter.kt:325`、`F/integration/UiFormalRemoteMount.kt:117`、`W/media/shared/WindowsRemotePlatform.kt:16` |
| E17 | Windows · 安全子菜单〔中 · 静〕 | 一眼能看出来 | 状态缺失 | 协同：需要被控端明确支持和确认三项安全策略，再回填状态；本地播放音量不能替代被控端静音。 | 自动锁屏默认勾选，静音、防窥默认未勾；点击只翻转原型偏好，不执行锁屏、静音或关显示器。`P/js/desktop-pages.js:17`、`P/js/session.js:220`、`P/js/session.js:289` | 三行都保留但禁用，偏好表为空；没有被控端动作或回执。`F/session/RemoteControlCenter.kt:362`、`F/session/RemoteSessionModels.kt:107`、`F/session/RemoteSessionModels.kt:156`、`F/session/RemoteSessionContract.kt:31` |
| E18 | Windows · 声音子菜单、工具与语音入口〔中 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：保留现有本地音量与键鼠开关；文件传输、语音需各自的真实能力，不能用播放或输入能力冒充。 | 声音一行图标加滑块，不接媒体；文件传输、观看模式、语音入口点后都是占位提示。`P/js/session.js:86`、`P/js/session.js:219`、`P/js/session.js:231`、`P/js/modal-misc.js:145` | 声音改为百分比行加下一行滑块；有立体声才启用，Windows 初始回填静音并调用实际本地音量能力。工具的观看／恢复可操作已许可的键鼠；文件传输禁用，顶栏语音仅提示当前不可用。原型与正式版均无独立「输入」子菜单。`F/session/RemoteControlCenter.kt:337`、`F/session/RemoteControlCenter.kt:373`、`F/desktop/DesktopRemoteWindow.kt:67`、`W/media/shared/WindowsMediaPlatformPort.kt:180`、`W/media/shared/SharedMediaBackend.kt:27` |
| E15 | Windows · 全屏入口和快捷键〔中 · 静→验〕 | 仔细看才发现 | 功能模型不同 | 协同：已有不重建 Surface 的 HWND 全屏；需统一两个窗口的全屏归属与稳定的进／退入口，再决定兑现还是移除快捷键提示。 | 菜单显示「全屏 `Ctrl+Alt+F`」，点击只是占位提示；快捷键本身也没接。`P/js/session.js:232`、`P/js/app.js:330` | 有权限的普通会话点菜单会让**独立画面窗**切换无边框全屏，Compose 控制窗不变。菜单仍显示 `Ctrl+Alt+F`，但正式外壳和原生键盘映射没有把它绑定到本机全屏操作。显式观看分支见 E12。`F/session/RemoteControlCenter.kt:131`、`F/desktop/DesktopShell.kt:79`、`W/media/shared/WindowsMediaPlatformPort.kt:327`、`W/media/client/DesktopMediaFullscreen.kt:13`、`W/media/client/DesktopInputMapper.kt:123` |

#### Android：横屏、操作首页、PiP 与热区

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E21 | Android · 竖持进入远控／旋转屏幕〔高 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：需要 Activity 级方向策略、恢复应用方向与 Surface 连续性；Compose 全屏不能代替方向切换。 | 远控期间外壳立即变横屏，不绘制竖屏应用导航；「旋转屏幕」可点，提示原型固定横屏。`P/js/app.js:19`、`P/css/remote.css:192`、`P/js/phone-session.js:514` 补充证据：`P/注意事项.md:133`、`P/css/keymap.css:627`、`P/css/keymap.css:885`。 | 正式根切掉普通应用页，但 Activity 未请求横屏；在竖持或系统锁定竖屏时依旧按当前方向摆 `16:9` 画面和右轨。「旋转屏幕」禁用；「全屏窗口」则已接系统栏隐藏及画面居中、收工具轨，右缘手柄可退出。`F/phone/PhoneShell.kt:126`、`F/session/RemoteSessionScreen.kt:86`、`F/session/RemoteSessionScreen.kt:288`、`F/session/RemoteOperationPanel.kt:157`、`R/androidApp/src/main/AndroidManifest.xml:23`、`A/media/AndroidMediaPort.kt:154`、`A/media/AndroidMediaPort.kt:252` 后续键位编辑仍用横屏布局；如以 360dp 竖屏按代码约束计算，选键的固定侧键区、页边距和间隔使主键区只余约 120dp，再扣键距。具体显示以设备尺寸为准。 补充证据：`F/keymap/KeymapPanel.kt:157`、`F/keymap/KeymapPicker.kt:319`、`F/keymap/KeymapPicker.kt:359`。 |
| E23 | Android · 进入、恢复与关闭小窗〔中 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：真实系统 PiP 已接；若还要求原型的应用内小窗，需要单独的应用内呈现／恢复状态，复用同一媒体所有者。 | 点击小窗回到竖屏应用，右下是带设备名、计时、绿色点的样例窗；点一下返回同一远控状态。`P/js/phone-session.js:400`、`P/js/phone-session.js:516`、`P/css/remote.css:1026`、`P/js/session.js:252` 手机返回自己的设备详情还应有「被控中」明细、时长和恢复遮罩；主页卡也应标「被控中」。 补充证据：`P/js/app.js:19`、`P/js/pages.js:37`、`P/js/session.js:144`、`P/注意事项.md:131`、`P/js/session.js:145`、`P/js/session.js:179`、`P/js/session.js:304`、`P/js/page-device.js:48`、`P/css/remote.css:4`、`P/css/remote.css:146`。 | 手动入口进 **系统 Activity PiP**：需系统支持、前台焦点、同一授权、首帧、远端尺寸及有效 Surface。系统回调确认后复用画面、关输入并隐藏 Compose 工具和统计，无应用内计时条。系统恢复回原远控；系统关窗进入停止／回收，非应用内缩回主页面。`F/integration/UiFormalRemoteMount.kt:118`、`F/session/RemoteSessionScreen.kt:106`、`F/session/RemoteSessionScreen.kt:288`、`A/media/AndroidPipOwner.kt:90`、`A/media/AndroidPipOwner.kt:139`、`A/media/AndroidMediaPort.kt:218` 只要正式 `state.session` 非空就挂远控根，主页／详情未和小窗并存；手机卡片本机分支的文字仍是「连接中」。已有停止、目标等本机数据，补展示要和真正后台呈现同步。 补充证据：`F/phone/PhoneShell.kt:126`、`F/phone/PhoneModel.kt:353`、`F/phone/PhoneDevicesPage.kt:160`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidRemotePlatform.kt:47`、`F/session/RemoteToolbar.kt:232`、`F/session/RemoteToolbar.kt:361`、`F/integration/UiActions.kt:124`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/AndroidRemotePlatform.kt:41`。 |
| E24 | Android · 更多 → 小窗模式／后台自动进入〔中 · 静〕 | 一眼能看出来 | 多/少了控件 | 协同：顶部快捷入口显隐已接；自动 PiP 需要系统生命周期与用户偏好接线，普通后台最小化未提供。 | 可进入应用内小窗，可拨「后台运行自动进入小窗」，可显隐顶部快捷砖；自动行为只写本地开关。`P/js/phone-session.js:280`、`P/js/phone-session.js:489` | 顶部快捷砖显隐可用；自动入小窗永远不可用，系统 `autoEnter` 显式关闭。子页额外出现「最小化到后台」，但 Android presentation 没有 `minimize/restore`，入口禁用；普通退后台也不能当作保持有效 Surface 的小窗。`F/session/RemoteOperationPanel.kt:549`、`F/session/RemoteSessionModels.kt:151`、`A/media/AndroidRemotePlatform.kt:37`、`A/media/AndroidPipWindow.kt:32`、`A/media/client/ClientSurfaceLifecycle.kt:53` |
| E25 | Android · 操作首页／触控方式与手势〔中 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：区分已有直接触控、触控板指针和本地缩放，与未接的平板模式／双指滚动。配置应按真实能力开放。 | 默认「鼠标指针」；可切「屏幕触控」，分别展示鼠标按钮或平板模式／虚拟鼠标开关。指南演示拖动、捏合、双指滚动，鼠标指针是固定 SVG。`P/js/phone-session.js:12`、`P/js/phone-session.js:135`、`P/js/phone-session.js:195`、`P/js/phone-session.js:378` | 正式手机默认 **屏幕触控**；切换器需实际尺寸及输入能力。直接模式可按对端能力发送多触点或回退绝对鼠标，指针模式发送相对移动和长按拖动；没有轨迹板双指滚轮分支。平板模式开关硬禁用，不能据此断言底层无多点。双指缩放有单独的本地 Surface 变换路径；不绘制固定示例光标。`F/integration/UiFormalRemoteMount.kt:128`、`F/session/RemoteOperationPanel.kt:215`、`A/media/AndroidRemotePlatform.kt:39`、`A/media/AndroidMediaContent.kt:55`、`A/media/client/ClientInputMapper.kt:102`、`A/media/client/AndroidMediaView.kt:135` |
| E26 | Android · 工具轨、仅观看、鼠标与窗口切换〔中 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：已有真实键鼠和观看闸门；轨上按钮应按事件类型显示可用性，不用示例任务缩略图冒充远端结果。 | 四项工具轨；「显示桌面」和「展示所有窗口」回显按键，后者另切换示例桌面卡片和高亮。仅观看给提示并隐藏鼠标，但工具轨仍能演示。`P/js/phone-session.js:135`、`P/js/phone-session.js:168`、`P/js/phone-session.js:460`、`P/js/phone-session.js:489` | 保留四项与观看标签。鼠标按钮、滚轮和快捷动作走机器输入，`Win+D`／`Win+Tab` 已接真实键序列；不会绘制示例卡片，`tasksOpen` 固定为 `false`。观看／输入关闭时键盘入口和发送被闸住，但工具轨仍显示可点，缺禁用态。显式观看连接不能用砖反开输入；普通控制内可临时关闭再恢复。`F/session/RemoteSessionScreen.kt:121`、`F/session/RemoteSessionScreen.kt:354`、`F/session/RemoteInputGestures.kt:42`、`F/integration/UiFormalRemoteMount.kt:71`、`F/integration/UiActions.kt:134` |

#### Android：「显示／外设／更多／系统快捷操作」子页

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E31 | Android · 更多 → 改走中转〔中 · 静〕 | 一眼能看出来 | 功能模型不同 | 协同：与 E01 共用线路能力与迁移依赖；未实现前仍可按来源给出准确禁用原因。 | 自建可模拟在本次远控切换；官方说明不提供中转，Tailscale 提示选 DERP，禁用原因因来源而异。`P/js/phone-session.js:259`、`P/js/phone-session.js:508`、`P/注意事项.md:244` | 开关对所有来源硬禁用，只给「下次连接前选择线路」；勾选只依赖 `activePath == "relay"`，没有单独确认 DERP 或实时媒体路径的状态。候选「网络状态」入口仍回到线路页，读数缺口见 E04。`F/session/RemoteOperationPanel.kt:494`、`F/integration/UiRemoteProjection.kt:18`、`F/integration/UiRemoteProjection.kt:39` |
| E32 | Android · 系统快捷操作、重启／关机确认〔中 · 静→验〕 | 一眼能看出来 | 状态缺失 | 协同：锁定和任务管理器已有键序列；电源须新增经过授权的被控端能力、执行结果及会话结束回执。 | 锁定、任务管理器回显快捷键；重启／关机会展示确认，确认后模拟退出与结果。`P/js/phone-session.js:303`、`P/js/phone-session.js:573` | 锁定、任务管理器接真实 `Win+L`、`Ctrl+Shift+Esc`，效果由对端能力与系统解释。重启、关机有确认框代码，但正式未注入 `power`，两项禁用，确认框不可达。`F/session/RemoteOperationPanel.kt:592`、`F/session/RemoteSessionScreen.kt:167`、`F/session/RemoteSessionScreen.kt:225`、`F/integration/UiFormalRemoteMount.kt:117`、`F/integration/UiRemoteInputBridge.kt:10` |
| E33 | Android · 显示 → 多显示屏、分辨率、缩放〔中 · 静〕 | 一眼能看出来 | 状态缺失 | 协同：需当前会话的显示拓扑及选择接口，分辨率应使用解码回执；被控端启动前选屏和本地捏合不能算会话内切屏。 | 有主屏单选样式、跟随被控端的分辨率及推荐缩放；分辨率和缩放点击为占位。`P/js/phone-session.js:241` | 保留卡片外形，却只显示「显示屏信息未提供」、分辨率待采集、缩放不可用。正式握手有显示尺寸供输入和布局使用；当前流协议另有解码回执，但这两者都没有接到显示页的屏幕清单或选择。`F/session/RemoteOperationPanel.kt:360`、`F/integration/UiRemoteProjection.kt:50`、`A/media/MediaCoordinator.kt:219`、`D/CurrentStreamObservation.kt:15`、`W/media/shared/WindowsMediaPlatformPort.kt:188` |
| E34 | Android · 外设 → 麦克风及顶部快捷砖〔中 · 静〕 | 一眼能看出来 | 状态缺失 | 协同：缺控制端麦克风上行、权限及实时状态。已有播放音量和被控端录屏音频走的是不同链路。 | 麦克风和「在顶部快捷栏显示」可独立拨动；显示后可用顶部砖模拟开关并提示。`P/js/phone-session.js:181`、`P/js/phone-session.js:251`、`P/js/phone-session.js:489` | 快捷栏显隐已接，但麦克风始终为 `false`，外设页开关与顶部砖均禁用；说明仍写开启后可直接开关。`F/session/RemoteOperationPanel.kt:161`、`F/session/RemoteOperationPanel.kt:474`、`F/session/RemoteSessionModels.kt:151`、`F/integration/UiFormalRemoteMount.kt:79`、`A/media/MediaCoordinator.kt:226` |
| E35 | Android · 外设 → 手柄、键盘、鼠标〔中 · 静→验〕 | 一眼能看出来 | 状态缺失 | 协同：外设枚举与连接状态需平台接线；转发能力应按设备和对端分开标。 | 三行都有「未连接」及可点占位入口。`P/js/phone-session.js:251` | 三行固定为「状态未提供」，无点击入口。实际 Android 鼠标有原生事件映射，但页面不感知设备连接；正式视图的键盘映射入口在条件式 IME `InputConnection`，不能凭此判定外接键盘已转发。手柄同样没有本页接线。`F/session/RemoteOperationPanel.kt:462`、`A/media/client/AndroidMediaView.kt:208`、`A/media/client/AndroidMediaView.kt:303`、`A/media/client/ClientInputMapper.kt:192`、`R/engine/host/android/native/input_android.cpp:51` |
| E36 | Android · 显示 → 自适应防遮挡〔中 · 静〕 | 一眼能看出来 | 状态缺失 | 协同：需把真实 cutout 安全区域和用户开关接给视口；现有系统栏／IME inset 不等于可切换防遮挡。 | 有独立开关和挖孔避让说明；原型只翻状态，未改变画面 CSS。`P/js/phone-session.js:247`、`P/js/phone-session.js:489`、`P/css/remote.css:232` | 同名开关固定关闭并标「当前平台不可用」。Activity 处理系统栏与 IME inset，正式视口没有该选项。`F/session/RemoteOperationPanel.kt:385`、`F/session/RemoteSessionModels.kt:156`、`A/MainActivity.kt:107`、`A/media/client/VideoViewportTransform.kt:29` |

#### Android：键盘、快捷键与组合键

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| E38 | Android · 输入法／按键能力分档〔中 · 静→验〕 | 一眼能看出来 | 功能模型不同 | 协同：保留真实文本和物理键两条路径；将 `text`／`keyboard` 能力传到对应标签、发送按钮和键帽，避免等点击后才解释。 | 「输入法」是示意键盘；点字母、符号或功能键只显示输入回显，CSS 明确说明真机应调系统输入法。`P/js/phone-session.js:320`、`P/js/phone-session.js:551`、`P/css/remote.css:965` | 保留仿键盘，另加系统 IME 输入框与「发送」；字母／标点可发文本，退格／回车与「中/英」走物理键或组合键。上层只用总闸门启用面板，事件分档到桥才校验；例如对端仅支持文本时，物理键仍可呈现为可点，反之也一样。桥成功仅代表媒体队列接收。`F/session/RemoteKeyboardPanel.kt:170`、`F/session/RemoteKeyboardPanel.kt:181`、`F/integration/UiFormalRemoteMount.kt:79`、`F/integration/UiRemoteInputBridge.kt:10`、`F/integration/UiInputSender.kt:42` |

### F · 首次引导、扫一扫、按键映射与动效

#### 首次引导

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| F06 | Android · 操控指南第 1 步文字相同，三项手势的使用条件不相同 | 一眼能看出来 | 功能模型不同 | 协同：与 E25 的实际触控和双指手势能力联动；当前引导也可先独立写准启用条件。 | 「指针模式下的手势」：①“按住屏幕拖，相当于按住左键拖拽”；②“两指张开放大画面，捏合缩小”；③“两指上下滑，相当于滚动滚轮”。原型远控初始为指针模式；`P/注意事项.md:124`、`P/js/phone-session.js:21`、`P/js/phone-session.js:376` | 三句照搬，但正式初始为屏幕触控。切到指针后，①原生轨迹要先保持约 350 ms 且起拖前位移低于阈值，直接滑是移动指针；②本地双指缩放要在键位设置开启，默认关闭；③触屏指针处理没有双指转滚轮分支，选了缩放时第二个触点交给缩放，鼠标的滚轮事件是另一条路径；`F/session/RemoteOperationGuide.kt:107`、`F/integration/UiFormalRemoteMount.kt:134`、`F/keymap/KeymapModels.kt:86`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/ClientInputMapper.kt:124`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/ClientInputMapper.kt:186`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/AndroidMediaView.kt:135` |
| F10 | 两端 · 未登录欢迎第 2、3 步 | 仔细看才发现 | 文案 | 协同（官方服务承诺、自建服务器及中继策略） | ②“永久免费的公益服务，只负责打洞，打不通时不会中转。”③“自己部署的服务器自带中继，打洞失败会自动改走中转。”；`P/注意事项.md:46`、`P/js/guide.js:38` | ②“公益服务提供账号、设备和连接请求；连接使用实际可用的线路，官方不提供中继。”③“使用自己部署的服务器，直连和中继以服务器公布的能力及实际线路为准。”目标仍是两种登录选项；`F/guide/GuideRegistry.kt:125`、`F/phone/business/PhoneAuthModals.kt:20`、`F/desktop/business/DesktopAuthDialogs.kt:22` |
| F11 | 两端 · 我的设备第 4 步／电脑外壳第 2 步 | 仔细看才发现 | 文案 | 协同（远程协助来源选择与批准流程） | “帮别人或让别人帮你时来这里，用设备 ID 和验证码连接。”；`P/注意事项.md:57`、`P/js/guide.js:47` 电脑版圈「开始协助」时使用同一句。 补充证据：`P/注意事项.md:63`、`P/js/guide.js:52`。 | “帮别人或让别人帮你时来这里，选择账号来源、输入设备 ID，再由对方明确批准。”仍圈底栏「远程协助」；`F/guide/GuideRegistry.kt:168`、`F/phone/PhoneShell.kt:197` 电脑外壳的第 2 步也替换成同一句批准流程说明。 补充证据：`F/guide/GuideRegistry.kt:187`、`F/desktop/DesktopShell.kt:231`、`F/desktop/DesktopShell.kt:334`。 |
| F16 | 两端 · 设备页第 2–5 步逐句变化 | 仔细看才发现 | 文案 | 协同（候选线路、延迟口径、连接批准、文件／观看能力） | ②“这台设备绑定了哪些账号，这里就列出哪些账号的线路。”③“默认会帮你选好一条，数字是延迟，越小越流畅。”④“点连接后依次寻址、打洞、握手，成功就进入远控画面。”⑤“文件传输、观看模式这些可以直接点，不用先进桌面。”；`P/注意事项.md:71`、`P/js/guide.js:66` | ②“这里按账号来源列出这台设备当前可用的线路；没有实际候选时需要先查询。”③“从实际候选中选择线路；延迟标签会区分服务器 HTTPS 探测和设备往返时间。”④“确认连接后查询对方并等待批准，收到真实首帧后进入远控画面。”⑤“可以直接选择观看模式；其他工具按当前平台支持情况开放。”此处登记的文件传输工具走不可用提示，观看才接选线路；`F/guide/GuideRegistry.kt:225`、`F/phone/PhoneDevicePage.kt:93`、`F/desktop/DesktopDevicePage.kt:82` |
| F19 | 两端 · 服务器第 1–4 步逐句变化 | 仔细看才发现 | 文案 | 协同（待选目标、自动选线、官方及自建线路承诺） | ①已登录：“连接设备时默认走这条线路，大数字是它现在的延迟。”未登录：“登录任意一种账号后，这里会出现可用的线路。”②“选自动时，一直用延迟最低的那条线路。”③“永久免费，但只负责打洞，打不通时不会中转。”④“自建服务器自带中继，打洞失败会自动改走中转。”；`P/注意事项.md:85`、`P/注意事项.md:93`、`P/js/guide.js:75` | ①已登录：“这里显示当前选择的线路与测量值，连接前会核对目标设备和线路有效期。”未登录：“先登录账号，再查询目标设备；只有实际可用的候选才会显示为可连接。”②“自动从当前有效候选中选择线路；已建立的会话不会自动切换。”③“官方提供公益账号和连接请求服务，使用实际可用的直连线路，不提供中继。”④“直连和中继取决于自建服务器公布的能力，以当前查询到的线路为准。”已登录但尚未选目标也走已登录的第 1 步；`F/guide/GuideRegistry.kt:269`、`F/phone/PhoneServersPage.kt:96`、`F/desktop/DesktopServersPage.kt:111` |
| F21 | 两端 · 远程协助第 1 步 | 仔细看才发现 | 文案 | 协同（跨服务器协助与身份选择） | “输入对方的设备 ID 就能发起远控，对方在别的服务器上也能连。”；`P/注意事项.md:97`、`P/js/guide.js:87` | 「选择账号来源并输入对方设备 ID；对方使用其他服务器时，先添加该服务器并登录。」此处是发起方式的承诺差异；圈选位置另记 F51。`F/guide/GuideRegistry.kt:330`、`F/phone/PhoneAssistPage.kt:49`、`F/desktop/DesktopAssistPage.kt:117`。 |
| F22 | 两端 · 有控制面账号的远程协助第 3–5 步 | 仔细看才发现 | 文案 | 协同（本机 ID、批准与监听语义） | ③“把本机的设备 ID 和验证码告诉对方，对方就能连过来。”④“验证码可以随时换一个新的。”⑤“关掉后，其他设备无法远控本机。”；`P/注意事项.md:99`、`P/js/guide.js:89` | ③“把本机的设备 ID 和账号来源告诉对方，收到请求后核对对方身份并批准。”④“每次连接都需要明确批准，可在待处理请求中核对并拒绝陌生请求。”⑤“关掉后停止接收新的远控请求；已有会话需要单独停止。”④在 Windows 登记了文案但未播，见 F23；纯 Tailscale 的替代句未改；`F/guide/GuideRegistry.kt:344` |
| F26 | Windows · 远控第 2 步 | 仔细看才发现 | 文案 | 协同（真实统计采集与缺失值） | “走哪条线路、帧率、码率和延迟都列在这里。”；`P/注意事项.md:116`、`P/js/guide.js:106` | “这里显示实际线路与已采集的统计，尚未采集的帧率、码率或延迟会标为待采集。”仍圈右下数据；当前统计投影明确提供实际呈现帧率，其他采样缺失不伪造；`F/guide/GuideRegistry.kt:424`、`F/desktop/DesktopRemoteWindow.kt:82`、`F/integration/UiRemoteProjection.kt:50` |

#### 扫一扫

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| F27 | Android · 扫电脑登录码，已登录和未登录均走不到预览 | 一眼能看出来 | 状态缺失 | 协同（码类型分发、电脑登录授权服务、手机确认流程） | 同一入口识别两种码。电脑码预览显示电脑名；已登录显示「将登录为…」，可取消／确认；未登录显示「手机上还没有登录」，可取消／去登录。确认后演示那台电脑登录；`P/注意事项.md:20`、`P/注意事项.md:27`、`P/js/scan.js:41`、`P/js/scan.js:87` | 取景仍宣传「服务器登录码、电脑上的登录码都能扫」。正式相机和相册都进入仅解析服务器凭证的回调，只能产生 `ScanResult.Server`；电脑码不会进入桌面结果、取消或去登录分支。`ScanResult.Desktop` 和对应预览存在，但没有正式生产者；即使外部传入，正式确认回调也只提示授权未提供。修复范围是手机扫码工作流，不把电脑出码页面算作原型缺失；`F/scan/ScanScreen.kt:53`、`F/phone/PhoneScanPage.kt:19`、`F/phone/PhoneScanPage.kt:41`、`F/scan/ScanResultSheet.kt:107`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/scan/AndroidScanTools.kt:149` |
| F48 | Android · 扫一扫／确认前是否保留刚扫到的画面 | 仔细看才发现 | 颜色与样式 | 协同：需要 Android 取景预览提供可定格的最后一帧或等价交接；识别须停止继续消费。 | 有效结果出现后，识别画面定住，绿勾和预览浮层叠在取景上；`P/js/scan.js:37`、`P/css/scan.css:118`、`P/css/scan.css:173`。 | 相机组合在 `result` 非空时直接卸载，有效相机码的绿勾底下只剩页面背景；没有保留上次画面。预览与明确确认动作都已保留；`F/phone/PhoneScanPage.kt:19`、`F/scan/ScanViewfinder.kt:76`、`F/scan/ScanScreen.kt:70`。 |

#### 按键映射

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| F34 | Android · 3D、右半屏、自动隐藏及禁用点击的实际输入边界 | 仔细看才发现 | 功能模型不同 | 协同（Android 原生输入、捕获状态、远端相对指针能力） | 呈现「全屏／右半屏」，并以“游戏解锁鼠标”“游戏锁定鼠标”说明自动隐藏、禁用点击；从原型事件看，这部分只保存设置，未实现真实注入；`P/js/keymap.js:197`、`P/js/keymap.js:327` | 正式已有真实拖拽发送，但 3D 生效依赖当前 Android 视图的本机 Pointer Capture、对端相对指针能力、尺寸及控制授权，而不是远端游戏锁鼠事件。捕获时选择「右半屏」，左半屏跳过 3D 手势，但底层原生触控已整体关掉；捕获鼠标自己的原生按钮事件仍从独立路径发出，不经过虚拟层的「禁用游戏画面点击」。自动隐藏也读取本机捕获状态。不能从可点开设置推断四种模式在所有会话可用；`F/session/RemoteSessionScreen.kt:337`、`F/session/RemoteMediaSlot.kt:15`、`F/keymap/KeymapLayer.kt:62`、`F/keymap/KeymapLayer.kt:138`、`F/integration/UiRemoteProjection.kt:42`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/AndroidMediaView.kt:208`、`R/androidApp/src/main/kotlin/io/github/chenming0v0/oreach/android/media/client/ClientInputMapper.kt:158` |

#### 动效

| 编号 | 位置／状态 | 严重程度 | 差异类型 | 修复依赖 | 原型表现与行号 | 正式表现与行号 |
| --- | --- | --- | --- | --- | --- | --- |
| F37 | 两端 · 系统减少动态偏好的应用级接线 | 一眼能看出来 | 状态缺失 | 协同（Android／Windows 系统偏好读取及共享动效策略） | 系统减少动态时 CSS 把动画／过渡压到极短并取消循环，JS 也不播放选中指示器的滑动。「动态背景」是评审另一个开关，只停指定循环装饰；`P/css/tokens.css:134`、`P/js/motion.js:11`、`P/js/motion.js:40`、`P/js/app.js:295`、`P/css/motion.css:556` | 共享代码有 `PrototypeMotionSettings`，但实际两端根没有提供系统值，使用 `reduced=false, decorations=true` 的默认值；手机页面的独立 tween、`rememberLoopFraction` 等路径也不读这套偏好。这里确认的是应用接线缺口；各系统／Compose 自身会缩短哪些动画需要真机核实。评审面板开关不是正式设置缺失项；`F/theme/OreachMotion.kt:44`、`F/theme/PrototypeTransitions.kt:19`、`F/phone/PhoneShell.kt:87`、`F/phone/PhoneShell.kt:134`、`F/desktop/DesktopApp.kt:31`、`F/session/Motion.kt:41` |

## 覆盖与证据

- **主页与外壳**：四个主入口按未登录、各单来源、多来源、登录但空、在线／离线、无共享、深浅色及宽窄窗口核对；另核了所有桌面弹出菜单、设置四标签、全部设备与收藏入口。
- **各弹窗与流程**：账号登录、等待与失败、添加及信任、身份切换、设备信息、选线、取消、等待批准、成功、失败、重选，协助接收和发送、最近与收藏、本机与第三方「被控中」均按原型状态分支和正式宿主核对。
- **远控与附加界面**：手机操作及键盘每个子页、电脑控制中心各分类、连接前与当前流、后台与恢复、安全权限、扫码预览、按键映射的编辑／保存／输入和各次引导均纳入。完整的引导逐句对照及不变步骤在 465 原稿「首次引导逐步核对」中。未提供方案库、文件导入导出、电脑出码页的部分没有借预览扩大原型范围。
- **截图**：[Actions run 46780445897](https://github.com/chenming0v0/MoFo-Remote/actions/runs/46780445897) 确认含 64 组 `reference/app/difference`、共 192 张图和 64 条对照元数据，四页 × 手机竖屏／横屏／电脑／紧凑 × 深浅色 × 登录前后。已目视抽查九组，包含手机「我的／协助／设备」、横屏「设备／服务器」、电脑及紧凑「服务器／协助／设置」；截图证据见产物 `qa/test-results/visual-C10-C11-*`。
- **图证边界**：产物是 Wasm 演示构建（外仓 `4e97b20dea7edca5799431a733cb6201f9bbd423`、实现 `503c79671d5f469e90104d868543362c6f5361a0`）；Git 对照共享 `app/src/commonMain` 与本轮基线无差异，平台媒体源码有后续变化。参考适配器清空可用线路、替换 ID 等数据（`C:/Users/HEI/Desktop/MoFo-Remote(2)/design-preview/reference/adapter.js:8`），不据此判密码值、长 ID、候选能力、平台连接或引导可达性。
- **规则与实现冲突**：《注意事项》规定手机「新手引导」优先在当前页重看，而原型 `P/js/guide.js:401` 先切到设备页；正式就地重看符合规则。桌面添加行的共用原型模板有「或扫码」，但桌面规则及实际弹窗无扫码入口，只记 TUI 提示差异。
- **验证边界**：状态可达性及依赖以源码为证，未在本机编译或运行应用、媒体、测试。真实部署、系统窗口／权限行为、媒体统计和极窄尺寸的实际表现仍需云端或真机取证。

### 六份原始报告

- [手机主页四页／共用协助](460-ui-parity-phone-home-agent.md)
- [设备详情／共用线路与连接](461-ui-parity-device-connect-agent.md)
- [登录、服务器信任与账号](462-ui-parity-auth-accounts-agent.md)
- [电脑端外壳与业务页](463-ui-parity-desktop-agent.md)
- [手机与电脑远控中界面](464-ui-parity-session-agent.md)
- [首次引导、扫一扫、按键映射与动效](465-ui-parity-guide-scan-keymap-motion-agent.md)

### 合并索引

下列原稿编号并入同一行（或同一功能下分拆）；总表不重复计数。

- `B02` ← `A06`、`D17`。
- `B03` ← `A12`、`D18`。
- `B04` ← `D21`。
- `B05` ← `A13`、`D12`。
- `B06` ← `D20`。
- `B10` ← `D26`。
- `B14/B17` ← `D24`。
- `B18` ← `D14`。
- `B19` ← `A41`、`A43`。
- `B21` ← `A42`。
- `B22` ← `A44`。
- `B23` ← `A40`、`D31`。
- `B26` ← `A45`、`D32`。
- `B28` ← `A05`、`D11`。
- `C12` ← `F28`。
- `C31` ← `A47`。
- `C38` ← `A59`。
- `C39` ← `A60`。
- `D06` ← `C37`。
- `E13` ← `D40`。
- `E21` ← `F32`。
- `E23` ← `A07`、`B01`。
- `F01` ← `E19`。
- `F23` ← `F24`。
- `F31` ← `E29`。
- `F42` ← `C44`。

本轮交付限任务单与审计文档；等辰林明确说「动手」后再进入实现阶段。
