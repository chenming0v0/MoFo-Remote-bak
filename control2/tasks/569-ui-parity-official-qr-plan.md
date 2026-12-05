# 569 · 界面续修、官方扫码登录与 PR

双方 PR 目标为各自 `dev`。客户端独立树 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-qr-continuation`（基线 75df917），官方 Worker 独立树 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/onexus-official-qr-login`（基线 012538b）。43f934d 已进入客户端 dev。先以当前 dev 源码复核审计条目，避免再次修已变更的逻辑。原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)` 只读。

1. 并行修复可复现的界面与功能问题。手机收藏、双端线路、桌面设备布局、账号结果反馈、远控码率和浅色对比、动效分别检查。保留 Auth Key 掩码、证书核对、删除二次确认及正式授权。B27 仅修未测速候选字段兼容并核对测量和授权校验。
2. 官方 Cloudflare Workers 用现有 D1 存短期扫码请求。手机走已经登录的官方账号，展示服务器返回的电脑名和核对码，再由用户确认。只有发起电脑持有私密领取凭据。D1 原子领取并发放独立账号会话。契约见 [570](570-official-qr-login-contract.md)。
3. 客户端接入 Windows 官方登录页和手机统一扫一扫；二维码用本地生成器，不向第三方发请求。仍从正式 Android 相机／相册和现有设备注册、会话保存路径进入。正式 Worker 暂未部署时给出可读失败并保留密码登录。
4. 两边均在独立分支云端验证。Worker 用 workerd/D1 跑真实事务与接口测试，客户端沿用并行截图、共享测试，并验 Android／Windows 编译。变更前查源码与 CRLF。禁止本机应用、浏览器、构建、测试和媒体。只用 fastctx shell。不得操作线上 Cloudflare 或合并。
5. 最终附两个面向 dev 的 PR，标出先合并并发布迁移和 Worker 的顺序。回填 562 的剩余项与证据。原生无缝换线仍需媒体能力和实证。
