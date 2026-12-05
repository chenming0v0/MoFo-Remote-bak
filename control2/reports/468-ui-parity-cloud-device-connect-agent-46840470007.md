# 468 · 双端设备与连接 / 选线独立复验

**结论：不通过。** 双端在云端夹具中都能禁用过期候选、重查后再次确认、取消待批并丢弃迟到查询结果；但过期行同时显示「可连接 · 30 秒内有效」和「已过期」。真实 HTTPS、原生拨号和批准后首帧仍缺同版现场证据。

## 范围与证据版本

- 只核手机、桌面的设备详情、默认线路弹窗、设备选线及连接进度；不验桌面主页或认证。原型 `P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`，含 `注意事项.md`。正式 `K` = `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach`，只读固定 `git show 3ec11ab5f4b1baa1cf15e7665ca8da2adfff1188:<文件>`。`Q` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46840470007/qa/test-results`。下文 `P/`、`K/`、`Q/` 按这些根定位，时间均为 UTC。
- [Actions 46840470007 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46840470007/attempts/1) 的 `head_sha`、`BUILD-INFO.json` 的 `oreach_commit` / `oreach_gitlink`、Playwright `results.json` 和本区 52 份图元数据一致。制品 `15583959759` 的 ZIP 实算 SHA-256 为 `6af2a20789f931ef3a423c2454dba8d45bde75ae2b6d87d587955ba7227f4023`，与 Actions 一致；抽比 251 个已解包条目字节一致。双端测速正式 PNG 还与 `results.json` 内嵌图逐字节一致，点击记录与对应附件一致。
- `shared-source-before.json` 的 184 个文件摘要与 `BUILD-INFO.json` 一致；重算摘要表得 `232f8dc40f7810315a5d89d4321278010aa3dca3235eeae9f47315d4054fd097`，与图元数据一致；抽核 22 个相关 Kotlin Git blob 一致。22 组对图共用的 36 个原型依赖摘要与本地基准逐个一致；`注意事项.md` 另行对读。核 PNG 尺寸和左右顺序，实看 6 个原型左／正式右的对图及 2 张正式候选过期图，其他状态以同版 ARIA、动作及 DTO 交叉核对。
- 本区 `parity-connect.spec.mjs` 6 项、`parity-scenes.spec.mjs` 的默认选线、测速和设备详情 8 项均完成且通过云端断言。run 的整体失败来自本区以外的用例；本区判定以逐项证据为准。

## HTTPS 测速与设备详情

| 端 | 同版 `*-default-route-measured-pair.png`、正式 ARIA | 「重新测速」可信命中 | `demo-dto.json` |
| --- | --- | --- | --- |
| 手机 390×844，`Q/parity-scenes-phone-defaul-af43b-ers-after-browsing-a-device` | 演示家庭服务器 **352.8 ms**，官方服务器 **357.6 ms**；名字与数值各完整一行 | `interactions.jsonl:15`，`(112.5, 781)` | 第 56、57 项 |
| 桌面 1440×900，`Q/parity-scenes-desktop-defa-7bca7-ers-after-browsing-a-device` | 演示家庭服务器 **462.3 ms**，官方服务器 **546.7 ms**；名字与数值各完整一行 | `interactions.jsonl:12`，`(614, 660)` | 第 55、56 项 |

两端都在浏览工作站并已有无可拨候选的查询结果后打开「默认线路」。命中点落在按钮可见矩形，后继 `pointerdown` 为 `trusted=true`、命中同坐标的 Compose Canvas。每端各有两次目标不同的 `backend` `GET /v0/capabilities`，没有 `connect`，也没有把前一个设备的不可用提示带进测速结果。原型在 `P/js/modal-route.js:64`、`P/js/core.js:79`、`P/js/app.js:158` 以样例延迟表现测速；正式两弹窗用独立「服务器 HTTPS 测速」组和弹性名称列（`K/ui/phone/business/PhoneRouteModals.kt:57`、`K/ui/desktop/business/DesktopRouteDialogs.kt:85`）。`K/domain/AccountStore.kt:270` 对请求用单调时钟计时，`K/ui/integration/UiProjection.kt:93` 仅取服务器目标的样本。显示项通过：浏览器内确实计时，计时对象是 `.invalid` 夹具（固定提交 `.github/ui-parity/install-fixtures.py:37` 延迟 350 ms 后回 `{}`），不是设备 RTT 或现场 TLS 实测。

设备详情：`Q/parity-scenes-{phone,desktop}-device-official-{phone,workstation}` 中，两端 ARIA 均有「演示工作站」「演示手机」标题；实际看过两组手机目标图。桌面手机画面占整块横向 16:9，手机端保持竖卡、提示和「设备详情」入口。原型（`P/js/page-device.js:49`、`P/css/device.css:45`、`P/js/desktop-pages.js:24`、`P/css/desktop.css:306`、`P/注意事项.md:15`）对照正式（`K/ui/phone/PhoneDevicePage.kt:54`、`:134`、`K/ui/desktop/DesktopDevicePage.kt:54`、`:113`）。离线样例右侧显示「设备离线」，手机进一步写待上线后查看远程协助状态，符合 DTO 的离线状态；无需照搬原型的共享权限推断。工作站详情窗可见设备 ID、绑定账号与完成；无可用线路的工作站选线窗连接禁用、可重查。对应 `*-device-info-*.aria.yml` / `*-device-route-unavailable-*.aria.yml`、`P/js/page-device.js:100`、`:128`，以及 `K/ui/phone/business/PhoneRouteModals.kt:116`、`:146`、`K/ui/desktop/DesktopConnectModals.kt:99`、`K/ui/desktop/business/DesktopDeviceDialogs.kt:55`。

## 连接主线、候选与取消

**四阶段旧主线。** 手机 `Q/parity-connect-phone-Tailn-e90a4--failure-and-explicit-retry`、桌面 `Q/parity-connect-desktop-Tai-8d8fd--failure-and-explicit-retry` 的 `*-tailnet-awaiting-pair.png` 均保留标题、目标与线路、四行状态、完成勾／当前转圈／后续空圈和「取消」。原型的定时流程为 Tailnet 寻址 → WireGuard 隧道 → 握手与端到端加密 → 进入远控画面（`P/js/modal-misc.js:12`、`:29`、`:57`，`P/css/pages.css:571`），对图左侧由云端脚本直接置于第二阶段（固定提交 `.github/ui-parity/parity-connect.spec.mjs:60`）。正式右侧是查询真实线路 → 等待伙伴批准 → 媒体授权与画面准备 → 进入远控画面（`K/ui/phone/PhoneModel.kt:489`、`K/ui/desktop/DesktopModel.kt:585`）。图中第一阶段完成、第二阶段进行、后两阶段待办。正式阶段由 `K/ui/integration/UiModelProjection.kt:108` 的连接/媒体状态推进，末阶段须满足 `K/ui/integration/UiContract.kt:106` 的媒体首帧门槛。两端的两次确认及中间「切换线路」均有 `interactions.jsonl:25`、`:28`、`:31` 与紧邻的可信 `pointerdown`；选线或切换自身不提交 `connect`。

**30 秒候选过期与重查。** 证据为 `Q/parity-connect-phone-refus-64a20-nd-cancels-pending-approval` 和 `Q/parity-connect-desktop-ref-1642c-nd-cancels-pending-approval`。以下用 `route_id` 前八位，DTO 项从 1 开始。进入详情已有一次预查；比较的是打开选线窗所得候选和点击「重新查询」所得候选。

| 端 | 页内旧候选及有效期 | 过期点按 → 重查 → 再确认（可信坐标） | 重查与提交 |
| --- | --- | --- | --- |
| 手机 | DTO #32 `0085b51d`，`08:25:30.809` → `08:26:00.809`；到期后 154 ms 的首条已禁拨快照 | `(277.5,781)` → `(195.5,725)` → `(277.5,781)` | DTO #78 得 `61844fbf`，#82 才有唯一的 `connect` |
| 桌面 | DTO #36 `0884eb5f`，`08:26:36.153` → `08:27:06.153`；到期后 89 ms 的首条已禁拨快照 | `(826,578)` → `(558,513)` → `(826,551)` | DTO #82 得 `7f58daa4`，#86 才有唯一的 `connect` |

两端 `interactions.jsonl:24`、`:27`、`:30` 的按钮语义矩形和下一行可信点按相符；`*-candidate-expired.aria.yml` 标记「连接」禁用，`*-candidate-expired.metadata.json` 两槽可拨数均为 0。过期点击没有发 `connect`，按钮重查产生新的 `routes` 请求/回复和新的 ID（同目标 `demo-tailnet-peer`、同 `media_session` grant、各自再有效 30 秒），不是重用旧 ID 或只清选项；重查后连接恢复可用，只有下一次明确确认才提交，且请求携带新 ID 和 `user_confirmed=true`。原型只有 `l.ok` / 选择确认（`P/js/page-device.js:89`、`:118`、`:162`），没有候选 TTL。正式在 `K/domain/RouteDiscovery.kt:47` 校验候选期限，`K/ui/phone/business/PhoneRouteModals.kt:81` / `K/ui/desktop/DesktopConnectModals.kt:53` 控制重查与禁用，`K/ui/integration/UiActions.kt:120` 按提交时钟、目标、来源和授权再校验。

**待伙伴批准时主动取消。** 同一组候选用例继续验证。手机 DTO #82 → #83 → #88；桌面 #86 → #87 → #91：`connect` 回复 `media_pending/connecting` → `tailnet_media:get` 返回 `pending` → 对同一个 `session_id` 的 `tailnet_media:cancel` 返回 `media_terminated/cancelled`。手机 `(195,781)`、桌面 `(720,574)`，见两端 `interactions.jsonl:33` 及下一行可信命中，外层对话框明确是「正在连接」，不是失败窗。`*-cancelled-pending-approval.aria.yml` 无连接或选线弹窗；两槽连接不忙、可拨数均 0，已选目标可保留；没有第二个 `connect`。原型取消只是关闭并使旧定时器失效（`P/js/modal-misc.js:43`、`:61`），正式走 `K/ui/phone/PhoneModel.kt:385`、`K/ui/desktop/DesktopModel.kt:520` 的停止入口，`K/ui/integration/UiActions.kt:141`、`K/domain/ConnectionStore.kt:385` 对实际请求绑定执行取消。

**会话授权过期是另一条用例。** 上述 `Tailnet picker, waiting, failure and explicit retry` 的 `*-tailnet-expired-app.aria.yml` 显示「会话授权已过期，请刷新线路并重新申请」。手机 DTO #56、桌面 #60 是已经确认后，对该会话的 `get` 回复 `media_terminated/expired`，状态快照为 `authorization_expired`；失败帧分别在 `08:25:51.461`、`08:26:42.126`，早于原候选自身的 `08:26:01.448`、`08:26:52.084`。`*-tailnet-reselect-app.aria.yml` 回到选线；换线后再次确认才分别提交 `8317a0e3` → `e6778563`、`a48d935a` → `fe2c98ef` 中的后一个 ID（每端共两次确认请求）。原型失败窗固定显示官方线路不中转说明（`P/js/modal-misc.js:44`、`:130`）；正式准确报告 Tailnet 会话的失败（`K/domain/TailnetMediaSession.kt:97`、`K/domain/EngineJson.kt:63`、`K/ui/phone/business/PhoneRouteModals.kt:224`、`K/ui/desktop/DesktopConnectModals.kt:213`）。此处没有走到媒体授权；「关闭」出现，但本用例操作的是「切换线路」。

**慢查询取消后迟到不回填。** 手机 `Q/parity-connect-phone-ignor-48c46-after-cancelling-the-picker`、桌面 `Q/parity-connect-desktop-ign-5e262-after-cancelling-the-picker` 的 `*-slow-route-before-cancel.aria.yml` 显示「正在查询可用线路…」且连接禁用。`interactions.jsonl:25` 的「取消」及下一行可信指针分别落在手机 `(112.5,781)`（`08:25:35.436`）、桌面 `(614,525)`（`08:26:59.950`）。固定 `.github/ui-parity/parity-connect.spec.mjs:120` 在关闭后先断言没有回复，再等带可用候选的回复；夹具先生成回包再延迟 15 秒（`.github/ui-parity/install-fixtures.py:46`），因此 DTO 的 `generated_at` 不是到达时间。最终确见手机 DTO #45 `2afd30fd`、桌面 #48 `c59c88bf` 均带可用候选。`*-slow-route-late-result` 快照在 `08:25:44.114` / `08:27:06.617`，两槽从取消后的首个空快照至此保持 `routes_busy=false`、`route_target=null`、可拨数为 0，选线窗不重开，`connect=0`。原型仅有关闭弹窗（`P/js/page-device.js:121`、`P/js/modal-route.js:133`），没有异步查线路；正式 `K/ui/integration/UiActions.kt:62` 按目标取消，`K/domain/ConnectionStore.kt:143` 增查询代次，成功、失败和结束清理均只接受当前代次。

**无实际拨号与媒体。** 两端六条 Tailnet 用例的 433 条 DTO 全标为 `prototype_demo` / `real_media_evidence=false`。6 条 `connect` 全是明确点击后的合成待批请求；过期禁拨及等迟到的窗口内无 `connect`。日志没有 `tailscale:dial`、`transport_socket` 握手许可、`media.*` 操作、`media_authorized` 或 `media_ready=true`；`tailnet_media` 只有会话列表、轮询和取消。`K/domain/ConnectionStore.kt:377` / `K/domain/TailnetMediaSession.kt:38` 仅在有效媒体授权后开启下一阶段。这批证据证明夹具里的未拨号/未开媒体行为；原生环境没有对应的拨号、媒体链路和首帧记录。

## 明确实差、协同项与缺证

- **UI 可单改 · 中 · 两端过期候选文案冲突。** 实看上述两张 `*-candidate-expired.png`，实际同一行副标题还写「可连接 · 30 秒内有效」，右侧写「已过期」，下方又要求重查；手机 ARIA 第 14 行、桌面第 32 行也读到两种状态。原型 `P/js/page-device.js:89`、`P/css/route.css:365` 的禁用行不保留可达承诺。正式 `K/domain/RouteDiscovery.kt:63` 把可连接写入初始原因，`K/ui/integration/UiProjection.kt:33` 已投影过期，`K/ui/integration/UiModelProjection.kt:34` 却仍无条件拼旧原因，由 `K/ui/phone/business/PhoneModalParts.kt:165`、`K/ui/desktop/DesktopConnectModals.kt:164` 渲染。按当前投影状态替换或隐藏旧原因即可；已证的禁拨和授权门不需改。
- **能力需协同 · 中 · 设备工具不等于已接入。** `P/js/page-device.js:59`、`:156` 及 `P/js/desktop-pages.js:34`、`:271` 允许文件传输和终端经过原型选线；`P/注意事项.md:74` 要求从设备工具栏直接进入。正式 `K/ui/phone/PhoneDevicePage.kt:87`、`K/ui/desktop/DesktopDevicePage.kt:87` 对这两项接 `Unsupported`，桌面快速启动应用列表也明确未接入（`K/ui/desktop/business/DesktopDeviceDialogs.kt:144`）。这是能力边界，设备图仅能证明入口造型，不能拿占位当可用动作；端口映射和重启在原型中也只是提示。
- **关键缺证 · 现场测速与连接后半程。** HTTPS DTO 只有两个夹具请求/响应，没有独立开始、结束或采样耗时字段，不能用 DTO 逐值重算图上的四个时间，更没有真实 HTTPS 服务测量。缺原生官方/自建/Tailnet 路径、对端批准至媒体授权及首帧的同版对应记录；四阶段形状和状态门已核，成功后半程仍不能验收。
- **补充缺证 · 覆盖边界。** 当前真实命中的是单个可用夹具候选与两次重查，没有同目标多有效候选的手动切换、跨账号组及其可比延迟证据；默认线路不能用旧图或原型模拟数值补齐。专用失败窗「关闭」、在线但不接收远程协助也未单独取得同版可信动作；慢查询只有取消前后的采样与通过的先后断言，没有逐请求网络到达时间。

FAIL
