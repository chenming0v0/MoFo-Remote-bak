# 474｜串流控制面与隧道流水线静态审查

工作区：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`；快照 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`。规则见 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/CLOUD-ONLY.md`。读快照或先确认文件一致。

只审 `.github/workflows/stream-contract-control2.yml`、`stream-manager-control2.yml`、`stream-platform-control2.yml`、`stream-tailnet-control2.yml`、`tunnel-control2.yml`。通读 job、实际调用脚本/测试，区分真实功能或契约测试与结果名单、来源/证据核验。完整比较组内及其他工作流的编译/测试命令、包、过滤参数、平台、事件与路径覆盖；确定是否能在不丢覆盖的情况下去重，不接管其他工作流审查。

最终回复按工作流列 job、精确步骤名、YAML 行号、脚本和关键行、检查内容、分类、删改后的消费者、建议整步删除的各行和数量。可用 Python 标准输入写静态覆盖/依赖检查，不写临时文件，不运行项目脚本、编译、测试或媒体；GitHub 历史由主审查汇总。只报现实问题，疑问单列，不修改文件、不切分支、不派其他代理。
