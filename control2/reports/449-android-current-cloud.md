# 449：Android 当前真实云端验收与失败修复

## 实施前方案、基线与写集

- owner：`codex-b39ac082`。独占工作树：`C:\Users\HEI\Desktop\MoFo-Remote(2)\.temp\agent-worktrees\oreach-449-android-cloud`；分支：`codex/android-current-cloud`；基线：`91f382479f1686ee037034e2a64adbc6d8a19af3`。
- 初始工作区和暂存区干净，`core.autocrlf=false`，`git diff --check` 与暂存区检查通过。156 个相关源码/文本文件均为 UTF-8、LF、无 BOM。方案先写入本报告，再编辑源码。
- 已全文读取任务449、CLOUD-ONLY、429/439完整交付、439 JSON、441任务和最新433集成记录。scratch 原始清单：`baseline-449.json`。
- 计划：读取实际 source/run/attempt、Android job 完整日志和 artifact；以真实失败为准追调用链；只在 Android 测试源码做最小修复；运行纯文件/AST/mock回归；精确提交；把最终同候选云端编译和设备结果留给父流程。
- 最终源码写集仅 `androidApp/src/androidTest/kotlin/io/github/chenming0v0/oreach/android/media/AndroidStreamConfigurationTest.kt`。R 下新增本报告 Markdown/JSON；验证脚本、原始日志、产物下载和补丁草案位于独占 scratch。没有本机编译、设备/媒体运行、push、dispatch 或取消云端运行。

## 实际云端结果

源 SHA `08fc7ffb3643e3ffbc1120e6a273dde0402476d3` 的 [run 46779059867](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46779059867)，attempt 1，已结束为 failure。

| Android job | 结果 | 真实执行及证据 |
|---|---|---|
| `android-dependencies (arm64-v8a)`，143114249273 | success | NDK 28.2.13676358 实际构建 host、client、protocol 和 ABI 工具。artifact 15556578550，API 553,381,566 bytes，SHA-256 `e1076da7c6721048074f9df3f6f01af0e4f40d75ae7bb39492e9132e9e747593`；内层 ZIP CRC 与 11,335 项 SHA256SUMS 全通过，内层包 SHA-256 `7b9471eade103a37a7166d3bb93ce7b46602657fdbc68ddc9a5b1581f888d979`。 |
| `android-dependencies (x86_64)`，143114249277 | success | 同 SHA、run、attempt 的真实 NDK 构建。artifact 15557785892，API 551,915,690 bytes，SHA-256 `d8f25eccb4e398b1ede2e418918480df2f991573588b351a573891771e4b61be`；内层 ZIP CRC 与 11,335 项 SHA256SUMS 全通过，内层包 SHA-256 `8ccfb41bfb54abe97db2edbd5cce58e8ca52e464909c1637c616b1dfa5e495b0`。 |
| `android-abi`，143123589019 | success | GitHub-hosted API 34 x86_64 AVD 实际加载并调用 host ABI smoke 与 protocol ABI。artifact 15556824061，17,271 bytes，API digest 与下载 SHA-256 均为 `786f3ce863278192837ef477c3f14774038b33c02947d64e453d9a5657b32911`；14 个 ZIP 项、13 项内部摘要通过。`abi-result.json` 明确 `media_projection=not-run`、`media_e2e=not-run`。 |
| `android-client`，143123589003 | **failure** | 真实 engine release 构建与 bindgen 成功，Android 主 Kotlin/Java 编译和 app APK `assembleDebug` 成功；`:androidApp:compileDebugAndroidTestKotlin` 在 `androidApp/src/androidTest/kotlin/io/github/chenming0v0/oreach/android/media/AndroidStreamConfigurationTest.kt:90:31` 失败。完整日志 312,187 bytes，SHA-256 `34a876ac993666775c6540f0c1e5cf4f9264abf7bfbe42ed33d035af4a175b86`。artifact 15558091313，41,372,924 bytes，SHA-256 `3c4d6f2bcc8d9337dc818a194faa965a3824a50ea7b93179d94f4328b7b8d0f8`；包含 74,275,193-byte 主 APK（SHA-256 `8fc28aa9cb5a99b80cd232fc5559caf9bc6e4b460ffaf06578bfedb7f2b6cbdf`），没有 AndroidTest APK。 |
| `android-scan`，143128562339 | failure | 下游证据指出缺少同轮 `build/media-app-logs/scan-apks.json`；扫码、Picker 和 camera 用例均 `not_run`。API artifact 15558557616，2,832 bytes，SHA-256 `d4707d356cbcfb2eb5cd779ebe8039b70a5e73f0ebc735a6c177ad015ab1b277`，ZIP CRC 与 4 项内部摘要通过。 |
| `android-host-pair`，143128562427 | failure | 首个 APK 门禁发现同轮 `androidApp-debug-androidTest.apk` 缺失，双端 emulator 未启动、13+3+4 轮均未运行。后续 cleanup verify 又在 `/proc/1129/fd/0` 收到 `PermissionError`，完整 job 日志 SHA-256 `76df89d88891fccea930d1296d053927132f30922fb0e52e4837f9d261c0d4c6`。 |

两 ABI 完整包的 API 体积/digest、外层 ZIP CRC、内层 ZIP CRC、来源字段（source/run/attempt/ABI）和 11,335 项 SHA256SUMS 均逐项核验。ABI emulator 只验证未准备 host 的 ABI 与协议调用；它没有启动 MediaProjection、真实应用媒体会话或双端流。

## 实际失败与最小修复

云端源码将 `names` 从 `toSet()` 得到，因此它是 Kotlin `Set`。`size` 是属性；`size()` 被解析为不相关的 suspend `invoke` 候选，导致三个编译诊断。仅将 `assertEquals(1, names.size())` 改为 `assertEquals(1, names.size)`，原“解码器实现数必须为 1”断言、18 类 84 方法及场景名单都保留。

修改前 SHA-256：`2e52a643e2e7535cc224efa6d443cd0145eaf990088bca723ecff30022c43172`；修改后 SHA-256：`72d4a0572afb5b9ebce22295d5f81a9a2487db09a8268dbcb66a2e4d5ab6fcf4`。diff 只有这一行、删除两个字符。临时源码/日志绑定复核 7 项通过；既有 `test_stream_configuration.py` 文件与内存 mock 回归 19 项通过，零失败、错误或 skip。云端来源/证据门禁在 Kotlin 编译之前也已通过。修复本身没有在本机编译。

精确提交：`ee228a228aa7f7df36f66cfade0371e1f8eece09`，父节点 `91f382479f1686ee037034e2a64adbc6d8a19af3`，标题 `fix: 修正Android配置测试的集合大小访问`。提交只有上述一个文件，工作树和暂存区干净，尚未推送。最终候选云端复验由父执行。

## 双端与当前候选状态

源绑定步骤确认 18 类 84 方法；它只证明同 SHA 源码名单，**实际执行数为 0**。原外层 13 轮、配置 3 轮、新同批准 4 轮均未运行，故不登记为媒体通过。

`91f382479f1686ee037034e2a64adbc6d8a19af3` 对应 [run 46782029815](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46782029815) 在 job 创建前被取消，Android jobs 与 artifacts 均为 0；本任务未取消它。

更新的完整媒体运行 [46783657259](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46783657259)，源 SHA `6568d4576dcd0588eb5ab0c1f0552f7ea13c6ec3`，attempt 1。该 SHA 的远端 `androidApp/src/androidTest/kotlin/io/github/chenming0v0/oreach/android/media/AndroidStreamConfigurationTest.kt:90` 仍是 `names.size()`，不是本地修复提交，不能当作修复后复验。Android job 已全部结束：arm64 与 x86_64 NDK build、API 34 x86_64 ABI AVD 成功；client 143135208435 与前一候选一样在第 90 行以相同三条 Kotlin 诊断失败；host-pair 143138943243 因缺测试 APK 未启动 AVD；scan 143138943454 因缺 `scan-apks.json` 失败。该 SHA 仍确认源码注册18类84方法、实际执行0项。current Android client artifact 15560346687（41,374,678 bytes，SHA-256 `b0373720d8d1a1976701c7740bc8237c24a0d1ce74c94af297dc48a72f05cf4a`）绑定该 source/run/attempt，含主 APK但无测试 APK；scan artifact 15559018806（2,831 bytes，SHA-256 `8b38d1a97197fa1636fade978e09017654fda1bcf6ae22528bbec5f5e07fb0ad`）确认 camera/Picker 均未运行。此时整个 workflow 仍 in progress，因为还有 Android 范围外的 jobs；我已在 Android job 全部完成后停止等待。

双端失败后的 `/proc` cleanup 位于任务只读范围的 `scripts/media/android_host_pair_cleanup.py`。两个真实 run 都在 APK 门禁失败、AVD 未启动且没有目标 emulator log 时，cleanup verify 仍遍历所有进程 fd 并因权限拒绝退出：run46779059867/job143128562427 的 `/proc/1129/fd/0`，以及 run46783657259/job143138943243 的 `/proc/1180/fd/0`。我生成的单行补丁已用 `git apply --check` 验证：当 `logs` inode 集合为空时跳过 FD 遍历；有实际日志时仍执行原完整检查。补丁在 scratch 的 `out-of-scope-cleanup-449.patch`（SHA-256 `7414ef1e8d41fa0668fc5ff494ece6804f3056047fff1b7e357aa0d395d88132`），没有应用。只读源文件 SHA-256 为 `5d369b281f8cecf9230b4d1be0396aba8481b623fa0a377c83d0dbd3896ad4f3`。修复后的最终候选仍需复验 host-pair 全部清理门禁。

## 本地验证与设备边界

- 7 项临时源码、实际日志绑定、注册名单与场景检查通过；配置文件/mock 回归 19 项通过。
- 真实云端：两 ABI NDK 包构建成功；x86_64 API 34 AVD 上 host/protocol ABI smoke 成功；engine release、bindgen、Android 主应用 APK 构建成功。
- AndroidTest APK 编译失败，84 方法实际执行 0；扫码/Picker/camera 未执行；双端 13+3+4 场景未启动。
- 没有真机/物理硬件结果，也没有持续 120 FPS 性能结论。

逐项 API 元数据、artifact digest/CRC、完整日志摘要、方法清单与回归计数见同名 JSON。父下一步将精确消费提交 `ee228a228aa7f7df36f66cfade0371e1f8eece09`，由最终候选云端重新编译测试 APK、执行 84 方法并跑完原 13+3+4 双端场景。
