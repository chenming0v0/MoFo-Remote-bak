# 466 · 辰夕易达 UI 云端复验记录

**验收状态：未通过。** 仅 `codex/ui-parity-fix` 推送到 `chenming0v0/Chenova-Oreach`。不合并，由辰林决定合并时机。

## 基准和证据规则

- 界面以 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 的原型和 `注意事项.md` 为准。预览参考固定于 `chenming0v0/MoFo-Remote@4e97b20dea7edca5799431a733cb6201f9bbd423`；逐字节核验原型全部 36 个引用文件。`注意事项.md` SHA-256：`55a7ddd471cc7cda83db38b35511b218e39660c01de95775f93e8e97f04f35c2`。
- 旧审计总表 `460-ui-parity-full-diff.md:3` 在旧基线发现 248 处实差，其中 164 处可由界面修复、84 处需后端、引擎或平台；这不是当前提交未修项目计数。
- 三联图片来自云端同一正式提交：原型参考、正式共享 Compose、差异。截图案例如运行断言成功只表示证据可查。静帧、相机 DTO、远控组件及无媒体背景不能代替动效、原生摄像头、系统窗口、真实会话验证。

## 云端运行

| 提交 | Actions | 共享构建 | 浏览器用例 | 主矩阵 | 补拍三联 | 共享测试 |
| --- | --- | --- | --- | ---: | ---: | ---: |
| `da207bc0d6c1eac137ddec5e5ea09d328542063e` | [46803397211](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46803397211) | 两处 Kotlin 编译错误 | 未运行 | 0/64 | 0 | 未运行 |
| `b7b11f69f46bcaa043b2ea903cb6f57c830bbeab` | [46804101075](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46804101075) | 成功 | 61/85 | 51/64 | 28 | 391/394 |
| `a635408006009fca40d4c02da9310c95b89c453c` | [46807993859](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46807993859) | `RemoteSource` 枚举分支编译失败 | 未运行 | 0/64 | 0 | 未运行 |
| `132dfc5aa161fa2764e094a31789b0c9c71f9516` | [46808272551](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808272551) | 成功 | 85/86 | 64/64 | 47 | 394/394 |
| `61ff307fc34d1492623aed70dd3c701abf0ca637` | [46808834896](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808834896) | 远控操作控件缺导入 | 未运行 | 0/64 | 0 | 未运行 |
| `9738fa67ffeea5b4e56532952b3db3a8fc78ecc0` | [46809684089](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46809684089) | 成功 | 97/101 | 64/64 | 71 | 394/394 |
| `fe3dc896d866cdfae92e14efce1d28958d0a492e` | [46814309988](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46814309988) | 成功 | 101/101 | 64/64 | 80 | 394/394 |
| `67cfeefdb2a7b99b14cecf344bb3db4cdc0f2564` | [46818401939](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46818401939) | 更多工具弹窗缺 `ColumnScope` | 未运行 | 0/64 | 0 | 未运行 |
| `b9bc5a80045848d0aa89fffc05d9034f24b511e8` | [46818738837](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46818738837) | 成功 | 106/109 | 64/64 | 92 | 393/394 |
| `0dd46d98de7f4d3bf05fc26deea8a1810b1ed028` | [46824411351](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46824411351) | 成功 | 109/109 | 64/64 | 95 | 395/395 |
| `b35007d3aee358b7a8af582d53a227b8d5545116` | [46828699751](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46828699751) | 弹窗与键位导入失败 | 未运行 | 0/64 | 0 | 未运行 |
| `8c5bfd2016cb7e2e577b431453ef59eb27e9542b` | [46829256418](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46829256418) | 成功 | 110/111 | 64/64 | 91 | 395/395 |
| `f4a41157609744bd9c9de9cb4de98be5c5d5952e` | [46833565694](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46833565694) | 成功 | 115/115 | 64/64 | 95 | 400/400 |
| `6c9912820133ed1845367f5b26d6410deb61df15` | [46845111085](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46845111085) | 成功 | 122/123 | 64/64 | 97 | 400/400 |
| `41ab0a76f890284e7281dba07aa6411c3575a1cb` | [46866745493](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866745493) | 成功 | 125/125 | 64/64 | 99 | 401/401 |
| `9f130acf2d38a0c01cfd9a8fd941278897150fc5` | [46869043306](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46869043306) | 成功 | 124/127 | 64/64 | 99 | 401/401 |
| `e5f490122b56011a79d12943fbe6a6659926ddca` | [46874934212](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46874934212) | 成功 | 120/127 | 64/64 | 100 | 401/401 |
| `daa4971fc3a1ee72a09606286aa45a89dbe6a6d6` | [46878562186](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46878562186) | 成功 | 130/130 | 64/64 | 111 | 402/402 |
| `9ae649aa8e4090795b1295823627497d3a950c5e` | [46882461572](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46882461572) | 成功 | 127/130 | 64/64 | 106 | 402/402 |
| `0e2f706853f22b1e809f1da3d169d1579d666e06` | [46887754250](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46887754250) | 排队 | 待核 | 待核 | 待核 | 待核 |

### 46804101075

- 已下载并核验 79 组三联图。校验项：正式提交、run ID、共享源码 SHA-256 `f82662d1685afcacf75fdd7b61e19f82248f4c254e495136add9a0b22afaa8cf`、PNG 尺寸、原型清单。解包位置：`C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46804101075`。
- 主矩阵缺手机竖屏 7 组、桌面宽屏 6 组，均为登录后用例；手机横屏和桌面紧凑矩阵各 16 组齐。自动续页在视口能容纳首批数据时取回第 5 台演示设备，与固定 4 台的旧断言冲突；不能用不同设备清单判断视觉等价。
- 同一分页状态冲突还影响账号、设备详情、桌面菜单场景及两条共享根异步回归。剩余失败集中在测试读取 Compose 的可编辑 `div`、扫码指纹和远控控制中心的合并可访问名称，以及桌面取消选线的 `Stop` 行为回归。扫码指纹、控制中心两处错误快照有目标按钮，缺的是配对截图。
- 已完结四区的原始报告：手机主页 [467](467-ui-parity-cloud-phone-home-agent.md)、设备与连接 [468](468-ui-parity-cloud-device-connect-agent.md)、桌面 [475](475-ui-parity-cloud-desktop-agent.md)、远控 [476](476-ui-parity-cloud-session-agent.md)，均判 `FAIL`。登录／账号与引导／扫码／键位两区达到图片输入上限，未收到最终判断。均不混用历史 run 或仅源码证据来补缺图。

### 46808272551

- 已下载 111 组三联、逐组核对来源和尺寸；主矩阵完整，394 项共享测试全过。目录：`C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46808272551`。
- 浏览器唯一失败场景为 `desktop notices and menu`：通知已拍，原型通知遮罩截获菜单点击，菜单及副屏未拍。下一版采图脚本以真实鼠标点击在双侧收起弹层，并在拍摄前核对打开的菜单。
- 该图包早于 `61ff307`、`9738fa6`，只用于定位和对照历史差异，不作为这两个提交的验收证据。
- 登录／账号与引导／扫码／键位两区完成独立补审，均判 `FAIL`。原稿：[469](469-ui-parity-cloud-auth-agent-46808272551.md)、[477](477-ui-parity-cloud-guide-scan-keymap-agent-46808272551.md)。

### 46809684089

- 已下载并核验 135 组三联、36 份原型文件哈希、固定 SHA、run 和 PNG 尺寸；目录：`C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46809684089`。主矩阵完整，新增双端选线／等待／失败／重选、授权等待、服务器详情和远控子页。
- 4 条浏览器失败：手机横屏滚轮未取回第二页；桌面菜单点击被原型通知遮罩拦截；手机键盘第 2 页的 4 px 指示条不满足采图器通用阈值；手机操作面板「外设」在视口外，采图器未识别到滚动的父容器。394 项共享测试通过。
- 同一 SHA 的六份独立终稿已收齐，**0/6 通过**。原稿：[手机主页](467-ui-parity-cloud-phone-home-agent-46809684089.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46809684089.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46809684089.md)、[桌面](475-ui-parity-cloud-desktop-agent-46809684089.md)、[远控会话](476-ui-parity-cloud-session-agent-46809684089.md)、[引导扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46809684089.md)。两组桌面设备图场景误配，左侧为信息弹窗，不能计为同态视觉证据。
- 已证实手机横屏外壳、两端不显示既存密码、桌面通知红点、窄窗协助表单和换线后的手动确认；主要残差包括线路玻璃卡、换证重核入口、指纹块、手机查询取消和操作面板、引导聚光、扫码预览、键位编辑。真实短号／验证码、电脑扫码授权、无缝换线和原生媒体／窗口另列协同。

### 46814309988

- 已下载并核验 **144 组三联**、36 个原型文件哈希、正式提交、run／attempt、原型规则文件哈希和全部图片尺寸。截图目录：`C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46814309988`。
- 主矩阵 64/64；浏览器 101/101，零失败、跳过和不稳定项；共享测试 394/394。补齐桌面菜单与副屏、手机外设和键盘三个状态、两端引导完成及组合键空槽取证。分页真实输入与游标用例也通过。
- 六份终稿均已核读、原样归档，独立复验 **0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46814309988.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46814309988.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46814309988.md)、[桌面](475-ui-parity-cloud-desktop-agent-46814309988.md)、[远控会话](476-ui-parity-cloud-session-agent-46814309988.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46814309988.md)。
- 主要可改残差：双端空卡灰带和错误重测速对象、候选有效期截断、登录弹层高度、桌面晚到设备自动落页和菜单无名按钮、手机全屏被隐藏侧板挡住输入、键盘能力提示、引导聚光贴边、轮盘和组合键禁用样式。新版按 [482](../tasks/482-ui-parity-six-area-fix-plan.md) 修订及补拍。

### 46818738837

- 已下载并核验 **156 组三联**，主矩阵 64/64，36 个原型文件、规则文件、同一正式提交和图片尺寸均核对。目录：`C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46818738837`。
- 浏览器 3 条未过：两端自建详情的地址断言、手机设备详情到服务器页的导航；桌面共享根的延迟状态回归仍有 1 条失败。已得到桌面 HTTPS 重测速、双端设备信息与身份选择、更多工具、设置页签、手机设置和许可图。设备换线后的第二次明确确认已加入真实点击和 DTO 检查。
- 六份终稿已收齐并逐字节归档，独立复验 **0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46818738837.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46818738837.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46818738837.md)、[桌面](475-ui-parity-cloud-desktop-agent-46818738837.md)、[远控会话](476-ui-parity-cloud-session-agent-46818738837.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46818738837.md)。
- 双端服务器玻璃仍有矩形暗边；默认线路仍混入上台设备的候选状态，且手机 HTTPS 探测尚未取证。其他可见残差包括设置三行层级、授权等待卡、引导断句、控件语义和远控子页间距。修订与复拍按 [484](../tasks/484-ui-parity-cloud-regression-plan.md) 执行。

### 46824411351

- 已核验同一 SHA／run／attempt 的 **159 组三联**，全部图片尺寸、36 份原型文件及规则文件 SHA-256 一致。目录：`C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46824411351`。
- 浏览器 109/109，共享 395/395，无失败、跳过或不稳定项。两端自建详情和手机从设备详情返回后重测速均补拍；桌面双批异步传播与早期主动导航分别有共享测试。六区按 [485](../tasks/485-ui-parity-cloud-review-46824411351.md) 只用同一图包复验。
- 六份终稿已核读并原样存档，独立复验 **0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46824411351.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46824411351.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46824411351.md)、[桌面](475-ui-parity-cloud-desktop-agent-46824411351.md)、[远控会话](476-ui-parity-cloud-session-agent-46824411351.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46824411351.md)。已确认设置三行、桌面默认落页、双端 HTTPS 动作与读数、认证等待卡、四个远控子页间距、桌面引导聚光下沿等改动。玻璃矩形边仍在，不能把两次绘制改动判作修好；弹窗读屏及原生、连续动效证据仍不足。

### 46828699751

- `b35007d3aee358b7a8af582d53a227b8d5545116` [云端 46828699751](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46828699751) 构建失败：三处弹窗错误引用 `isDialog`，键位删除按钮缺 `clickable` 导入。未生成同版截图，未启动六区复验。

### 46829256418

- 已下载并逐组校验同一 SHA、run、attempt 1 的 **155 组三联**、全部尺寸、36 份原型文件和规则文件 SHA-256。目录：`C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46829256418`。六区已按 [490](../tasks/490-ui-parity-cloud-review-46829256418.md) 开始独立复验，不纳入工作树的未提交远控草稿。
- 主矩阵 64/64，共享 395/395。浏览器 110/111，唯一失败的手机 Tailnet 流程全页定位「连接」时同时匹配设备页入口和选线弹窗提交，手机选线、等待、过期和重选四组缺图；桌面四组在包内。[492](../tasks/492-ui-parity-tailnet-dialog-regression.md) 记录重跑方案。
- 横屏和紧凑桌面服务器卡在深浅、登录前后八组旧断层位置的横条亮度差中位数均由 −11／−12 降到 0；同区域内原型与实现最大差值不超过 1。这个数只证明采样区域的旧灰带消失，仍需六区视觉结论。
- 六份终稿均已核读、逐字节验证并归档，独立复验 **0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46829256418.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46829256418.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46829256418.md)、[桌面](475-ui-parity-cloud-desktop-agent-46829256418.md)、[远控会话](476-ui-parity-cloud-session-agent-46829256418.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46829256418.md)。
- 独立复验确认两端空卡旧灰带消失、共享弹窗内外点按、两端隐藏已存密码、手机登录／账号窗高度差约 2 px、引导长句和 4／8 步、扫码预览进指纹、键位画布去匿名层、桌面红点和默认导航。仍有已证实的 UI 差异与关键动作缺证；来源短号、会中换线和原生媒体等不同能力单列。下一轮按 [493](../tasks/493-ui-parity-confirmed-residuals-plan.md) 修订。

### 46833565694

- `f4a41157609744bd9c9de9cb4de98be5c5d5952e` 已推独立分支，[Actions 46833565694](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46833565694) attempt 1 全绿。下载并核验 **159 组三联**、64/64 四页矩阵、同版 SHA／run／attempt、36 个原型文件和规则文件、全部图尺寸。图包为 `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46833565694`。
- 浏览器 115/115、共享 400/400，无失败、跳过或不稳定；按 [492](../tasks/492-ui-parity-tailnet-dialog-regression.md) 补齐手机选线、等待、授权过期及重选四组；新回执及鼠标能力四张单侧组件图不计入三联。已按 [494](../tasks/494-ui-parity-cloud-review-46833565694.md) 派六区复验；自动全绿不作视觉或设备级最终结论。
- 六份终稿已核读、逐字节比对并归档，独立复验 **0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46833565694.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46833565694.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46833565694.md)、[桌面](475-ui-parity-cloud-desktop-agent-46833565694.md)、[远控会话](476-ui-parity-cloud-session-agent-46833565694.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46833565694.md)。
- 已复验：空卡旧断层无回归，两端密码未露，手机设置与许可可分别真点关闭，手机设备和协助标题可读，桌面铃铛红点及工作站默认落页正常，两端明确选线两次确认、候选不自动拨号，手机组合键标签区对齐。残差与缺证按 [496](../tasks/496-ui-parity-visible-residuals-plan.md) 和 [495](../tasks/495-ui-parity-motion-evidence-plan.md) 处理；短号与验证码、独立全局线路、不中断换线、扫码授权和真实媒体等仍需协同。

### 46839303764

- 已将 `521bd46cd1d60835a7f1d16805cd8c558e6ae8b8` 推至 `codex/ui-parity-fix`，不合并；[Actions 46839303764](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46839303764) 构建并取证。修订包括玻璃镜像模糊、名单行高、测速名称宽度、认证局部、远控字幕与发送状态、桌面具名动作、手机重播回主页与引导渐入渐出。
- 已通过文本 UTF-8/LF、补丁空白、浏览器脚本语法和固定版夹具替换锚点检查。实际删键、选线期限与取消、引导时间帧等待云端证据；下载并核对同版后按 [497](../tasks/497-ui-parity-cloud-review-46839303764.md) 派六区。
- 编译失败，未出图，未发起六区复验。`GuideOverlay.kt:320` 把原本可以省略的气泡方向 `GuideSide?` 写入必填字段；保留可空方向，以沿用原有自动选边逻辑后重跑。

### 46839716542

- `fbe52f2abd6ea9cf8b6799582d446ed3797e4760` 已推至同一独立分支，修复引导气泡可选方向类型。[Actions 46839716542](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46839716542) 重跑，复验任务见 [498](../tasks/498-ui-parity-cloud-review-46839716542.md)。
- 同版 159 组三联、64/64 主页矩阵、共享 400/400，浏览器 118/121。双端候选期限、重查、等待授权中取消、慢查询取消均通过合成轨迹；新增引导动效、横屏操作「显示」、真点删键三个用例缺完整证据。四视口空卡与同版参考取样平均差 8.2–9.8 灰阶，镜像采样未实质解决偏暗。

### 46840470007

- `3ec11ab5f4b1baa1cf15e7665ca8da2adfff1188` 已推同一独立分支。按 [499](../tasks/499-ui-parity-scan-keymap-motion-plan.md) 对齐扫描线、绿勾、结果底板、键位错峰、删除钮、工具条和组合键动画。云端 [46840470007](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46840470007) 需另证真点扫码／重扫和工具条收放的连续帧；下代复验为 [500](../tasks/500-ui-parity-cloud-review-46840470007.md)。
- 云端失败日志确认浏览器 118/123。原型评审页依赖首个设备，使两项未登录动效初始化失败；另有工具条小按钮被当成滚动目标、横屏显示入口滚动方向不对、原型 `Esc` 删除钮被工具条覆盖。按 [501](../tasks/501-ui-parity-evidence-failures-plan.md) 修正实际动作取证和空卡明度，不改变原型。
- 同版图包已下载并校 SHA／run／attempt、36 份原型及规则，159 组三联和 64/64 主矩阵完整，共享 400/400。引导与扫码活帧未采，工具条仅有两段原型侧帧。双端线路期限、待批与慢查询取消用例通过。
- 六份原稿已核读并逐字节归档，独立复验 **0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46840470007.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46840470007.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46840470007.md)、[桌面](475-ui-parity-cloud-desktop-agent-46840470007.md)、[远控会话](476-ui-parity-cloud-session-agent-46840470007.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46840470007.md)。主要未过项：默认线路磨砂偏暗、候选过期文案冲突、桌面账号说明拆词、输入法键排内缩及交互缺证。原生端到端缺证按各区单列。

### 46845111085

- `6c9912820133ed1845367f5b26d6410deb61df15` 已推独立分支。[Actions 46845111085](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46845111085) attempt 1 已下载并核验版本、36 份原型与规则；**161 组三联、64/64 主页、400/400 共享测试、122/123 浏览器用例**。引导和扫码有双侧活帧；横屏「显示」和真点删除 `Ctrl` 的取证用例通过。
- 唯一浏览器失败是手机横屏键位工具条：正式真点收起后报预览加载错误，`app-expand-before/after.png` 工具条区域无变化；原型收展有可信点击与前后态，未发生持续过渡。玻璃中央差已明显收窄，左侧仍缺静态亮带。根因和复验步骤见 [504](../tasks/504-ui-parity-fold-and-glass-plan.md)；过期文案、账号断行和输入法键排见 [503](../tasks/503-ui-parity-state-copy-and-spacing-plan.md)。六区按 [502](../tasks/502-ui-parity-cloud-review-46845111085.md) 复验此版。
- 已读并逐字节归档六份独立终稿，**0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46845111085.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46845111085.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46845111085.md)、[桌面](475-ui-parity-cloud-desktop-agent-46845111085.md)、[远控会话](476-ui-parity-cloud-session-agent-46845111085.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46845111085.md)。三组首次遇额度限制，按 [505](../tasks/505-ui-parity-retry-46845111085.md) 补派后均已交终稿。另确认长域名可使添加服务器失败、收藏页删除图标无读屏名、重看引导首圈缺放大收束、浏览器语义无底部导航地标。非空收藏／最近连接和原生会话等缺证详见各区。

### 46866745493

- `41ab0a76f890284e7281dba07aa6411c3575a1cb` 已推 `codex/ui-parity-fix`。此批修改键位工具条收展、静态玻璃亮带、过期候选副标题、长地址默认备注、桌面账号说明和收藏操作名称、输入法键排及引导聚光。已通过 16 个文件 UTF-8/LF、补丁空白与 3 个云端用例文件的静态语法检查。
- [Actions 46866745493](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866745493) attempt 1 同版图包已下载核验。浏览器 **125/125**、共享 **401/401**、主页 **64/64**、总计 **163 组三联**。已按 [507](../tasks/507-ui-parity-cloud-review-46866745493.md) 派六组独立复验。
- 从同版 PNG 复算，四视口玻璃左下部带的灰阶差从 −22.19 至 −23.85 收窄到 +0.67 至 +1.09。桌面和紧凑中央样本仍有约 2–3 个灰阶差。横屏输入法第二排键底左右边界原型和正式同为 `x=69…774`，上一版正式为 `x=54…789`。工具条四个收展阶段均有可信动作和目标区域变化，正式展开后已真点组合键并出现两个空槽。双端长地址、候选期限用例均通过，具体呈现由同版原稿复核。
- 六份原稿已全文核读、逐字节归档，**0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46866745493.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46866745493.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46866745493.md)、[桌面](475-ui-parity-cloud-desktop-agent-46866745493.md)、[远控会话](476-ui-parity-cloud-session-agent-46866745493.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46866745493.md)。主要可修项为过期线读屏残留、转交指引误导、输入法末排权重、操作摘要高度和引导首圈短暂错位；本轮浏览器已证键位展开与组合键入口、长域名和静态玻璃亮带。导航地标、非空状态及真实平台场景仍有缺证或跨层差异，详见各原稿。
- 非空最近和收藏的补证代码已备齐并完成静态检查，送云端后验证实际回填、取消收藏与清除记录。该补证使用预览内存样本和正式 UI，方案见 [508](../tasks/508-ui-parity-library-evidence-plan.md)。

### 46869043306

- `9f130acf2d38a0c01cfd9a8fd941278897150fc5` 已推 `codex/ui-parity-fix`。三个修改文件均属云端取证，正式界面源码沿用 `41ab0a7`。已核固定预览基座的替换点和初始化顺序。两轮独立运行，[Actions 46869043306](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46869043306) 的产物按 [509](../tasks/509-ui-parity-cloud-review-46869043306.md) 复验。
- 浏览器 **124/127**，手机非空记录用例通过。紧凑窗最近条目的真实点击框高度 16 像素，定位器的 24 像素阈值挡住了取证；键位真点回到组合键后，录屏流漏采展开末帧；另一次手机 Tailnet 登录未收 `login_auth_key` 请求。按 [510](../tasks/510-ui-parity-stabilize-library-motion-capture-plan.md) 复核失败状态和动作。

### 46874934212

- `e5f490122b56011a79d12943fbe6a6659926ddca` 已推独立分支。[510](../tasks/510-ui-parity-stabilize-library-motion-capture-plan.md) 修三项取证问题，[511](../tasks/511-ui-parity-settings-and-identity-plan.md) 修转交提示并补身份切换，[512](../tasks/512-ui-parity-expiry-accessibility-plan.md) 修过期读屏及禁用色，[513](../tasks/513-ui-parity-session-and-guide-layout-plan.md) 对齐末排键宽、操作摘要与重看首圈锚点。已静态检查九个文件 UTF-8/LF、补丁空白及四个 JS 用例文件。
- [Actions 46874934212](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46874934212) 同版图包已下载核验。共有 164 组三联，主页 64/64，共享 401/401。浏览器 120/127，其中六个连接用例被 Auth Key 输入辅助函数的 DOM 类型错误中止，紧凑收藏的取消收藏控件宽度为 0。键位重开后的组合键、双端身份切换、手机收藏移除、桌面历史清空已有同版图。六区按 [514](../tasks/514-ui-parity-cloud-review-46874934212.md) 独立复验，按 [518](../tasks/518-ui-parity-auth-input-and-compact-favorite-plan.md) 修两个失败根因。
- 六份原稿已全文核读、逐字节归档，**0/6 通过**：[手机主页](467-ui-parity-cloud-phone-home-agent-46874934212.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46874934212.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46874934212.md)、[桌面](475-ui-parity-cloud-desktop-agent-46874934212.md)、[远控会话](476-ui-parity-cloud-session-agent-46874934212.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46874934212.md)。五组原稿和补派的桌面原稿均已归档。实拍已确认身份切换、引导首圈跟住按钮、末排输入法宽度、「显示」露出和桌面近期回填／删除／清空。剩余具体实差及证据列在原稿。

### 46878562186

- `daa4971fc3a1ee72a09606286aa45a89dbe6a6d6` 已推独立分支。[515](../tasks/515-ui-parity-phone-device-vanishes-plan.md) 修手机设备被移除后的空白详情，[516](../tasks/516-ui-parity-window-restore-label-plan.md) 接入桌面远控标题栏最大化／还原状态，[517](../tasks/517-ui-parity-nonempty-line-card-plan.md) 补双端非空线路主卡，[518](../tasks/518-ui-parity-auth-input-and-compact-favorite-plan.md) 修 Auth Key 验证和窄窗收藏按钮。十个文件的 UTF-8/LF、JS 语法、补丁空白已核。
- [Actions 46878562186](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46878562186) attempt 1 已下载并核验同版。浏览器 **130/130**、共享 **402/402**、主页 **64/64**、总计 **175 组三联**。已按 [519](../tasks/519-ui-parity-cloud-review-46878562186.md) 派六区独立复验。Windows 原生流程的分支检查只允许 `dev`／`main`，本支使用浏览器验证共享窗体控件。
- 双端保存候选有效、到期、重查后的 PNG 与 ARIA。旧有效文案在到期后消失，新候选产生后过期文案消失。两种服务器主卡已采到实际候选的非空态，双槽各有 1 条有效候选。桌面紧凑收藏已取得取消后的空态对图，桌面远控已保存组件最大化与还原两份语义及操作。设备详情移除回退在共享状态用例中通过。
- 五份终稿已全文核读并逐字节归档：[手机主页](467-ui-parity-cloud-phone-home-agent-46878562186.md)、[设备与连接](468-ui-parity-cloud-device-connect-agent-46878562186.md)、[认证与账号](469-ui-parity-cloud-auth-agent-46878562186.md)、[远控会话](476-ui-parity-cloud-session-agent-46878562186.md)、[引导、扫码与键位](477-ui-parity-cloud-guide-scan-keymap-agent-46878562186.md)。五组为 `FAIL`，桌面组输出连接超时、未交终稿。桌面组继续在 46882461572 及最新版本复验。连接区另核出根界面重复关闭设备详情、主卡误判中转和桌面侧栏空延迟，已纳入 [551](../tasks/551-ui-parity-semantic-wait-and-device-state-plan.md)。

### 46882461572

- `9ae649aa8e4090795b1295823627497d3a950c5e` 已推独立分支。[520](../tasks/520-ui-parity-keymap-slots-and-halo-plan.md) 修合键槽间距及外晕，[521](../tasks/521-ui-parity-phone-history-readable-source-plan.md) 修近期来源及空态，[522](../tasks/522-ui-parity-desktop-favorite-add-pill-plan.md) 修收藏添加按钮底色。五个文件的 UTF-8/LF 与补丁校验已过。
- [Actions 46882461572](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46882461572) 同版图包已下载核验，共 170 组三联，主页 64/64，共享 402/402，浏览器 127/130。三条桌面连接用例都停在整棵无障碍 DOM 连续一致的等待上，其中两条已经收到 Auth Key 登录成功回执。其余用例（含本轮样式相关）通过。六区复验任务为 [523](../tasks/523-ui-parity-cloud-review-46882461572.md)，等待改法见 [551](../tasks/551-ui-parity-semantic-wait-and-device-state-plan.md)。
- 已按 523 交 467、475、477 独立复验这次有源码变化的区域。完整六区验收跟随最新次运行。

### 46887754250

- `0e2f706853f22b1e809f1da3d169d1579d666e06` 已推独立分支。按 [550](../tasks/550-ui-parity-default-route-server-list-plan.md) 显示已知自建来源的只读不可用行，按 [551](../tasks/551-ui-parity-semantic-wait-and-device-state-plan.md) 修手机根目录刷新、真实中转摘要和桌面待测速，并让云端稳定性采样聚焦可操作控件。已核静态 LF、脚本、补丁与固定预览源码的替换点。
- [Actions 46887754250](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46887754250) 已通过构建，正在采集对照和真实操作。复验按 [552](../tasks/552-ui-parity-cloud-review-46887754250.md)。

### 后续修订

- `a635408` 处理选线取消、换线超时、未登录入口与会话控件；编译时发现的枚举问题由 `132dfc5` 修正。`132dfc5` 同时放开手机横屏正文和全宽底栏、校正未登录卡片和读屏名称。
- `61ff307` 调整桌面窄窗协助首屏，保留逐账号监听和待批入口；修订默认线路玻璃卡、桌面设备标题和图标控件，补拍认证、默认线路及会话操作／键盘子页。
- `9738fa6` 修复 `61ff307` 的云端编译导入缺失；维护目录已加载分页及测速历史，明确失效候选状态。补采双端 Tailnet 选线、等待、过期和手动换线，演示服务不会产生真实媒体证据。
- `fe3dc89` 调整指纹和退出反馈、查询取消和失效提示、桌面导航、默认线路玻璃、欢迎聚光、扫码、键位及手机远控。保持显式信任、真实连接确认和能力门控。
- 六区复查将使用同一轮下载图包的并排图、单组元数据与固定源码；按任务文件 [479](../tasks/479-ui-parity-cloud-rereview.md) 执行。过往 `FAIL` 不清零，以新的可复验证据逐项更新。
