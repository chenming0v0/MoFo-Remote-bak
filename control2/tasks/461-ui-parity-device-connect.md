# 461 · 手机设备详情与共用连接流程只读审计

用途：为「辰夕易达」全量界面对照提供本区域的原始报告。唯一基准是 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 原型与 `注意事项.md`。正式实现为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`，以 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a` 为静态对照起点；若读期间相关文件变化，用 `git show <该提交>:<文件>` 取固定版本，不换分支。

## 范围和证据
- 手机设备详情：预览、有图/默认画面、在线/离线/无共享、本机后台正在远控/其他设备正在控制、工具栏六类入口、右上角更多与设备信息弹窗、身份标签；如实现多出刷新、重命名、移除、断开、预连接设置等，在入口所属页面或弹窗列出。
- 共用线路弹窗和连接流程由本区唯一计数：服务器页的「默认线路」、设备的「选择线路」、自动/手选/可用与不可用/延迟与重测、寻址→打洞→握手/需要中继、取消、连接失败与重选；核对桌面实现中的同款交互与已知状态。助手异服专属弹窗与协议交 460；电脑设备主页面、桌面设备信息/右键菜单交 463；登录、引导、远控会话入口之后交其他区。
- 读 `C:/Users/HEI/Desktop/MoFo-Remote(3)/js/{page-device.js,modal-route.js,modal-misc.js,core.js,data.js,app.js}`、`css/{device.css,route.css,components.css,desktop.css}` 和 `注意事项.md`。读 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/` 的 `Phone{DevicePage,Modals,Model,Shell}.kt`、`business/Phone{RouteModals,PreconnectStreamConfiguration,DeviceRevocation}.kt`；同款对照该 UI 根下 `desktop/{DesktopConnectModals,DesktopModals,DesktopPreconnectStreamConfiguration}.kt`、`desktop/business/DesktopRouteDialogs.kt`；核查 `ControlSessionsPanel.kt`、`integration/` 和所需的工作流/平台壳。

## 执行与输出
- 逐个读原型 JS 渲染/事件、CSS，再读 Compose 和正式挂载；核实不可达分支和平台差异。只有真实缺失的路由控制、引擎能力或数据归协同；已有能力只差呈现/动作接线则归界面。旧报告仅作线索，「已批准」不作基准。只报用户能看见/用到的差异；不把样例值、美术中的微小字体渲染当差异。
- 只读，不写任何文件、不编译、不运行应用/媒体/测试、不切分支/提交/推送/取消运行，不派生代理。仅用静态源码/Git/gh/既有图证。上下文压缩后重读本文件。最终消息交完整 Markdown，父代理存档。
- 每项用 `| B01 | 平台 · 页面/弹窗/状态 | 一眼/细看/几乎 | 类型 | 界面/协同 | 原型表现；P/js/文件:行、P/css/文件:行 | 实现表现；F/phone/文件:行 |`。`P` 为原型根，`F` 为实现 `.../oreach/ui`，`R` 为实现仓库根。类型选文案、布局与间距、颜色与样式、图标、多/少了控件、交互与动效、状态缺失、功能模型不同；协同写清依赖对象。分页分组并按严重程度排列；表后列覆盖、近似但不计数、静态不能确认项。
