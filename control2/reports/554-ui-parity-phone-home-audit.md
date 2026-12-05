**554 · 手机四主页及近期收藏独立只读审查**

结论：固定版本有 **1 项 UI 优先修复问题（P2）**：收藏弹层始终展开多账号来源选项，并在可新增时另占一行展示完整长 ID，明显挤高弹层。四主页本轮选定场景未发现其他值得优先修复的可见问题。近期来源、空态居中和主卡摘要已有源码修复，分开记录；本报告不作整区 FAIL 判定。

**基准与证据**

- 原型唯一基准：[MoFo-Remote(3)](C:/Users/HEI/Desktop/MoFo-Remote(3))。先读实际 JS 渲染、相关 CSS、《注意事项》及已有原型对图，再审对应 Kotlin。
- 实现：[oreach-ui-parity-fix](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix)，固定 SHA `0e2f706853f22b1e809f1da3d169d1579d666e06`；已核 `9ae649a`、`0e2f706` 两次相关提交 diff。15 个相关工作区文件逐字节等于固定 Git blob，均为 LF；相关 diff 的 `--check` 通过。
- 固定树没有 `PhoneLibraryModals.kt`；近期与收藏实际实现在 [PhoneAssistModals.kt](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/business/PhoneAssistModals.kt:47)。
- 已有图包：[46882461572 / qa/test-results](C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46882461572/qa/test-results)，SHA `9ae649aa8e4090795b1295823627497d3a950c5e`、attempt 1。12 组双侧画面实看并核对元数据、PNG 尺寸、左右顺序；6 个本区原型 JS/CSS 哈希与图包一致，15 个相关旧 Git blob 与构建清单一致。旧图用于定位；`0e2f706` 对应取消的运行没有产物，同版视觉验收仍需云端截图。

| 已实看对图文件前缀 | 数量 | 观察 |
| --- | ---: | --- |
| `phone-Dark-success-{devices,assist,servers,mine}` | 4 | 四主页构成、入口、底栏与主要布局一致；协助页按实际长 ID、本机批准呈现。 |
| `phone-Light-signed-out-{devices,assist}` | 2 | 空设备卡、登录入口和未登录协助卡无新增优先问题。 |
| `landscape-Dark-success-servers`、`landscape-Light-signed-out-mine` | 2 | 横屏内容宽度、底栏及可滚动结构一致。 |
| `phone-library-{recent,favorites,favorites-empty}` | 3 | 近期来源可见、空态居中；收藏来源块与完整目标 ID 仍挤高弹层。 |
| `phone-default-route-nonempty` | 1 | Tailnet 待测速卡可见；原型 `null ms` 和示例折线不作为正式端需要模仿的状态。 |

**现存优先项：P2 · 收拢收藏弹层的新增区域**

触发：官方及自建账号同时登录，从最近连接回填一个已收藏的 64 位伙伴 ID，再打开收藏。`candidate == null`、底部只有“关闭”，仍展开两条来源选项。删除最后一项后，来源列表继续展开，并新增“待收藏的设备 ID”与多行长 ID，空列表弹层反而更高。

- 原型依据：[assist.js:168](C:/Users/HEI/Desktop/MoFo-Remote(3)/js/assist.js:168) 至收藏渲染结束，默认内容为收藏列表／空态及底部新增、关闭按钮；[components.css:223](C:/Users/HEI/Desktop/MoFo-Remote(3)/css/components.css:223) 定义紧凑按钮区。
- 当前原因：[PhoneAssistModals.kt:98](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/business/PhoneAssistModals.kt:98) 仅按输入长度展开所有身份，未与新增操作的展开状态关联；第 104 行另加完整 ID 行。[PhoneModalParts.kt:83](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/business/PhoneModalParts.kt:83) 每条来源至少 62 dp；[PhoneComponents.kt:565](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/PhoneComponents.kt:565) 的 `DialogRow` 将键限制为 72 dp，完整 ID 在余下宽度换行。
- 可见证据：[收藏非空对图](C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46882461572/qa/test-results/parity-library-phone-fills-5539b-cent-and-removes-a-favorite/phone-library-favorites-pair.png)、[取消最后一项后的对图](C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46882461572/qa/test-results/parity-library-phone-fills-5539b-cent-and-removes-a-favorite/phone-library-favorites-empty-pair.png)。[交互记录第 13 行](C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46882461572/qa/test-results/parity-library-phone-fills-5539b-cent-and-removes-a-favorite/interactions.jsonl:13) 记录两条来源各高 62 px、合计 124 px；下一条为 `(345,582)` 的可信 Canvas 删除点击。两张 ARIA 分别确认“无新增按钮但有两条来源”和“有来源、完整 ID 行及新增按钮”。相关弹层、通用行组件在旧图版本与固定版本之间无变化。
- 明确修法：将来源选择收进显式的新增收藏流程，默认只留紧凑的“收藏当前设备”／“收藏到其他账号”入口；进入新增后用单行“收藏到：账号／切换”表达归属，需要时再展开来源。用紧凑目标摘要替代独立的完整 ID 行，显示可首尾省略，保存及回填仍使用完整值。多账号尚未选来源时保留可达的选择入口；同 ID 在其他账号下仍可新增，按 `profileId + id` 对应的 `trustKey` 去重。
- 候选修改文件：**PhoneAssistModals.kt**，可在文件内拆出新增收藏区的局部 Composable；共享行高和设备库契约无需为此变化。
- 云端定点验证：390×844、844×390，浅／深色；双账号最近回填已收藏项、删除最后一项、重新收藏、同 ID 改选另一来源、首次手输未选来源及单账号新增。确认来源选择、完整 ID 回填、取消收藏仍正确，关闭按钮始终可达；收藏动作不产生线路查询或拨号。

**源码已修，等待固定版云端复验**

| 项目 | 固定源码与已有证据 | 后续验证 |
| --- | --- | --- |
| 近期长 ID 挤掉线路来源 | [PhoneAssistModals.kt:66](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/business/PhoneAssistModals.kt:66) 将 ID 与来源拆开；[PhoneComponents.kt:389](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/PhoneComponents.kt:389) 对 ID 分配剩余宽度。`9ae649a` 的近期对图已看见两个“官方服务器”，固定源码保留修复。 | 固定版近期弹层、长 ID、回填。 |
| 收藏／近期空态未居中 | [PhoneAssistModals.kt:61](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/business/PhoneAssistModals.kt:61) 已传 `fillMaxWidth()` 与 `center = true`；旧图“还没有收藏”已居中。 | 固定版两种空态；不要与本次新增区域过高的问题混算。 |
| 自建中转主卡误标直连 | [UiProjection.kt:67](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/integration/UiProjection.kt:67) 按 route ID 读取原始 path；[PhoneModel.kt:480](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/PhoneModel.kt:480) 已接新摘要函数。脚本确认中转、直连、未知及 Tailnet 共 8 个分支场景。 | 自建 `relay-quic` 主卡显示“中继”，未知 path 显示“连接路径待确认”；现有 Tailnet 旧图不能验证此修复。 |

**后端／平台事项，与 UI 修复分开**

- 自建服务器的“已登录／仅打洞”：原型 [page-servers.js:85](C:/Users/HEI/Desktop/MoFo-Remote(3)/js/page-servers.js:85) 有明确演示能力布尔值；正式 [ServerRow:240](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/PhoneServersPage.kt:240) 使用“已登录”作为回退。实际 [AccountControl.kt:25](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/AccountControl.kt:25) 构造目录快照时没有赋入 `relaySupported`，而 [Devices.kt:24](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/Devices.kt:24) 默认是 `false`。需先接入可信能力值／已知状态，才能区分“仅打洞”与能力未知；当前不建议直接改文案。
- 浏览器底栏 `navigation` 地标缺失：原型 [app.js:26](C:/Users/HEI/Desktop/MoFo-Remote(3)/js/app.js:26) 为 `<nav>`；正式 [PhoneShell.kt:235](C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/PhoneShell.kt:235) 已有遍历分组及“底部导航”描述，图包四按钮具名且可点击。此差异应在 Compose/Wasm 语义导出层及原生读屏验证中处理，不列为本区业务/UI 优先改动。

**静态验证脚本及实际结果**

脚本：[audit554_static.py](C:/Users/HEI/.fastctx/world/conversations/codex-751a698c/scratch/audit554_static.py)。执行 `PYTHONDONTWRITEBYTECODE=1 PYTHONUTF8=1 python C:/Users/HEI/.fastctx/world/conversations/codex-751a698c/scratch/audit554_static.py`，退出码 **0**。

实际结果：12/12 组旧图版本、尺寸和双侧顺序正确；6/6 个原型哈希一致；15/15 个构建源码哈希一致、当前文件匹配固定提交且 CRLF 为 0；最近两次相关 diff 检查通过；5/5 个收藏状态静态复现符合源码，其中已收藏状态为 `candidate=false / source_rows=2 / add_button=false`，删除最后一项后为 `candidate=true / source_rows=2 / full_id_row=true`；旧交互日志证实多余来源块合计 124 px；近期与居中修复仍在；8/8 个原始路径摘要分支符合预期。此为源码及既有证据核验，未运行应用或正式测试。

本次仅写本报告及上述 scratch 脚本，源码与 CI 未修改。
