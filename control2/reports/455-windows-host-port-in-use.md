# 455：Windows 被控端「停止后再启动，Sunshine 端口被占用」

## 结论

`port_in_use` 是产品缺陷，不是测试编排问题：被控端引擎停止时把 Job 的 `ActiveProcesses == 0` 当成「Sunshine 已退出」，但该计数在进程收尾前就归零，此时 video/control/audio 三个 UDP 端口仍绑在刚结束的 `sunshine.exe` 上；停止返回后紧接着的 prepare 只做一次 bind 预检，正好落在约 15–31 ms 的内核回收窗口里，绑定失败得到 WSAEADDRINUSE(10048)，映射为 `port_in_use`。

`cached_restart_cloud.py` 的失败与端口占用无关，是独立问题：

- 原始失败 run 46783657259 / 46792896720 的 cached 证据是 `native status=-25, stage=8, upstream=-9`，首次 launch 就失败、`streams` 为空。原因是测试用 harness 写出的 `sunshine.conf` 缺 `output_name`，受控 Sunshine 的编码探测拒绝所有模式，launch 返回 503（提交 `6c96690` 修复）。
- 修复后另出现过一次偶发：会话在客户端断开后 10 秒内没有终止，第二次 resume 收到 upstream -5（提交 `6133466` 之后、`40310ca` 之前，运行 46804360624 第 1 次尝试的 verify (2)）。完整复跑后未复现，仍属独立的上游会话收尾问题，与端口占用无关。

## 三个问题的回答

### 1. `port_in_use` 的真实原因

产品缺陷。证据链：

- 修复前的 exact 结果：run 46796385879 两台托管 Windows，未改动的 `run_exact_modes.py` 三次全部在第二次 `host.prepare()` 失败，summary 中 exact-1/2/3 均为 exit 1，报 `{"code": "port_in_use", ..., "upstream_code": 10048}`；同一 run 中两台机器的 6 次立即重启里有 5 次 prepare 失败。
- 内核端口事实：同一 run 的 diag 产物在 stop 返回那一刻普查端口，`udp/48998`、`udp/48999`、`udp/49000`（video/control/audio）仍不可绑定，错误码 10048，约 15–16 ms 后才释放；同时 `sunshine.exe` 的退出时刻在 stop 返回之后 15–32 ms。即 stop 返回时进程还没真正结束。
- 代码位置：`engine/host/windows/src/native.rs` 的 `Child::drained()` 只检查 Job 的 `ActiveProcesses == 0`；`engine/host/windows/src/process.rs` 的 `SunshineProcess::stop()` 据此认为停止完成；`engine/host/windows/src/worker.rs` 的 `prepare()` 调用 `ports::preflight()` 只尝试绑定一次，失败即返回 `PortInUse`。
- 协商端口来源：`LocalGameStreamEndpoint`（`engine/media-api/src/types.rs`），测试 base 48989。Sunshine 配置写 `port = base`（`engine/host/windows/src/config.rs`），上游据此绑定 http=base、https=base-5、rtsp=base+21、WebUI=base+1、video/control/audio=base+9/10/11。失败的是 base+9/10/11 三个 UDP 端口，TCP 的 TIME_WAIT（如 48989）本身不阻止绑定。
- 版本口径：`ActiveProcesses == 0` 的判据和单次 preflight 都来自 `1205ba7`（2026-11-29 接入 Windows 被控生命周期），不是最近几天的回归；此前 dev 上的 interactive job 多次为 skipped，没有可对照的通过记录。

真实用户路径同样会碰到：在应用里关掉「允许远控本机」再立即打开时，停止流程在会话刚断开、Sunshine 无法在 2 秒内优雅退出时改走 `TerminateJobObject`，stop 在进程真正退出前返回，紧接着的 prepare 报端口被占用。

### 2. `cached_restart_cloud.py` 是否连带

不是同一原因。原始失败是 harness 配置缺 `output_name` 导致的 launch 503（`-25/-9`），首次 launch 即失败，和端口无关；该问题由 `6c96690` 修复，修复后 cached 在多次运行中通过。修复后出现的一次 cached 偶发（会话未在 10 秒内终止、resume 收到 upstream -5）发生在 tests 直接拉起的独立 Sunshine 进程里，不经过 Rust 引擎，也与本次停止/端口改动无关。

### 3. 历史上是否稳定失败在同一处

- run 46783657259（6568d45）：interactive 在 `run_exact_modes.py` 的 prepare 处 `port_in_use` 失败；cached 另行以 `-25/-9` 失败。
- run 46792896720（1013d4b）：同样在 exact prepare 处 `port_in_use`；cached 同样 `-25/-9`。
- 修复前的分支诊断 run 46796385879：两台机器 exact 6/6 复现 `port_in_use`。
- 更早的 dev 运行（46753400524、46779059867、46771411940、46767231917）interactive 为 skipped，不能作为通过对照。

结论：从 Windows 被控生命周期落地起就存在，稳定复现，不是新回归。

## 修复

提交 `6133466`（真实修复，需合入 dev）：

- `engine/host/windows/src/native.rs:257`：`drained()` 要求 Job 排空且子进程句柄已有信号，停止流程等到进程真正退出。
- `engine/host/windows/src/ports.rs:194-209`：新增 `wait_free()`，上限 2 秒、每 25 ms 复查，等待期间执行传入的检查（租约、取消、interrupt）。
- `engine/host/windows/src/process.rs:241`：`stop()` 在进程退出后等待协商端口可重新绑定再返回；超时不让停止失败，由下一次 prepare 报告。
- `engine/host/windows/src/worker.rs:434`：`prepare()` 的端口预检改为有限等待，超时仍返回 `port_in_use`。
- `engine/host/windows/src/config.rs:112`：`PrivateConfig` 记录本次协商端点，供停止时核对。
- `engine/host/windows/README.md:21,49`：同步停止与预检行为说明。

配套的测试修复（不属于产品问题，但为让验收脚本反映真实协议行为，需一并合入才能让 interactive 全绿）：

- `6c96690` `tests/media/protocol/sunshine_harness.py:16,46`：Windows 上写明实际显示输出名，修复 harness 配置缺 `output_name` 导致的 launch 503。
- `00ab6d7` `tests/media/windows-host/stream_probe_evidence.py:171`、`tests/media/windows-host/test_exact_probe.py`：15Mbps 以上预算按固定 Moonlight/Sunshine 的高质量双声道音频扣除（512kbps）计算期望码率。

不合入 dev 的临时提交：`5f60b54`、`14795b6`、`6fe7230`、`598b90d`、`40310ca`（`.github/tmp-455/` 与 `.github/workflows/tmp-455-host-port.yml`）。

## 云端验证

分支 `codex/windows-host-port`（HEAD `40310ca`），临时工作流「TMP 455 Windows host port」在 windows-2022 上双机并行，用本分支源码重编 harness，复用 run 46783657259 的原生产物。`format` job 执行 `cargo +1.100.1 fmt --all -- --check` 通过；windows job 重编 `oreach-host-windows` 的库单测与 `host_lifecycle` 测试均通过。

云端结果：

- run 46803372882（598b90d）：verify (1)、verify (2) 全部通过；lifecycle / diag / exact-1..3 / cached 均 exit 0。
- run 46804360624 第 2 次尝试（40310ca，仅重跑失败的 verify (2)）：lifecycle 8.62s、diag 36.89s、exact-1/2/3 22.06/21.92/22.05s、cached 22.23s、protocol-os 35.94s，全部 exit 0；verify (1) 保持第 1 次尝试的通过结果。
- run 46804360624 第 3 次尝试（40310ca，整轮复跑）：verify (1)、verify (2) 全部通过；verify (1) lifecycle 7.95s / diag 39.56s / exact-1..3 23.97/23.83/24.03s / cached 23.77s，verify (2) lifecycle 7.41s / diag 38.08s / exact-1..3 23.22/23.14/23.12s / cached 23.42s，全部 exit 0，`failed` 为空。
- 修复后的 diag：每次 stop 返回时 `first_busy` 为空，`next_prepare.ok` 全部为 true；会话刚断开、Sunshine 走 Job 终止的用例中 stop 约等待 2.0 秒后返回，prepare 立即成功。

## 剩余风险

- 修复后仍观察到一次 cached 偶发：客户端瞬断后固定版 Sunshine 的会话 10 秒内未终止，第二次 resume 收到 upstream -5。该路径由测试 harness 直接拉起 Sunshine，不经过引擎停止流程；整轮复跑两次均通过。若后续在真实环境复现，应单独排查上游会话回收，不属于本次端口修复范围。
- 端口的 2 秒等待是上限；端口被其他进程真实占用时，prepare 仍按 `port_in_use` 返回，这是预期行为。
- 本机按 CLOUD-ONLY 只做了源码、git 与日志分析；编译、单测和真实 Sunshine/Moonlight 行为均由云端 windows-2022 验证。

## 对真实用户的影响

修复前：关闭「允许远控本机」后立即重新打开，或会话刚建立就断开后重新启用，会收到 `port_in_use`（retryable）。界面上的重试可能正好避开十几毫秒的窗口而成功，但连续操作时会稳定失败。修复后停止会等进程退出和端口释放，启动时也会在 2 秒内等待可重试的占用，只有真实冲突才报错。
