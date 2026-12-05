# 470｜Chenova-Oreach CI 精简交付

## 实施方案

1. 从 `origin/dev` 建立独立的 `oreach-470-ci-slim` 工作树，核对原实现与 UTF-8/LF。主工作区只读。
2. 候选包选择最近一次已产出完整原生包的 `dev` 构建，允许显式指定；缺单个依赖许可告警并继续收集。dev 候选和 S1 调试可消费 bootstrap 包，正式晋级继续只接受有审核锁、实际通过验收的候选。
3. 按工作流逐笔提交。移除重复哈希、名单、封存、纯门禁夹具和同事件重复调度；保留真实工具链、签名、源码许可、构建测试、串流和排障输入。审计标为拿不准的分发用途先不改。
4. 本机仅检查 Git、YAML/依赖、脚本路径、Python AST 和换行；同步当前 `origin/dev`。仅在隔离分支用标题含“临时”的提交放开云端验证；交付分支不包含临时提交。
5. 推送 `origin/codex/ci-slim`，记录每笔 SHA、云端结果及冲突提示；不碰 `dev`、不建 PR、不取消运行。

## 交付范围

- 基线 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`；已推送 [待审分支 `codex/ci-slim`](https://github.com/chenming0v0/Chenova-Oreach/tree/codex/ci-slim)，正式末端 `771ad4ea3677106481384338c0b88cea391c3f26`。下表 14 笔是合并范围；已核对远端历史不含任何临时提交。
- 17 个工作流保留，job 从 **54→52**、YAML 步骤从 **407→371**（未展开矩阵和复用 job）；改 14 个工作流、共 59 个文件，删除 12 个失去引用的脚本和夹具。未改引擎、应用或 Android/桌面生产源码。
- 候选默认复用 `dev` 最近一组所需原生 job 已成功、工件未过期的产物；不等原生整轮，不要求与当前应用源码 SHA 相同。原生代码或 ABI 变更时，先生成新的原生包，再显式指定 `producer_run`。候选携带所用原生包及当前应用的对应源码与许可；缺单个依赖许可证告警继续。
- 保留正式晋级、依赖上游验签、APK 签名、ABI/16 KiB、EXE 装卸、真实编译测试、回环和清理脱敏。未审锁的 Windows dev 候选标为预览，正式晋级仍不接受；当前没有接通的 `release-acceptance`，未把它替换为较宽的发布门槛。既有专用分支入口和人工分发格式未统一退役。

## 正式提交

| SHA | 工作流 | 变更 |
| --- | --- | --- |
| `a7adc7264683ba2860cbd6960e9f1e63fc7bbfb9` | `release-media-control2.yml` | 同组选取可复用的原生包；去候选的 ZIP CRC、全树哈希、mock 门禁和复报。Rust/Go 源码 ZIP 接受早于 1980 年的文件时间，源码内容及许可证保留。 |
| `35fd9071fe7800cba36f26945c72e5e31a9fdd7a` | `windows-control2.yml` | 去 JUnit 方法名单、重复封存及对应夹具；保留 Gradle、实际 DLL/EXE、装卸和探针/依赖暂存检查；dev/S1 允许 bootstrap，Windows 候选标为 preview。 |
| `c5c937fd951761280e363f6b5b5c8c116922323f` | `android-control2.yml` | 去 APK 指纹、烟测下载校验和及冗余报告；补调试包需要的真实音频测试夹具，保留签名、ABI、16 KiB、R8、源包和实际安装/加载。 |
| `6ac68a6f75512d35c9c3249559b89f7eebbe2188` | `engine-control2.yml` | 直接使用已提交 Cargo.lock；移除锁工件传递、重复生成检查、普通日志副本；保留 fmt、Clippy、运行测试和产物。 |
| `455af5f7da88c1108331fea354eb32a2fba572d0` | `stream-contract-control2.yml` | 去 Rust 测试结果的事后名单、来源和重复生成；保留实际契约、ABI 检查和退出码。 |
| `ba4ce5fb117ae4164c7c63d9b2541b496601d09a` | `shared-ui-control2.yml` | 去一份重复的原型检查，保留覆盖同样断言的入口和 Kotlin 单测。 |
| `fd2feff6925f76af7bc4455af9d86286c243b450` | `virtual-display-control2.yml` | 常规运行判构建和官方签名；设备安装、像素和恢复用例仅在明确请求验收时判定。 |
| `079bb8445e78aa5a57e66490c56cb8038619316f` | `media-source-control2.yml` | 普通 push 由 Media Native 复用同一源码/Sunshine 构建入口；保留独立 PR、手动、许可和实际 MTU。 |
| `4bd7b1b462d783ca752a47dce41def81dba80ab2` | `media-transport-control2.yml` | 保留 Tailnet 矩阵中的真测试与发包材料；去重复授权 job 和 MTU 证据夹具。 |
| `22623ad549f2d857684a2d8b90d2ea12add1ddd1` | `stream-tailnet-control2.yml` | 普通 push/PR 由媒体传输覆盖；保留现有专用分支和独立手动诊断。 |
| `2c63687f839f91a9592bc476ff7a041b59fdd68a` | `stream-manager-control2.yml` | 去方法名单，保留真实 cargo tests、实际 ACK 原始字节和队列溢出检查。 |
| `68e7b2b2fff34cba6d6ca8e3d81f5b4281bba871` | `stream-platform-control2.yml` | 去工作树哈希、来源封存和名单；保留三平台 check、Windows 实际测试及格式修复补丁。 |
| `73db0631e24e1a660f42f2d4d848778dccf2afb2` | `desktop-input-kotlin-control2.yml` | 直接跑 Xvfb/Gradle 测试，保留 XML/HTML/日志；去方法名单和源码/任务哈希。 |
| `771ad4ea3677106481384338c0b88cea391c3f26` | `media-control2.yml` | Android 直接安装两份 APK、按真实 instrumentation 判定；去 scan/双端来源账本和封存，保留 Picker/摄像头、双 AVD 场景及清理脱敏。保留 Windows 双声道阈值、S1/交互实跑和失败诊断；删重复验证，显式关闭交互仅豁免相关 jobs。 |

## 临时提交与云测

云测状态截至 2026-12-02 12:47（北京时间）。临时提交只给隔离分支启用云测或收窄复测范围；真实 GitHub-hosted、Windows x64、设备条件和正式晋级保持不变。每轮运行固定到对应临时 SHA，交付分支不包含这些提交。

| 临时 SHA | 云端运行 | 结果 |
| --- | --- | --- |
| `7e79d35bfd6a4d06610ffaee5d87329ad5003bf6` | [候选首轮](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46807055480) | 自动选中 [dev 原生包 46792896720/1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46792896720)：该生产者整轮报红，所需原生与许可 jobs 全绿，且源码 SHA `1013d4b06de4` 不同于候选。Android 两格和 Windows 随后均在 Rust 对应源码归档遇到早于 1980 年的时间戳，未出包。已在正式发布提交修复并复测。 |
| `77d7a6e1b7f9bb2531b94aaacc0cc0105557829d` | [候选复测](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808496850) | **失败**。两种 Android ABI 和 Windows 均通过原先失败的源码/许可打包。[调试包](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808496850/job/143214331196) 随后因缺 `media/tone.wav` 失败，已补夹具并定向复测；[arm64](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808496850/job/143214331333) 在 R8 因 JNA 引用 `java.awt` 缺类；[Windows](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808496850/job/143214355890) 在 `:desktopApp:compileTestKotlin` 因 `NativeMediaWindowCloudTest.kt:47` 的 `performTextInput` 接收者类型不匹配。两项真实检查均保留，无正式候选安装包。 |
| `77d7a6e1b7f9bb2531b94aaacc0cc0105557829d` | [媒体首轮](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808504579) | Kotlin 与 Moonlight 源码路径通过。源码归档和 Windows Native 被旧门禁夹具拦截；WASAPI 为临时分支被内部白名单拒绝。两个夹具已从正式历史清理；白名单仅在复测临时提交放开。 |
| `77d7a6e1b7f9bb2531b94aaacc0cc0105557829d` | [串流管理](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808511780) | **通过**：fmt、Cargo 契约/管理测试和实际认证 ACK 捕获。 |
| `1f4aa430c9538531b8761dc2c41f6b04ae91109c` | [媒体复测](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808886618) | **整轮失败**。通过项包括源码/许可归档、Sunshine 原生构建、[WASAPI 双声道回录](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808886618/job/143213820003)、Kotlin、Moonlight、Opus/ENet MTU、Android 双 ABI 与 [真实媒体 instrumentation](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808886618/job/143217040269)。[扫码](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46808886618/job/143222210094) 实跑 23 项、22 通过，Picker 已通过，`actualDriverReadbackAndPauseReleaseAgreeWithToolState` 等待相机状态超时。此快照的 Windows Native 旧导入和双 AVD 日志哈希夹具均已清理；双 AVD 和 Windows S1/交互实跑尚未确认。 |
| `89334221fafc3cce4f92ba2261d520fa85f72694` | [Windows Native 定向复测](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46809230644) | **运行中**。通过官方签名和原先报错的暂存夹具，正在实际构建 Windows 原生客户端；该轮只验证此 job。 |
| `85e66162a5001cfcba80c4da20517e323b6efb53` | [Android 调试包与烟测](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46810532816) | **运行中**。仅复测 x86_64 调试包和烟测，包含补齐的 `tone.wav`，尚未到烟测；正式矩阵未变。 |

## 本机静态验证与合并提示

- 验证 17 个 YAML 无重复键并可由 PyYAML 解析；核对 52 个 job 的 `needs` 无环，step、输出、复用输入引用有效；93 条本仓脚本路径存在，删除模块无剩余导入。28 个改动 Python 文件、14 段内联 Python 通过 AST；改动文件为 UTF-8/LF，`git diff --check` 通过。
- 在独立树同步 `origin/dev` 无冲突；主工作区 `dev` 与该分支当前没有同改文件。如果 `dev` 后续推进，优先复核 `.github/workflows/{release-media,media,windows,android,engine}-control2.yml`，以及 `scripts/release_media/{producer,bundles,materials}.py`、`scripts/{android-release-media,windows-stage,package-cloud}.py`。
- 出包会话优先处理两处真实阻塞：Android 的 `:androidApp:minifyReleaseWithR8`（JNA `Native$AWT` 引用 `GraphicsEnvironment`、`HeadlessException`、`Window`），以及 Windows 的 `desktopApp/src/test/kotlin/io/github/chenming0v0/oreach/desktop/media/app/NativeMediaWindowCloudTest.kt:47`。本分支不改应用、R8 或 Kotlin 实际测试来绕开它们。
- 本机未编译或运行应用、媒体和设备测试。合并由另一会话检查和处理；完整候选及媒体运行结果要从上表链接确认，不把子 job 通过视为整轮通过。
