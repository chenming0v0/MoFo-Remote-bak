# 483 · 六区修订后的云端复验任务

验证父任务交付的**单一**正式提交、Actions run 和 attempt；截图尚未验证或构建未成功时不得据旧图判通过。截图与动作证据从委派指定图包取，正式 Kotlin 从 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 用 `git show <SHA>:<路径>` 取。唯一基准为 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 的原始 JS/CSS 和 `注意事项.md`，父任务不允许更改它们。开始及压缩恢复后都重读本任务、[480](480-ui-parity-cloud-evidence-review.md) 的取证规则和自己上次的终稿。

| 任务号 | 分区源码与本轮关键对照 |
| --- | --- |
| 467 | 手机四主页。对照 `js/pages.js`、`page-servers.js`、`assist.js`、`css/route.css` 及 `ui/phone`；复核四页 32 组主矩阵、两色空卡是否还有直边灰带、最近及收藏的实际回填、手机的设置和许可。 |
| 468 | 双端设备详情、选线／重测、进度、失败。对照 `page-device.js`、`modal-route.js`、`modal-misc.js` 与两端 `*Route*`、`DesktopConnectModals.kt`、`ui/integration/UiActions.kt`；核服务器 HTTPS 不使用上次设备目标、实际调用和反馈、限时说明、信息窗与换线后第二次确认使用新候选。 |
| 469 | 登录与账号。对照 `modal-auth.js`、`css/pages.css` 与两端 `*Auth*`、`*ServerDialogs*`/`*ServerModals*`、`*Account*`；核登录选择间距、证书及第 3 步、等待卡、自有详情、身份子窗、已存密码遮蔽。重核、退出和原生授权缺证仍单列。 |
| 475 | 桌面外壳及各页。对照 `desktop-shell.js`、`desktop-pages.js`、`css/desktop.css` 与 `ui/desktop`；核 32 组主矩阵、菜单背景及语义、初始默认设备和主动导航、快速启动、更多工具、窄屏协助及设置页签。 |
| 476 | 双端远控。对照 `session.js`、`phone-session.js`、`css/remote.css` 与 `ui/session`、`UiFormalRemoteMount.kt`；核桌面音量／安全、手机全屏隐藏侧板的修复接线、触控卡、键盘读屏、文本权限和系统操作分级。区别真原生验证和无媒体夹具。 |
| 477 | 欢迎引导、扫码、键位和共享动效。对照 `guide.js`、`scan.js`、`keymap.js`、`motion.js` 及对应 CSS、`ui/guide`、`ui/scan`、`ui/keymap`；核原有双端完成态、聚光范围、短句气泡、返回操作语义、方向盘虚线、组合键空槽及禁用保存。静帧不算连续动效或真相机。 |

报告必须列固定版本及图组、已确认对齐、可由 UI 修复的真实残差、后端／引擎／平台协同项、缺证；每个发现写双侧文件和行号、状态、显著度及复现。只看分配的区域，先看上次未过的项目和新增状态，最多实看 38 张并排图；其余可校验尺寸与元数据。正视渲染引擎字体的一两个像素差、不同演示桌面、合成长号等取证噪声；新图实差不能因自动测试全绿而忽略。结论仅 `PASS`/`FAIL`，任何属于本区的可见 UI 实差或关键缺证都不能判 `PASS`。

只读，禁止本机启动应用、编译、跑测试或媒体，禁止对子代理再次委派；不得修改基准、分支、工作树、云端或报告。静态文件解析和哈希核对可使用临时脚本；完整原稿只在指定图包目录用指定文件名写一次，最终消息给出结论和原稿路径，不发进度消息。父任务将读完整报告后归档。
