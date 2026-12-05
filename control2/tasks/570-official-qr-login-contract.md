# 570 · 官方扫码登录接口约定

端点只由 Chenova-Onexus 的官方 Cloudflare Worker 提供。客户端固定发送到应用配置的正式官方 HTTPS origin，不从二维码获取域名。设计参考 [D1 事务批处理](https://developers.cloudflare.com/d1/worker-api/d1-database/#batch) 和 [设备授权流程](https://www.rfc-editor.org/rfc/rfc8628.html)。业务协议沿用 Onexus v0 账号认证。

| 方法和路径 | 入参 | 成功响应 |
| --- | --- | --- |
| POST `/v0/auth/qr_login` | 无 Bearer。JSON `device_name`，限制在 1–64 个字符，拒控制字符 | 201 JSON `request_id`、`claim_secret`、`verification_code`、`expires_at`、`poll_interval_seconds` |
| GET `/v0/auth/qr_login/{request_id}` | 官方账号 Bearer | 200 JSON `request_id`、`device_name`、`verification_code`、`expires_at`、`account`，仅待确认时可查 |
| POST `/v0/auth/qr_login/{request_id}/approve` | 官方账号 Bearer。JSON `account_id`、`verification_code`，与预览账号及请求匹配 | 200 JSON `state: approved` |
| POST `/v0/auth/qr_login/{request_id}/poll` | JSON `claim_secret` | 200 JSON `state: pending`，或 `state: complete` 与 `login`（与 `/v0/auth/login` 成功体相同） |
| POST `/v0/auth/qr_login/{request_id}/cancel` | JSON `claim_secret` | 200 JSON `state: cancelled` |

`request_id` 为现有 ObjectId 格式。实际 QR 文本严格为 `ornova://desktop-login/<request_id>`。`claim_secret` 是 32 随机字节的无填充 base64url（43 字符），存储仅保留 SHA-256，二维码和手机响应均无此字段。核对码为六位数字字符串，手机与电脑同时显示。有效期 180 秒，以后端 Unix 秒为准，客户端至少每 5 秒轮询。使用现有 `AUTH`／公开路由限流，并限制每个 IP 创建待确认请求的速率，cron 按过期索引清理。错误码沿用现有 `NOT_FOUND`（id/领取凭据无效）、`CHALLENGE_EXPIRED`（过期或已领取）、`STATE_CONFLICT`（无法再次批准／账号或核对码已变），未登录和设备令牌照现有 401/403。

由已登录账号明确批准，同一个 D1 事务检查请求、当前有效授权和账号会话数量并签发新凭据，领取与撤销只能有一个获胜。令牌在发起电脑上走已有安全存储。重放不能拿到原令牌；网络中断导致领取响应丢失时，客户端提示重新生成二维码。二维码不携用户名、密码、手机会话或领取凭据。云端测试至少覆盖错误领取凭据、未确认、确认后的新账号令牌、并发领取、过期、取消及审批账号不匹配。
