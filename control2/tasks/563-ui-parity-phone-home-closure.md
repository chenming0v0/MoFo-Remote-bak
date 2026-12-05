# 563 · 手机四主页、主导航、共用协助逐项复核

原型（只读）`C:/Users/HEI/Desktop/MoFo-Remote(3)`，使用 `注意事项.md` 与源码。当前工作副本 `C:/Users/HEI/.codex/visualizations/2026/12/02/01a2370d-d6b4-7852-aa58-ed1ad573a6d4/oreach-ui-parity-fix`，固定 Git 提交 `43f934d993a0825e2827e6f5b668e91a64619af4`。实现路径为仓库中 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`。范围：phone/PhoneShell.kt、Phone*Page.kt、phone/business/PhoneAssistModals.kt；原型 js/assist.js、app.js、pages.js、page-servers.js 与 css/shell.css、pages.css 等。

原始差异表 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/reports/460-ui-parity-full-diff.md` 第一部分的 A 区 34 项：A01, A02, A03, A04, A08, A09, A10, A11, A14, A26, A27, A28, A29, A30, A31, A32, A33, A34, A35, A36, A37, A38, A39, A48, A49, A50, A51, A52, A53, A54, A55, A57, A58, A61。原表第二部分仅记录与你区有关的现实外部依赖，注明当前行为。不可把旧裁决直接沿用。固定提交使用 `git show`，避免读到其他组后续修改。

产物根 `C:/Users/HEI/.codex/visualizations/2026/12/02/01a2370d-d6b4-7852-aa58-ed1ad573a6d4/ui-parity-review-46921280343`。第 1 片在 `verified-shard-1/test-results`，第 2–8 片在 `shard-N/test-results`，并行下载中。先查源码，随后用 `rg --files` 定位本区实际 PNG、ARIA、场景元信息与交互记录；行为结论要核对截图 SHA 或同一用例证据。若所需图没下载或缺状态就如实记录。

每项按 Markdown 表 `编号 | 状态 | 当前依据 | 最小修法或缺失证据`，状态只能是 已对齐 / 仍有实差 / 待实证 / 依赖平台或后端。可以合并描述，编号逐项覆盖一次。优先复现真实能触发且可修的偏差，注明原型和实现的具体文件和行号。编写并运行临时静态检验脚本，检查本区编号覆盖，并复现至少一条关键状态或读取实际图与交互，输出实际结果。避免扩大到风格新设计、理论边角或把真实安全门控替换成演示。指出明确可低风险 UI 修复的优先项，给云端复用用例。

将报告写成 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/reports/563-ui-parity-phone-home-closure.md`，终稿给链接、统计与优先修复点。临时静态脚本放 fastctx scratch。只读审查，不改源码、不提交、不再派代理、不发途中消息。`C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/CLOUD-ONLY.md` 生效，禁止本机应用、构建、浏览器、正式测试和媒体。用 fastctx shell。
