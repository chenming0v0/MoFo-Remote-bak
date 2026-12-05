# 555 · 双端设备与连接弹窗并行审查

先读本文件，压缩后重读。主任务见 553-ui-parity-parallel-continuation-plan.md。只读审查，不修改源码，不提交，不推送，不再派生子代理，不给其他代理发消息。你结束后主代理才处理本区修改。

原型唯一基准：C:/Users/HEI/Desktop/MoFo-Remote(3)，JS/CSS/注意事项.md 均只读。
当前实现：C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix，固定 SHA 0e2f706853f22b1e809f1da3d169d1579d666e06。UI 根为 app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/。
职责范围：phone/PhoneDevicePage.kt、PhoneApp.kt、desktop/DesktopDevicePage.kt、两端选线弹窗及 integration；原型 js/page-device.js、modal-route.js、modal-misc.js、css/device.css、route.css。
重点：本版已修根目录回退和默认自建分组，重点离线且拒收设备提示优先级、真实连接状态、取消和重选的 UI 差异。

参考旧报告：C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/reports/468-ui-parity-cloud-device-connect-agent-46878562186.md。
最新已有证据根：C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46882461572，对应 9ae649aa8e4090795b1295823627497d3a950c5e。更早 46878562186 同级目录可定位旧问题。最新 46887754250 已取消无图，不把旧图冒充当前 0e2f706 的验收证据。

先读实际原型渲染和 CSS，再读对应 Kotlin 与最近两次提交的 diff。选择本区最相关 6–12 组已有对图实看，避免每轮重新全量验收已确认的区域。编写临时静态验证脚本复现关键逻辑或核实具体证据，放 fastctx 当前 scratch；本机禁止编译、运行应用、浏览器、正式测试或媒体。shell 全用 fastctx on hei1491，exec 第一行用规定 pragma。

务实：只报现实会碰到且本次相关的问题；一两个字体像素不要列。报告要明确现存可由 UI 修复的问题、已在新源码修好待云端验证的问题、需后端/平台的事项，不能一律 FAIL。每个现存问题附双方绝对路径/行号、触发/表现、修法建议、适合验证的具体场景。最多选 3 个本区优先修复问题，有零个就明确零个。请不要扩大范围发掘理论边角。

最终完整报告写 C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/reports/555-ui-parity-device-connect-audit.md，末尾列静态验证脚本路径与实际结果；最终消息给出结论、候选修改文件和报告绝对路径。报告应简洁明确，不重复已知外部能力清单。
