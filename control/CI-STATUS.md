# 云端构建状态

快照时间：2026-12-02 11:09 UTC（北京时间 19:09）。数据来自 `gh run list --commit <dev 头>`、`gh run view --json jobs`、`gh pr checks`。逐项依据和发布链路缺口见 [522 报告](reports/522-release-gap-ledger.md)。本文件只记四仓 `dev` 头提交上的结果；Oreach 本轮未跑完，跑完后需更新。

run 链接前缀：`https://github.com/chenming0v0/<仓>/actions/runs/<run id>`。

## 总览

| 仓 | `dev` 头 | 草稿 PR | required checks | 结论 |
|---|---|---|---|---|
| MoFo-Remote | `229d7dc` | #9 | `branch-policy` 通过 | 原型工作流失败 |
| Chenova-Oreach | `5dbe0b2` | #8 | `branch-policy` 通过 | 进行中：7 成功、1 失败（虚拟显示，延后）、7 进行中 |
| Chenova-Onexus | `012538b` | #8 | `branch-policy` 通过 | 全绿 |
| Chenova-Ornova | `73d5bd3` | #10 | `branch-policy` 通过 | 全绿 |

四仓 `main` 的 required check 都只有 `branch-policy`，其它工作流的红灯不会拦住合并。四仓都还没有 `v0.1.0-control2.1` 的 tag 或 Release。

## MoFo-Remote `229d7dc`

| 工作流 | push | pull_request | 失败位置 |
|---|---|---|---|
| Control2 workspace | 成功 46786053491 | 成功 46786062322 | — |
| Control2 shared UI prototype | 失败 46786053389 | 失败 46786062386 | job `prototype`，步骤 `Build shared Compose UI and run shared tests in Chromium` |
| Control2 root state regression contrast | 本 SHA 未触发；`30faaf8` 成功 46783821115 | — | — |
| Control2 cloud Windows audio | 本 SHA 未触发 | — | — |

根仓 gitlink 指向 Oreach `6568d45`，落后 Oreach `dev` 头。

## Chenova-Oreach `5dbe0b2`

| 工作流 | push | pull_request | 说明 |
|---|---|---|---|
| Shared UI control2 | 成功 46867207459 | 成功 46867218596 | |
| Control2 embedded Tailscale tunnel | 成功 46867207542 | 成功 46867219029 | |
| Current stream manager control2 | 成功 46867207516 | — | |
| Current stream platform assembly control2 | 成功 46867207479 | — | 类型装配，不是真实媒体 |
| Engine control2 | 进行中 46867207454 | 进行中 46867218934 | `ticketed-punch` 已过，`linux` 进行中 |
| Control2 six-channel media transport | 进行中 46867207497 | 进行中 46867218705 | `transport (quic)` 已过，`transport (tailnet)`、`tailnet-consent` 进行中 |
| Current stream tailnet control2 | 进行中 46867208000 | 进行中 46867218570 | |
| Media Source Control2 | 本 SHA 未触发 | 进行中 46867219048 | `source-license`、`protocol-mtu` 已过，`windows-sunshine` 进行中 |
| Media Native Control2 | 进行中 46867207546 | — | 原生编译阶段；Android 双端、Windows S1、交互验收尚未开始 |
| Virtual display Control2 | 本 SHA 未触发 | 失败 46867218610 | job `acceptance`，步骤 `Require actual device evidence for acceptance`。延后，不阻断发布 |
| Complete Media Release Control2 | 本 SHA 未触发 | — | `dev` 上唯一一次候选构建 46823600449（`3fb11b4`）失败 |
| Android control2 / Windows Control2 | 无 | 只由候选入口调用或手动触发 |
| Stream contract control2 | 本 SHA 未触发；`b664646` 成功 46773842145 | — | |
| Desktop input Kotlin control2 | 本 SHA 未触发；`91f3824` 成功 46782029993 | — | |

上一轮 `3558120` 的参考结果（不算本 SHA 通过）：

| 工作流 | run | 结果 | 失败位置 |
|---|---|---|---|
| Media Native Control2 | 46825289448 | 失败 | `android-host-pair`：`Run real Android host and client system tests on two AVDs`（任务 520）；`windows-s1-runtime`：`Build same-SHA Engine, bindings and complete S1 JVM runtime once`（任务 521）；`windows-s1`、`interactive` 被跳过 |
| Engine control2 | 46825263117 | 失败 | `linux`：`Real UDP lifecycle and HTTPS integration` |
| Shared UI control2（PR） | 46825273346 | 失败 | `shared-ui`：`Compile shared UI and run state tests` |
| Virtual display Control2（PR） | 46825273197 | 失败 | `acceptance`，同上 |

## Chenova-Onexus `012538b`

| 工作流 | push | pull_request |
|---|---|---|
| Rust control2 | 成功 46732594763 | 成功 46732615870 |
| CF control2 | 成功 46732594799 | 成功 46732615892 |
| CF to Rust UDP control2 | 成功 46732595196 | 成功 46732615888 |
| Official CF smoke control2 | 本 SHA 未触发；`7620932` 成功 46639632324 | — |

## Chenova-Ornova `73d5bd3`

| 工作流 | push | pull_request |
|---|---|---|
| Ornova control2 | 成功 46763051127 | 成功 46763060739 |

八个 job 全过：`branch-policy`、`lock`、`source`、Linux、Windows、Android arm64、`turn-relay`、`gate`。

## 其它分支上正在进行的工作（未合 `dev`）

| 分支 | 任务 | 快照时状态 |
|---|---|---|
| `codex/ui-parity-fix`（`41ab0a7`） | 460–508 界面与原型对齐 | 云端取证 46866745493 进行中；前两轮失败 |
| `codex/ci-slim-safe`（`b805f0d`） | 470–474 CI 精简与 Windows Native 缓存 | 冷跑 46865973279 进行中，热跑 46866156519 排队 |
| `codex/android-host-pair-dev`（`10aeb34`） | 520 Android 双端失败 | 媒体 run 46868123299 进行中 |
| 远端未见分支 | 521 Windows S1 构建失败 | 未见报告 |

## 历史

以下为 2026-11-29 首轮起的旧记录，原样保留。

# 云端构建状态（首轮）

- Ornova dev2 125064e / run46222072148：失败。Windows Rust测试通过但Clippy要求chunks_exact改as_chunks；Linux 4/5网络测试通过，short_accept_timeouts测试在network.rs:294 WouldBlock；AndroidClippy同上。源码编译已实际开始。
- Oreach dev2 6d79e09 / engine run46222184893：serde精确版本冲突，Ornova=1.0.219 vs engine=1.0.229。需统一版本后固定Ornova rev。
- Oreach Android run46222184880：setup-android@v3默认请求已移除tools包，需显式packages: platform-tools。
- Oreach Windows run46222184891：同setup-android默认tools包失败；早期失败时没有证据文件导致上传步骤也失败。UniFFI旧CLI参数另待修复。

失败日志在忽略目录.local/control2-ci。独立审查21/23/24正在运行，遵循用户要求，审查完成前不改它们所审实现。后端CF16和Rust17并行继续。首轮失败必须修复后再构建，不能标记完成。

## Onexus a8ac7a2 第二轮
- CF control2 run46225377563成功：类型检查、OpenAPI编译、14个真实workerd/D1测试、Worker构建及交付包上传通过。下载包后发现upload-artifact默认忽略隐藏文件webui/.gitkeep，原始SHA256SUMS仍包含它，故当前下载包不满足完整性验收，后续云端外层归档修复。证据.local/control2-run-46225377563。
- Rust control2 run46225377572失败：Axum serde_core与Ornova固定serde1.0.219的serde_derive版本冲突，尚未开始编译；日志已保存。标准传输迁移后统一三仓serde1.0.229/serde_json1.0.154再生成锁。

## 共享UI与原型首次云端
- Oreach Shared UI run46229827292在androidApp/build.gradle.kts配置失败：SourceSet不允许Provider实例；已改为前置CI生成目录的实际File。
- 根Prototype run46230661163在collect-dependencies脚本编译失败：旧LenientConfiguration.files已删除；已用Gradle官方ArtifactView lenient API替换。两次日志保存在.local/control2-ci，修复后继续云端验证。

## 共享界面云端验证
- Oreach49e95586013ffde0bc03d06806c2e59d8c362ff7，PR run46233147628成功。下载8份JUnit XML，实际34测试、0失败、0错误、0跳过。报告在.local/control2-ci/shared-ui-46233147628。
- 同提交push run46233143807失败于Gradle下载serialization插件，已重新执行失败job。此前f9044e7的侧栏作用域编译问题已修正。
- 发布校验必需workflow扩展至12项，Python实际50回归通过；完整媒体workflow尚待实现，发布门禁保持关闭。
