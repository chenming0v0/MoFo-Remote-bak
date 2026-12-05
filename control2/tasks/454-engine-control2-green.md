# 454：把 Oreach「Engine control2」云端检查修到全绿

本任务书是你的唯一指令来源。上下文被压缩后，先重读本文件再继续。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`，Oreach 主工作区 O=`R/Chenova-Oreach`（分支 `dev`，当前远端 `origin/dev`=`1013d4b`）。**不要在 O 里改任何东西**，O 归主代理。
- Oreach 的 `Engine control2`（`.github/workflows/engine-control2.yml`）在 `dev` 上持续失败。最近一次：run `46783657106`（SHA `6568d45`），`linux` job 的步骤「Real UDP lifecycle and HTTPS integration」失败，`windows`、`android` 因此被跳过。
- 失败现象：14 个媒体管理器流测试在 `tests/media/manager/stream_support.rs:623` panic。原因是多个测试并行运行时争用「进程内唯一客户端」。失败日志已下载到 `C:/Users/HEI/.fastctx/world/conversations/codex-fd11500c/scratch/logs/engine-6568-failed.log`。
- 上一个子代理（任务 451，任务书 `R/control2/tasks/451-engine-parallel-fixtures.md`）已经做了修复，工作中途被关闭，没有写最终报告。它的成果都已提交并推送：
  - 工作树 W=`R/.temp/agent-worktrees/oreach-451-engine-fixtures`，分支 `codex/engine-stream-fixtures`，HEAD `fbfd73b`，基于 `6568d45`，工作区干净。
  - 5 笔提交：`8c18ac6 fix: 修复普通Engine流夹具并发冲突`、`545abcf`、`d356b58`、`9b517da`、`fbfd73b`。
  - 改动文件：`engine/core/src/media_manager/worker.rs`（只是把测试模块声明挪到文件末尾）、`tests/media/manager/stream_support.rs`、`tests/media/manager/stream_wire.rs`，外加两个仅供该分支验证用的脚手架：`.github/workflows/engine-stream-fixtures-control2.yml`、`tests/media/manager/cloud_engine_fixtures.py`。
- 451 最后一次云端验证 run `46789102811`（SHA `fbfd73b`，专用工作流 `Engine stream fixture concurrency`）：
  - `windows` job 全部成功。
  - `linux` job：「Run the ordinary Engine Linux test commands」**成功**（说明并发修复有效）；失败两步：
    1. 「Check Clippy for core targets without linting dependencies」——3 个 Clippy 错误，都是 `dev` 上原本就有的代码：
       - `engine/core/src/media_manager/stream_change.rs:135/141/148`：`clippy::if_same_then_else`，三个连续的 `else if` 分支都返回 `Some(StreamErrorCodeV2::ModeNotSupported)`。
       - `engine/core/src/media_manager/worker.rs:228`：`clippy::collapsible_if`，嵌套 `if` 可合并。Clippy 给出的合并写法在日志里。
    2. 「Bind Linux test methods to this source and run」——原因未查，你需要读日志确认。
  - 失败日志：`C:/Users/HEI/.fastctx/world/conversations/codex-fd11500c/scratch/logs/e451-fbfd73b-failed.log`。
- 另一个已知隐患：正式工作流的 Clippy 命令是 `cargo +1.100.1 clippy --locked --workspace --all-targets -- -D warnings`（`engine-control2.yml` 第 176 行附近），对整个工作区生效。451 的日志里 `engine/media-transport/src/limits.rs:164` 有 `associated function new is never used` 的 dead_code 警告，在正式门禁下会变成错误。workspace manifest 层面的两条 cargo 警告（unused workspace dependency `async-trait`、unused field `repository`）是否会被拦，需要你按正式命令的真实行为确认。

## 目标

`origin/dev` 合入你的修复后，`Engine control2` 的 `linux`、`windows`、`android`、`ticketed-punch` 四个 job 全部成功。

## 做法

1. 直接复用 451 的工作树 W 和分支 `codex/engine-stream-fixtures` 继续干（它已经有专用云端工作流可以验证）。先把 `origin/dev`（`1013d4b`）合进来或 rebase 上去，保证基线是最新的 `dev`。
2. 读 451 任务书、它的 5 笔提交的完整 diff、两份失败日志，确认当前源码逻辑后再动手。
3. 修复：
   - 3 个 Clippy 错误。优先用不改变求值顺序和语义的写法（合并条件、合并嵌套 `if`）。
   - `limits.rs` 的未使用函数：先 `rg` 确认 `PacketQueue::new` 的真实调用点，再决定删除还是限定到测试配置。
   - 「Bind Linux test methods to this source and run」失败的真实原因。
   - 修完后云端暴露出的其它真实失败（格式、Clippy、测试），直到全绿。
4. 云端验证：推送到 `codex/engine-stream-fixtures` 触发专用工作流，读结果，迭代。专用工作流必须按与正式 `engine-control2.yml` **相同的命令**跑 fmt、测试、Clippy（发现不一致就对齐专用工作流，让它如实代表正式门禁）。`android` 相关步骤如果专用工作流没有覆盖，在报告里写明，由主代理合入 `dev` 后看正式结果。
5. Rust 格式：本机不能跑 rustfmt。手写代码时严格按 rustfmt 默认风格；云端 `cargo fmt --all -- --check` 报差异时，按它打印的 diff 原样回填。

## 交付

- 把「真实修复」和「分支验证脚手架」分成不同的提交。主代理只会把真实修复（引擎源码、测试夹具、Clippy/格式修正）合入 `dev`；专用工作流和 `cloud_engine_fixtures.py` 留在你的分支上，不进 `dev`。
- 最终报告写到 `R/control2/reports/454-engine-control2-green.md`，内容：
  - 每个失败的真实原因和修法（附文件路径和行号）。
  - 需要合入 `dev` 的提交 SHA 列表（按顺序），以及不合入的脚手架提交。
  - 最后一次全绿的云端 run 链接和每个 job 的结果。
  - 仍未覆盖、需要在 `dev` 上才能验证的部分。
- 工作树保持干净，全部提交已推送到 `codex/engine-stream-fixtures`。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机禁止编译、运行测试、运行应用或媒体。本机只做读写源码、git、Python 静态脚本、`gh` 编排、下载日志和产物。编译和测试全部走 GitHub 云端。
- 禁止 `rm -rf`、`git clean`、`git reset --hard`。不删除任何分支、标签。
- 只动工作树 W 和分支 `codex/engine-stream-fixtures`。不推 `dev`、不改 PR、不取消别人的云端运行、不碰其它工作树。
- 文件保持 UTF-8、LF。提交前跑 `git diff --check`。
- 提交信息：英文前缀（`fix:`/`test:`/`ci:` 等）+ 简体中文，标题简洁，正文写清原因和验证。代码注释用简体中文，专业风格。
- **不要再派生子代理**。
- 务实原则：只修现实里真会发生、真影响结果的问题。不新增「证据」「哈希核验」类的门禁和脚本，不为理论上的边角情况加防御代码或测试。能用最小改动解决就用最小改动。
- 每完成一个阶段，在最终报告里留下记录即可，不需要向主代理发消息；主代理在你工作期间不会打扰你。
