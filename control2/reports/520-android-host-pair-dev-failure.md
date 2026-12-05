# 520：Android 双端 `android-host-pair` 在 dev 上失败

## 结论

- **根因（一句话）**：失败的直接原因有两层——(1) 清理器在存在 emulator 日志时遍历同 UID 进程的 `/proc/<pid>/fd`，对无关系统进程的 `fd/0` 收到 `PermissionError` 后 `stop` 失败、`verify` 直接抛异常，证据封存/上传被跳过，真实场景失败无从取证；(2) 真正让 13 个场景全部失败的是 host 端审批流程——`control_accept` 已在 100 ms 内返回，但会话在界面上仍停在「待审批」，媒体授权始终没有生成，host 和 client 各自等待「批准后的真实伙伴身份」60–105 秒后超时。
- **是否产品缺陷**：清理问题是 CI 测试基础设施缺陷（不影响真实用户），已修复并在云端验证。审批不生效属于 Android 被控端产品链路的真实缺陷，**未修复**，只完成定位；按最新范围调整（安卓被控端降级为后续打磨项）停止继续追。

## 三个问题的回答

### 1. 第 1 步哪些场景退出非零，真实原因是什么

run 46825289448 / job 143279544602 的 13 个场景全部 `exit_code=1`，随后 `stream_suite` 的 3 轮配置 + 4 轮同批准也全部失败。日志（`.local/control2-ci/520/job-143279544602.log` 第 2531–2749 行）只给出汇总错误，没有单场景日志；分支复跑 run 46868123299 / job 143431615610 的 `media-android-host-pair-46868123299-1` 工件补齐了逐场景 traceback，两类失败如下：

| 场景 | 退出点 | 性质 |
|---|---|---|
| `realThirtySecondCaptureAndInputThenRestart`（audio=false / true） | host 与 client 均 `IllegalStateException: 等待 批准后的真实伙伴身份 超时` | **产品缺陷**（Android 被控端审批链路） |
| 其余 11 个场景 + `stream-configuration` 全部 7 轮 | `android_device_readiness.py --phase pre-case` 返回 1：`status=blocked, reason=ui_hierarchy_unavailable` | 测试编排问题（就绪门禁被 `uiautomator dump` 的 null root 卡死） |

产品缺陷的证据（工件 `realThirtySecondCaptureAndInputThenRestart/audio-false/`）：

- `host-instrumentation.txt`：`java.lang.IllegalStateException: 等待 批准后的真实伙伴身份 超时`，栈顶 `CloudMediaUi.connect(CloudMediaUi.kt:139)` → `ProductionHostDeviceHarness.approvedPermissionWait(ProductionHostDeviceHarness.kt:34)`，耗时 104.8 s。
- `client-0-instrumentation.txt`：同一异常、同一 `connect` 行，耗时 79.3 s。两端都在等同一件事，说明审批结果没有传播，而不是单端失败。
- `host-files.tar → files/media-evidence/app/registration-requests.jsonl`：`request_id=32 stage=control_accept outcome=response elapsed_ms=100`，即点击「确认身份并批准」后确实发出了 `op=accept` 且正常返回；之后到超时前**没有任何**后续 accept/approve 请求。
- `host-files.tar → files/media-evidence/app/last-window.xml`（超时那一刻的界面）：仍是「待审批 · 收到的请求」「会话 ID d4fd7aa1…」「核对并批准 / 拒绝此请求」，说明本地会话状态没有推进到「已批准」。
- `state.json`：`{"phase":"idle","snapshot":"","capture_id":0}`，媒体会话从未启动，即 `media.state.authorization` 一直为 null。

还需一步才能定位到具体行：需要 Onexus 服务端对 `op=accept` 的实际响应（当前被 `onexus_ephemeral.py cleanup` 作为私有文件删除），或 App 侧对 accept 响应的日志。本轮未取到，故不宣称已找到确切的代码缺陷点。

测试编排问题的证据（`consentStopAndRotation/audio-false/readiness/host/result.json`）：`status=blocked, reason=ui_hierarchy_unavailable`；快照 3（stage=settings）`ui_unavailable=null_root`，对应 `0038-ui-dump.stderr.txt` 的 `ERROR: null root node returned by UiTestAutomationBridge.`。此时 `0040-window.stdout.txt` 显示 `mAwake=true mScreenOnFully=true`、焦点为 `com.android.settings/...SettingsHomepageActivity`，屏幕并未熄灭，排除休眠原因。`android_device_readiness.py` 只在 `phase=boot`、`stage=preflight` 允许重采样，pre-case 的单次 null root 直接判死；此后再没有任何场景能进入业务步骤。

关联的系统层证据：案例 1 期间 host logcat 出现大量 `QueryController: Could not detect idle state.`（11:44:32 起连续刷屏），以及 `AccessibilityManagerService: wait for adding window timeout: 215–219`。这是在 `--enable-host-accessibility` 启用 `RemoteAccessibilityService` 后出现的；instrumentation 结束、App 被 `force-stop`、但服务仍留在 `enabled_accessibility_services` 中之后，`uiautomator dump` 持续拿到 null root。服务本身（`androidApp/src/main/kotlin/.../host/RemoteAccessibilityService.kt`）未发任何事件，故判断是「启用第三方无障碍服务 + 测试进程持有 UiAutomation + 结束后 App 被强杀」这一测试时序组合导致的无障碍状态残留，而不是用户会遇到的路径。

### 2. `/proc/.../fd/0` 权限错误是独立问题还是连带

**独立问题**，与第 1 步失败无因果关系，但它掩盖了第 1 步的真实原因。

- 旧日志：`scripts/media/android_host_pair_cleanup.py:62 stat = fd.stat()` → `PermissionError: [Errno 13] /proc/1114/fd/0`，发生在 `stop` 的首次快照；`stop` 失败后模拟器未停，`verify` 再次走同一 `snapshot()` 直接崩溃，于是 `Seal Android host-pair evidence` 因依赖 `steps.emulator-cleanup.outcome == 'success'` 被跳过，`media-android-host-pair-*` 工件从未上传——这就是两次失败运行都拿不到逐场景证据的原因。
- `1013d4b` 没盖住的原因：它只把 `if live(process):` 改成 `if live(process) and logs:`，即**没有日志时**跳过 fd 遍历。本轮双 AVD 正常启动、`emulator-*.log` 存在，`logs` 非空，仍然逐个 `fd.stat()`，因此照样命中无关系统进程的拒绝访问。同样未被覆盖的还有 `(path / 'fd').iterdir()` 自身的 `PermissionError` 和 `fdinfo` 读取的拒绝。

### 3. 第 2、3 步是否只是连带

- 第 2 步（`verify`）：是连带，但它不是被动受害者——`verify` 自己在快照时崩溃，`emulator-cleanup.json` / `emulator-seal-check.json` 都不存在，导致证据整轮丢失。已随本次修复解决。
- 第 3 步（`audit`）：**不是**第 1 步的连带。本轮修复后第 3 步仍然独立失败：`artifact-secret-audit.json` 为 `status=failed, upload_safe=true, removed_binary_file_count=2`，即两个二进制证据文件里出现了本轮账号口令/URL 等真实值，被 `redact_tree` 删除后按 fail-closed 判失败（旧 run 因为没有工件，无法判断是哪一类）。这是一个独立的测试卫生问题：不应把含口令的画面/录像写进证据，或在二进制中找到值时应可脱敏而不是整体删除。

## 修复（真实修复，需合入 dev）

提交：`bbc23a4b63a8748f66c7369d9add3e982ce8e024`（`fix: Android 双端清理容忍无关进程描述符拒绝访问`），父提交 `5dbe0b27dd926f6bf9572b95912b453fd0acdb67`。

- `scripts/media/android_host_pair_cleanup.py:60-76`：`fd` 目录枚举包在 `try/except PermissionError`，描述符 `stat` 的异常集合加入 `PermissionError`，跳过但保留该进程在快照中，session / 父子归属 / PID 身份 / 端口检查全部不变；`fileNotFound`、`ProcessLookup` 语义不变。
- `tests/media/android-host/test_host_pair_cleanup.py:271-303`：新增文件级 mock 回归，分别模拟 `fd/0` 条目拒绝访问和 `fd` 目录拒绝访问，断言两个进程仍出现在快照中且不被标成日志写入者。既有 18 项回归不变。
- 改动只涉及 CI 清理脚本与测试，不触碰媒体链路、不涉及 Moonlight/Sunshine 上游实现，也没有恢复任何自研解码/渲染/编码逻辑。

云端验证（一次，按范围调整不再迭代）：[run 46868123299](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46868123299)，job 143431615610。

- `Check readiness and cleanup with pure Python responses`：success（含新增回归）。
- `Run real Android host and client system tests on two AVDs`：failure（审批缺陷，预期内）。
- `Verify emulator exit and stable evidence before audit`：**success**（修复前此处崩溃）。`emulator-stop.json status=passed`，`emulator-cleanup.json status=passed`（`business_exit_code=1`，`waits` 两路均 `waited/0`），`emulator-seal-check.json status=passed`，端口 5554–5557 全部释放。
- `Seal Android host-pair evidence`、`upload-artifact`：success，工件 `media-android-host-pair-46868123299-1`（361 MB）已上传——这是首次能在失败轮次拿到逐场景证据。
- 结论：清理缺陷已修复并有云端证据；场景失败是另一层的产品/编排问题。

## 分支与临时提交

- 分支 `codex/android-host-pair-dev`，工作树 `.temp/agent-worktrees/oreach-520-android-host-pair`。
- **不合入**：`10aeb34cd538df8d6c224ee4de7570340b51ab48`（`tmp: 520 分支验证专用，仅跑 Android 双端并输出诊断（不合入）`）——放开 `branch-policy` 对本分支白名单、关闭与 Android 双端无关的 job（`windows-native`、`kotlin`、`windows-wasapi-tone`、`sources-and-sunshine`、`android-abi`、`android-scan`、`interactive-resource`、`windows-media-gate`）、新增诊断步骤打印证据摘要。
- 未推 `dev`，未动其他工作树/分支，未强推、未删分支，未在本机编译/跑测试/启模拟器。

## 剩余步骤（移交后续打磨）

1. 定位审批缺陷：抓取 `control_accept` 的实际响应（服务端状态迁移、`revision`、`expected_revision`）与 App 侧 `ControlSessionStore.confirmApproval` / `ControlPlaneClient.acceptControl` 的响应处理；需要 Onexus 服务端日志或临时增加一次性的客户端响应日志。修复点在 `app/src/commonMain/kotlin/.../domain/ControlSessionStore.kt`、`ControlPlaneClient.kt` 与 Android UI 面板，不涉及媒体编解码。
2. 就绪门禁：pre-case 阶段对 `null_root` 做一次有上限的重采样，或在测试结束时显式关闭 `RemoteAccessibilityService` 再 `force-stop`，避免后续 11 个场景被单次 dump 失败连锁判死；门禁标准不放宽，仍要求真实层级可用。
3. 证据审计：避免把含口令/URL 的二进制画面写入证据，或在二进制中命中真实值时按文件丢弃并在 `run-status.json` 里显式登记，而不是让整轮工件门禁失败。
4. 按新范围，安卓作被控端的双 AVD 场景降为后续项；首版优先「安卓控制 Windows」「Windows 控制 Windows」。

## 影响面

- 清理缺陷只影响 CI：修复前任何双 AVD 失败都会连带丢失全部证据并把失败原因藏起来。
- 审批缺陷影响真实用户：Android 设备作为被控端时，对端请求「查看画面、声音与远程输入」后，即使点击「核对并批准 / 确认身份并批准」，双端都停在「正在验证对端身份」，无法建立远控会话。这是本次必须记录的产品问题。
