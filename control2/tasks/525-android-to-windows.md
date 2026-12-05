# 525：安卓控制 Windows——接线核对与云端验证

本任务书是唯一指令来源。上下文被压缩后先重读本文件。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`（Git Bash 下同 `/c/Users/HEI/Desktop/MoFo-Remote(2)`，路径带括号必须加引号），Oreach 主工作区 O=`R/Chenova-Oreach`（分支 `dev`，现为 `5dbe0b27dd926f6bf9572b95912b453fd0acdb67`）。**不要在 O 里改任何东西。**
- 辰林 2026-12-02 决定：首版先要「安卓控制 Windows」和「Windows 控制 Windows」。Windows 控 Windows 由任务 521 在修（`windows-s1-runtime` 构建失败）。**安卓控 Windows 目前没有任何云端 job 在测**（见 `R/control2/reports/522-release-gap-ledger.md`），这是本任务要补的。
- 实现原则：媒体链路直接接上游 Moonlight（Android 客户端用 moonlight-android 的解码与渲染）和 Sunshine（Windows 被控端），只写接线，不恢复旧的自研实现。
- 现有可参考的云端 job（`.github/workflows/media-control2.yml`）：`android-client`（Android 客户端真实媒体 instrumentation，Linux + AVD）、`windows-s1`／`interactive`（Windows 上真实 Sunshine ↔ Moonlight 回环）、`android-host-pair`（双 AVD）。先弄清 `android-client` 现在连的对端到底是什么。

## 要回答的问题

1. 从用户路径看，安卓控 Windows 的完整链路是什么：手机上登录、看到 Windows 设备、发起连接、Windows 端批准、配对、出画面、触摸和键盘输入回传、声音、断开。每一步对应的代码在哪，哪些已经接到上游实现，哪些还是占位、未接线或只在测试里存在。
2. 这条链路上有没有**现在就能从源码看出会失败**的地方（例如 Android 客户端与 Windows 被控端协商的端口、配对、编码格式、流配置合同不一致，Android 端输入映射没接到 Moonlight 的输入通道）。
3. 现有云端 job 实际覆盖了这条链路的哪些段，缺哪些段。

## 目标

1. 修掉第 2 问里确认的真实接线缺陷。
2. 给这条方向补一个云端验证。GitHub 托管环境的现实限制：Android 模拟器要 Linux + KVM，Sunshine 被控端要 Windows，两者不在同一台机器上。按可行性依次考虑并选最务实的一个，把取舍写进报告：
   - 两个 job（Linux AVD 与 Windows 被控端）通过内嵌 Tailnet 或其它已有传输在同一轮里真实互连。现有工作流里已有 tsnet testcontrol 和六通道传输的用法可参考；先评估两台托管机器之间能否建立可用的 UDP 通路。
   - 做不到真互连时：在 Linux 上让 Android 客户端连到与 Windows 被控端**协议行为一致**的对端（同一固定版本 Sunshine 的 Linux 构建或现有受控 harness），同时证明 Windows 被控端对外的协商、配对、流配置与该对端逐项一致。这种方式要明确写出它没有覆盖什么。
3. 给辰林一份真机自测清单：他装上安装包后，在自己家里局域网用安卓手机控 Windows 时按什么顺序试、每一步预期看到什么、失败时抓哪份日志。

## 做法

1. 新建独立工作树：`git -C O worktree add R/.temp/agent-worktrees/oreach-525-android-to-windows -b codex/android-to-windows origin/dev`。只在这棵树和这个分支上工作。
2. 先读源码回答三个问题，再动手修；修复和新增验证都在自己的分支上用 GitHub Actions 跑（分支门禁只在临时提交里放开，可用 `actions/download-artifact` 的 `run-id` 复用已有 run 的 APK 和原生产物来缩短迭代）。

## 交付

- 真实修复、新增的验证、临时验证提交三类分开提交，全部推到 `codex/android-to-windows`。
- 报告 `R/control2/reports/525-android-to-windows.md`：三个问题的答案（文件和行号）、修了什么、云端验证方案与取舍、run 链接与结果、没有覆盖的部分、真机自测清单、要合入 dev 的提交 SHA。
- 最终回复只给：这条方向现在的真实状态、修了哪几处、云端验证到什么程度、要合入的 SHA、报告路径。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机禁止编译、跑测试、启动模拟器、应用或媒体。本机只读写源码、git、Python 静态脚本、`gh` 编排、下载日志和产物。
- 不使用真实 Tailscale 账号或任何需要新 secret 的方案；不输出任何 secret。
- 禁止 `rm -rf`、`git clean`、`git reset --hard`，不删分支和标签，不强推。
- 只动自己的工作树和分支。不推 `dev`，不改 PR，不取消别人的云端运行。其他人在 `codex/ui-parity-fix`（界面）、`codex/ci-slim-safe`（CI 精简与缓存）、`codex/windows-s1-runtime-dev`（521）、`codex/preview-packages`（523）、`codex/lan-120fps`（524，负责帧率配置链路）上工作，不要改它们，帧率相关的问题记进报告交给 524。
- 不新增「证据」「哈希核验」类门禁；验证只判真实行为。
- 文件 UTF-8、LF，提交前 `git diff --check`。提交信息：英文前缀 + 简体中文标题。Rust 按 rustfmt 默认风格手写。
- 不要再派生子代理。
