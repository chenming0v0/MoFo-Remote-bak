# 455：Windows 被控端「停止后再启动，Sunshine 端口被占用」

本任务书是你的唯一指令来源。上下文被压缩后，先重读本文件再继续。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`，Oreach 主工作区 O=`R/Chenova-Oreach`（分支 `dev`，远端 `origin/dev`=`1013d4b`）。**不要在 O 里改任何东西**，O 归主代理。
- 产品形态：Windows 被控端把固定版本的 Sunshine 作为内部子进程运行，由 Rust 引擎管理生命周期（见 `R/control2/DECISIONS.md` D011）。控制端用 Moonlight 公共客户端库。
- Oreach 的整套媒体工作流 `Media Native Control2`（`.github/workflows/media-control2.yml`）里，`interactive` job 在 GitHub 托管的 Windows 机器上跑真实的 Sunshine ↔ Moonlight 回环。
- 最近一次完整候选 run `46783657259`（SHA `6568d45`，attempt 1），`interactive` job id `143147038336`，失败过程：
  1. `scripts/media/cloud_interactive.py` 先跑 `tests/media/windows-host/run_lifecycle.py`：成功，日志里 Moonlight 的 11 个阶段（platform initialization … input stream establishment）全部建立，说明真实连接是通的。
  2. 接着 `test_exact_probe.py`（10 项）、`test_encoder_selection.py`（5 项）通过。
  3. 再跑 `tests/media/windows-host/run_exact_modes.py`：`host.prepare()` 抛出
     `{"code": "port_in_use", "detail": "协商的 Sunshine 端口被占用", "retryable": true, "stage": "host_prepare", "upstream_code": 10048}`。
  4. 后续步骤 `tests/media/protocol/cached_restart_cloud.py run` 报「真实 native/HTTPS 双重启失败，公开结果见 evidence.json」，job 失败。
- 该 job 的完整日志已下载：`C:/Users/HEI/.fastctx/world/conversations/codex-fd11500c/scratch/logs/interactive-6568.log`。
- 同一 run 的相关产物还在 GitHub 上（未过期）：`media-interactive-evidence-46783657259-1`（id `15560971380`）、`media-cached-restart-46783657259-1`（id `15561601422`）、`media-host-tools-46783657259-1`、`media-native-clients-46783657259-1`、`media-windows-sunshine-46783657259-1`。
- 新候选 run `46792896720`（SHA `1013d4b`）已经在跑，同一个 `interactive` job 会再执行一次。它的结果可以帮你判断这个失败是必现还是偶发。

## 要回答的问题

1. `port_in_use` 的真实原因是什么？重点区分两种情况：
   - **产品缺陷**：上一轮停止后 Sunshine 子进程（或它的某个监听端口）没有真正释放，引擎就返回了「已停止」。这种情况真实用户会碰到——在应用里关掉「允许远控本机」再打开，就报端口被占用。
   - **测试编排问题**：两个测试脚本连续使用同一组固定端口，前一个的清理和后一个的启动之间存在竞争，或后一个脚本本身的端口选择有问题。
2. `cached_restart_cloud.py` 的失败是同一个原因的连带结果，还是独立问题？
3. 历史上这个 job 是否稳定失败在同一处？翻一下最近几次 `Media Native Control2` 在 `dev` 上的 `interactive` job 结果（例如 run `46753400524`、`46755392137` 以及更近的几次），确认是新引入的回归还是一直存在。

## 目标

- 修掉真实原因。如果是产品缺陷，修引擎/被控端的停止与启动逻辑，让「停止 → 立即再启动」稳定成功（停止必须等子进程真正退出、端口真正释放后才返回；启动遇到可重试的端口占用应有合理的有限等待）。如果只是测试编排问题，用最小改动修测试。
- 在云端验证 `interactive` job 里 `run_lifecycle.py` → `run_exact_modes.py` → `cached_restart_cloud.py` 这段完整通过。

## 做法

1. 新建独立工作树：`git -C O worktree add R/.temp/agent-worktrees/oreach-455-host-port -b codex/windows-host-port origin/dev`。只在这棵树和这个分支上工作。
2. 先读源码确认逻辑，再动手：
   - `tests/media/windows-host/run_lifecycle.py`、`run_exact_modes.py`、`scripts/media/cloud_interactive.py`、`scripts/media/windows_sunshine.py`、`tests/media/protocol/cached_restart_cloud.py`。
   - 被控端生命周期实现：`engine/host/` 下 Windows 相关代码（Sunshine 子进程的启动、端口协商、停止与等待退出），以及测试用的 `windows-host-harness`。
   - `port_in_use` 这个错误码在哪里产生（`rg -n port_in_use`），判断端口占用的方式是什么。
3. 下载并阅读上面列出的证据产物（host 日志、evidence.json），用真实日志定位，不要猜。
4. 云端验证：
   - 完整的 `Media Native Control2` 一轮要一个多小时，原生构建占大头。为了缩短迭代，可以在你的分支上加一个临时的专用工作流：用 `actions/download-artifact@v4` 的 `run-id` 参数直接复用已有 run 的原生产物（`media-native-clients-*`、`media-windows-sunshine-*`、`media-host-tools-*`），只重跑交互这一段。如果你的修复改到了需要重新编译的部分（引擎、harness、Sunshine 补丁），就只重编那一部分。
   - 修复后至少连续两次云端运行通过，确认不是偶然。
5. Rust 格式：本机不能跑 rustfmt。手写代码严格按 rustfmt 默认风格；云端 `cargo fmt --check` 报差异时按它打印的 diff 原样回填。

## 交付

- 把「真实修复」和「分支验证用的临时工作流」分成不同的提交。主代理只把真实修复合入 `dev`。
- 最终报告写到 `R/control2/reports/455-windows-host-port-in-use.md`，内容：
  - 三个问题的答案，附日志证据（文件名、关键行）。
  - 根因、修法、涉及的文件路径和行号。
  - 需要合入 `dev` 的提交 SHA 列表，以及不合入的临时提交。
  - 云端验证的 run 链接和结果。
  - 对真实用户的影响判断：修复前用户在什么操作下会碰到这个问题。
- 工作树干净，全部提交已推送到 `codex/windows-host-port`。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机禁止编译、运行测试、启动 Sunshine/Moonlight/应用或任何媒体。本机只做读写源码、git、Python 静态脚本、`gh` 编排、下载日志和产物。
- 禁止 `rm -rf`、`git clean`、`git reset --hard`。不删除任何分支、标签。
- 只动你自己的工作树和分支 `codex/windows-host-port`。不推 `dev`、不改 PR、不取消别人的云端运行（包括正在跑的 `46792896720` 和打包运行 `46792567756`）、不碰其它工作树。
- 文件保持 UTF-8、LF。提交前跑 `git diff --check`。
- 提交信息：英文前缀 + 简体中文，标题简洁，正文写清原因和验证。代码注释用简体中文，专业风格。
- **不要再派生子代理**。
- 务实原则：只修现实里真会发生、真影响结果的问题。不新增「证据」「哈希核验」类的门禁和脚本，不为理论边角情况加防御代码或测试。
- 主代理在你工作期间不会打扰你；全部结论写进最终报告。
