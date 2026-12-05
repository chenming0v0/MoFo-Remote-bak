# 465 · 首次引导、扫一扫、按键映射与动效只读审计

用途：为「辰夕易达」全量对照提供本区域原始报告。唯一基准为 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 原型及 `注意事项.md`，后者的逐步文案同等有效。实现为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`，起点 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`；相关文件若变化，`git show <该提交>:<文件>` 取固定版本，不换分支。

## 范围和证据
- 首次引导按 `注意事项.md` 第 4 节每一段、每一步和各登录/设备状态逐字核对，关注主动开关弹窗、点击高亮/上一步/跳过、重看路由、按页面存储、远控第一次的桌面及手机三步。区别漏步/错误目标/文案变化；同一连续步骤的一类差异可合组，但写足每一步。
- 扫一扫检查手机入口登录前后、取景/权限/无效码、服务器与电脑登录码预览/确认/取消及有效工作流；正式相机权限存在是原型模拟边界，不因原型没摄像头而报差。电脑端出码界面不在原型承诺内，若记录正式入口作为新增说明不要混成需求缺失。确认后安全核对和账号弹窗归 462。
- 按键映射检查面板、下拉/方案增删重命名与切换、编辑画布/键位选择、长按/组合/透明度、保存/导入导出与运行时实际可用；只解释 UI/输入支持，不运行或写程序。动效检查手机/电脑换页、导航、弹窗、背景、手势提示、减弱动态偏好和过场规范；个别页面的布局/文案归相应分区。
- 原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)/js/{guide.js,scan.js,keymap.js,motion.js,app.js,phone-session.js}`、`css/{guide.css,scan.css,keymap.css,motion.css,components.css,remote.css}`、`注意事项.md`。实现 `C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/` 下 `guide/`、`keymap/`、`scan/`、`theme/PrototypeTransitions.kt`、`theme/OreachMotion.kt`、`phone/{PhoneGuide,PhoneScanPage,PhoneShell}.kt`、`desktop/{DesktopGuide,DesktopShell,DesktopApp}.kt`、`session/{RemoteOperationGuide,RemoteSessionScreen,Motion}.kt`、`integration/` 与实际 `androidApp/`、`desktopApp/` 平台壳/接线。

## 执行与输出
- 逐个读原型 JS 渲染/事件/CSS/规则，再读 Kotlin 命中实现，尤其区分未挂载演示、平台回调、真缺失。历史批准不作基准。只报现实用户能见/能用差异，不列样例字段和一两个像素字体渲染差。
- 完全只读，不写文件、不编译/运行应用/媒体/测试、不切分支、提交、推送、取消运行，不派生代理。上下文压缩后重读本文件。最终消息交完整 Markdown，父代理存档。
- 每项 `| F01 | 平台 · 页面/弹窗/步骤或状态 | 一眼/细看/几乎 | 类型 | 界面/协同 | 原型表现；P/js/文件:行或 P/注意事项.md:行 | 正式表现；F/guide/文件:行 |`；`P` 是原型根、`F` 是实现 `.../oreach/ui`、`R` 是实现仓库根。类型从文案、布局与间距、颜色与样式、图标、多/少了控件、交互与动效、状态缺失、功能模型不同中选；协同注明依赖。按四类功能/页面和严重程度分组；表后列覆盖与静态验证边界。
