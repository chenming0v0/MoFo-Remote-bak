# 562 · 原型一致性验收记录

**当前不能判为完全符合原型。** 上轮的测试通过证明了测试覆盖的演示场景。完整一致性还需要逐项核销界面实差，并验证原生端和协议依赖的交互。

复核基线为 `43f934d993a0825e2827e6f5b668e91a64619af4`。本地已从八个分片独立重核 134 项用例、175 组对照图、四种视口各 16 组主页矩阵和 36 份原型文件 SHA-256。每组源码哈希、运行轮次、尺寸和顺序均匹配。27 组远控图没有真实媒体流，3 组扫码图使用模拟摄像输入。[该次云端运行](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46921280343) · [逐项复核方案](../tasks/562-ui-parity-closure-plan.md)

即便视觉逐项复核完，以下真实行为仍影响完整一致性的判定：

| 范围 | 原型或规则 | 固定基线的事实 |
| --- | --- | --- |
| 远控中切换线路 | 切线时画面不中断。[规则](<C:/Users/HEI/Desktop/MoFo-Remote(3)/注意事项.md:118>) | 当前选择写入下次连接，立即切换需断开重连。[实现](<C:/Users/HEI/.codex/visualizations/2026/12/02/01a2370d-d6b4-7852-aa58-ed1ad573a6d4/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/integration/UiActions.kt:74>) |
| 手机扫电脑登录码 | 识别后预览电脑及账号，用户确认后完成电脑登录。[规则](<C:/Users/HEI/Desktop/MoFo-Remote(3)/注意事项.md:20>) | 实际摄像入口只解析服务器登录凭证，电脑授权没有接入。已有桌面码预览组件还不能从摄像入口实际到达。[实现](<C:/Users/HEI/.codex/visualizations/2026/12/02/01a2370d-d6b4-7852-aa58-ed1ad573a6d4/oreach-ui-parity-fix/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/phone/PhoneScanPage.kt:24>) |
| 远程协助的短 ID 与验证码 | 原型按短 ID 加验证码演示协助。[历史审计](460-ui-parity-full-diff.md:19) | 正式按来源查询公钥绑定的设备 ID，由接收方明确授权。完整功能对齐涉及身份和授权协议。 |
| 原生窗口、真实画面和相机 | Windows 系统窗口、Android 相机、媒体承载后的动效和效果须在对应环境检验。 | 当前浏览器证据覆盖共享 UI、模拟输入和无媒体远控组件。原生摄像、实时视频磨砂等仍待实证和平台接入。 |

原始“只改界面”队列共 164 项。六位子代理逐项归档：**108 项已对齐、28 项仍有实差、20 项待实证、8 项依赖平台或后端**。这些是 `43f934d` 基线的统计，本轮改动后的判断应结合下面的证据。分区记录：[手机主页](563-ui-parity-phone-home-closure.md) · [设备与连线](564-ui-parity-device-connect-closure.md) · [账号与服务器](565-ui-parity-auth-closure.md) · [桌面界面](566-ui-parity-desktop-closure.md) · [远控](567-ui-parity-remote-closure.md) · [引导和扫一扫](568-ui-parity-onboarding-closure.md)。

## 本轮续修

官方扫码登录已接入 Windows 登录和 Android 共用扫一扫。手机确认电脑名、账号和核对码后，电脑通过自己的领取凭据完成登录。[Onexus #9](https://github.com/chenming0v0/Chenova-Onexus/pull/9) 的 [CF control2](https://github.com/chenming0v0/Chenova-Onexus/actions/runs/47028645438) 通过真实 workerd/D1 测试和打包：97 条测试通过，其中 12 条为扫码专项。发布时先应用 D1 `0005_official_qr_login.sql`，再部署 Worker，然后发布 [Oreach #11](https://github.com/chenming0v0/Chenova-Oreach/pull/11) 的客户端。

本轮续修已处理收藏来源和回填、双端选线反馈及未测速中继候选解析、窄窗口布局、码率保存回填、浅色对比、账号操作结果和动效。媒体会话仍绑定建立时取得的已授权线路，切换当前线路需要重连。远程协助短 ID 协议、真实视频上的效果和 Windows／Android 原生扫码全链路仍需对应的实现或实机证据；浏览器模拟输入只能确认共享界面与授权交互。

[云端快测](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/47032497562) 复用同一应用源码的 Wasm 产物，仅替换两份验收脚本，两台 runner 并行通过 5 条选线和收藏用例。窄窗删除测试先用真实滚轮避开预览水印，保留实际点击及删除结果断言。

最终客户端提交 `ad4d40820da0af6f577cfccdf291ac4bfaf5b2f4`：[并行界面验收](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/47032498183) 通过 8 个分片、136 条浏览器用例、422 条共享测试，产出 175 组对照（含 64 组主页）；没有失败、跳过或不稳定用例。扫码用例用模拟输入验证预览阶段没有发出授权、点确认后只发出一次。Windows 正式编码器通过编解码往返，[Windows 回归](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/47032503113) 通过真实桌面源码编译和平台状态测试。原型已知差异及实机缺口不能用这组通过率核销。
