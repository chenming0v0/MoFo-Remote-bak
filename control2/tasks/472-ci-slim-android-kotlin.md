# 472｜Android 与 Kotlin 流水线静态审查

工作区：`C:/Users/HEI/Desktop/MoFo-Remote(2)/Chenova-Oreach`；快照 `9dc4bef4fa6cd133a02b121653f0944d0a637b4a`。规则见 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/CLOUD-ONLY.md`。读快照或先确认文件一致。

只审 `.github/workflows/android-control2.yml`、`desktop-input-kotlin-control2.yml`、`shared-ui-control2.yml`。通读全部 job 和所调脚本，包括 `scripts/android-*.py`、`androidApp/ci/`。区分 Gradle/Kotlin 单测、APK 实际签名、模拟器执行与 XML 方法名单、来源绑定、hash/CRC、证据封存、门禁 mock。查哪些步骤还生产下游真要用的 APK、XML 或 job 输出；核对相近 Kotlin 命令的任务、测试过滤、分支和路径触发，避免把不同覆盖误判成重复。

最终回复按工作流列 job、精确步骤名、YAML 行号、脚本和关键行、检查内容、分类、删改后的消费者及建议整步删除的各行和数量。用 Python 标准输入临时做静态覆盖/依赖检查即可，不写文件、不运行项目脚本、测试、编译或媒体；GitHub 失败历史由主审查汇总。现实影响优先，疑问单列，不改文件、不切分支、不派其他代理。
