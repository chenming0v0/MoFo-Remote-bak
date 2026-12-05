# 523：出一套辰林能自己装来用的 Windows 和 Android 安装包

本任务书是唯一指令来源。上下文被压缩后先重读本文件。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`（Git Bash 下同 `/c/Users/HEI/Desktop/MoFo-Remote(2)`，路径带括号必须加引号），Oreach 主工作区 O=`R/Chenova-Oreach`（分支 `dev`，现为 `5dbe0b27dd926f6bf9572b95912b453fd0acdb67`）。**不要在 O 里改任何东西。**
- 辰林 2026-12-02 决定：首版先要「安卓控制 Windows」和「Windows 控制 Windows」，他要先自己装上用。安卓作被控端、手机副屏、日本公网后端都延后。所以眼下最要紧的交付是**一份能安装的 Windows 包和一份能安装的 Android APK**，来自当前 `dev` 源码。
- 出包入口是 `Complete Media Release Control2`（`.github/workflows/release-media-control2.yml`，`workflow_dispatch`）。它在 `dev` 上唯一一次候选构建 run `46823600449`（SHA `3fb11b4`）失败：`windows / windows`（job `143263194279`）、`android / build (release, arm64-v8a)`（`143263195810`）、`android / build (debug, x86_64)`（`143263195895`）都失败。之后 `3558120`（允许源码归档写入 1980 年前的时间戳）进了 dev，但没有再跑过候选构建。
- 相关背景：`R/control2/reports/522-release-gap-ledger.md` 第三部分（发布链路缺口，含「候选只接受已审核 expanded lock、仓库里没有」）、`R/control2/reports/470-ci-slim-changes.md`（另一条分支上做过「dev 候选可消费 bootstrap 包、标为预览」的改法，可参考思路，不要直接合并那条分支）。
- 候选构建要消费一轮 `Media Native Control2` 的原生产物（producer run）。`5dbe0b2` 的这一轮正在跑。

## 目标

在云端产出当前 `dev` 源码对应的两份可安装产物，并下载到本机供辰林取用：

- Windows：安装包或便携包（EXE），普通用户可安装运行。
- Android：**arm64-v8a 的 release APK**，已签名，能装到真机上。

这是给辰林试用的**预览包**，不是正式发布：正式晋级（`promote`）的门槛一律不动，不放宽审核锁、签名、验收这些正式条件。如果现有流程只允许已审核锁才能出包，就给 dev 增加一条明确标为预览的出包路径（产物名和元数据里带 preview 标记，`promote` 仍然拒收它）。

## 做法

1. 新建独立工作树：`git -C O worktree add R/.temp/agent-worktrees/oreach-523-preview-packages -b codex/preview-packages origin/dev`。只在这棵树和这个分支上工作。
2. 先拿 run `46823600449` 三个失败 job 的日志，确认各自的真实原因，并核对哪些已被 `1a64ab1`、`3fb11b4`、`3558120` 修掉。
3. 读 `release-media-control2.yml`、它复用的 `windows-control2.yml` 和 `android-control2.yml`、`scripts/release_media/`、`scripts/windows-stage.py`、`scripts/android-release-media.py`、`scripts/package-cloud.py`。
4. 在自己的分支上触发候选构建（分支门禁只在临时提交里放开），修掉挡住出包的真实问题，直到两份产物都生成。
5. 用 `gh run download` 把产物下到 `R/artifacts/preview/<Oreach 提交短 SHA>/`，核对文件大小和 SHA-256，用 Python 静态检查 APK 的 ABI 与签名块、Windows 包的文件清单。**不在本机安装或启动。**

## 交付

- 真实修复与临时验证提交分开，全部推到 `codex/preview-packages`。
- 报告 `R/control2/reports/523-preview-packages.md`：三个失败的根因、修法、要合入 dev 的提交 SHA、云端 run 链接、产物路径与 SHA-256、安装说明（给辰林看的三五行）、已知限制。
- 最终回复只给：是否拿到两份包、路径、要合入的 SHA、报告路径。没拿到就写清卡在哪里。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机禁止编译、跑测试、安装或启动应用。本机只读写源码、git、Python 静态脚本、`gh` 编排、下载产物。
- 媒体链路只接上游 Moonlight／Sunshine 的现成实现，不恢复旧的自研实现。
- Android 签名私钥在 `R/.local/control2-signing`，禁止读取或输出其内容；签名只在云端按现有流程进行。不输出任何 secret。
- 禁止 `rm -rf`、`git clean`、`git reset --hard`，不删分支和标签，不强推。
- 只动自己的工作树和分支。不推 `dev`，不改 PR，不建 Release，不打 tag，不取消别人的云端运行。其他人在 `codex/ui-parity-fix`（界面）、`codex/ci-slim-safe`（CI 精简与缓存）、`codex/windows-s1-runtime-dev`（任务 521）上工作，不要改它们。
- 文件 UTF-8、LF，提交前 `git diff --check`。提交信息：英文前缀 + 简体中文标题。
- 不要再派生子代理。
