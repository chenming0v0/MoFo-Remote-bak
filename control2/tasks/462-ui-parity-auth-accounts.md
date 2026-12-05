# 462 · 登录、服务器信任与账号弹窗只读审计

用途：为「辰夕易达」全量界面对照提供本区域的原始报告。唯一基准为 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 原型及 `注意事项.md`。实现为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`，起点 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`；如读期间相关文件变化，用 `git show <该提交>:<文件>` 取固定版本，不换分支。

## 范围和证据
- 手机＋电脑的三种登录入口、官方登录/注册/错误状态、自有服务器添加（粘贴、HTTPS、指纹核对、取消、再输入密码）、Tailscale 登录/进行中/错误、官方/自有/TS 账号详情和退出/移除/转交、「我的账号」和显示身份选择弹窗、账号相关新增弹窗；核对专用文案、图标、顺序、按钮和简短说明规则。电脑账号菜单内容由本区负责，菜单锚点和标题栏布局交 463。
- 核对哪些已登录的密码 UI 只是掩码、哪些有显示按钮并能显示明文（不记录密码值）；「我的」主页密码行交 460，本区记录其他真实入口，并把共用实现合并为一项。扫码的取景与预览交 465，本区从扫码确认进入添加/核对之后开始；服务器首页交 460/463，线路弹窗交 461。
- 原型路径 `C:/Users/HEI/Desktop/MoFo-Remote(3)/js/{modal-auth.js,desktop-shell.js,page-servers.js,core.js}`、`css/{components.css,desktop.css,route.css}`、`注意事项.md`。主要实现路径 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/business/Phone{AuthModals,ServerModals,AccountModals,PasswordRow,BusinessDialog,ModalParts}.kt`、同一 UI 根下 `desktop/business/Desktop{AuthDialogs,AccountDialogs,ServerDialogs}.kt`、`desktop/{DesktopPopovers,DesktopModals}.kt`、`integration/{UiActions,UiBindings,UiProjection,UiPasswordState}.kt`；追到实际产品挂载和用于判断依赖的账号工作流。

## 执行与输出
- 逐个读原型 JS/CSS 再读 Kotlin，要求逐弹窗和状态。历史报告只作入口索引，不继承其「已批准」。不列样例字段值和字体引擎小差异，只报现实中用户可达的差异。区分协议/安全约束与纯排版或可在现有模型上补的 UI；正式环境本来需要联网/真实 OAuth 不单列为差异。
- 只读，不写任何文件，不编译/运行应用/媒体/测试，不切分支、提交、推送或取消运行，不派生代理。仅用静态源码/Git/gh/既有图证。上下文压缩后重读任务文件。结束在最终消息交完整 Markdown，父代理存档。
- 每项用 `| C01 | 平台 · 页面/弹窗/状态 | 一眼/细看/几乎 | 类型 | 界面/协同 | 原型表现；P/js/文件:行或 P/注意事项.md:行 | 实现表现；F/phone/文件:行、F/desktop/文件:行 |`；`P` 是原型根、`F` 是实现 `.../oreach/ui`、`R` 是实现仓库根。类型选文案、布局与间距、颜色与样式、图标、多/少了控件、交互与动效、状态缺失、功能模型不同；协同注明具体依赖。按页面/弹窗分组和严重程度排序；表后列覆盖与静态边界。
