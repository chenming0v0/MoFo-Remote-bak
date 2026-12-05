# 560 · 收藏新增区域收拢

554 原始报告已被主代理完整核读并确认，用户已授权继续修 UI。现在可以修改本区。先重读 554 报告和此文件，压缩后重读。工作树 C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix，只读原型 C:/Users/HEI/Desktop/MoFo-Remote(3)。其他代理仍在独立区工作，不发消息、不覆盖其他文件。

方案：默认收藏弹层仅显示列表/空态与紧凑新增入口；点击新增后再展示必要来源选择，长 ID 用紧凑摘要，但真实保存及回填必须完整。保留 profileId+id 去重，已在一个账号收藏的同 ID 仍可选另一账号；多账号尚无选择时新增入口必须可达。可用 remember(modal) 的局部编辑状态控制，减少对 PhoneModal/业务模型的改动。取消新增应回到原列表，关闭弹层始终可达。单账号应可直接新增。

允许写集：
- app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/business/PhoneAssistModals.kt
- 如拆分局部 UI，可新增同目录 PhoneFavoriteComposer.kt
- 新增 .github/ui-parity/parity-favorites.spec.mjs（不要改其他已有用例/夹具）。云端实点验证多账号新增入口与选择、取消、重新收藏以及完整值回填；复用当前 library fixture 和其他辅助函数。用例数量应围绕本次风险，避免扩大视口矩阵。

先核源码及 LF/diff，再直接修改。先读现有 library 用例与 fixture，保证真实 Canvas 点击、语义、DTO，无真实拨号。只在 scratch 写静态复现检查脚本，核所有关键分支与原有取消收藏、近期回填不退化。本机禁止编译、应用、浏览器、正式测试、媒体；最终云端由主代理执行。不得提交或推送，不派子代理，不修改原型或 dev。最终给具体文件、改动及静态验证和必要云端用例清单，完整结果写 control2/reports/560-ui-parity-favorites-fix.md。
