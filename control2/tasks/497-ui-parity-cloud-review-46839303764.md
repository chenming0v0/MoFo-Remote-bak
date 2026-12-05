# 497 · 521bd46 六区云端独立复验

固定正式提交 `521bd46cd1d60835a7f1d16805cd8c558e6ae8b8`，只用 [Actions 46839303764](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46839303764) attempt 1 同版下载包。开工先读本文件、[496 修订方案](496-ui-parity-visible-residuals-plan.md) 和 [494 上轮方法](494-ui-parity-cloud-review-46833565694.md)，上下文压缩后重读；对应 46833565694 区分原稿只作回归索引，不转抄旧结论。

唯一基准 `C:/Users/HEI/Desktop/MoFo-Remote(3)`（含 `注意事项.md`）；正式工作树 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，用 `git show 521bd46cd1d60835a7f1d16805cd8c558e6ae8b8:<文件>`，不读其他会话源码工作区。图包 `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46839303764`；对照图左原型、右正式。先证实版本和参考散列，再以实际截图和可信动作复核下面的点。

| 分区 | 原型与正式范围 | 新增复验要点 |
| --- | --- | --- |
| 467 手机四主页 | 原型 `js/pages.js`、`js/page-servers.js`、`js/assist.js` 与 `css/{shell,pages,components,route}.css`；正式 `ui/phone` 主页面与 `ui/theme/PrototypeRoute*`。 | 手机横竖、深浅、登录前后。用同视口取样测玻璃上区下区和旧断层位置，量两段名单而不是只看行数。回归密码隐藏、设置／许可关闭、协助标题；底栏地标、非空最近／收藏或非空线路若缺证就单列。 |
| 468 设备与连接 | 原型 `js/{page-device,modal-route,modal-misc}.js` 与 `css/{device,route,pages}.css`；正式 `ui/{phone,desktop}` 设备与线路对话框、`ui/integration` 的连接绑定。 | 双端 HTTPS 名称与实测数值。分别核四阶段旧流程、候选过期禁拨、重查后收到新 ID、等待批准中主动取消、慢查询取消后旧结果不回填；失败窗关闭和会话授权过期不代替候选过期。查同版动作/DTO，不以夹具替代真实网络/媒体。 |
| 469 认证与账号 | 原型 `js/modal-auth.js`、`css/{components,pages,shell}.css`；正式 `ui/phone/business/Phone{Auth,Server,Account}*`、`ui/desktop/business/Desktop{Auth,Server,Account}*`。 | 手机添加步骤条和指纹主机行；桌面账号说明断行；双端 Tailscale 旋转箭头（静帧只核图形）。确认密码隐藏、地址完整、转交的真实状态与证书核对未退化。 |
| 475 桌面 | 原型 `js/{desktop-shell,desktop-pages,page-servers}.js`、`css/{desktop,route}.css`；正式 `ui/desktop` 壳与主页，排除连接窗、账号窗、远控窗口。 | 两个协助子标题、最近项动作名称、玻璃亮度（各宽度），登录前后铃铛红点与工作站默认导航不回归。非空最近项如未取图，单列源码结果。 |
| 476 远控会话 | 原型 `js/{session,phone-session}.js`、`css/{remote,desktop}.css`；正式 `ui/session` 和 `ui/desktop/DesktopRemoteWindow.kt`。 | 操作侧板可读完整传输副标题；发送灰色与可用蓝色对比；最小化／最大化具名、不新增遮罩按钮，核 Esc／真实外点。记录平台门槛，不把合成输入、占位或画布渐变当正式媒体／输入。 |
| 477 引导、扫码、键位与动效 | 原型 `js/{guide,scan,keymap,motion}.js`、`css/{guide,scan,keymap,motion}.css`；正式 `ui/{guide,scan,keymap,theme}` 相关代码。 | 核双侧手机重播、跳过可信动作与 `motion-evidence.json` 的帧时间、视口、遮罩亮度和稳定后无引导，区分重播导航时延与渐变本身。实看选中／删除键位，留用其他键。复验两端完整引导、组合键、扫码预览；无连续证据或仅模拟的分开列。 |

只负责所列分区：先读渲染 JS/CSS 和规则，再读对应固定 Kotlin，逐项看同版图及证据。可以用临时静态脚本复核图包的哈希、像素、ARIA、可信指针与 DTO；本机不编译、不运行应用、测试或媒体，不改代码、原型、其他工作区、已有报告，不再派代理，不发中途消息。务实，只报用户看得见、用得到的差异。原稿只写图包根 `audit-<编号>.md`，每处列双侧文件和行号、证据、类型、显著度、UI 可单改或需协同，另列缺证；末行单独为 `PASS` 或 `FAIL`。任何未解决实差或关键缺证不能 `PASS`。最终答复只附结论和原稿绝对路径。
