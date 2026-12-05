# 471｜引擎与锁文件流水线静态审查

工作区：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`；快照 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`。规则见 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/CLOUD-ONLY.md`。读快照或先确认文件一致。

只审 `.github/workflows/engine-control2.yml` 和 `.github/workflows/lock-refresh-control2.yml`。通读全部 job 及其调用脚本，重点检查 `engine/ci/`、测试清单、来源/evidence 与真正的 Rust 编译、测试、fmt、clippy、锁文件生成之间的界线；确认上传件、job/step 输出和下游消费者。可以查其他工作流中的具体引用/重复命令，不接管其审查。

最终回复按工作流给出 job、YAML 行号、精确步骤名、脚本和关键行、检查内容、分类（保留/建议砍/建议放宽/拿不准）、删改后的输入与产物依赖。列明建议整步删除的各行及数量，归并保留项时列出范围。用即席 Python 标准输入做静态依赖/覆盖检查即可，不写文件，不执行项目脚本、构建、测试或媒体；主审查查询 GitHub 历史。只报现实影响，疑问单列。不修改、不切分支、不派其他代理。
