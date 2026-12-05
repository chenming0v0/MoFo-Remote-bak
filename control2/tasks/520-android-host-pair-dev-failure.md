# 520：Android 双端 `android-host-pair` 在 dev 上失败

本任务书是唯一指令来源。上下文被压缩后先重读本文件。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`（Git Bash 下同 `/c/Users/HEI/Desktop/MoFo-Remote(2)`，路径带括号，必须加引号），Oreach 主工作区 O=`R/Chenova-Oreach`（分支 `dev`）。**不要在 O 里改任何东西。**
- Oreach `dev` 刚推进到 `5dbe0b27dd926f6bf9572b95912b453fd0acdb67`（在 `3558120` 上加了 Engine 夹具/Clippy 修复和 Windows 被控端端口修复，没有动 Android）。这次推送触发的新一轮 `Media Native Control2` 正在跑，可用来确认失败是否必现。
- 上一轮完整媒体 run `46825289448`（SHA `3558120`，仓库 `chenming0v0/Chenova-Oreach`）里 job `android-host-pair`（job id `143279544602`）失败，失败步骤依次为：
  1. `Run real Android host and client system tests on two AVDs`
  2. `Verify emulator exit and stable evidence before audit`
  3. `Audit Android evidence for account secrets and private files`
- 已知线索（来自 `R/control2/reports/472-ci-slim-safe.md` 第 63、69 行）：双 AVD 多个场景 runner 退出非零，清理阶段读取 `/proc/.../fd/0` 报权限错误。提交 `1013d4b`（修复无日志时的 host-pair 清理）已在 dev 里，但失败仍在。
- 同一 run 里 `android-client`、`android-scan`、`android-abi` 都成功，说明 APK 构建和单端设备测试是通的。

## 要回答的问题

1. 第 1 步里哪些场景退出非零，各自的真实原因是什么？区分**产品缺陷**（真实用户双端远控会碰到）和**测试编排问题**（AVD 就绪、时序、夹具）。
2. `/proc/.../fd/0` 权限错误是独立问题还是第 1 步失败的连带结果？`1013d4b` 为什么没盖住它？
3. 第 2、3 步是否只是第 1 步失败的连带？

## 目标

修掉真实原因，让 `android-host-pair` 在云端通过。产品缺陷修产品代码；测试编排问题用最小改动修测试或脚本。不削弱现有场景和断言，不用跳过或放宽门槛来变绿。

## 做法

1. 新建独立工作树：`git -C O worktree add R/.temp/agent-worktrees/oreach-520-android-host-pair -b codex/android-host-pair-dev origin/dev`。只在这棵树和这个分支上工作。
2. 用 `gh run view 46825289448 -R chenming0v0/Chenova-Oreach --job 143279544602 --log` 拿完整日志，下载该 run 的相关产物（`gh run download`，放到 `R/.local/control2-ci/520/`）。用真实日志和证据定位，不要猜。新一轮 dev 的结果出来后一并对照。
3. 读源码再动手：`.github/workflows/media-control2.yml` 的 `android-host-pair` job、它调用的 `scripts/media/android_host_pair*.py`、`tests/media/android-host/`、相关 instrumentation 测试，以及失败场景涉及的产品代码。
4. 云端验证：完整媒体一轮要一个多小时。可以在自己的分支上加一个临时专用工作流，用 `actions/download-artifact` 的 `run-id` 复用已有 run 的 APK／原生产物，只重跑双 AVD 这段；改到需要重编的部分就只重编那部分。分支门禁（`branch-policy`、脚本内白名单）只在临时提交里放开。修复后至少连续两次云端通过。

## 交付

- 「真实修复」和「分支验证用的临时提交」分开提交，全部推到 `codex/android-host-pair-dev`。主代理只把真实修复合入 dev。
- 报告写到 `R/control2/reports/520-android-host-pair-dev-failure.md`：三个问题的答案及日志证据（文件、关键行）、根因、修法（路径和行号）、要合入的提交 SHA、不合入的临时提交、云端 run 链接与结果、对真实用户的影响。没修完也要写清卡在哪里。
- 最终回复只给结论、要合入的 SHA 和报告路径。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机禁止编译、跑测试、启动模拟器／应用／媒体。本机只读写源码、git、Python 静态脚本、`gh` 编排、下载日志和产物。
- 禁止 `rm -rf`、`git clean`、`git reset --hard`，不删任何分支和标签，不强推。
- 只动自己的工作树和分支。不推 `dev`，不改 PR，不取消别人的云端运行，不碰其它工作树。其他组正在 `codex/ui-parity-fix`（界面）和 `codex/ci-slim-safe`（CI 精简与缓存）上工作，不要改它们，也不要顺手做 CI 精简。
- 文件保持 UTF-8、LF，提交前跑 `git diff --check`。提交信息：英文前缀 + 简体中文标题，正文写原因和验证。代码注释用简体中文。
- 不要再派生子代理。
- 务实：只修现实里真会发生的问题，不新增「证据」「哈希核验」类门禁。
