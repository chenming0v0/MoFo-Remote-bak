# Moonlight 与 RustDesk 解码内核调研：性能、144 FPS 与可插拔性

日期：2026-12-03

范围：只读检查 MoFo-Remote 当前工作区与公开上游资料；本报告为唯一新增文件，未修改源码、项目配置、任务记录或其他文档。

## 结论

1. **目前没有足够的同机同流数据，能说 Moonlight 或 RustDesk 的解码速度领先多少毫秒或百分之几。** 两边都调用 FFmpeg / 平台硬件解码能力时，实测差异通常更受 GPU/驱动、解码器实现、零拷贝路径、帧排队与呈现策略影响。公开社区中能找到的 FPS、延迟样本混合了不同分辨率、编码格式、机器、连接路径和画面动态，不能拿来做公平的内核对比。
2. **144 FPS 不是“选了内核就能达到”的固定能力。** 144 FPS 的平均帧间隔是 6.94 ms。144 是流输入目标与显示输出目标；主机采集/编码、网络交付、客户端解码、帧调度和屏幕刷新都必须跟上。静态画面时 Sunshine 与 RustDesk 都会按画面变化减少发送帧，统计 FPS 低于目标不一定表示解码器不够快。
3. **对照当前项目，Windows→Windows 路径把 144 列为候选并对主机/客户端做能力探测；Android→Windows 的 Moonlight 能力候选只确认到 120。RustDesk 公开配置和用户记录能确认可选到 120，但目前查到的官方设置文档没有承诺 144。** 因而当前可支持的结论是“Windows 路径具备协商 144 的设计入口，须设备实测”；“Android 和 RustDesk 两边当前都能跑 144”没有证据支持。两边都能请求 120，但稳定实际帧率仍由设备端到端决定。这里不把 120 表述为 RustDesk 已证实的硬上限。
4. **架构可以容纳可选解码后端，但不适合直接塞入两套完整客户端。** 现有 Rust/C ABI 视频 sink 已收完整帧并提供 setup/start/submit/stop/cleanup 生命周期，是合理的适配边界；但 Windows/Android 的实际 sink 都直接绑定 Moonlight decoder 与呈现器。RustDesk 的 `hwcodec` 库可作为候选解码实现评估，不能把 RustDesk 客户端自身当成一个可直接替换的解码 DLL/插件。最小方向是在现有 sink 生命周期内抽出平台解码器适配层，保留 MoFo 的连接、授权、流配置、统计与 UI。
5. **在接入 RustDesk `hwcodec` 前需先解决其上游许可声明。** 公开的 `rustdesk-org/hwcodec` 仓库 Cargo 清单未声明 `license`，仓库根目录也未找到明确 LICENSE；RustDesk 许可讨论列出的独立 `hwcodec` 固定提交 `398e5a8938dd8768ade0fcdc27ea80e8b4b38738` 也没有找到显式许可声明。现有 MoFo 分发了 GPL Moonlight 源码，因此许可审查本来就是构建门禁，不能仅因 RustDesk 主程序采用 AGPL 就推定 `hwcodec` 单独仓库也授予了可再分发许可。

## 性能差异：现有证据能回答到哪里

### 不能给出可信的“快 X%”结论

目前没有找到 Moonlight 与 RustDesk 使用同一客户端硬件、同一条 H.264/H.265/AV1 码流、同一分辨率/帧率/码率、同一硬件解码 API 和同一呈现路径的公开基准。RustDesk issue 与 discussion 中的 30/60/120 FPS、几十毫秒延迟样本是用户排障记录；Moonlight 的 FAQ 也明确指出解码延迟会随硬件、码率、帧率、分辨率变化。这些资料足以说明两者的速度都依赖运行条件，不能证明某个内核恒定快于另一个。

因此当前负责任的回答是：**无法量化两边的固定性能差距；若两边都使用相同设备的硬件解码，单纯换封装未必带来可感知的大幅提升，关键要看数据复制、GPU surface 零拷贝、帧队列和 pacer。** 这句话是基于架构与测试证据的判断，不是跑分结论。

### 144 FPS 的实际门槛

144 FPS 对应每帧约 6.94 ms；120 FPS 对应约 8.33 ms。要让画面持续以目标帧率呈现，还要求：

- 被控端显示/采集源确实提供目标刷新率，Sunshine 选择的编码器与编码预设也能持续输出；
- 客户端硬件解码器支持对应格式、分辨率和帧率，解码输出能及时进入呈现队列；
- 客户端显示器/Android Surface 实际刷新率匹配，Pacer、VSync 与系统合成器没有把帧率压低；
- 网络吞吐与时延抖动能稳定运送相应码率；动态画面才会持续产生目标数量的新帧。

Sunshine 的 Moonlight FAQ 说明它按主机画面变化生成可变帧率内容，静态画面可能只有约 10 FPS，画面变化后才会上升到 Moonlight 设置的最大 FPS。RustDesk 用户报告显示，客户端即使设为自定义 120 FPS，连接统计仍可能停在 30 FPS；这类报告说明配置值不是实际呈现值，无法单凭报告判断瓶颈在采集、编码、网络、解码还是呈现。**目标 FPS、接收 FPS、解码 FPS 和真实呈现 FPS 是四个不同指标。**

### 本项目的 144/120 状态

项目内帧率配置候选为 30/60/90/120/144；现有验收记录指出 Windows Moonlight 客户端探测候选含 120 与 144，Sunshine 受控端也有相应帧率探测档位。但能力必须在两端探测并协商成功，不能因为 UI 有 144 选项就认定实际能稳定 144。

Android 客户端的 `MoonlightCapabilities` 当前候选记录为 120；现有 Android 解码证据来自 x86_64 模拟环境，测试报告中的运行工作流为 failure，样本没有证明 Android 真机持续 120，更没有证明 144。Windows 的本地 sink 回归报告记录了首帧 13/16 ms 和帧计数，这些是初始化/呈现回归数据，不是逐帧解码耗时，也不是 120/144 FPS 验收。

可复核的项目证据：

- `control2/reports/524-lan-120fps.md`：帧率从界面到 Sunshine/Moonlight 的配置链、Windows 144 候选、Android 120 候选及“配置接受不等于持续帧率”的限制。
- `control2/reports/271-native-decoder-success-evidence.json`：Windows sink 首帧时间与 Android 模拟器解码/呈现观测；总工作流标记为 failure，且样本不是 Moonlight/RustDesk 对照跑分。
- `Chenova-Oreach/engine/client/windows/native/moonlight_video.cpp`：Windows 接收协商到的 H.264 帧率，配置上游 FFmpegVideoDecoder、D3D 渲染器与上游 Pacer。
- `Chenova-Oreach/engine/client/android/java/io/github/chenming0v0/oreach/media/client/MoonlightDecoder.java`：Android 使用 Moonlight MediaCodecDecoderRenderer，并按设备能力校验请求的宽、高、FPS。

## 两套“内核”实际包含什么

| 项目 | Moonlight 客户端链 | RustDesk 解码相关实现 |
|---|---|---|
| 传输输入 | GameStream/RTP 帧与切片先由 Moonlight common 层重组为 decode unit，再交给具体 decoder | RustDesk 自己的会话/帧封装先重组，再交给它的解码层 |
| Windows 解码 | 上游 FFmpegVideoDecoder，枚举硬件解码器、设备上下文、像素格式与 renderer；D3D11VA/DXVA 等输出路径与 FFmpeg renderer/pacer 配合 | `rustdesk-org/hwcodec` 对 FFmpeg 的 Rust/C++ 封装，区分 RAM/VRAM 路径并枚举平台硬件编解码能力；需对接其版本化 API 和输出帧格式 |
| Android 解码 | 上游 MediaCodecDecoderRenderer 负责 MediaCodec 队列、Surface 输出、恢复和帧 pacing；MoFo 的 wrapper 记录真实呈现事件 | RustDesk Android 客户端由自己的 JNI/Flutter 数据路径组织解码与绘制；`hwcodec` Android 路径需要单独确认当前实现、Surface/纹理输出 API 及可用性，不能视为直接兼容 MoFo Surface sink |
| 设备与硬件选择 | Moonlight 会按平台选择 decoder、像素格式、硬件/软件路径，并由上游 renderer 管输出 | RustDesk 根据探测缓存选硬件解码器；不同平台、显卡与驱动可能进入不同 RAM/VRAM 路径 |
| 可移植单位 | 可单独替换解码/呈现后端，不能省略 Moonlight 帧组装与上游生命周期 | 可复用经许可确认的 hwcodec crate/适配代码，不能直接把整个 RustDesk 网络/会话客户端嵌入 MoFo |

这里的“Moonlight 内核”也不是一个孤立 decoder 库：它把帧接收、访问单元重组、解码、恢复、同步和呈现联系在一起。解码后端可以有选择，但必须保留输入帧边界、关键帧请求、PTS、错误/恢复通知、缓冲区所有权和 Surface 生命周期等合同。

## MoFo 当前架构与可插拔程度

### 已具备的接入边界

- 平台 sink 有明确生命周期函数 `setup/start/submit/stop/cleanup`。编码帧和时序元数据经统一媒体 API 交给平台 sink，UI 与解码实现隔开。
- Windows 的 `engine/client/windows/native/media_windows.cpp` 创建一个 owner，持有 `Video`/`Audio` sink；`moonlight_video.cpp` 再调用上游 FFmpegVideoDecoder。设置目前只有硬件优先/软件回退一类的布尔选项，没有 Moonlight/RustDesk decoder backend enum。
- Android 的 `MoonlightDecoder` 将 sink 调用适配成 Annex-B H.264，再调用 `MoonlightRenderer.submitPicture()`；`MoonlightRenderer` 继承上游 MediaCodecDecoderRenderer，并通过 Surface/真实呈现 callback 观察输出。它目前不是一个可任意替换 decoder 的接口实现。
- 媒体 API 已有帧格式、帧索引、PTS、keyframe 标记以及平台 decoder observation 事件，这些可作为后端共用合同的基础。

### 需要先解开的耦合

1. **Windows backend 绑定：** `moonlight_video.cpp` 直接 include `ffmpeg.h`、实例化 `FFmpegVideoDecoder`，通过 `PDECODE_UNIT`、Moonlight 帧拉取 callback 和 `MoonlightBridge` 接入。接入 hwcodec 需在这一层设置 decoder factory/adapter，并匹配硬件 AVFrame 与当前 D3D 渲染/观察机制。
2. **Android backend 绑定：** `MoonlightDecoder` 创建 `MoonlightRenderer`，后者继承上游类；`MoonlightAccess` 还通过反射读取上游 MediaCodec 私有状态，支持恢复与观察。RustDesk decoder 若不能直接输出到同一 Surface 并暴露真实输出时间，需要另一套平台实现和观测来源，不能复用 Moonlight 私有反射代码。
3. **当前协议编码格式范围：** Windows sink setup 明确只接受 8-bit H.264 SDR（`moonlight_video.cpp`）。Moonlight 上游可处理的其他编码格式，不代表当前 MoFo 的传输/主机协商合同已经接通；RustDesk `hwcodec` 支持的 H.265、AV1 等也不能只靠更换解码器启用，需要 host capture/encoder、媒体协商、配置与帧校验一并支持。
4. **设置与能力回报：** 当前 UI 没找到用户选择 Moonlight/RustDesk 后端的设置。新增选项应作为偏好传入客户端 sink；每端按选定后端实际探测宽高/编码/位深/FPS，只公布可用模式，初始化失败后明确回退或报错，不应让 UI 选择一个实际没有执行的后端。
5. **统计必须对齐：** Moonlight 当前分别观察解码与呈现。若新后端只报告“packet submitted”或 decoder 初始化成功，就无法比较速度或确认 144；需要相同语义的 decoded/presented 时间戳、丢帧与恢复计数。

### 建议的拼装边界

保持一套 MoFo 连接和媒体合同，在各平台的 sink 层选择实现：

`Moonlight transport/reassembly → MoFo video sink → [Moonlight decoder | RustDesk hwcodec adapter] → platform renderer/Surface`

偏好设置只控制本地客户端解码后端，不改变远端 Sunshine 的编码协议。首个可比目标建议锁定**Windows H.264 8-bit SDR、同一输出 HWND、同一输入 Annex-B 访问单元**；Android 作为第二阶段，先确认 hwcodec 当前 Android Surface API 与许可，再决定能否纳入同一选项。用户若选了当前平台不支持的后端，应显示该会话可用的实际 backend 与原因。

## 建议的公平基准

当前证据不支持跑分数字。若后续要回答“快多少”，建议在相同机器分别跑两个后端，使用同一条从生产路径录制并校验的 H.264 Annex-B 码流，固定 1280×720、120 FPS、相同 bitrate/profile/关键帧间隔和输出 surface；另外单独测 144 FPS。每个测试运行足够长以越过初始化与温控短波动，并至少重复多轮。

同时记录：

- 解码提交到真实呈现的 p50/p95/p99 延迟；decoder-only latency 与端到端 latency 分开；
- 接收/解码/呈现 FPS、各阶段丢帧数、队列深度与等待时间；
- CPU/GPU 利用率、功耗、显存/系统内存传输和颜色格式转换；
- 实际 hardware decoder 名称、驱动、设备刷新率、stream FPS 与持续稳定时间；
- 先测离线重复播放以剥离网络，再测 LAN live stream 以覆盖采集/编码/网络/Pacer。

分别报告“能持续呈现目标 FPS 的成功比例”和“解码延迟分布”。达到平均 144 FPS 但 p95 超过 6.94 ms 或频繁掉帧，不应判为稳定 144。无需把目标 FPS 当固定输出帧率：静态画面要通过持续运动画面/测试图确认能力。

## 上游资料

- Moonlight FAQ：静态画面 FPS、平台差异及 decode latency 口径。https://github.com/moonlight-stream/moonlight-docs/wiki/Frequently-Asked-Questions#why-is-my-frame-rate-low-when-streaming-static-content-from-sunshine
- RustDesk 官方高级设置文档：列出 `custom-fps` 与 `codec-preference` 等会话设置，但未在文档中承诺 144 FPS。https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings
- RustDesk `hwcodec` 仓库：FFmpeg 为基础的硬件 codec library 及平台支持说明。https://github.com/rustdesk-org/hwcodec
- `hwcodec` Cargo 清单：当前公开清单未声明 Cargo `license`。https://github.com/rustdesk-org/hwcodec/blob/master/Cargo.toml
- RustDesk 许可讨论（2026）：列出 `hwcodec` 固定提交并指出独立依赖仓库未找到明确 license 文件或声明。https://github.com/rustdesk/rustdesk/discussions/15801
- RustDesk 自定义 FPS 实测讨论：用户设为 120 FPS 而连接统计未超过 30 FPS 的排障案例，无法单独归因于解码器，不是内核性能基准。https://github.com/rustdesk/rustdesk/discussions/11804
