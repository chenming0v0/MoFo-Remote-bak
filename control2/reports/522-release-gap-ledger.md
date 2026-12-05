# 522：离首版发布还差什么——现状台账与发布链路缺口

快照时间：2026-12-02 11:09 UTC（北京时间 19:09）。只读调查，未改源码和工作流，未触发或取消任何云端运行，本机未编译或运行任何东西。任务书：[522](../tasks/522-release-gap-ledger.md)。

判定口径：「已通过」只用于在该仓 `dev` 头提交上找到云端成功 run 的条目；上一个 SHA 或其它分支的成功只作参考，不算通过；找不到就写「未见证据」。

run 链接前缀：`https://github.com/chenming0v0/<仓>/actions/runs/<run id>`。

## 0. 结论

1. **Onexus 和 Ornova 的 `dev` 头已全绿**（`012538b`、`73d5bd3`）。**根仓 `dev` 头原型工作流失败**，**Oreach `5dbe0b2` 这一轮还在跑**：15 个 run 里 7 个成功、1 个失败（虚拟显示，按决定延后）、7 个进行中，其中完整媒体 `Media Native Control2` 刚开始编译。
2. **四个 PR 的 required check 只有 `branch-policy`**，四个都已通过。也就是说 GitHub 不会拦住一个媒体红灯的合并，「全绿再合」目前只靠人守。
3. **真实远控（画面、声音、输入）在 `dev` 上还没有一次云端通过**：上一轮 `3558120` 的 Android 双端失败（任务 520）、Windows 双进程 S1 构建失败导致 S1 和交互验收被跳过（任务 521）。Windows↔Android 两个跨平台方向没有任何工作流 job 在跑。
4. **正式安装包候选在 `dev` 上从未构建成功**：唯一一次 `dev` 上的候选构建（run 46823600449，`3fb11b4`）Windows 和 Android 都失败；且仓库里没有已审核的 expanded lock，候选构建按设计拒收 bootstrap 包。
5. **发布链路从「候选」往后基本没接通**，共 12 处缺口（第 3 节）。最硬的五处：没有 `release-acceptance` job；验收清单把虚拟显示当必需项；没有任何工作流会建 tag、建 Release 或生成 `release-SHA256SUMS`；根仓 collector 的工作流清单与 Oreach 现在的统一候选入口对不上；Ornova 合并到 `main` 后 SHA 会变，Oreach 和 Onexus 必须重新固定依赖并重跑。
6. 手机副屏（虚拟显示）按辰林 2026-12-02 的决定单列为「延后，不阻断发布」，但现在有 4 处代码把它当必需项（3.2 节），不改就无法晋级。

## 1. 四仓云端现状

### 1.1 总览

| 仓 | `dev` 头 | 草稿 PR | required checks | 全部检查 | 结论 |
|---|---|---|---|---|---|
| MoFo-Remote | `229d7dc` | #9，MERGEABLE / UNSTABLE | `branch-policy` 通过 | 6 过 2 败 | 原型工作流失败 |
| Chenova-Oreach | `5dbe0b2` | #8，MERGEABLE / UNSTABLE | `branch-policy` 通过 | 21 过 24 进行中 1 跳过（11:05 UTC） | 进行中 |
| Chenova-Onexus | `012538b` | #8，MERGEABLE / CLEAN | `branch-policy` 通过 | 14 过 | 全绿 |
| Chenova-Ornova | `73d5bd3` | #10，MERGEABLE / CLEAN | `branch-policy` 通过 | 16 过 | 全绿 |

出处：`gh pr list`、`gh pr checks --required`、`gh api repos/.../branches/main/protection`（四仓 `required_status_checks.contexts` 均为 `["branch-policy"]`，评审数 0，`enforce_admins` 开）；与 [BRANCH-PROTECTION.json](../BRANCH-PROTECTION.json) 一致。

四仓均无 `v0.1.0-control2.1` 的 tag 或 Release（`gh api repos/.../releases`、`/tags`，只有旧的 `-m1`/`-m2` 和快照标签）。

### 1.2 MoFo-Remote `229d7dc`

| 工作流 | push | pull_request | 失败位置 |
|---|---|---|---|
| Control2 workspace | 成功 46786053491 | 成功 46786062322 | — |
| Control2 shared UI prototype | **失败** 46786053389 | **失败** 46786062386 | job `prototype`，步骤 `Build shared Compose UI and run shared tests in Chromium` |
| Control2 root state regression contrast | 本 SHA 未触发；最近一次 `30faaf8` 成功 46783821115 | — | — |
| Control2 cloud Windows audio | 本 SHA 未触发 | — | — |

原型工作流在最近 9 个根提交上连续失败（`0c774dc` 至 `229d7dc`）。根仓 gitlink 仍指向 Oreach `6568d45`，落后 `dev` 头 `5dbe0b2`（`git ls-tree HEAD`）。

### 1.3 Chenova-Oreach `5dbe0b2`（本轮，11:09 UTC 快照）

| 工作流 | push | pull_request | 说明 |
|---|---|---|---|
| Shared UI control2 | 成功 46867207459 | 成功 46867218596 | 上一 SHA 的 PR 失败已消失 |
| Control2 embedded Tailscale tunnel | 成功 46867207542 | 成功 46867219029 | linux、windows-x64、android-arm64 三 job 全过 |
| Current stream manager control2 | 成功 46867207516 | — | |
| Current stream platform assembly control2 | 成功 46867207479 | — | 三目标类型装配，不是真实媒体 |
| Engine control2 | 进行中 46867207454 | 进行中 46867218934 | `ticketed-punch` 已过；`linux` 进行中。上一 SHA `3558120` 的 `linux` 失败在 `Real UDP lifecycle and HTTPS integration` |
| Control2 six-channel media transport | 进行中 46867207497 | 进行中 46867218705 | `transport (quic)` 已过；`transport (tailnet)`、`tailnet-consent` 进行中 |
| Current stream tailnet control2 | 进行中 46867208000 | 进行中 46867218570 | |
| Media Source Control2 | 本 SHA 未触发（路径过滤） | 进行中 46867219048 | `source-license`、`protocol-mtu` 已过；`windows-sunshine` 进行中 |
| Media Native Control2 | 进行中 46867207546 | — | 已过：`windows-wasapi-tone`、`kotlin`、`moonlight-source-check`、`source-license`、`protocol-mtu`；进行中：`windows-native`、`windows-sunshine`、`android-dependencies` 两个 ABI；其余未开始 |
| Virtual display control2 | 本 SHA 未触发 | **失败** 46867218610 | job `acceptance`，步骤 `Require actual device evidence for acceptance`。**延后，不阻断发布**（见 1.5） |
| Complete Media Release Control2 | 本 SHA 未触发 | — | 仅路径变更或手动触发 |
| Android control2 / Windows Control2 | 无 | 无 | 只能由候选入口调用或手动触发，`dev` 头没有 run |
| Stream contract / Desktop input Kotlin | 本 SHA 未触发 | — | 最近成功分别在 `b664646`（46773842145）、`91f3824`（46782029993） |

上一轮 `3558120` 的完整媒体 run 46825289448（参考，不算本 SHA 通过）：

| job | 结果 | 失败步骤 |
|---|---|---|
| `windows-native`、`windows-sunshine`、`windows-wasapi-tone`、`kotlin`、`source-license`、`protocol-mtu`、`android-dependencies` ×2、`android-abi`、`android-client`、`android-scan` | 成功 | — |
| `android-host-pair` | 失败 | `Run real Android host and client system tests on two AVDs` 及其后两步清理、审计（任务 520） |
| `windows-s1-runtime` | 失败 | `Build same-SHA Engine, bindings and complete S1 JVM runtime once`（任务 521） |
| `windows-s1`、`interactive` | 跳过 | 依赖上一条 |
| `windows-media-gate` | 失败 | 汇总 |

### 1.4 Onexus `012538b` 与 Ornova `73d5bd3`

| 仓 | 工作流 | push | pull_request | 覆盖的 job |
|---|---|---|---|---|
| Onexus | Rust control2 | 成功 46732594763 | 成功 46732615870 | `lockfile`、Linux 和 Windows `build`（含真实 HTTPS/UDP、WebUI 隔离、云终端交互部署、隔离云网标准 TURN 客户端、打包） |
| Onexus | CF control2 | 成功 46732594799 | 成功 46732615892 | `verify-package`（契约、类型、真实 workerd 与 D1、可部署包） |
| Onexus | CF to Rust UDP control2 | 成功 46732595196 | 成功 46732615888 | `cf-punch-udp` |
| Onexus | Official CF smoke control2 | 本 SHA 未触发 | — | 最近成功在 `7620932`（46639632324），不是当前头 |
| Ornova | Ornova control2 | 成功 46763051127 | 成功 46763060739 | `lock`、`source`、Linux、Windows、Android arm64、`turn-relay`、`gate` |

### 1.5 延后项：手机副屏（虚拟显示）

| 项 | 现状 | 出处 |
|---|---|---|
| `Virtual display control2` | 从未成功过。`helper`、`driver` 编译成功，`device` 被跳过，`acceptance` 在没有真实设备证据时必然失败 | run 46867218610、46825273197；`virtual-display-control2.yml:85-86,120-140`；`gh run list -w virtual-display-control2.yml -s success` 为空 |
| 为什么跑不了 | GitHub 托管 Windows 镜像开着 TESTSIGNING，安装前按安全策略拒绝；个人仓没有合规的自托管设备 runner | [TODO.md](../TODO.md) 任务 155、169；[480 报告](480-virtual-display-signing-research.md) |
| 对 PR 的影响 | PR #8 改动了 `virtual-display/**`，这个工作流每轮都会在 PR 上亮红灯。它不是 required check，不拦合并，但 Oreach PR 无法「全绿」 | `virtual-display-control2.yml:6-8` |

### 1.6 别人在做、不归本任务的四条线

| 线 | 分支 / 任务 | 快照时状态 | 出处 |
|---|---|---|---|
| 界面与原型对齐 | `codex/ui-parity-fix`，任务 460–508 | 最新提交 `41ab0a7` 的云端取证 run 46866745493 进行中；前两轮 46845111085、46840470007 失败。[466 报告](466-ui-parity-cloud-acceptance.md) 记为「验收未通过」，未合 `dev` | `gh run list -b codex/ui-parity-fix` |
| CI 精简与 Windows Native 缓存 | `codex/ci-slim-safe`，任务 470–474 | 头 `b805f0d`；Release policy、Android 定向验证在该分支成功；新版缓存冷跑 46865973279 进行中、热跑 46866156519 排队。未合 `dev` | [472 报告](472-ci-slim-safe.md) |
| Android 双端失败 | `codex/android-host-pair-dev`，任务 520 | 分支已推 `10aeb34`，其媒体 run 46868123299 进行中；报告未见 | `gh run list -b codex/android-host-pair-dev` |
| Windows S1 构建失败 | 任务 521 | 远端未见 `codex/windows-s1-runtime-dev` 分支，报告未见 | `gh api .../branches` |

## 2. 功能验收对照

状态取值：**已通过**（`dev` 头同 SHA 云端成功）／**进行中**（`5dbe0b2` 本轮未跑完）／**有代码无证据**／**未实现**／**外部阻断**／**延后**。

### 2.1 FEATURE-ACCEPTANCE.md 逐行

| # | 功能 | 现在的真实状态 | 依据 | 还缺什么 |
|---|---|---|---|---|
| 1 | 分支隔离与回退 | 已通过（现有部分） | 四仓快照标签在、`main` 受保护、四个草稿 PR 在（1.1） | `dev → main` 合并、发布 SHA 审核 |
| 2 | 标准 QUIC/TLS1.3 | 已通过 | Ornova `73d5bd3` run 46763051127 八个 job 全过 | 合并后在 `main` SHA 重跑 |
| 3 | OpenAPI、CF/Rust 控制面 | 已通过；续期合同未见证据 | Onexus `012538b` 三个工作流全过（1.4） | 任务 69 续期合同：未见证据。官方 Worker 是否已部署到 `012538b`：未见证据（smoke 最近一次在 `7620932`） |
| 4 | 注册→审批→候选→安全连接 | 进行中 | Engine control2 `linux` 进行中；上一 SHA 在 `Real UDP lifecycle and HTTPS integration` 失败（run 46825263117）。分支 `93a079d` 曾全绿（[454 报告](454-engine-control2-green.md)），不是 `dev` SHA | 等本轮 Engine 结果 |
| 5 | 局域网/手动邀请与 TOFU | 有代码无证据 | 未见针对真实两机体验的云端 run | 平台媒体入口上的真实两机验收 |
| 6 | STUN/受限 NAT | 回环部分已通过；公网部分外部阻断 | `ticketed-punch` 在 `5dbe0b2` 两个 run 中成功；[445 报告](445-ticketed-current-cloud.md) 明确 `public_nat_verified=false` | 可控公网 NAT 环境（需要公网 VPS） |
| 7 | 内置 TS 登录/六通道 | 隧道已通过；媒体侧进行中 | tunnel 46867207542 成功；`transport (tailnet)`、stream-tailnet 进行中 | 等本轮结果 |
| 8 | QUIC 六通道 | 进行中 | `transport (quic)` job 已过，整轮 46867207497 未结束 | 上层四方向媒体 |
| 9 | 默认深色、四导航、磨砂渐变 | 共享状态测试已通过；与原型对齐未通过 | Shared UI 46867207459 成功；根原型工作流失败（1.2）；[466 报告](466-ui-parity-cloud-acceptance.md) | 界面对齐线（不归本任务） |
| 10 | 账号优先级与线路/延迟 | 共享层已通过；平台实机未见证据 | 同上 Shared UI run | 两平台真实显示 |
| 11 | Windows host/client | 进行中；上一 SHA 无通过证据 | `windows-native` 进行中。`3558120`：原生编译成功，S1 构建失败，交互验收被跳过 | 任务 521 |
| 12 | Android client | 进行中 | `3558120` 的 `android-client`、`android-abi`、`android-scan` 成功（非本 SHA） | 等本轮媒体结果 |
| 13 | Android host | 进行中；上一 SHA 失败 | `android-host-pair` 在 `3558120` 失败 | 任务 520 |
| 14 | 媒体授权/生命周期 | manager 已通过；真实控制面进行中 | stream-manager 46867207516 成功；Engine `linux` 进行中 | 平台真实 stop/join |
| 15 | 长期远控（续期） | 未见证据 | STATE.md、reports 中未检到续期合同的实现或云端结果 | 任务 69、72 |
| 16 | 四方向真实媒体 | 无通过证据 | Windows↔Windows：`windows-s1` 被跳过；Android↔Android：失败；**Windows↔Android 两个方向没有任何工作流 job**（`media-control2.yml:1759` 自己写明跨平台验收未接）；1% 丢包：有 `tests/media/transport/udp_impairment.py`，未见四方向丢包运行证据 | 见 3.3 |
| 17 | 高保真共源原型 | 未通过 | 根 `prototype` 46786053389、46786062386 失败 | 界面对齐线；根 gitlink 更新 |
| 18 | Windows 安装包 | 有代码无证据 | `dev` 上唯一候选构建 46823600449（`3fb11b4`）`windows / windows` 失败在 `Generate Kotlin from this DLL and stage resources`；`windows-control2.yml` 在 `dev` 上无成功 run | 见 3.5 |
| 19 | Android 发行包 | 有代码无证据 | 同一 run 两个 `android / build` 失败在 `Validate generated production bindings and stage APK source assets`，API24/37 smoke 被跳过。`codex/ci-slim-safe` 上的成功是跳过正式签名的定向 job（[472 报告](472-ci-slim-safe.md)） | 见 3.5 |
| 20 | 手机副屏 | **延后，不阻断发布** | 1.5 | 合规签名驱动的设备 runner，等辰林回家 |
| 21 | 自建中继与注册表 | 隔离云网已通过；公网部署外部阻断 | Onexus `Verify independent standard TURN client on isolated cloud network` 成功、Ornova `turn-relay` 成功；STATE.md:154 写明没有 VPS 主机变量和部署凭据 | 公网 VPS；默认启用与注册表的线上验证未见证据 |
| 22 | TUI/WebUI 部署 | 云终端已通过；真实安装未见证据 | Onexus `Verify WebUI identity and profile isolation`、`Verify interactive deployment on cloud terminal` 成功 | 真机安装、证书管理 |
| 23 | Release 与四组归档 | 校验脚本已通过；真实 Release 没有 | 根 Control2 workspace 46786053491 成功（`test_delivery.py`、`test_verify_artifacts.py` 的正反夹具）；四仓无 Release | 第 3 节全部 |

### 2.2 TODO.md 第 13–29 行（顶部 17 条未勾选项）

| 行 | 条目 | 状态 | 依据或缺口 |
|---|---|---|---|
| 13 | 65 媒体授权/管理器 | 进行中 | stream-manager 已过；Engine `linux` 的真实双 HTTPS 用例进行中 |
| 14 | 66 Windows 正式媒体入口 | 有代码无证据 | stream-platform 类型装配已过；真实入口依赖 S1（任务 521） |
| 15 | 67 Android 正式装配 | 进行中 | 上一 SHA 单端通过、双端失败（任务 520） |
| 16 | 68 原生媒体来源、双 ABI、Windows 编译、源码包 | 进行中 | 上一 SHA 全部构建 job 成功；本 SHA 的 Media Source、Media Native 进行中 |
| 17 | 69 续期合同 | 未见证据 | 同 2.1 第 15 行 |
| 18 | 70 双视口原型 | 未通过 | 根原型工作流失败 |
| 19 | 71 共享媒体入口 | 共享层已通过 | Shared UI 成功；平台挂载的真实运行未见证据 |
| 20 | TS 媒体批准/租约/控制流 | 进行中 | stream-tailnet、`tailnet-consent` 进行中；上一 SHA 成功（46825262997） |
| 21 | Windows 安装包打包、安装/卸载/便携重定位 | 有代码无证据 | 2.1 第 18 行 |
| 22 | Android APK 签名、16KB、API24/37 | 有代码无证据 | 2.1 第 19 行；四个 `CONTROL2_` 签名 secret 已在仓库（`gh secret list`） |
| 23 | 四方向 30 秒画面、音频、输入、重连、丢包 | 无通过证据 | 2.1 第 16 行 |
| 24 | 手机副屏、默认中继、注册表、部署 TUI/WebUI | 副屏**延后**；中继公网部署外部阻断；其余见 2.1 第 21、22 行 | |
| 25 | 最终独立审查 | 未见证据 | 未见针对最终候选 SHA 的终审报告 |
| 26 | 冻结 workflow/资产角色，四仓 `dev → main` 全绿 | 未做 | 冻结清单与实际流水线已不一致（3.6） |
| 27 | 三仓首版 Release，下载四组产物 | 未做 | 没有发布步骤（3.4） |
| 28 | Python 二次校验 | 脚本已通过夹具；真实资产未做 | 没有真实发布计划文件（3.8） |
| 29 | 最终交付表 | 未做 | 依赖以上全部 |

## 3. 发布链路缺口

现有设计的预期路径（出自 `Chenova-Oreach/scripts/release_media/README.md:5-23`）：

`media-control2`（带两份审核锁，producer）→ `release-media-control2` `mode=build`（候选包）→ `media-control2` 里的 `release-acceptance` job（对候选字节做真实验收）→ `release-media-control2` `mode=promote`（晋级相同字节）→ 三仓 Release → 根仓 collector 加两个 checker。

下面按这条路径的先后列出没接通的环节。路径相对各自仓库根目录。

| # | 缺口 | 涉及文件与行 | 接通它需要做什么 |
|---|---|---|---|
| 3.1 | **没有 `release-acceptance` job**。`promote.py` 要求 media run 里有同名成功 job，并下载 `release-media-acceptance-RUN-ATTEMPT` 产物；`media-control2.yml` 的 19 个 job 里没有它，也没有 `candidate_run`、`candidate_attempt` 输入 | Oreach `scripts/release_media/promote.py:35-37,72`；`.github/workflows/media-control2.yml:4-17`（输入）、`:54-1743`（job 列表）；`scripts/release_media/README.md:47-51` | 在 `media-control2.yml` 加两个输入和 `release-acceptance` job：下载同 SHA 候选包，对候选字节跑真实验收，按 `acceptance.py` 的形状写 `acceptance.json`，用 `common.seal` 封存后上传 |
| 3.2 | **验收清单把虚拟显示当必需项**，与「延后」决定冲突。不改则 `promote` 永远拒绝 | Oreach `scripts/release_media/acceptance.py:6-7`（`OTHER_CASES` 含 `virtual-display-signed-device`）、`:17-18`（集合必须完全相等）、`:39-42`（要求受信任签名和设备实测）；`README.md:57,60`；`release-media-control2.yml:103`（摘要文案）；`virtual-display-control2.yml:6-8,120-140`（PR 上必红） | 把该 case 从必需集合移到可选，并在 `release.json` 里如实写「副屏未随首版交付」（`promote.py:80-81` 已有 `driver_distribution` 字段可沿用）。PR 红灯二选一：保留并在 PR 描述说明，或把 `acceptance` 改成未请求设备测试时只报告不失败。`delivery_policy.py:18-21` 的冻结清单本来就不含虚拟显示，不用改 |
| 3.3 | **验收清单要求四个方向，其中两个没有任何执行入口**。`windows-android`、`android-windows` 没有 job；另外 `android-arm64-release-r8` 要求 arm64 release 包真实运行，托管模拟器是 x86_64 | Oreach `acceptance.py:5`（`MEDIA_CASES`）、`:26-31`（四方向各要 30 秒、帧数、采集与播放音频帧、输入反馈、回收）、`:36-38`（arm64）；`media-control2.yml:1759` | 需要辰林决定：首版是否只验同平台两个方向。若要跨平台，得新写一个让 Windows runner 和 Android 模拟器 runner 经真实线路互连的验收 job。arm64 真实运行需要 arm64 设备或 runner，托管环境能否满足：未见证据 |
| 3.4 | **没有任何步骤会建 tag、建 Release、上传资产**。四仓工作流里没有 `gh release`、没有 `contents: write`。`promote` 只产出一个 Actions artifact；Onexus、Ornova 只上传 `*-release-*` artifact | Oreach `release-media-control2.yml:38-40,128-134`；Onexus `rust-control2.yml:129-133`、`cf-control2.yml:91-92`；Ornova `protocol-control2.yml:196-197`；全仓检索 `gh release`、`action-gh-release` 无结果 | 定一个发布动作（手动 `gh release create --prerelease` 的固定清单，或各仓一个只在 `main` 手动触发的发布工作流）：tag 指向审核过的 `main` SHA，上传的文件集合必须恰好等于计划角色加校验清单（`delivery_policy.py:520-536`） |
| 3.5 | **候选构建在 `dev` 上没成功过，且缺已审核的 expanded lock**。候选只接受 `locked` 模式；仓库里没有 expanded lock 文件，`media-control2` 的锁输入默认空（bootstrap） | Oreach `scripts/release_media/bundles.py:25-29`；`media-control2.yml:6-13,439-443`；`git ls-files` 无 expanded lock；失败 run 46823600449；`promote.py:39-43`（要求五个候选 job 成功） | 用一轮 bootstrap producer 生成两份锁快照，人工审核后提交，再带锁路径重跑 producer；修掉 46823600449 的两处失败（Windows 暂存、Android 绑定校验）；`codex/ci-slim-safe` 的相关修复是否覆盖这两处，需要那条线确认 |
| 3.6 | **根仓 collector 的冻结清单与 Oreach 现有流水线对不上**。清单把 `android-control2.yml`、`windows-control2.yml` 当成各自独立、run ID 互不相同的工作流，并核对 run 的 `path`；而这两个现在只作为 `release-media-control2.yml` 的子工作流运行，`promote` 也只认统一入口的候选 run。按现状 collector 必然拒收 | 根 `scripts/delivery_policy.py:18-21`（`WORKFLOWS`）、`:32-43`（角色绑定的工作流）、`:135`（run ID 不得重复）、`:475`（`path` 必须相等）；Oreach `android-control2.yml:3-12`、`promote.py:31-32`、`README.md:25`；[RELEASE-CHECKLIST.md](../RELEASE-CHECKLIST.md) 第 37 行仍写 13 个工作流 | 把 Oreach-app、Oreach-exe 的角色改绑到 `release-media-control2.yml` 的晋级 run，并决定冻结清单是否纳入新增的 stream-contract/manager/platform/tailnet、desktop-input-kotlin、Onexus cf-punch-udp。同步改 `test_delivery.py` 夹具和 `release-plan.example.json` |
| 3.7 | **没有 `release-SHA256SUMS` 的生产者**。collector 要求每个 Release 有一份校验清单，条目恰好等于计划资产 | 根 `scripts/delivery_policy.py:136-140,512-517`；`collect_release.py:177-182`；检索 `release-SHA256SUMS` 只出现在测试夹具（`scripts/test_delivery.py:96`） | 在 3.4 的发布动作里从云端产物生成并上传，不能在本地重新算一份再宣称通过（RELEASE-CHECKLIST 第 31 行） |
| 3.8 | **没有真实发布计划**。只有 `approved=false` 的示例；真实计划要填 13 个 run、20 个资产的哈希和 artifact ID，并另存计划自身的 SHA256 | 根 `control2/release-plan.example.json`；`scripts/delivery_policy.py:119-185`；`collect_release.py:239-246` | Release 建好后填写、独立审核、冻结，再跑 collector |
| 3.9 | **所有证据必须来自 `main`**，`dev` 上的绿灯不能复用。collector 要求 run 的分支是 `main` 且整轮成功；`promote` 要求候选和验收产物的 SHA 等于当前 SHA | 根 `scripts/delivery_policy.py:477-479,486-487`；Oreach `promote.py:16`、`README.md:7` | 合并后在 `main` 上把 producer → 候选 → 验收 → 晋级整条重跑一遍。`media-control2` 整轮成功要求 `windows-media-gate` 的 13 个依赖 job 全部成功（`media-control2.yml:1743-1762`），包含 Android 双端、S1 和交互验收；根 `prototype-control2.yml` 也必须在 `main` 上成功 |
| 3.10 | **Ornova 依赖 SHA 的先后次序**。collector 要求 Oreach 和 Onexus 的 `Cargo.lock` 里 Ornova 的 rev 等于计划里 Ornova 的审核 SHA，而该 SHA 同时必须是 Release tag 指向的 `main` 提交。PR 合并会产生新 SHA。现在 Oreach 固定 `73d5bd3`，Onexus 固定 `b48125b`，两者还不一致 | 根 `scripts/delivery_policy.py:271-280,322-325,393-404,521`；Oreach `engine/Cargo.toml:18`；Onexus `Cargo.toml:32` | 先合 Ornova，拿到 `main` SHA；Oreach 和 Onexus 改固定到它，各跑一次 lock-refresh 并回填，重跑 CI，再合并。或者改 policy，允许「依赖 SHA」与「发布 SHA」分开登记——需要辰林决定 |
| 3.11 | **根仓 gitlink 落后**，根原型工作流因此验的不是最终 Oreach | 根 `git ls-tree HEAD`：Oreach `6568d45`；`.github/workflows/control2.yml:24-26`（递归检出子模块） | Oreach 定稿后更新三个 gitlink，再让根仓两个工作流在该 SHA 上通过 |
| 3.12 | **GitHub 不强制「全绿」**。required check 只有 `branch-policy` | 四仓 `main` 保护设置；[BRANCH-PROTECTION.json](../BRANCH-PROTECTION.json) | 需要辰林决定：合并前把关键工作流加入 required checks，或维持现状靠人核对 |

另外三点提醒，不单列为缺口：

- 候选产物只保留 14 天（Oreach `windows-control2.yml:254,264`、`android-control2.yml:203,219`），从候选到晋级到下载不能拖过这个期限。
- Windows 首版没有 Authenticode 证书，安装包以 SHA256 和 Release 来源验收（[SIGNING.md](../SIGNING.md)），交付报告里要写明。
- `promote` 产出的文件名与根仓 20 个角色（尤其 Oreach-exe 的 `source`、`native-source`、`build-record`）是否一一对应：没有成功的候选可核对，未见证据，需在第一份成功候选上实测。

## 4. 建议的收尾顺序

| 步 | 做什么 | 依赖 | 能否并行 | 谁 |
|---|---|---|---|---|
| A | 辰林定夺第 5 节的事项 | 无 | 现在就可以 | 辰林 |
| B1 | 等 Oreach `5dbe0b2` 本轮跑完，更新 [CI-STATUS.md](../CI-STATUS.md) | 无 | 与 B2–B6 并行 | 主代理 |
| B2 | 任务 520：Android 双端通过 | 无 | 并行 | 已有人做 |
| B3 | 任务 521：Windows S1 构建通过，S1 和交互验收真正跑起来 | 无 | 并行 | 已有人做 |
| B4 | 界面对齐线、CI 精简线各自收口并合入 `dev` | 无 | 并行 | 已有人做 |
| B5 | 生成、审核、提交两份 expanded lock（3.5） | 一轮成功的原生构建即可，不必等 B2、B3 | 并行 | 需新派 |
| B6 | 改发布脚本和根仓 policy：3.2（副屏降为可选）、3.6（角色改绑）、3.4 与 3.7（发布动作与校验清单） | A 的决定 | 并行，彼此文件不重叠 | 需新派 |
| C | 写 `release-acceptance` job（3.1、3.3） | B2、B3 通过后才有可复用的真实验收入口；A 决定方向范围 | 等 B2、B3 | 需新派 |
| D | Oreach `dev` 同一 SHA 上全部工作流通过；更新根 gitlink，根仓两个工作流通过（3.11） | B1–B6、C | 串行 | 主代理 |
| E | 在 `dev` 上完整演练一次：带锁 producer → 候选 → 验收 → 晋级 | D、B5 | 串行，一轮一个多小时 | 主代理 |
| F | 最终独立审查 | E | 可与 G 的准备并行 | 需新派 |
| G | 按依赖顺序合并：Ornova → 重新固定 Oreach 和 Onexus 的 Ornova rev 并回填锁 → Onexus → Oreach → 更新根 gitlink → 根仓（3.10） | E、F；每一步等前一步的 `main` SHA | 串行 | 主代理，合并需辰林同意 |
| H | 在四仓 `main` 上重跑全部必需工作流，并在 Oreach `main` 上重做 producer → 候选 → 验收 → 晋级（3.9） | G | Onexus、Ornova 与 Oreach 可并行 | 主代理 |
| I | 三仓打 tag、建预发布 Release、上传资产和 `release-SHA256SUMS`（3.4、3.7） | H | 三仓可并行 | 主代理，发布需辰林同意 |
| J | 填写并冻结发布计划，跑 collector 和两个 checker，下载四组产物到 `artifacts/`（3.8） | I | 串行 | 主代理 |
| K | 最终交付表 | J | — | 主代理 |

延后、不在这条线上：手机副屏（等合规设备）、公网中继 VPS 部署、120Hz 硬件验收、公网 NAT 实测——除非辰林在 A 里把其中某项划回首版。

## 5. 需要辰林决定的事项

1. **副屏降级的落法**：是否同意把 `virtual-display-signed-device` 从晋级必需项改为可选，并接受 Oreach PR 上保留一个已知红灯（或改成不请求设备测试时不失败）。
2. **首版验收几个方向**：四个方向全要，还是首版只要 Windows↔Windows 和 Android↔Android，跨平台两个方向延后。全要的话得新写跨 runner 的验收，工作量明显更大。
3. **arm64 release 包的真实运行**：托管环境没有 arm64 Android 设备。是首版改为「arm64 包构建加静态校验、x86_64 模拟器真实运行」，还是等有真机。
4. **Ornova 依赖 SHA**：按「先合 Ornova，再重新固定、重跑、再合其余」的串行顺序走（多一到两轮云端），还是改 policy 允许依赖 SHA 与发布 SHA 分开登记。
5. **required checks**：合并前要不要把关键工作流设为 required。
6. **首版是否包含公网中继、注册表默认启用、长期续期、120Hz**：这几项现在都没有云端通过证据，其中公网中继需要你提供 VPS。建议明确写进首版「不包含」清单，否则「全部正常使用」的完成标准无法满足。
7. **合并与发布的授权**：四个 PR 目前都是草稿；G、I 两步需要你点头。
