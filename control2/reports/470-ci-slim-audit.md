# 470｜Chenova-Oreach 云端流水线精简审计

审计基线：`dev` / `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`，采样时与远端 `dev` 一致。本文是第一阶段的待批准清单。

## 总表

| 指标 | 结果 |
|---|---:|
| 工作流 / job 定义 / 步骤定义 | **17 / 54 / 407** |
| 工作流源码 | **4,127 行**；214 个 `run`，193 个步骤级 `uses` |
| 工作流直接引用的仓内脚本 | **132 个 / 19,876 行** |
| 建议整步删除 | **23 步**；另列命令级删减、放宽、条件去重，不计入 23 |
| 常规单轮耗时收益 | **估计 0–2 分钟**：已执行的纯封存、名单、mock 多为 0–4 秒/步；只有命中重复准备/上传时才接近上限。发布整包复核在样本没跑到，暂不估秒数 |
| 发布候选复用原生构建 | 已有合适原生包时，省去新跑生产者的等待；两个实测样本原生 jobs 齐备用 **33–41 分钟**，现有流程还等该 run 结束，样本整轮 **45–49 分钟** |
| 重叠触发去重 | Media Source 三个 job 约 **30 runner 分钟/次**；Tailnet 删一到两份副本约 **9–20 runner 分钟/次**。这些并行运行，不能等额算作墙钟收益 |

计数口径：YAML 矩阵不展开，3 个复用 job 计入 54，复用步骤只在定义文件计一次。脚本统计去重后的本仓路径，包含 `run`、action 的 `script`/`command`/`entrypoint`、`gradlew` 和 `unittest discover` 明示命中的文件；不把脚本传递依赖、内联脚本和业务源码重复计入。整步候选在下表及明细以 `D` 标识。

| `.github/workflows/` | job | 步骤 | 建议整删（基线步骤起始行） |
|---|---:|---:|---|
| `media-control2.yml` | 16 | 150 | **8**：L662、L724、L729、L763、L843、L922、L966、L1571 |
| `engine-control2.yml` | 5 | 56 | **5**：L71、L199、L233、L282、L320 |
| `release-media-control2.yml` | 5 | 8 | **3**：L62、L65、L92 |
| `windows-control2.yml` | 2 | 26 | **2**：L189、L265 |
| `android-control2.yml` | 3 | 29 | **2**：L250、L267 |
| `media-source-control2.yml` | 3 | 21 | **2**：L88、L111 |
| `stream-contract-control2.yml` | 1 | 7 | **1**：L54 |
| `desktop-input-kotlin-control2.yml` | 1 | 5 | 0 |
| `lock-refresh-control2.yml` | 1 | 6 | 0 |
| `media-transport-control2.yml` | 3 | 17 | 0 |
| `ocr-fixture-control2.yml` | 1 | 4 | 0 |
| `shared-ui-control2.yml` | 2 | 10 | 0 |
| `stream-manager-control2.yml` | 1 | 9 | 0 |
| `stream-platform-control2.yml` | 1 | 7 | 0 |
| `stream-tailnet-control2.yml` | 1 | 8 | 0 |
| `tunnel-control2.yml` | 4 | 23 | 0 |
| `virtual-display-control2.yml` | 4 | 21 | 0 |

## 优先十项

| 编号 | 建议 | 实际影响 |
|---|---|---|
| **P1** | 放宽发布 `producer.py` 的同源码 SHA/显式 attempt 门槛，复用 `dev` 上最近一组已成功构建的原生包 | 最大的发布等待收益；只改应用层时可直接进入候选打包，Windows/Android 仍编译当前引擎、应用并实测 |
| **P2** | 单个第三方依赖找不到许可文件时，记录包名、版本和可用声明，继续收集、打候选 | [一次发布](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792567756) 两格 Android 同时被 `asn1-rs-impl-0.2.0` 拦住；许可证、NOTICE 和对应源码仍进包 |
| **P3** | 把 Windows 的 `expanded lock` 审核和 dev 候选/S1 调试分开 | 发布候选、S1 真实运行各被挡 1 次。建议允许 dev 候选/S1 使用已实际构建的 bootstrap 包；正式晋级是否仍要求审核锁由辰林决定 |
| **P4** | 去掉 Stream Manager 的事后测试方法名单 | 7 次报红中 **1 次真实测试已绿、只败在名单**；另 6 次复报。实际 ACK 发送字节与捕获内容仍校验 |
| **P5** | 删除 Windows 正式 JUnit 名单、XML 计数以及 producer 绑定门禁 | 1 次上游暂存失败后的复报；保留完整 `:desktopApp:test`、JUnit/HTML 和真实双机入口 |
| **P6** | `package-cloud.py` 只生成 ZIP 和独立分发件，去前置全树及事后 CRC/SHA 复核 | 保留 EXE、APK、便携包和源码；先划清与 `promote.py` 的清单接口 |
| **P7** | 去掉 Android APK 的二次 SHA、源码绑定和事后方法名单，保留实际装包及测试 | 发布 smoke 去 L250；媒体流程从两份实际 APK、instrumentation 结论和原始日志接线。历史同名步骤的 3 次失败没证实为 hash 错误 |
| **P8** | 副屏默认 push/PR 只判构建；显式请求设备验收时才判真实设备 | **12 次**默认运行被标红；没有设备的运行显示跳过，官方签名、真安装、像素和恢复检查继续保留 |
| **P9** | 去掉自测核验器的 mock、无消费者的封存和重复 S1 复验 | 先删独立的发布归档 mock、扫描证据 mock、通用 hash 封装；把仍有价值的原始失败日志和真实断言留下 |
| **P10** | 相同事件下去重 Media Source 构建链和 Tailnet 控制测试 | 同一提交的两条 Sunshine 路径已实证；Tailnet 完整相同入口在重叠事件执行三次。保留独有 PR/手动覆盖和发布消费 |

## 最近 200 次：失败归因

2026-12-02 11:33（北京时间）读取 `gh run list -R chenming0v0/Chenova-Oreach --limit 200`，创建时间范围 06:53:49–11:33:12，首末 ID `46803397211` / `46764472886`。**87 成功、69 失败、42 取消、2 仍在跑**。读取了全部 200 个 run 的 latest-attempt jobs，API 无缺页或失败。下文次数按 69 个结论为 `failure` 的 run ID 去重：矩阵两格同因失败算一次，单独标明格数；上游失败后 `always()` 二次报红记为复报，不当作独立拦截。另有 4 个已取消 run 见到失败 job，未计入。历史临时工作流的步骤不冒充当前 17 个文件的步骤。`0` 表示样本未见该步骤失败，未被执行的步骤也可能是 0。

| 核对结果 | 证据 |
|---|---|
| Stream Manager 名单 **独立拦截 1 次**；另 6 次复报 | [46775485053](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46775485053/job/143099714081)：格式、真实 manager/contract 测试、ACK 回归步骤均成功，`ack-writer.log方法缺失、重复或多出` 导致红灯。另有 [46771726041](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46771726041/job/143086696800) 真实 Rust 测试失败的反例 |
| 发布 `expanded lock` 和单依赖许可，各独立拦截 **1 次**（同一 run） | [Windows job](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792567756/job/143158500356) 下载 producer、构建 tsnet 和 DLL、生成绑定后在资源暂存拒绝 bootstrap；[arm64](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792567756/job/143158502482)、[x86_64](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792567756/job/143158502591) 均在 APK 装配前因该 Cargo 许可项中止。Windows XML 和 release-gate 各复报 1 次，包和平台测试尚未跑完 |
| 同一 `expanded lock` 另挡住 **1 次 S1** | [46792896720 的 S1 runtime](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792896720/job/143173638452)；该轮 `media-windows-s1-build` 的 `stage.log` 指到 `bundles.py:29`。这是保留失败时 S1 构建日志的理由 |
| 副屏 **12 次**默认验收红灯 | helper 和 driver 在样本均成功；默认未请求 `device`。例如 [46794029960](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46794029960/job/143163935715) 的 `acceptance` 报 `actual installation, extension, pixels and restoration evidence required` |
| 媒体真实运行失败和复报要分开 | `android-scan` 实际步骤失败 4 次、封存复报 4 次，例 [ADB 未就绪](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46779059867/job/143128562339)；host-pair 的 APK 步骤 3 次伴随上游 Android 构建失败，例 [下载成功但 APK 步骤非零](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46779059867/job/143128562427)，没有摘要不符证据；[interactive 真实 Sunshine 端口占用/重启失败](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792896720/job/143173638427) 不是删 hash 能修的 |
| 保留真实失败 | Engine 普通 Linux Rust 测试 12 次、携票客户端 9 次；Shared UI 真编译/单测 9 次；传输 QUIC 真测试 2 次。Stream Platform 的复合步 2 次（每次 3 格）；[样本](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46775687169/job/143101700074) 明确有 fmt 和 FFI `cargo check` 失败。Stream Contract 的来源封存 1 次是 fmt 后复报；Tailnet 的格式/证据混合步 1 次经核实是 rustfmt |
| 临时分支经验，单独统计 | 非基线的 `Engine stream fixture concurrency` 中 Linux 名单 6 次、Windows 名单 2 次失败，均在本 job 已有失败之后，不能算当前 Engine 的独立门禁拦截 |

## 发布生产者：复用方案

`scripts/release_media/producer.py:29` 要求显式 run/attempt、同仓、同当前 `GITHUB_SHA`、正确工作流、已结束；`:47` 再查固定 jobs；`:62` 到 `:79` 对 artifact 名、SHA、API digest 和内容重新核验。没有把整轮 `conclusion=success` 当条件：实际使用的 `46783657259/1` 最终是 `cancelled`，但四份原生包和必需 jobs 已齐。另一个有齐备原生包的 [46792896720](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792896720) 整轮是 `failure`，原因包含后置真实用例。补看最近 35 条 `dev` Media Native 记录，没有整轮 `success`；若用整轮绿灯筛选，反而会选不到现成包。

1. 建议由 `release-media-control2` 为两平台选**同一个**最近可用的 `dev` Media Native run/attempt；Windows/Android 独立 dispatch 可共用选择逻辑，显式指定留给重现和原生更新。只认本仓、这个生产工作流、原生生产 job 的成功以及尚未过期的必要工件。选 `media-native-clients`、`media-windows-sunshine` 和 `media-ndk-{arm64-v8a,x86_64}`；不能只看文件名存在，Windows 客户端的包在同 job 真实测试之前上传，历史确有包存在但 job 失败。不要把 interactive、扫描等整轮结果拿来阻断候选构建；它们仍按自己的 CI/验收入口判定。选不到可用包，报出所缺的组件，不悄悄取另一个分支的包。
2. 接线要一起改：发布 policy 的必填 run、两个 reusable inputs、Windows L85/Android L72，及 `bundles.py:8`、`:18`、`:32`、`:49` 的二次同 SHA/lock；`materials.py:12` 用当前 checkout 的锁检查旧 producer 源码也会拒绝复用。按原生产物带的对应源码、许可和锁整套搬运，不用当前 checkout 的材料给旧二进制冒名。若保留轻量来源说明，写实际生产者信息即可；不能再要求它等于当前 app checkout。保留下载/安全解包、实际 ABI、APK/EXE 装配和真实运行结果。`promote.py` 共用 `validate_run`，须把候选取包逻辑和晋级逻辑分开，不能改一个共享函数后误放宽晋级。
3. **最适合只改应用层时复用。** 实际改动了原生客户端、Sunshine/NDK 构建输入或 ABI，验证该改动仍要走新原生构建。现有 `bundles.py:25` 还拒绝 bootstrap，而两个 expanded lock 输入默认为空，基线也没提交 expanded lock 文件；即使去掉同 SHA，Windows 仍会在这里失败。请确定 dev 候选/S1 与正式晋级分别采用什么锁政策。固定上游 SHA、从外网取包时的签名/固定依赖约束与这道候选政策是两件事。

## 逐文件清单

以下工作流文件均位于 `.github/workflows/`，脚本路径相对 `Chenova-Oreach`。无 `name` 的步骤以 action 与 artifact 名定位。`建议砍 D` 表示计入总表的整步项；`建议砍` 未标 D 表示只删子命令或重复核验逻辑。

### `release-media-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `policy` L48 `Require exact control2 branch and explicit run inputs` | 内联 Bash；保留 `dev/main`，候选 `build` 不再强制填 producer run；`promote` 保持显式输入，待晋级方案确认。Windows/Android 都依赖 policy 结论 | 建议放宽 P1 | 0 |
| `policy` L62 `actions/checkout@v4`；L65 `File and archive regression checks` | `tests/release_media/test_packaging.py`、`tests/release_media/test_android_archive.py` 以假目录/APK 测封存、旧 SHA/attempt、归档和装配 guard。删除这道必跑夹具门禁及仅为它服务的 checkout；真实装包/验签/smoke 走独立 jobs。仍保留的安全解包、装配功能可有测试，不必随门禁脚本全删 | 建议砍 D（2） | 各 0 |
| `windows` L71；`android` L79，可复用 jobs | 调用 `windows-control2.yml`、`android-control2.yml`，保留真实编译、打包、签名及测试；共用一组原生包输入 | 保留，联动 P1 | 见子工作流 |
| `release-gate` L92 `Keep unaccepted candidates out of formal distribution` | 内联 Python 重读 `needs` 并打印候选/待验信息，判已失败的子 jobs 再失败。没有消费者；删整个 job，原红灯由 Windows/Android/`policy` 保持，候选 artifact 名继续区分未验收包 | 建议砍 D | 1 复报，0 独立 |
| `promote` L119 `Verify immutable candidate bytes and complete production evidence`；L128 `actions/upload-artifact@v4` | `scripts/release_media/promote.py:13`、`:29` 与 `acceptance.py:10` 同时检查已验收候选字节、运行/证据谱系和实际功能门槛；再生成 `build/accepted-release` 给上传。当前 `media-control2.yml` **没有 `release-acceptance` job**，删整步会既丢复制动作也丢真正晋级门槛。见待拍板 | 拿不准 | 0，样本没有 promote |

### `windows-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `branch-policy` L41 `Require same-repository dev pull requests` | 内联 Bash；保留 `dev/main` 及同仓 `dev → main` 规则，Windows job 依赖它 | 保留 | 0 |
| `windows` L85 `Fetch strictly bound native producer` | `scripts/release_media/producer.py:42`；保留下载到 `build/release-incoming`，另改使用 `producer.json` 的 `windows-stage.py`/`bundles.py`/`windows.py`。L189 不再靠它验证 JUnit | 建议放宽 P1 | 0，观测的发布下载成功 |
| `windows` L97 `Install fixed tsnet C toolchain`；L101 `Build embedded tsnet and complete corresponding Go sources`；L113 `Prepare shared project Android SDK`；L118 `Prepare pinned toolchains and WiX 3`；L150 `Resolve native lockfile and build DLL` | `engine/native/tsnet/ci/windows_toolchain.py`、`scripts/release_media/tsnet.py`、Cargo/SDK/WiX 真工具链、DLL、Cargo metadata，供装配使用。可去 tsnet 同轮 Go 锁二次 hash（已 `-mod=readonly`），保留 Go 构建、依赖及源码；L149 工具 JSON 只有 L238 消费 | 保留，建议砍多余记录/复核 | 各 0 |
| `windows` L158 `Generate Kotlin from this DLL and stage resources` | `scripts/windows-stage.py:35` → `scripts/release_media/bundles.py:25`、`materials.py:96`。保留真实 UniFFI、源包、DLL/许可暂存；去包内 `verify_tree`、与当前 SHA/lock 的横向勾稽和逐成员重验。APK/EXE 共用的单依赖许可政策改为告警；bootstrap 拒绝见 P3 | 建议放宽 P1/P2/P3 | 1，expanded lock |
| `windows` L172 `Compile shared UI checks and collect JVM dependencies` | 同时跑 `control2SharedCheck` 和 `:desktopApp:stageJvmDependencies`，`scripts/windows-audit.py:21` 收集 JAR 许可。L179 的 `scripts/release_media/seal_windows.py` 重算资源清单；`windows_s1_build.py:59` 也调用。`desktopApp/build.gradle.kts:66` 要求非空 `release-media.json`，由 `windows-stage.py:54` 保留最小文件，去掉 `windows.py:61`、`:73` 的全目录 hash 和 S1 的对应读取；不能直接不生成。JVM 索引路径仍用于找许可文件 | 建议放宽 | 0 |
| `windows` L181 `Run formal Windows platform tests`；L199 `Upload formal Windows platform test evidence` | 真 Gradle `:desktopApp:test` 和原始 XML/HTML；保留测试失败非零。上传不需要 `gate.json`，缺失时只记诊断。既有条件跳过的两机媒体见真正云端入口，不把跳过当通过 | 保留 | 各 0，发布样本未到测试 |
| `windows` L189 `Require complete formal platform JUnit results` | `scripts/release_media/windows_platform_tests.py:11`、`:76`、`:103`、`:179`：硬名单 + 扫源码 `@Test` + XML 计数/方法、HTML、producer 身份。删后 L199 仍上传原始测试报告；`promote.py:38` 看 job 结论，不读 `gate.json`/`.md`。脚本无其它调用可随删 | 建议砍 D，P5 | 1 复报，0 独立 |
| `windows` L210 `Package EXE and self-contained application image`；L234 `Verify bundled runtime, real engine, relocation, UI and installer` | `scripts/windows-verify.py:34`、`:59`，`scripts/windows-audit.py:49`，`scripts/windows-smoke.ps1:18`、`:65`、`:91` 和 `scripts/release_media/windows_load.py:11`。保留 WiX 安装器、便携 ZIP、实际装卸、随包 JRE/DLL、原生导出、重定位与 UI。首轮 `image` 与 `package()` 重复，可删一次；三形态别逐文件重算资源 hash，保留实际 DLL/启动/安装检查。`oreach-host-build.json` 的 revision/接缝是运行输入，保留，不反复比 exe hash | 保留，建议砍重复子命令 | 各 0 |
| `windows` L238 `Seal verified deliverables` | `scripts/windows-verify.py:72` 重读 smoke/PE/安装 JSON 并生成 `build-info.json`、`release-candidate.json`、`SHA256SUMS`。先确认并将独有真实断言留在 smoke，再去哈希；L243 当前必须读 `SHA256SUMS`，晋级读候选清单，不能只删此步 | 建议放宽 P6 | 0，打包未到此处 |
| `windows` L243 `Archive complete cloud distribution`；L247 `Upload cloud release assets`；L255 `Upload verified Windows distribution` | `scripts/package-cloud.py:16` 先验 `SHA256SUMS`，封 ZIP 再 testzip/重算所有成员，最后复制独立 EXE/ZIP。保留真实压缩和必需文件；去首尾重复扫；L247 是晋级输入。L255 再传一套 `dist`，无仓内自动消费者，人工取用兼容需确认 | 建议放宽 P6；L255 拿不准 | 各 0 |
| `windows` L265 `Record failed-run summary`；L286 `Upload failed-run evidence` | 内联 PowerShell 把 Actions 已有 run/attempt/`steps` 复制进 `failed-run.json`，无人机器读取。删 L265；保留 jpackage/Gradle/安装原始失败日志，上传缺文件改 `warn`，避免早期失败后再报错 | L265 建议砍 D；L286 保留 | 各 0 |

### `android-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `branch-policy` L33 `Enforce control2 branch policy` | 内联 Bash，限制分支和同仓 PR；保留 `build → emulator-smoke` 的实际成功依赖 | 保留 | 0 |
| `build` L72 `Fetch strictly bound native producer`；L120 `Build current embedded tsnet and complete corresponding sources`；L122 `Resolve workspace lock and build native engine`；L139 `Validate generated production bindings and stage APK source assets` | `scripts/release_media/producer.py:42`、`bundles.py:49`、`tsnet.py:12`、`scripts/android-release-media.py:17`、`:29`、`scripts/release_media/materials.py:96`。去双重同 SHA/lock，缺单个许可告警；保留每 ABI 的 JNI/ELF 实体、真实 Kotlin 绑定、Cargo metadata、AGPL 及源码/notice。`scripts/release_media/android.init.gradle:3` 消费装配资产和测试源码 | 建议放宽 P1/P2 | L139 为 1（两格），其余 0 |
| `build` L92 `Require fixed preview signing credentials`；L113 `Install locked SDK and Rust tools`；L143 `Build signed arm64 release`；L152 `Build emulator app and instrumentation`；L204 `Remove temporary signing key` | keystore、真实 release R8/签名/SDK 及 debug/test APK 构建、两个 lint 和密钥清理都保留 | 保留 | 各 0，APK 构建未到 |
| `build` L157 `Verify final APK and collect distribution` | 保留 `apksigner`、16 KiB `zipalign`/ELF、最终 Manifest、R8/Provider 实体及两个 APK 的复制。`scripts/media/check_moonlight_apk.py:18`、`scripts/android-release-media.py:53`、`scripts/verify_android_apk.py:110` 的额外 CRC、资产 hash、同源/装载段指纹可拆；`candidate.py:7` 还产出对应源码 ZIP，不能整删。`androidApp/ci/record-build.py:11` 产生 `build-info.json`/`SHA256SUMS`，后两行读者须与 L192/L250/L267 一起厘清 | 建议放宽 P6/P7 | 0，样本未达 |
| `build` L192 `Archive complete release distribution`；L195 `Upload cloud release assets`；L212 `actions/upload-artifact@v4` → `media-android-candidate-*` | `scripts/package-cloud.py:16` 与 Windows 同改，保留 arm64 APK 与分发 ZIP；L195 供晋级。L212 的 debug artifact 为 L246 两份 APK 的硬依赖；只有 release 的重复整包上传可缩成失败诊断 | 建议放宽 P6 | 各 0 |
| `emulator-smoke` L250 `Check downloaded artifact hashes` | 内联 `sha256sum -c SHA256SUMS` 重验上游已打包目录；删后保留 L246 下载、L253 KVM 和 L258 真实 APK 安装。`SHA256SUMS` 可等打包和晋级都解绑后再停产 | 建议砍 D，P7 | 0，未运行到 smoke |
| `emulator-smoke` L258 `Run native and platform smoke on emulator`；L267 `Collect smoke evidence`；L276 `actions/upload-artifact@v4` → `media-android-smoke-api*` | 保留 API 24/37（4/16 KiB）的真设备命令与非空、非失败结果：`scripts/android-release-smoke.py:17`、`androidApp/ci/run-smoke.sh:5`、`tests/release_media/android/ReleaseNativeLoadTest.kt:14`。删 L267 的 `apk-build-info.json` 和 `record-smoke.py` 复封；L276 直接上传已写入 `dist` 的原始日志，缺件警告，晋级取 job 结论。原摘要可能在后置 native load 失败时仍写 success，退役后不再读取它 | L267 建议砍 D；其余保留 | 各 0 |

### `media-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `branch-policy` L57 `Require control2 branch`；`windows-wasapi-tone` L67 job | 保留校验；WASAPI job 没有 `needs: branch-policy`，其它 ref 手动 dispatch 时可在 policy 已失败后仍排到真回录。建议补依赖，算接线修正 | 保留 | 0 |
| `sources-and-sunshine` L61；`windows-native` L435 `Build fixed native clients and full source bundle`、L446 `Publish native bundle and actual dependency lock`、L471 `Build actual Windows host harness` | `media-source-control2.yml`、`scripts/media/windows_clients.py:59`、`windows_dependencies.py:390`。保留 Sunshine/客户端编译、官方签名、源码/许可、完整 ZIP、`media-native-clients`/`media-windows-sunshine` 和 `media-host-tools`；S1、interactive、发布消费这些文件 | 保留；触发去重见 P10 | 各 0 |
| `windows-wasapi-tone` L71 `Prepare failure-safe WASAPI artifact directory`、L88 `Create source-bound WASAPI evidence metadata`、L123 `Prepare the fixed signed Windows render endpoint`、L137 `Run ignored WASAPI stereo target-tone recording`、L151 `Validate WASAPI evidence and bind it to this run attempt`；L363 `actions/upload-artifact@v4` → `media-wasapi-tone` | `engine/host/windows/src/audio.rs:745` 真回录；保留输出目录、实际端点、退出码、左右声道/采样阈值。去 L88/L151 的提交、源码 hash、run 复核须同时调整上下游；有 `continue-on-error`，不能删成功/失败的实际传递。上传可只留原始诊断 | 建议放宽，真实部分保留 | 各 0 |
| `windows-native` L410 `Verify official signatures and reject tampered or untrusted payloads`、L416 `Check Moonlight configuration source, delivery and failure gates` | `tests/media/build/test_msys_signatures.py` 用官方包实测，保留验签；完全相同的夹具也跑于复用的 Source L178，可在等价入口去重。L416 的 `tests/media/windows-client/check_moonlight.py`、mode-probe 等混合真实生产接线、测试门禁自身的反例；去纯校验器反例，保留实际接线/产品行为 | 建议放宽 | L416 为 1（混合步），L410 为 0 |
| `windows-native` L454 `Same-source ABI, Moonlight configuration lifecycle and two real renderer rounds`；L463 `MSVC Rust loads actual UCRT64 DLLs and tests cached restart`；L495/L503/L514 真端点、WASAPI、SDL/Opus；L530 `Validate SDL audio results and bind the real endpoint to this run`；L576 `Validate stereo zero-volume renderer evidence` | `scripts/media/cloud_checks.py:46`、`scripts/media/hosted_desktop/prepare_audio.ps1:22`、`tests/media/windows/run_cloud.py:42`、`tests/media/protocol/run_restart_cloud.py`。去源/run/attempt/校验和的部分，保留实际 DLL、静音/可听声、帧、旧代清理与真实结果。L503/L514 等有软失败分支，L530/L576 不能直接整步删 | 建议放宽，真实部分保留 | L454 2；L463 1（同轮早已有失败）；L503 2；L530 1 复报；L576 3 复报 |
| `windows-native` L662 `Seal SDL real-audio evidence` | `scripts/media/seal_artifact.py:16` 只写 BUILD-INFO/目录校验和。L671 留实际音频诊断，早期无日志用 `warn`；不会影响 L530 的真实判定 | 建议砍 D | 0 |
| `windows-native` L407 `Record actual hosted desktop and audio session`、L679 `Seal hosted evidence and diagnostics`、L687 `actions/upload-artifact@v4` → `media-hosted-evidence`；L655/L671 另外两份音频上传 | 审计没找到会读取外层校验和的运行消费者，但产物含 DLL probe、真实音频诊断和失败时 MSYS2 锁/签名日志。可精简成功上传，保留失败诊断；L702 `media-host-tools` 的两个 EXE 仍要上传 | 拿不准：原始诊断取用方 | 各 0 |
| `kotlin` L719 `Compile actual desktop media Kotlin module`；L724 `Seal Kotlin evidence`；L729 `actions/upload-artifact@v4` → `media-kotlin` | `tests/media/windows-client/kotlin/build.gradle.kts` 真编译保留；`seal_artifact.py` 封存+上传只复制 `tee` 已在 Actions 日志的内容，无消费者 | L724/L729 建议砍 D（2）；L719 保留 | L719 为 1；其余 0 |
| `moonlight-source-check` L748 `Verify PiP orchestration and existing volume gates`、L755 `Verify original Moonlight sources and production JNI wiring`、L763 `actions/upload-artifact@v4` → `moonlight-source-check` | `tests/media/android-client/check_sources.py`、`check_moonlight.py`、`test_output_observation.py`、`tests/media/app/android/test_{pip,volume}_*.py` 混有生产 API/接线与证据解析。可收窄 mock；L763 无消费者，可删。L769 的 `needs` 仍保证源接线先检查 | L763 建议砍 D；其余建议放宽 | 各 0 |
| `android-dependencies` L791 `Build fixed NDK host, client, protocol and ABI executables`、L797/L803 两个 artifact；`android-abi` L826 `Verify and stage native bundle`、L833 `Load real host and protocol libraries on AVD`、L843 `Seal actual ABI result` | `scripts/media/android_dependencies.py:62`、`android_stage.py`、`android_runtime.py:13`。双 ABI 编译及对应源码、两套产物、AVD 真实加载/ABI 验证保留。L843 外层 seal 无消费者，L848 留原始运行报告；L803 原生失败日志保留 | L843 建议砍 D；其余保留 | 各 0 |
| `android-client` L875 `Verify and stage same-run native libraries and fixtures`、L887 `Verify configuration source and evidence rejection gates`、L896 `Record source-counted media configuration tests before build`、L898 `Build actual engine and generate Kotlin bindings`、L900 `Bind media configuration source to actual APK and JNI bytes`、L902 `Bind scan APKs to this source and run attempt`、L909 `Real MediaCodec Surface AudioTrack and input mapper cases` | `scripts/media/android_stage.py`、`android_app.sh`、`tests/media/android-client/instrumentation_contract.py:150`、`cloud_scan.py`、`cloud_instrumentation.sh:159`。保留真实编译、AVD、MediaCodec/Surface/AudioTrack/input 与实际 instrumentation 失败判定。L896 的 `media-source.json` 给 L900，`media-apks.json` 给 L909 和 host-pair；L902 的 `scan-apks.json` 给 scan。去来源 SHA、JNI 字节、逐方法清单/夹具时消费者一起改用实际 APK 路径和测试结论，不能先删生产方 | 建议放宽 P7/P9；L898/L909 真实部分保留 | L898 为 3；其余 0 |
| `android-client` L922 `Seal actual client result`、L927 `actions/upload-artifact@v4` → `media-android-client` | 去 `seal_artifact.py` 外层封存。L927 必留两份原相对路径 APK、`build/media-app-logs/scan-apks.json` 和 `build/media-evidence/android-client/media-apks.json`，直至 P7 迁移两个消费者；保留 `always()` 供收集上游失败诊断 | L922 建议砍 D；L927 保留 | 各 0 |
| `android-scan` L944 `Prepare failure-safe scan evidence`、L966 `Verify scan result rejection gates`、L982 `Run source-counted scan cases with real Picker and emulated camera`、L994 `Seal scan result including startup and collection failures`、L999 上传 | L966 `tests/media/android-client/test_scan_evidence.py` 对假结果/证据门禁做反例，不产运行输入，可删。`cloud_scan.py:171` / `scan_contract.py` 的 L982/L994 混合真实 AVD、Picker、摄像头、5 类运行和设备退出判定；保留实际失败和原始诊断，去 run/文件摘要与逐方法名单。L944 仍给 `SCAN_EVIDENCE` | L966 建议砍 D；其它建议放宽，真实保留 | L982 4；L994 4 复报；其余 0 |
| `android-host-pair` L1033 `Check readiness and cleanup with pure Python responses`、L1041 `Verify same-run Android APKs and record their hashes`、L1088 `Preserve and verify configuration APK producer and source manifest` | `tests/media/android-host/test_device_readiness_cold_boot.py`、`test_host_pair_cleanup.py`、`tests/media/app/android/stream_suite.py:37`。L1041 前置必须有两个 APK 并设置 `HOST_PAIR_APP_APK`/`HOST_PAIR_TEST_APK`；删 hash/源身份，不删路径设置。L1088 的 `producer-media-apks.json`/`stream-source.json`/`current-stream-source.json` 由后段读取，清掉同源复查须改 `stream_suite`。L1033 的部分真防资源残留/隐私，不为证据 mock 整删 | 建议放宽 P7/P9 | L1041 为 3（上游未交齐两份 APK，未证实是 hash）；其余 0 |
| `android-host-pair` L1131 `Run real Android host and client system tests on two AVDs`；L1415 `Verify emulator exit and stable evidence before audit`；L1419 `Stop Onexus and remove private temporary state`；L1425 `Audit Android evidence for account secrets and private files`；L1431 `Clear ephemeral Onexus job environment`；L1439 `Seal Android host-pair evidence`、L1445 `media-android-host-pair` 上传 | `tests/media/app/android/cloud_pair.py`、`stream_suite.py`、`onexus_ephemeral.py:537`、`scripts/media/android_host_pair_cleanup.py:195`。保留双 AVD 真实 13+7 轮、生产用例结果、清理与脱敏；L1415 可去单纯的日志稳定/重复 hash，不去残留进程、端口检查。L1425 的 `upload_safe` 控制 L1445；不要因为名字叫 audit 就砍隐私边界。L1439 只封存可拆，但 L1033 的 mock 在 `test_host_pair_cleanup.py:286` 锁了此接线，须同步移除无意义断言 | 建议放宽，真实部分保留 | L1131 1；L1415 4 复报；L1425 1 复报；其余 0 |
| `windows-s1-runtime` L1509 `Preserve original ACK regressions and check pair orchestration`；L1517 `Build same-SHA Engine, bindings and complete S1 JVM runtime once`；L1521 runtime 上传；L1529 `media-windows-s1-build` 上传 | `scripts/media/windows_s1_build.py:37`、`windows_s1_bundle.py:55`。去 L1511 的重复证据 mock（必经 L429 已执行）；保留真实编译、JVM classpath、工具 EXE 和 stage，L1557 读取 runtime，`runtime.json` 的 `main_class`/`classpath` 是真输入，去它的文件 hash/producer 绑定字段不去文件本身。构建用到 `cargo-metadata.json`、`classpath.json`；保留 L1529 失败时上传 | 建议放宽 P3/P9 | L1517 为 1（expanded lock）；其余 0 |
| `windows-s1` L1561 `Prepare actual Windows S1 desktop and signed audio`、L1566 `Run real two-JVM QUIC loopback S1 with production input and raw ACK`、L1571 `Require complete same-run two-JVM S1 evidence`、L1580 上传 | `scripts/media/hosted_desktop/prepare.py`、`tests/media/windows-host/hosted_pair.py:127`。`run` 已在同流程执行完整验证并非零失败，L1571 再跑同一个 verifier；删它不改变两 JVM 实跑、生产输入/ACK、清理和总门禁结论。原始 S1 诊断可继续下载 | L1571 建议砍 D；其余保留 | 各 0，S1 受 runtime 阻断 |
| `interactive-resource` L1596 `id: check`；`interactive` L1646 `Verify same-SHA bundles and stage controlled Sunshine`、L1650 `Prepare actual hosted desktop, signed audio and pinned OCR` | `scripts/media/prepare_interactive.py:34`、`hosted_desktop/prepare.py`。删外层同 SHA/全树 hash，不删 host 工件、Sunshine/JAR 资源目录和真实工具准备；`ready`、`tooling-manifest.json`/`preparation.json`/`render-endpoints.json` 有真实消费者 | 建议放宽 | 各 0 |
| `interactive` L1658 `Run real pairing, 30-second video/audio, OCR, OS input and release`、L1666 `Run real HTTPS cached pairing and two native restarts`、L1674 `Require exact cached restart checks and same-run evidence`、L1691 `Validate full interactive evidence and source/run binding` | `scripts/media/cloud_interactive.py:24`、`tests/media/protocol/cached_restart_cloud.py:51`。保留真实画面/音频/输入和两次重启。去逐文件 hash/来源/测试名字前须让实际失败直接传到 job；当前两个 `continue-on-error` 靠 L1674/L1691 传递。L1683 上传是排查原始重启日志入口，也被 `test_restart_cloud.py:98` 检查；L1733 供新 OCR 夹具人工提取 | 建议放宽，真实部分保留 | L1674 为 1，实际重启失败；L1691 同次复报 |
| `windows-media-gate` L1748 `Report actual native and interactive results` | 内联 Python 遍历 `needs`。失败由真实 jobs 继续判定；用户显式 `interactive=false` 目前也因 skipped 返回非零，建议只对已请求的 case 判失败，把未请求的写成跳过 | 建议放宽 | 4 复报、0 证实为仅可选跳过 |

### `engine-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `branch-policy` L27 `Validate control2 source` | 同仓 `dev → main` 及 push/dispatch 规则；Linux 和携票 job 按它接线 | 保留 | 0 |
| `linux` L59 `Bootstrap lock only when absent`；L71 `Save exact lock for this build`；`windows` L233、`android` L320 两个 `actions/download-artifact@v4` → `engine-control2-lock` | 基线已提交 `engine/Cargo.lock`，三个 jobs 默认检出同一事件提交。建议去缺锁自动生成回退、改用 checkout 锁与 `--locked`；用 `engine/ci/check_transport_lock.py:116` 保留固定依赖版本/来源，L70 metadata 给 L211 装包；不去 `needs` 或 Windows 下载 Linux bindings 的另一份 artifact | L71/L233/L320 建议砍 D（3，成组）；L59 放宽 | 各 0 |
| `linux` L77 `Static checks`；L81 `Verify shared media contract and native ABI` | `engine/ci/check_static.py:14` 扫编码、配置、SPDX、vendor 字节；只收窄重复文件清单/摘要，保留 fmt 和锁住的上游输入。L85/L86/L88 单独 `generate_* --check` 已被 `engine/media-api/tools/check_contract.py:19`/`check_stream_contract.py:11` 包含；保留 schema、C/Rust ABI、真实 C11/C++17 编译 | 建议放宽；重复命令建议砍 | L77 为 4（日志均指向 fmt）；L81 为 0 |
| `linux` L100 `Verify pinned relay backend contract`；L111 `Real HTTPS and UDP relay lifecycle`；L150 `Real UDP lifecycle and HTTPS integration`；L175 `Clippy`；L177 `Real HTTPS registration and approved peer connection`；L179 `Preserve control-plane integration evidence` | `engine/core/tests/relay/run_cloud.py:149`、`test_run_cloud.py:27`、`engine/ci/control_plane_e2e.py:155`。L100 的固定 SHA/步骤形状 mock 和真正隔离负例可分，固定 Onexus、真实 UDP/HTTPS、`cargo test` 与 lint 保留。`control_plane_e2e_evidence.py:17` 的精确 log 名单可收窄，但指定忽略测试应确实执行；`engine-control-plane-validation` 有已知人工排障消费者 | 建议放宽 L100/事后名单；真实部分保留 | L150 12；其余 0 |
| `linux` L188–198 release/bindgen/`Load actual cdylib through generated UniFFI in two processes`、L209 `Stage dist`；`windows` L264–281 DLL/绑定/加载/跨目标对比、L291 `Stage dist`；`android` L324–349 NDK、arm64 库、绑定、ELF、dist | `engine/ci/ffi_smoke.py:25`、`stage.py:25`、`check_elf.py:6`。保留真实平台产物、双进程/DLL 装载与跨目标绑定对照、每平台 metadata 和源码许可。Linux L193 的 Android binding 没消费者，Android 已自生成；L334 的目标外 `jniLibs` 副本可去，后段取 `target/`。`stage.py` 哈希是记录，未见发布流程下载这三份 dist | 保留；两条旁路建议放宽 | 各 0 |
| `linux` L199 `Save standard transport evidence`；`windows` L282 `Save Windows transport evidence` | 重复上传普通 stdout/FFI 日志和 metadata；无人自动消费。删两步后可简化对应 `tee` 与 `cargo tree` 副本，留控制台、失败码；打包用 metadata 仍产出，不影响真实联调单独归档 | 建议砍 D（2） | 各 0 |
| `windows` L239 `Windows real UDP and HTTPS tests`；`ticketed-punch` L371 `Verify ticketed orchestration and evidence regressions`、L387 `Build actual Oreach client integration binary`、L392 `Actual ticketed clients and same socket QUIC authorization`、L402 `Preserve redacted ticketed client evidence` | `tests/transport/test_ticketed_punch.py` 混合自证和真正脱敏/清理负例，拆掉前者；`ticketed_punch_run.py:37` 的 `ticketed-build.jsonl` 用于定位真实可执行文件，不是可删账本。保留 Onexus signer/服务、实际套接字联调、去敏证据 | 保留；mock 子项建议放宽 | L392 为 9；其余 0 |
| `linux` L155–173 / `windows` L244–262 中的显式 `oreach-core` targets | 16 个 target 是 `cargo test` 的真实选择器，不是事后测试名单。8 个只有 ignored；专门入口实际跑其中 7 个，移出会损失 Windows 编译覆盖；`control_plane_tailscale` 尚未找到相同真实入口 | 拿不准：哪些编译覆盖可收窄 | 计入所属真实测试步，不单算 |

### `lock-refresh-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `lock` L21 `Validate branch`、L33 `Resolve workspace members and preserve fixed transport`、L53 `Upload lock for review before committing` | `engine/ci/check_transport_lock.py` 与 `cargo update --workspace` 真实生成候选锁，人工取 `Cargo.lock`/diff/metadata 审核后提交；不自动提供给 Engine。只建议将 L42–43 的 fmt 修复 diff 和相关摘要改按需生成，不动正式 Engine fmt。可保留审核下载件 | 建议放宽，其余保留 | 各 0 |

### `media-source-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `source-license` L61 `Enforce control2 branch policy`；L80 `Static archive and patch regressions` | 保留同仓分支策略；`tests/media/build/test_foundation.py`、`test_integration.py`、`test_cloud_fixes.py`、`test_spdx_coverage.py` 混合实际源码/许可和归档门禁夹具，保留实际补丁和对应源码覆盖。L87 `scripts/media/jcodec_sources.py` 只查 metadata，L86 `test_jcodec_sources.py:52` 已执行同校验，可去该命令 | 建议放宽 | 各 0 |
| `source-license` L88 `Fetch immutable source trees and licenses`；L90 `Package full corresponding sources`；L92 `Upload source and license evidence` | `scripts/media/fetch_sources.py:197` 的 `--verify --locked` 只解析；`scripts/media/package_sources.py:143` 已用同锁/路径自行 fetch + verify。删 L88，L90 仍会首次下载/解包，不把 L88 的 62 秒中位数全算节省。真正源码、许可、SPDX/归档和上传保留 | L88 建议砍 D；其余保留 | 各 0 |
| `protocol-mtu` L111 `Verify packet source and capture evidence rejection`；L115 `Measure actual fixed Opus and ENet packet limits`；L122 `Preserve actual MTU measurements on success or failure` | L111 的 `tests/media/protocol/mtu/test_evidence.py` / `test_source_evidence.py` 只测证据解析负例；第二条调用没主入口、已被第一条导入。去 gate，不去 `scripts/media/protocol_mtu.py:13` / `tests/media/protocol/mtu/run_cloud.py:32` 的真实 CTest、固定输入和测量日志。Media Transport L84 还有同一 mock 调用，若退役文件也要删它 | L111 建议砍 D；其余保留 | L115 独立工作流 2、Native 复用内 1；其余 0 |
| `windows-sunshine` L178 `Verify official signatures and reject tampered or untrusted payloads`、L183 `Build, audit, and package Sunshine`、L194 `Upload complete Windows bundle including hidden files`、L202 `Preserve real signature regression evidence`、L209 `Preserve failed-run build diagnostics` | `tests/media/build/test_msys_signatures.py:26`、`scripts/media/windows_sunshine.py:85`、`windows_dependencies.py:341`。真实官方包验签、SAL/PE、编译、对应源码及实际依赖照留；L202 不是构建输入。`media-windows-sunshine` 必须保留，S1/interactive/发布依赖。单改 L22–34 重叠 push 调度即可避免三 job 重跑，保留独有 PR/dispatch 和未覆盖路径 | 保留；去重调度 P10 | 各 0 |

### `media-transport-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `branch-policy` L32 `Require dev/main and same-repository dev to main PR`；`transport` L57/L63 两个 checkout、L79 `Check static ABI and cloud contracts` | 保留分支、固定 Ornova 输入和真实 ABI/C/Go/Rust 接线。`tests/media/transport/static_check.py:23` 里固化 workflow/名字的断言，L83/L84 `test_cloud_evidence.py`/`test_evidence.py` 测门禁本身，可按保留的真实抓包入口收窄 | 建议放宽 P9；分支/ABI 保留 | 各 0 |
| `transport` L85 `Run complete real transport suite`、L92 `Archive sources, locks, BUILD-INFO, logs and SHA256` | `tests/media/transport/run_cloud.py:103`、`:121`、`:207`。Rust、真实 QUIC/PMTU、Go race/ABI 和 Tailnet FIN/授权保留。`production-sources.json`/源码包只供取证，不进 Rust 构建；`tests/media/protocol/mtu/check_capture.py:23` 若仍需要同轮抓包材料，移到真正抓包入口。原始 evidence 给 L100 及人工消费 | 保留真实部分；取证部分拿不准 | QUIC 2；归档 0 |
| `transport` L100 `Package successful transport record for Release`、L116 `Upload transport Release asset` | 内联脚本把 L92 同一 evidence 再压缩上传，不调用 Release API。若同意人工改读原始 artifact 可整删 2 步；历史 `control2/reports/438-production-packet-bounds.md:35` 有读取内层 ZIP 的流程 | 拿不准：交付格式 | 各 0 |
| `tailnet-consent` L124 job；L131/L135/L138 三个 action，L142 `Install fixed Rust toolchain`，L144 `Validate actual Tailnet consent and revocable media leases`，L149 上传 | `tests/media/transport/tailnet_media_cloud.py:115` 是真实测试，但 `transport (tailnet)` 的 `run_cloud.py:207` 已运行同样脚本/过滤，并留在该 route 的 `tailnet-media-consent/`；共同事件还有 `stream-tailnet-control2`。可整删这 6 步，前提是接受主 route 早败时没有同轮独立诊断、把人工 artifact 引用切过去 | 建议放宽：P10 条件去重 | 各 0 |

### `ocr-fixture-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `fixed-artifact` L34 `Compare default PSM 3 and sparse PSM 11 on the original BMP`；L42 `Preserve original fixture and both OCR diagnostics` | `tests/media/windows-client/ocr_fixture_source.py:43`、`:139` 从固定旧 run/attempt/API digest/整包取 BMP；`ocr_fixture_probe.py:56`、`:109` 实跑 Tesseract 两档并对固定文本断言。建议把已审定 BMP/期望文本作为长期夹具，继续跑真实 OCR；旧附件 API 显示未过期，预计北京时间 2027-01-01 05:29 到期，过期后现逻辑先于 OCR 中断。原始对照报告有人取用 | 建议放宽输入；真实 OCR/报告保留 | 0，样本没有此工作流 |

### `shared-ui-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `branch-policy` L18 `Enforce isolated branch policy`；`shared-ui` L42 `Verify prototype geometry and source assets`、L56 `Compile shared UI and run state tests`、L58 `Upload actual shared test results` | 保留同仓分支、几何/原型检查、真正的 `:app:desktopTest`、可下载 XML/HTML。`scripts/ui/prototype_glyphs.py` L44 默认不写文件，L45 `scripts/ui/test_prototype_assets.py:92` 覆盖同源资产/生成字节比对；可去前一条。Windows 发布也跑 `control2SharedCheck`，但没有 Shared UI 的常规 push/PR 触发，不能直接删现有工作流 | L44 建议砍；其它保留 | L42 为 2（未归到 L44 的独立失败）；L56 为 9；其它 0 |

### `desktop-input-kotlin-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `input-kotlin` L31 `Require exact allowed branch`；L45 `Compile actual client and shared sources and execute ten formal methods`；L48 `Preserve exact source, full command logs and JUnit XML` | 保留分支检查和独立 Xvfb Gradle `clean test`。`tests/media/windows-client/kotlin/cloud_run.py:56`、`input_evidence.py:79` 另比 checkout/blob、两份 XML 的 8+2 方法、工具版本与 hash；删事后身份/硬名单，上传仍可读真实 XML/HTML，去纯证据文件。Windows 正式发布的同 10 方法存在，但无这条路径触发/runner，保留快速入口 | 建议放宽，真实部分保留 | 各 0 |

### `stream-contract-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `contract` L37 `Verify both contract generations and formatting`；L46 `Execute original and stream v2 Rust contracts` | 保留 `cargo fmt`、真实 `cargo test -p oreach-media-api --all-targets` 及 schema/布局。L41、L42、L44 的单独生成物检查被 L43/L45 的 `engine/media-api/tools/check_contract.py:19`、`check_stream_contract.py:11` 重跑，可直接去三条；Engine 常规有覆盖，但不能替代独立 dispatch | 建议砍三条命令；其余保留 | L37 为 1（fmt），L46 为 0 |
| `contract` L54 `Bind exact source and preserve actual test results`；L59 `Preserve contract evidence including failures` | `engine/media-api/tools/cloud_contract_evidence.py:42` 核 hosted、来源摘要、真实日志名单和零 ignored；生成 `result.json`/`manifest.json`。建议整删 L54，直接让 L46 的 Cargo 结果决定状态，L59 留原始日志；旧人工说明 `control2/reports/409-stream-contract-cloud-check.md:17` 改按 log 判读，`id: tests` 可去 | L54 建议砍 D；L59 保留 | L54 为 1 复报，0 独立；L59 为 0 |

### `stream-manager-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `manager` L25 `Require approved source branch`；L37 `Verify committed format and source`；L64 `Run actual stream contract and manager tests`；L71 `Run authenticated ACK capture and failure regressions` | `engine/ci/check_static.py`、`tests/media/manager/check_static.py:29`、真实 Cargo/ACK 采集（默认关闭、实际采集、打开/写入失败），保留格式、行为/ABI 和退出码。L89 Python 证据反例和 Media L429/L1511 有重复，可去重复的自证；真实 ACK 和专用分支覆盖没有完全等价替代 | 保留真实部分；建议放宽 mock/重复来源 | L37 为 5（fmt），L64 为 1；其它 0 |
| `manager` L90 `Bind source and exact executed methods`；L93 `Upload actual results and failure diagnostics` | `tests/media/manager/cloud_stream_evidence.py:49` 重读六份日志的准确方法/计数、来源；`:79`–`:100` 还对真实捕获流和 `.sent.bin` 作跨语言比对。去方法清单和重复 hash，不整删 L90；保留真实字节校验，L93 留原始诊断，不必依赖旧账本 | 建议放宽 P4 | L90 为 7＝1 独立＋6 复报；L93 为 0 |

### `stream-platform-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `platform` L34 `Require exact integration branch`；L61 `Check exact source and platform Rust`；L64 `actions/upload-artifact` | `scripts/media/stream_platform_cloud.py:50` 查 git clean/blob、fmt 后做三目标真实 `oreach-ffi --all-targets`；`:90` 另外核 Windows 8+4 方法输出。去重复 Git 来源记录和测试名字校验，保留三目标、fmt、Windows lifecycle/单测与实用失败补丁；`native_loading --no-run` 只有编译覆盖，Media 另有实载；双 Android ABI 覆盖不同，不整删。归档只留命令日志/失败补丁 | 建议放宽，真实部分保留 | L61 为 2（每次 3 格，样本见真实 fmt/FFI 失败）；其余 0 |

### `stream-tailnet-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `tailnet-stream` L34 `Require approved source branch`；L62 `Verify evidence rules and committed format`；L83 `Run real dual tsnet approval and nine-stage stream revocation`；L88 `Archive actual results and failure diagnostics` | L67 `tests/media/transport/test_tailnet_stream_evidence.py:23` 只测 evidence 名单/Git blob 等，可与真实 fmt 分开；`tailnet_media_cloud.py:124` 真编译/起双 tsnet、测批准、撤销和清理，但 `tailnet_stream_evidence.py` 又按日志名单/阶段重验。保留真实 Rust 终态、真实测试和日志。合并共同触发前保留手动/专用分支；整删 YAML 会让 `tailnet_stream_evidence.py:16` 的固定文件清单连同其它调用一起失败 | 建议放宽 P9/P10 | L62 为 1（fmt），L83 为 1（混合步）；其余 0 |

### `tunnel-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `branch-policy` L28 `Require supported branch and same-repository PR`；`linux-tests` L57 `Verify formatting and fixed dependencies`、L63 `Official testcontrol and two embedded nodes with race checks`、L68 `Build and verify C ABI`、L72 `Validate isolated Rust wrapper against actual library` | `engine/native/tsnet/ci/static_check.py:25`、`smoke_abi.py:9`、`prepare_rust.py`：固定工具、gofmt、Go 双节点 race、SO 实际装载和独立 Rust wrapper 功能保留；只考虑收窄检查 workflow 文本的静态项。Media Transport 有部分 Go/race 重叠，但 PR 取 head 而本入口默认取 merge commit，且无这组独立 Rust wrapper | 保留；静态接线可放宽 | 各 0 |
| `windows-x64` L102 `Install verified LLVM-MinGW 20240619`、L104 `Build c-shared DLL using MinGW C ABI`、L110 `Verify MSVC Rust loads MinGW C ABI`；`android-arm64` L136–153 NDK/16 KiB ELF/Rust 适配器 | `engine/native/tsnet/ci/windows_toolchain.py`、`smoke_abi.py`、`check_elf.py`：校验外来工具链、真实 Windows ABI 加载、真正 arm64 构建和布局，保留 | 保留 | 各 0 |
| `linux-tests` L78 `Package source, licenses and checksum evidence`；`windows-x64` L116、`android-arm64` L154 `Package source and licenses` | `engine/native/tsnet/ci/package.py:14` 生产二进制随附头文件、许可和源码；保留交付，附带摘要无发现后续机器复核。若要停产摘要脚本文件超出本次阶段二编辑范围 | 保留交付；摘要可选 | 各 0 |

### `virtual-display-control2.yml`

| Job / 行 / 精确步骤 | 脚本、实际检查与删改影响 | 分类 | 失败 |
|---|---|---|---|
| `helper` L33 `Prepare complete fixed source and original official package`、L36 `Build standalone native helper and desktop pixel fixture`、L39 `Seal evidence including failures`、L43 `Preserve helper, source, license and logs` | `virtual-display/ci/inputs.py:82`、`build.ps1:9`、`seal.py:8`。真 helper/像素 EXE、`run.json` 给 device；源码/官方包准备与 driver 重叠，若缩减须由 driver 承接对应源码并保留 `run.json`。helper 的同名 hash 清单亦是正式运行时入口约定（`engine/ffi/src/virtual_display/mod.rs:76` 读签名后 EXE 的 hash），本轮不删 | 保留；准备重复可放宽 | 各 0 |
| `driver` L60 `Prepare complete fixed source and original official package`、L63 `Build upstream driver without signing`、L66 `Verify official signature and catalog even after reconstruction failure`、L70 `Seal evidence including failures`、L74 `Preserve unsigned build, official package, signatures and complete source` | `virtual-display/ci/{inputs.py,build.ps1,verify-package.ps1,seal.py}`。保留官方包/证书验签、真实重建/许可，device 用官方包而不装未签重建件。L70 全树表在线不读，但副屏离线复核 `.local/control2-ci/cloud169/verify_report.py:45` 读取 | L70 拿不准；其余保留 | 各 0 |
| `device` L102 `Install signed package and test actual desktop lifecycle`；L109 `Seal actual device evidence`；L113 `Preserve actual installation and desktop evidence` | `virtual-display/ci/install-test.ps1:14`、`virtual-display/tests/device_e2e.py:74` 实际安装、扩展、读屏像素、恢复/卸载。`seal.py` 的 L109 全树表未被在线验收消费，但离线同上；L113 的 device JSON、日志、BMP 必留 | L109 拿不准；其余保留 | 各 0，默认设备未启用 |
| `acceptance` L133 `Require actual device evidence for acceptance`；L141 上传 | `virtual-display/ci/acceptance.py:10` 核真设备、签名、生命周期、像素，同时复核同轮身份及 evidence hash。默认不跑 device 时仍红；建议仅在显式请求时判设备验收，对默认构建保持独立状态；没有设备不能宣布通过。L141 跟随设备验收保留其结果 | 建议放宽 P8 | **12** 默认触发被挡 |

## 重复执行与待拍板

- **Media Source**：同 SHA `1013d4b06de4` 的 [Native 复用](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792896720) 和 [Source 独立 push](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792896452) 已分开执行同三个 jobs；`6568d4576dcd` 也有同样两条。保留 Native 内部 `workflow_call`，仅收窄 Source 的重叠 `push` 路径，保留独立 PR、手动及 Native 不覆盖的路径。成功 `dev` 独立 job 用时中位数：Sunshine 26.2、源码许可 2.7、MTU 1.1 分钟。相同的官方签名回归在 Native 客户端和复用 Sunshine 各跑一次，若继续去重，要保证独立 Source PR/dispatch 仍覆盖及真实构建下载依旧验签。
- **Tailnet**：`transport (tailnet)` 内嵌、`tailnet-consent`、`stream-tailnet` 在共同触发的 `dev/main` push 和同仓 PR（head SHA）跑同一入口。成功 `dev` 的后两者 job 中位数 9.4 / 10.5 分钟。建议让重叠的自动事件只运行一份、保留 route 发布产物以及需要的独立手动定位入口。若还保留 `codex/stream-tailnet-cloud` 入口，不因去重而丢掉。其它重叠如 Engine/Stream Contract、Windows/Shared UI、Windows/桌面输入、Tunnel/Transport 的平台/PR ref/触发不同，不建议整删。
- **拿不准：晋级的最小契约。** `promote.py:35` 要求尚未接入的 `release-acceptance`；`acceptance.py:26` 真正要验四向画/声/输入、API24/37、arm64 R8、资源回收/Tailnet 和副屏。请决定阶段二是否保留当前晋级入口待真实验收接通，或者先退下失效的 `promote` 入口。若保留，建议只以实际通过的候选 artifact 为交接，复用已验收原字节；不要为了去 hash 而让另一个未跑验收的包直接变正式发布。对应源码/许可仍随候选一起交付。
- **拿不准：Windows 审核锁与分发。** 建议在 dev 候选/S1 放宽，在正式晋级是否继续要求审核过的 `expanded lock` 由辰林定；日常候选缺单份依赖许可告警继续，但固定上游的签名、真实许可和 GPL/AGPL 对应源码收集照旧。
- **拿不准：人工交付格式。** Windows/Android 重复的 `dist` 副本、成功 Transport 内层 ZIP、媒体成功诊断、VDD 离线 `asset-hashes.json` 都没有普通 CI 的自动运行依赖，但部分有已知人工用途。默认先去重复核验，保留对真实故障有用的原始日志，并把可退役的旧格式单列；`main` 可见的必需状态检查是 `branch-policy`，没有上述 job 名。
- **分支和编辑范围。** 保留现有 branch-policy。基线并不全是 `dev/main`：桌面输入、Stream Manager/Platform/Tailnet 有 `codex/*` 特例，Media Transport 还允许一次手动特例；是否同步退役单独决定。阶段二只动 `.github/workflows/`、`scripts/`、`tests/`；即便某些 `engine/ci/`、`androidApp/ci/`、`virtual-display/ci/` 脚本失去引用，也不在未批准扩大范围时删文件或改生产代码。

阶段一验证：在固定 Git 快照用 Python 解析全部 YAML、复核 `needs`、候选步骤、跨阶段工件与脚本消费者；GitHub 只读取运行和诊断。下一步按辰林批准的编号/步骤处理；当前主工作区未修改。
