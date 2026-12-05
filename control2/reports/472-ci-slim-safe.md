# 472｜CI 安全精简分支

基线为 `origin/dev` 的 `3558120ddf4b5722145e9f2adc5ddb7ffbd1d233`，交付提交为 `codex/ci-slim-safe@a8875af31efe9c56ec4e7dbc5fbec4fe537ca13b`，工作树为 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.local/wt/ci-slim-safe`。按 471 的清单逐项移植。`771ad4e` 仅用于源码对照。文中的文件路径相对 Chenova-Oreach 根目录。[471 盘点](471-test-gate-inventory.md)

## 工作流与覆盖数量

|口径|3558120|精简分支|差值|
|---|---:|---:|---:|
|工作流 YAML|17|17|0|
|job 定义|54|53|−1|
|step 定义|407|403|−4|
|media-control2 的 step|150|152|+2|
|media-transport-control2 的 step|17|11|−6|
|全仓 Python `test_` 函数或方法定义|675|671|−4|
|发布 policy 两个文件的测试方法|14 + 2|14 + 3|+1|
|Android 扫码设备 `@Test`|23|23|0|

对 Git 树解析 YAML，矩阵按定义计一次，复用 workflow 按其定义计一次，临时分支验证入口不计。MTU 和 shared-ui 各少一次命令，均在原有 step 内。扫码省一项绑定 step，缓存重启省一项重复核验 step，Tailnet 省一个含六个 step 的 job。Windows Native 增加工具准备、两层缓存及统计四个 step。Python 数量来自 AST，不展开 `subTest`，也不与 Kotlin、Rust、设备运行次数相加。

Python 定义差额来自扫码 14→12、Android 归档 2→3、旧套件读回 3→0、Tailnet 6→5、构建集成 14→15。Windows 交付/JUnit 7→7、发布打包 14→14、Android 原有两项归档用例均保留。MTU 入口仍发现 5 项协议测试和导入的 2 项来源测试。扫码、安装布局和 JUnit 中按变体运行的拒收断言见下表。

## 删除或改写的逐项依据

|471 条目|改动及仍由谁拒收错误输入|
|---|---|
|1548，MTU 来源重复执行|`media-source-control2.yml` 在 `protocol-mtu` 中只运行 `mtu/test_evidence.py`，其中导入 `test_source_evidence.SourceTests`。保留 transport 工作流原有独立事件入口、真实 Opus/ENet、端点绑定及人工 pcap 解析。|
|1548，Tailnet consent|`media-transport-control2.yml` 删除独立 `tailnet-consent`。同工作流 `transport (tailnet)` 经 `transport/run_cloud.py` 调用相同授权启动器，错误退出传播，`finally` 收集子目录证据。消费者应从矩阵作业工件取授权证据。|
|1549，共享 UI|`shared-ui-control2.yml` 保留 `test_prototype_assets.py` 的默认字形比较、资源检查、几何负例及真实 Gradle；去掉同一 shell 块的生成器默认核对命令。|
|1550，扫码|下载同 run/attempt 命名的 app/test 工件，按扫码包执行 instrumentation。保留五个业务类，按当前 Kotlin 源码枚举其方法，允许新增方法。实际开始/终态集合、runner 总结和 `numtests` 均须自洽。去掉单独 APK 来源账本、固定 23、成功时二次读回及 seal 哈希。失败的设备启动或 action 仍写失败结果；模拟器 action 失败也把同一失败写入 JUnit；正常执行归档日志与 JUnit。|
|1550，扫码拒收|`test_scan_evidence.py` 在不传 contract 的入口验证重复开始、孤立结束、数量错误、跳过、失败、崩溃、缺 runner 完成和非零退出。执行级夹具覆盖安装/准备/采集失败、ANR、重启、只写 `passed`，以及整类缺席但自报数量一致。带 contract 的媒体配置测试继续检查预期集合。|
|1551，Android 双端配置|移除 `stream_suite_summary.py`、其三个账本读回测试和配置场景外层重封。`stream_suite.py` 保留 APK/producer 绑定、逐场真实验证、退出码和报告。shell 收到非零状态后整轮失败；`test_stream_change_collection.py` 故意让第四场失败，检查继续跑完七场、错误数与原退出码。其他双端场景的采集、清理和审计继续执行。|
|1551，交互包|`prepare_interactive.py` 的同轮交互输入按工件名、安全路径、构建状态与实际组件验收，覆盖错组件与未构建。当前基线的 Android 暂存、Android runtime 和两个重启入口共享完整 `verify()`，故保留这些入口及损坏字节、错 run 的定向回归。|
|1552，Windows JUnit|取消硬编码 96/26 等总数和方法名单。正式 Windows 仍运行 Gradle，并按实际源码和关键类核对 XML，拒绝缺 XML、缺项、失败、意外跳过。未开启双机环境的单个 cloud case 保持其专用语义。`mode_probe/test_delivery.py` 的暂存、漏探针和递归依赖三项继续执行。|
|1552，旧输入源码清册|移除 `writeInputSourceManifest`、每个输入源文件的 Git blob 及清册复报。Linux/Xvfb 继续按 Gradle 原有源集编译真实队列和 Mapper，校验编译/测试任务实际执行、两类实际结果以及逐例失败和跳过。|
|1552，Windows 安装树及宿主|改为保留发布身份和已安装布局，逐件要求原生 DLL、各解码/音频依赖、宿主资源、组件 SPDX、Rust/Go/Oreach 与媒体源码包。取消整树逐文件 SHA 复报和安装处 Sunshine EXE 标记摘要；继续拒绝错 integration/revision、驱动混入，保留实际装载、上游来源审计与正式候选资产哈希。|
|1552，Android ELF|移除装载段指纹生成及 strip 前后比较，保留 APK 的库集合、ABI、ELF64、对齐、SONAME、动态导出、绑定与来源材料。回归覆盖非 ELF 和缺必需导出，最终 APK 逐个删 DSO 的拒收与设备装载用例保留。|
|1553，缓存重启|`cached_restart_cloud.run()` 已调用 `validate_result()`。移除成功后的同输出 CLI `verify`，最终交互汇总读取原步骤 outcome，跳过/失败仍拒收。保留诊断用 `verify` 子命令和证据上传。|
|1553，Tailnet 源码字串|只删除精确命令拼写及 `source.index` 顺序方法。保留真实 testcontrol、同意/撤销、九阶段 join 顺序、零测试、重复、ignored、失败/恐慌日志、错 Git blob 与缺依赖。|

## 必须保留项

|基线测试位置|覆盖及核对方式|
|---|---|
|`test_packaging.py` 62、72、82|隐藏文件字节变更、额外实体、重复清单、实体缺失、内层校验清单被改。|
|同文件 90、107|ZIP 路径穿越、盘符、反斜杠、大小写碰撞、符号链接、合法隐藏文件解包读回。|
|同文件 113、119|候选 SHA、attempt、锁等身份字段与 REST run 来源、分支、workflow、完成状态。|
|同文件 212、236|普通用户安装包中出现驱动，正式晋级缺实际播放音频、签名不合格、缺 R8 场景或候选摘要不符。以上九个测试方法的 AST 与基线逐一相同。|
|`test_android_archive.py` 两项与 `ReleaseNativeLoadTest`|保留最终 APK 各必需 DSO 缺失与绑定缺授权 API 的拒收，以及设备实际装载。两个原有 Python 回归在发布 policy 和 Android 定向 run 都运行。新增一项检查最终 APK 的错误 SONAME 和缺失导出。|
|设备、网络、来源与授权|Android 相机/Picker、双 AVD、Android/Windows 音频与 ABI、Windows S1/交互、WASAPI/Opus、Rust/Go 实网、驱动验收和恢复的测试源保留。保留其 testcontrol、JNI、媒体样本、许可扫描器与错误输入。各工作流有各自运行结果，见下节。|
|现役发布检查|`producer.validate_run`、`promote.py`、`acceptance.py`、来源 ZIP/SPDX 生产与验证继续使用当前 dev 实现。policy 保留 `test_packaging.py` 与 `test_android_archive.py` 两条真实命令。471 针对参考分支 `producer.select()` 和 preview 政策的建议不适用于本基线。|

## 云端验证

|分支验证|结果与证据|
|---|---|
|Release policy|四轮通过。最后一轮 14 项打包与 3 项归档通过，包括逐一缺源码/SPDX、最终 APK 错 SONAME 和缺导出。[首轮](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830233189) · [新增 SPDX 拒收](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830928806) · [扫码收尾修复后](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46834385817) · [缓存改版后](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866166663)|
|Android 定向验证|最终 50 项通过，分别为归档 3、扫码 12、配置 19、场景 13、失败收集 3。使用临时定向 job，正式签名与候选构建跳过。[初轮](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830238822) · [扫码收尾修复后](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46834391346) · [缓存改版后](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866176255)|
|传输矩阵|QUIC、Tailnet 均成功，尾网作业内保留完整真实授权启动器运行及失败传播。[矩阵 run](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830244063)|
|独立 stream-tailnet|5 项日志/来源回归通过，真实 testcontrol 与九阶段撤销作业成功。[Tailnet run](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830248629)|
|共享 UI|14 项原型/几何回归及 Gradle 实际编译与测试通过。[Shared UI run](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830253199)|
|桌面输入|Xvfb / Gradle 实际运行 10 项，错误、失败和跳过均为 0。[桌面输入 run](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830257784)|
|首轮完整 Media|原始音频子脚本限制 dev/main，此轮 WASAPI 在初始化拒绝分支。MTU 7 项文件回归和原生测量已成功。经辰林确认取消该轮，释放分支串行锁。[首轮 Media](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830226628)|
|修正入口后的完整 Media|整轮失败。Windows Native、WASAPI、来源、MTU 和 Android 单端通过。扫码工件记录 23 项通过，相机、Picker 均通过。双 AVD 多场退出非零及清理读取 `/proc/.../fd/0` 权限错误与基线相同。Windows S1 构建失败，依赖的 S1 运行跳过。交互准备后实际宿主报 `port_in_use`（10048），原生重启也未通过，汇总如实失败。[完整 Media](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46830923041)|

## 合并注意事项

- 已推送交付分支，与当时远端 `dev@5db99abaa8049338ceb514c53790c6b739920e65` 的 Git 三方合并检查无冲突。临时验证 job、输入及音频分支权限已撤回。静态检查通过了 17 份工作流 YAML、255 个 Python 文件的 AST、105 个直接脚本路径及 `git diff --check`。最终 `windows-native` 的实际运行步骤与整合热跑一致，正式缓存按 `dev` / `main` 作用域保存。
- 分支试验使用独立的 GitHub Actions 缓存。合并后，`dev` 在自己的可读缓存缺失时会先完成一轮冷跑，再供后续运行复用。签名、对应源码、ABI、重启和音频判断随每轮构建执行。
- 独立 Tailnet 工件的取证路径变化。取 `transport (tailnet)` 上传的 `media-transport-tailnet-…` 工件根目录下 `tailnet-media-consent/`。扫码消费者取 `result.json`、`scan-junit.xml` 和原始日志。双端配置详情从 `stream-configuration/suite-status.json` 读取。
- 471 记录 Windows Native 曾耗时 38 分 24 秒，其中构建与打包占 30 分 08 秒。本次分支运行采用 bootstrap。每轮重新验证实际包、官方签名与对应源码，并运行 ABI、重启、真实设备和音频检查。
- `dev@3558120` 原有完整 Media 在 Android 双端工作流出现多场 runner 非零及 `/proc/.../fd/0` 读取权限错误。该版本的 Windows S1 暂存日志另明确拒收 bootstrap expanded lock；仓库中未检出已审核 expanded-lock JSON。正式发布仍需审核锁、同 SHA producer 和实际 `release-acceptance`。[基线 Media](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46825289448)

## Windows Native 跨运行缓存

- `windows_native_cache.py` 校验 ccache `4.12.2` 官方归档的 SHA256。对象库与下载包分别保存在 runner 临时目录，`actions/cache` 固定在 `0057852bfaa89a56745cba8c7296529d2fc39830`。
- 下载缓存按架构与上游锁恢复。MSYS2 依据本轮实际包版本或审核锁选用归档，补齐所需文件。每轮继续校验上游摘要、Git blob、包签名、对应源码与许可，保存时剔除过时的包和签名。
- CMake launcher 用于依赖、客户端及 SDL 音频工程。OpenSSL 与 x264 用 `CC`，FFmpeg 配置显式指定 `--cc` 与 `--cxx`。对象库按工具链恢复候选，ccache 按已验签编译工具包的身份、编译器文件、编译参数和预处理内容判断命中。每轮配置、链接、安装、暂存和组装源码包。
- 仓库变量 `OREACH_DISABLE_NATIVE_CACHE=true` 可恢复常规无缓存构建。正式缓存由成功的 `dev` 或 `main` 作业写入，试验使用独立分支缓存。

|第一版同提交 `a1b00c1`|构建与打包|整个 job|ccache 命中 / 未命中|
|---|---:|---:|---:|
|[首次运行](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46838430462)|31:32|39:45|57 / 2,578|
|[第二次运行](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46839956630)|33:18|42:28|57 / 2,578|

第一版第二轮未恢复任何一层缓存。两轮使用相同的 runner 镜像 `20261123.376.1` 和 GCC 包 `16.2.0-7`。UCRT64 的 `headers`、`crt`、`libwinpthread`、`winpthreads`、`ca-certificates` 和 `openssl` 六个包更新，使两层缓存的整套工具链键同时失效。两轮七个第三方库的编译项均为零命中。

|编译缓存改版 `b805f0d`|冷跑|热跑|少用时|
|---|---:|---:|---:|
|构建及打包步骤|37:35|23:17|14:18（38.0%）|
|整个 `windows-native` job|45:46|31:06|14:40（32.0%）|
|准备并验证源码与 MSYS2 包|7:58.2|6:24.6|1:33.6|
|构建七个固定第三方库|22:54.6|11:30.1|11:24.5|
|构建及链接客户端|2:02.0|0:39.0|1:23.0|
|暂存运行库与生成源码包|4:39.8|4:42.6|多 2.8 秒|
|七个第三方库编译对象命中|0 / 2,058|2,057 / 2,058|—|
|全 job ccache 命中 / 未命中|57 / 2,578|2,206 / 429|—|

两轮使用同一提交、相同的 63 个 UCRT64 包版本和编译器命名空间。热跑恢复编译对象 13,493,691 字节与上游下载归档 360,859,119 字节，分别用 2 秒和 3 秒。对比上一版第二轮，构建打包少 10 分 01 秒。缓存改版首轮从空缓存构建，构建打包比上一版首轮多 6 分 03 秒。[冷跑 job](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46865973279/job/143407419509) · [热跑 job](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866156519/job/143433966562)

两轮均通过上游签名篡改拒收、同源码 ABI、Moonlight 配置、Rust 实际装载和重启、真实 WASAPI 和 SDL/Opus 音频。分发 DLL/EXE 的 21 个文件名相同，其中 3 个文件的 SHA256 一致。两轮分别生成链接输出与发布证据。[冷跑](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46865973279) · [热跑](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866156519)

`b805f0d` 热跑复用了上游源码缓存，仍重新下载了 242 个 MSYS2 实体。随后将上游与 MSYS2 目录分别纳入缓存路径，并按包类型和文件名检查保留集合。

|MSYS2 定向验证 `35c5062`|从空缓存|热缓存|
|---|---:|---:|
|恢复后、验签前的 MSYS2 归档及签名|0|242|
|本轮复用 / 新下载实体|0 / 242|242 / 0|
|验签后实际保留实体|242|242|
|源码准备、官方验签和许可提取|7:28.7|1:57.9|

下载镜像与上游归档缓存合计 1,094,251,372 字节。两轮核对了 63 个实际安装包及相应归档、签名与许可，冷/热复用结果见日志。该步骤少用 5 分 30.8 秒。[下载冷跑](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46879390450/job/143454143242) · [下载热跑](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46879575355/job/143460278649)

### 两层热缓存整合实测

整合热跑 `35c5062` 的构建打包用时 **19:11**，整个 `windows-native` 作业用时 **27:29**。与第一版第二轮缓存失效时的 `33:18` 和 `42:28` 相比，分别少 **14:07（42.4%）** 和 **14:59（35.3%）**。[整合热跑](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46882010107/job/143463321418) · [第一版第二轮](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46839956630/job/143337696495)

|整合热跑阶段|实测|
|---|---:|
|恢复已缓存下载 / 编译对象|0:14 / 0:03|
|源码准备、验签及许可|2:55.1|
|七个固定第三方库|11:47.6|
|客户端构建与链接|0:41.5|
|运行库暂存及源码包组装|3:46.7|
|MSYS2 归档和签名复用 / 新下载|242 / 0|
|七个固定第三方库编译对象命中|2,048 / 2,058|
|全 job ccache 命中 / 未命中|2,197 / 438|

整合热跑发布了带当前 run 和 attempt 的源码及运行库工件，记录了 21 个分发 DLL/EXE 的摘要。官方签名篡改拒收、ABI、Moonlight 配置、Rust 实际装载和重启、真实 WASAPI 以及 SDL/Opus 全部通过。Windows Native 的结果以该作业为准。完整 Media 工作流的 Android 双端、Windows S1 和交互失败另见上文。[Windows Native 日志](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46882010107/job/143463321418)
