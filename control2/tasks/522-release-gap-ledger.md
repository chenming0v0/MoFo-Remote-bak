# 522：离首版发布还差什么——现状台账与发布链路缺口

本任务书是唯一指令来源。上下文被压缩后先重读本文件。只读调查加文档，不改任何源码和工作流。

## 背景

- 根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`（Git Bash 下同 `/c/Users/HEI/Desktop/MoFo-Remote(2)`，路径带括号，必须加引号）。三个子仓 `Chenova-Oreach`、`Chenova-Onexus`、`Chenova-Ornova`，GitHub 上都在 `chenming0v0/` 名下，各有一个 `dev → main` 草稿 PR（根 #9、Oreach #8、Onexus #8、Ornova #10）。
- 产品目标见 `R/README.md`、`R/立意.md`、`R/PLAN.md`。目标版本 `v0.1.0-control2.1`，尚无 Release。
- 过程文档在 `R/control2/`。其中 `TODO.md`、`CI-STATUS.md`、`FEATURE-ACCEPTANCE.md`、`RELEASE-CHECKLIST.md` 已经落后于实际：`CI-STATUS.md` 还停在首轮，`TODO.md` 没有记录 460 之后的工作。`STATE.md` 文末有按日期追加的最新进展，`reports/` 和 `tasks/` 按编号保存。
- Oreach `dev` 现为 `5dbe0b27dd926f6bf9572b95912b453fd0acdb67`，新一轮云端检查刚触发。
- 辰林 2026-12-02 决定：手机副屏（虚拟显示）**不作为首版发布条件**，因为没有云端设备可跑，等他回家后再做；首版先保证远程连接功能。台账里把副屏及 `Virtual display control2` 的红灯单列为「延后，不阻断发布」，发布链路里凡是把它当必需项的地方要指出来。
- 已有人在做、**不归本任务**：界面与原型对齐（`codex/ui-parity-fix`，任务 460–507）、CI 精简与 Windows Native 编译缓存（`codex/ci-slim-safe`，任务 470–474）、Android 双端失败（任务 520）、Windows S1 构建失败（任务 521）。台账里要列出它们的状态，但不要去调查或修它们。

## 要做的事

1. **四仓云端现状**：用 `gh` 查四个仓 `dev` 头提交上每个工作流的最新结果（成功／失败／进行中，失败到 job 和步骤），以及四个草稿 PR 的 required checks 状态。Oreach 的结果以 `5dbe0b2` 这一轮为准，没跑完的如实标「进行中」。
2. **功能验收对照**：逐条对照 `FEATURE-ACCEPTANCE.md` 和 `TODO.md` 顶部未勾选的 13–29 项，判断每条现在的真实状态：已有同 SHA 云端证据／代码已有但没有云端通过证据／未实现／被外部条件阻断（写清缺什么，例如合规的虚拟显示驱动签名 runner、公网 VPS、GPU 或 120Hz 设备）。依据必须是报告、run 结果或源码，给出出处；找不到证据就写「未见证据」，不要推断为通过。
3. **发布链路缺口**：读 Oreach `.github/workflows/release-media-control2.yml`、`scripts/release_media/promote.py`、`acceptance.py`，以及根仓的 `control2.yml`、`scripts/` 下的 collector 和两个 checker。回答：从「dev 全绿」到「三仓 Release 加四组产物下载校验」中间还缺哪些没接通的环节。已知一条：`promote.py` 要求名为 `release-acceptance` 的 job 成功，而现有 Media 工作流没有这个 job。逐项写出缺口、涉及文件和行号、接通它需要做什么。只写方案，不实施。
4. **建议的收尾顺序**：按依赖关系排出从现在到发布的步骤，标明哪些可并行、哪些必须等别的先绿、哪些需要辰林决定或提供外部条件。

## 交付

- 报告 `R/control2/reports/522-release-gap-ledger.md`：上面四部分，结论先行，表格为主，每条带出处。
- 重写 `R/control2/CI-STATUS.md` 为当前四仓云端状态（旧内容整体移到文件末尾的「历史」小节保留，不删）。
- 在 `R/control2/TODO.md` 末尾追加一节「2026-12-02 收尾台账」，列出真实剩余项并链接到 522 报告；不改动上面已有的行。
- 这些文件不要提交，留在工作区给主代理审。
- 最终回复只给：最关键的五条剩余项、需要辰林决定的事项、报告路径。

## 硬性约束

- 遵守 `R/control2/CLOUD-ONLY.md`：本机禁止编译、跑测试、启动应用或媒体。只读源码和文档、用 `gh` 查询、写上面三个文件。
- 只写这三个文件。不改源码、工作流、其它报告和任务文件；不切分支、不提交、不推送、不触发或取消任何云端运行。
- 根仓工作区有 120 多项其他代理的未提交文件，原样保留，不整理、不暂存。
- 文件保持 UTF-8、LF。
- 不要再派生子代理。
