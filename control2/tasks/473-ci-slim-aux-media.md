# 473｜媒体辅助流水线静态审查

工作区：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`；快照 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`。规则见 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/CLOUD-ONLY.md`。读快照或先确认文件一致。

只审 `.github/workflows/media-source-control2.yml`、`media-transport-control2.yml`、`ocr-fixture-control2.yml`、`virtual-display-control2.yml`。通读所有 job 和实际调用脚本，区分源码拉取/编译真正需要的固定版本、运行/设备测试、数据 fixture 验证，与同轮/跨轮只证明来源、hash、归档内容的门禁。确认副作用、产物和下游使用点；如怀疑重复，比较具体命令、过滤、runner 与触发范围，不接管其他工作流审查。

最终回复按工作流列 job、精确步骤名、YAML 行号、脚本和关键行、检查内容、分类、删改后的消费者、建议整步删除的各行和数量。可用 Python 标准输入做静态核对，不写临时文件，不运行项目脚本、编译或测试；GitHub 失败历史由主审查汇总。只报现实问题，疑问单列，不改文件、不切分支、不派其他代理。
