# 454：把 Oreach「Engine control2」云端检查修到全绿

状态：分支验证已全绿，待合入 `dev` 后由正式 `Engine control2` 复核。

## 结论

- 工作树：`C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-451-engine-fixtures`
- 分支：`codex/engine-stream-fixtures`，HEAD `93a079d`，基于 `origin/dev` = `9dc4bef`
- 最后一次全绿运行：[run 46805178020](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46805178020)，SHA `93a079d`，由 push 触发
- 该运行的 `branch-policy`、`linux`、`windows`、`android`、`ticketed-punch` 五个 job 全部成功。`linux` 中的 `Static checks`（含 `cargo fmt --all -- --check`）、`Clippy`（`cargo clippy --locked --workspace --all-targets -- -D warnings`）、三条测试命令、真实控制面 e2e、FFI 冒烟与 dist 打包均通过。
- 专用工作流 `.github/workflows/engine-stream-fixtures-control2.yml` 的 jobs 与 `.github/workflows/engine-control2.yml` 逐字一致，仅名称、触发分支、并发组和分支门禁不同；已用脚本对比确认。
- `git diff --check origin/dev...HEAD` 通过；全部变更文件为 UTF-8 + LF；工作区干净且已推送。

## 每个失败的真实原因与修法

### 1. 14 个流测试并行 panic

媒体客户端在进程内只允许一个活动实例。`media_stream_change` 与 `media_stream_wire` 默认并行执行，多个夹具同时启动客户端时，除第一个外都在 `media.client.start` 得到 `Busy`，随后在夹具构造阶段 panic。

修法：在 `tests/media/manager/stream_support.rs:12-20` 增加进程级互斥锁，`Fixture`（`:503`、`:507`、`:652`）与 `Peer`（`tests/media/manager/stream_wire.rs:27`、`:31`、`:126`）从构造到析构全程持有。取锁时忽略毒化，避免一个真实失败把整组用例放大成 `PoisonError`。生产侧单客户端约束与原有断言不变。

### 2. Clippy `if_same_then_else`

`engine/core/src/media_manager/stream_change.rs:135`、`:139` 的三段 `else if` 都返回 `ModeNotSupported`。改为用 `||` 合并为一个条件（`:126-145`），短路顺序与各分支的求值顺序保持原样。

### 3. Clippy `collapsible_if` 与 `items_after_test_module`

`engine/core/src/media_manager/worker.rs:228` 的嵌套 `if` 合并为单个 `&&` 条件；`&&` 短路保证只有任务已结束时才 `take()` 并 `await`。同时把 `#[cfg(test)] mod tests` 移到文件末尾，消除 `items_after_test_module`。

### 4. `PacketQueue::new` 未使用

`engine/media-transport/src/limits.rs` 中的 `PacketQueue::new` 只被单元测试调用，非测试构建下是 `dead_code`，在 `-D warnings` 下成为错误。删除该构造函数，`tests/media/transport/unit.rs:53` 改用生产代码使用的 `for_revision(..., NonZeroU64::new(1).unwrap())`，代次取原默认值 1。全仓已无 `PacketQueue::new` 调用。

### 5. Clippy `ptr_eq` 与 `await_holding_lock`

- `engine/media-transport/src/route.rs:184`：裸指针用 `!=` 比较改为 `std::ptr::eq`，仍是地址比较。
- `tests/media/protocol/cached_restart.rs:41-56`：工厂调用记录的 `MutexGuard` 被异步块保守判活到作用域结束。把加锁与断言放进独立代码块，断言内容不变。

### 6. 「Bind Linux test methods to this source and run」失败

该步骤属于 451 遗留的专用工作流，内部执行 `cloud_engine_fixtures.py` 复跑 `oreach-core` Clippy。Clippy 因上述第 2、3 项未通过时，脚本抛出 `ValueError: oreach-core Clippy门禁未通过`，所以它不是独立故障。专用工作流在 `93a079d` 被替换为正式工作流镜像，该证据绑定步骤及 `cloud_engine_fixtures.py` 一并移除。

### 7. 两处云端测试竞态

- `tests/media/manager/stream_change.rs:320-325`：`final_ack_is_required_and_decoder_recovery_invalidates_collected_frame` 在未放行一轮同时要求 client 必须是 `Failed`。client 与 host 的结果确认阶段同为 5 秒截止，host 先超时并拆除会话时，client 按停止优先锁存为 `Stopped`；两种结果都符合 v2 约定，且都不允许发布 `Applied`。该轮改为接受 `Failed` 或 `Stopped`，放行的一轮仍严格要求 `Failed` + `ObservedMismatch`。
- `engine/core/tests/control_plane_media.rs:276`、`engine/core/tests/control_plane_media_lease.rs:154`：两端租约失效后立即断言本端引用已撤销，但本端引用由 25ms 轮询的监视线程撤销，对端先到期时会落在断言之后的窗口内。改为与同文件既有写法一致的 2 秒有界等待；撤销后不可恢复，后续断言不变。

## 提交

需要合入 `dev` 的真实修复，按顺序：

1. `c2cfe8a` fix: 修复普通Engine流夹具并发冲突
2. `e55eae8` fix: 清理Engine工作区Clippy门禁阻断项
3. `7c69378` test: 修正最终确认超时用例的竞态断言
4. `2af597d` test: 修正控制面媒体到期用例的引用撤销竞态

仅用于分支验证、不合入 `dev` 的脚手架：

- `eca2f35` ci: 保留分支专用的Engine流夹具云端验证入口
- `b241c41` ci: 在专用验证中列出全工作区Clippy诊断
- `93a079d` ci: 将专用验证对齐为Engine control2的分支镜像（替换工作流并删除 `cloud_engine_fixtures.py`）

## 验证细节

- Linux 测试日志：`media_stream_change` 15 项通过，`media_stream_wire` 3 项通过、1 项按既有条件忽略，全部 target 无 `FAILED`/`panicked`。
- Windows 测试日志：同样无 `FAILED`/`panicked`，流测试 15 项与 3 项通过。
- `android` job 完成 arm64 API 24 构建、实际库绑定生成与 16 KiB ELF 段对齐检查。
- `ticketed-punch` job 完成真实票据客户端与同 socket QUIC 授权验证。
- 仅使用 GitHub 云端执行编译与测试，本机未编译、未运行测试或应用。

## 仍未覆盖

- 正式 `Engine control2` 只接受 `dev`/`main` 的 push 或指向 `main` 的 `dev` PR，无法在当前分支直接触发；因此正式工作流的最终结论要在合入 `dev` 后观察。镜像工作流已用相同 runner、相同命令和相同 job 依赖验证通过。
- 合入后需确认正式 run 的 `linux`、`windows`、`android`、`ticketed-punch` 四个 job 全部成功；分支侧没有已知未解决问题。
