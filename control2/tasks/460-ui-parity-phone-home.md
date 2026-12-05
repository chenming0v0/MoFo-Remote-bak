# 460 · 手机主页四页只读审计

用途：为「辰夕易达」全量界面对照提供本区域的原始报告。原型以 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 中的原始代码和 `注意事项.md` 为唯一基准；正式实现位于 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`，静态对照起点为 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`。如果相关文件在读期间有变化，用 `git show <该提交>:<文件>` 取固定版本，不换分支。

## 范围和证据
- 手机外壳（页头、底栏、竖横屏/紧凑及主题）、我的设备（登录前、登录后有/无设备、筛选、在线/离线/无共享）、远程协助（发起、允许远控、最近连接/收藏、TS 独占、异服及直连等协助专属弹窗）、服务器（线路卡、各来源及登录/离线状态）、我的（登录前后、头部、设置行与本页专属弹窗）。重点查「刷新设备」「加载更多」、两页文案、头部多出的密码行。
- 共享协助业务模型由本区唯一计数：9 位数字 ID、6 位验证码（核对原型校验和生成器的实际字符）、接收开关/复制/批准、最近/收藏及跨服务器流程。核对桌面同款只作佐证；桌面独有界面由 463 负责。把协议缺口与可以单独去掉的控件分开；不把可操作性依赖协议的部分误算为纯界面。
- 原型读 `C:/Users/HEI/Desktop/MoFo-Remote(3)/js/{pages.js,page-servers.js,assist.js,modal-misc.js,app.js,core.js,data.js}` 和 `css/{shell.css,pages.css,components.css,tokens.css}`，以及 `注意事项.md`。实现读 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/` 的 `Phone{Shell,DevicesPage,AssistPage,ServersPage,MinePage,Components,Modals,Model}.kt`、相关 `phone/business/Phone{AssistModals,ApprovalModal,SettingsModals,PasswordRow}.kt` 及该 UI 根下 `integration/`、`theme/` 和平台挂载。服务器详情/登录/我的账号弹窗交 462；共用线路弹窗与设备二级页交 461；引导/扫码/纯动效交 465。

## 执行与输出
- 先逐个读 JS 的渲染和状态分支、CSS，再读命中的 Kotlin 和正式路由，按页面/弹窗/状态留覆盖笔记；与登录和尺寸组合交叉检查。旧报告及 QA 只作索引，「已批准」不改变基准。只报用户看得到或用得到的实差，不报示例值、预览脚手架、字体引擎的细微像素差；不输出真实凭证。
- 只读，禁止写任何文件、编译、运行应用/媒体/测试，禁止切分支、提交、推送、取消运行、派生代理。仅用静态源码/Git/gh/既有图证。上下文压缩后重读本文件。完成后在最终消息交完整原始 Markdown，父代理存档，不要自己写报告。
- 每项用 `| A01 | 手机 · 页面/弹窗/状态 | 一眼/细看/几乎 | 类型 | 界面/协同 | 原型表现；P/js/文件:行、P/css/文件:行 | 正式表现；F/phone/文件:行 |`；`P` 为原型根、`F` 为实现 `.../oreach/ui`，平台引用用 `R/...:行`（实现仓库根）。类型从文案、布局与间距、颜色与样式、图标、多/少了控件、交互与动效、状态缺失、功能模型不同中选；协同写明后端、引擎或平台依赖。分页分组并严重优先；表后写清已检查状态、同款归属和不能静态确认的点。
