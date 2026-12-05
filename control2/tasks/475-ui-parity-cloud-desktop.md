# 475 · 桌面独有界面云端复验

先读 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/tasks/466-ui-parity-cloud-review.md`。以 `463-ui-parity-desktop.md`、对应报告和台账 D 项为索引。

- 看 `desktop-*` 和 `compact-*` 主矩阵，核对侧栏、标题栏、通知红点、菜单、副屏、全部设备、桌面设备页工具、协助/线路与登录的桌面布局、设置和收藏；分清有未读／无未读和浏览器不可代替的窗口行为。账号与登录弹窗归 469、连接流程归 468、远控窗口归 476、引导归 477。
- 原型 `js/{desktop-shell,desktop-pages,app}.js` 与 `css/{desktop,shell,tokens}.css`；实现 `ui/desktop/Desktop{Shell,Components,Popovers,DevicesPage,DevicePage,AssistPage,ServersPage,SettingsPage,Model}.kt`、`desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/`。
