# 521：Windows `windows-s1-runtime` 在 dev 上构建失败

本任务书是唯一指令来源。上下文被压缩后先重读本文件。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`（Git Bash 下同 `/c/Users/HEI/Desktop/MoFo-Remote(2)`，路径带括号，必须加引号），Oreach 主工作区 O=`R/Chenova-Oreach`（分支 `dev`）。**不要在 O 里改任何东西。**
- Oreach `dev` 刚推进到 `5dbe0b27dd926f6bf9572b95912b453fd0acdb67`（在 `3558120` 上加了 Engine 夹具/Clippy 修复和 Windows 被控端「停止后端口未释放」修复，见 `R/control2/reports/455-windows-host-port-in-use.md`）。这次推送触发的新一轮 `Media Native Control2` 正在跑，可用来对照。
- 上一轮完整媒体 run `46825289448`（SHA `3558120`，仓库 `chenming0v0/Chenova-Oreach`）里 job `windows-s1-runtime`（job id `143285205788`）失败在步骤 `Build same-SHA Engine, bindings and complete S1 JVM runtime once`。它一失败，下游 `windows-s1` 和 `interactive` 被跳过，`windows-media-gate` 汇总失败。也就是说 Windows 真实双进程远控和交互验收这一整段都没有跑到。
- 同一 run 里 `windows-native`、`windows-sunshine`、`windows-wasapi-tone`、`kotlin` 都成功。
- 已知线索（`R/control2/reports/472-ci-slim-safe.md` 第 69 行）：S1 暂存日志明确拒收 bootstrap expanded lock，仓库里没有检出已审核的 expanded-lock JSON。这条线索是否就是本次构建失败的直接原因，需要用日志确认。
- S1 的含义、合同和已有证据见 `R/control2/reports/443-windows-s1-hosted-pair.md`、`448-windows-s1-integration.md`、`450-s1-parent-resource-integration.md`。

## 要回答的问题

1. 构建步骤失败的直接原因是什么（编译错误、依赖／锁、暂存校验拒收、资源缺失）？给出日志关键行。
2. 如果是 expanded lock 被拒收：dev 上的 S1 调试运行到底应不应该接受 bootstrap 包？现有代码和文档的本意是什么？（正式晋级只接受审核锁这一点不能放宽。）
3. 这个 job 历史上是否通过过？是回归还是从未通过？

## 目标

让 `windows-s1-runtime` 构建通过，使下游 `windows-s1` 和 `interactive` 真正跑起来；它们暴露的下一个真实失败也继续修，直到这段在云端通过或遇到确实需要用户决定／缺云端条件的阻断。不放宽正式发布的门槛，不用跳过来变绿。

## 做法

1. 新建独立工作树：`git -C O worktree add R/.temp/agent-worktrees/oreach-521-windows-s1-runtime -b codex/windows-s1-runtime-dev origin/dev`。只在这棵树和这个分支上工作。
2. 用 `gh run view 46825289448 -R chenming0v0/Chenova-Oreach --job 143285205788 --log` 拿完整日志，需要的产物下载到 `R/.local/control2-ci/521/`。用真实日志定位，不要猜。
3. 读源码再动手：`.github/workflows/media-control2.yml` 的 `windows-s1-runtime`／`windows-s1`／`interactive`／`windows-media-gate`，以及它们调用的 `scripts/media/windows_s1_*.py`、`scripts/windows-stage.py`、`scripts/release_media/` 中相关部分和 `tests/media/windows-host/`。
4. 云端验证：完整媒体一轮要一个多小时。可以在自己的分支上加临时专用工作流，用 `actions/download-artifact` 的 `run-id` 复用已有 run 的原生产物（`media-native-clients-*`、`media-windows-sunshine-*`、`media-host-tools-*`），只重跑 S1 构建和运行这段。分支门禁只在临时提交里放开。修复后至少连续两次云端通过。
5. Rust 格式：本机不能跑 rustfmt，手写按默认风格；云端 `cargo fmt --check` 报差异时按 diff 原样回填。

## 交付

- 「真实修复」和「分支验证用的临时提交」分开提交，全部推到 `codex/windows-s1-runtime-dev`。主代理只把真实修复合入 dev。
- 报告写到 `R/control2/reports/521-windows-s1-runtime-dev-failure.md`：三个问题的答案及日志证据、根因、修法（路径和行号）、要合入的提交 SHA、不合入的临时提交、云端 run 链接与结果、仍未通过的下游项及原因。
- 最终回复只给结论、要合入的 SHA 和报告路径。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机禁止编译、跑测试、启动 Sunshine／Moonlight／应用／媒体。本机只读写源码、git、Python 静态脚本、`gh` 编排、下载日志和产物。
- 禁止 `rm -rf`、`git clean`、`git reset --hard`，不删任何分支和标签，不强推。
- 只动自己的工作树和分支。不推 `dev`，不改 PR，不取消别人的云端运行，不碰其它工作树。其他组正在 `codex/ui-parity-fix`（界面）和 `codex/ci-slim-safe`（CI 精简与 Windows Native 编译缓存）上工作，不要改它们，也不要顺手做 CI 精简或缓存。
- 文件保持 UTF-8、LF，提交前跑 `git diff --check`。提交信息：英文前缀 + 简体中文标题，正文写原因和验证。代码注释用简体中文。
- 不要再派生子代理。
- 务实：只修现实里真会发生的问题，不新增「证据」「哈希核验」类门禁。
