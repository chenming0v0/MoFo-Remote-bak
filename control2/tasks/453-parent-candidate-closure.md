# 453：当前候选集成、真实云端闭环与高帧率验收口径

辰林已授权继续修复、提交并推送 dev、维护草稿 PR、使用 temp 工作树和子代理。先读本文件及 CLOUD-ONLY；压缩后重读。当前根仓 R=`C:/Users/HEI/Desktop/MoFo-Remote(2)`，Oreach O=`R/Chenova-Oreach`，原型 P=`C:/Users/HEI/Desktop/MoFo-Remote(3)`（只读）。当前已核实基线：R dev/origin=`229d7dced725dd4fe2848596c6a8f0f6c43e2ccb`，O dev/origin=`6568d4576dcd0588eb5ab0c1f0552f7ea13c6ec3`。

## 当前云端状态与验收用语

- Oreach完整媒体 run `46783657259` / attempt 1 / SHA `6568d4576dcd0588eb5ab0c1f0552f7ea13c6ec3` 尚在执行；Android客户端编译与依赖它的host-pair/scan已失败，Windows/Sunshine作业仍在运行。保留原失败与产物，待它结束后再推进新候选。
- Engine fixture 专项 run `46787000734` / SHA `d356b58cd0125e89b5f2b44217e05e4e6189f939` 失败于 Clippy；owner仍在独立树继续处理。不得改其写集或发消息。
- 根 prototype run `46786062386` / SHA `229d7dced725dd4fe2848596c6a8f0f6c43e2ccb` 的 shared UI 步骤失败；442 owner仍在独立根/子仓树持续闭环。不得改其写集或发消息。
- 449仅一行Android正式测试源码修复，精确提交 `ee228a228aa7f7df36f66cfade0371e1f8eece09`，将 `Set.size()` 改为 `Set.size` 并保留原实现数断言；其云端通过必须由新候选实际建立。
- 449另发现同轮Android host-pair cleanup在无日志时遍历`/proc/*/fd`，因`PermissionError`产生真实失败；精确补丁在owner scratch `out-of-scope-cleanup-449.patch`，摘要 `7414ef1e8d41fa0668fc5ff494ece6804f3056047fff1b7e357aa0d395d88132`。父已读原实现、确认目标文件为LF且`git apply --check`通过。修复写集固定为`O/scripts/media/android_host_pair_cleanup.py`与`O/tests/media/android-host/test_host_pair_cleanup.py`；增加文件/mock回归，证明无日志时不枚举FD、有日志时仍执行原完整writer检查。

## 交付与集成步骤

1. 阅读当前Oreach Android测试源码、449提交完整diff和父cleanup目标源码，确认真实逻辑与任务写集；记录`git ls-files --eol`、UTF-8/LF和diff检查。只集成449精确单提交，不合并整分支。
2. 写入独立父提交：精确cherry-pick 449提交；cleanup仅在补丁核实与原逻辑匹配时按同一项修复。提交英文前缀、专业中文标题和正文。变更进入候选后，由真正GitHub-hosted媒体workflow重新编译AndroidTest并运行原84方法和原13+3+4双端测试；以同SHA、run、attempt、完整源集/XML/artifact为准。
3. 等 Oreach 46783657259 结束后，先保存每个真实失败日志、artifact与API身份。等451 owner最终报告、全文审查并关闭后，再只消费其精确提交。442 UI结果同样等完整报告后只按交付集成。不得替代理修其正在工作的文件。
4. Android cleanup修复后，重新执行对应host-pair cleanup；不借真实主候选前置APK失败作为cleanup验收。
5. 新Oreach候选推送后只保留四个dev→main草稿PR，不合并/发布/部署；更新Oreach PR和根gitlink/PR，完整推送顺序遵守Onexus→Oreach→Ornova→根仓。保留根仓261/265报告WIP。
6. 清理工作树：先盘点所有worktree的owner/运行状态、dirty状态、分支ref和交付报告。保留`.local/wt/and`、`win`、`ui`、`md`及所有仍有owner的树；只移除已完成、干净且报告/提交已确认保存的历史临时checkout。删除checkout之前保留分支ref，不删分支、提交、标签或报告；不得clean/reset/rm-rf。

## Moonlight与120 FPS验收合同

- 必须继续使用固定版本Moonlight正式`FFmpegVideoDecoder`、其硬件候选/软件回退和Moonlight pacer/renderer链路；不重写自研视频解码器。既有30 FPS模式探测、配置回执、decoder build、单帧或软件renderer smoke均不是120 FPS验收。
- 120 FPS的被测配置必须在同一会话确实到达host capture/encoder与client Moonlight stream request；记录实际接受的分辨率、帧率、编码器和decoder backend。输入配置/协商成功本身只算前置通过。
- 真实性能至少绑定同一SHA/run/attempt/session和素材。连续运行30秒；预先固定预热3秒后的12秒窗口，记录服务器真实编码帧、客户端唯一decoded与presented累计值和单调时间戳、呈现间隔分布、pacer/render drops、队列年龄及帧身份/PTS。要求该固定窗口内decoded、presented实测速率都≥120 FPS，且帧身份正确、无持续队列增长和被隐藏丢帧。未达120则记录准确值并判该目标未验收。
- 要声明硬件解码，必须采到实际选中的Moonlight decoder backend、AVHWDeviceContext/帧格式及adapter身份；`VDS_AUTO`配置、GPU型号、GPU利用率或decoder名称不足以证明。要声明显示侧120Hz，须记录同窗口实际活动显示模式与Present/DWM帧时间；只有Present提交速率时明确记为提交速率，不称显示呈现成功。
- 任务294已核实目前个人仓库无已登记self-hosted runner；标准GitHub Windows hosted媒体证据是720p30软件解码，VDD又被镜像`testsigning Yes`前置策略拒绝。因此当前不能宣称120 FPS硬件/显示验收通过；代码/测试先准备好并用能访问的真实云环境运行，GPU/≥120Hz/合规显示条件缺少时如实阻断，不伪装runner、不改安全门槛。
- Android若单独主张120 FPS，需要真实ARM设备、硬件MediaCodec选择证据、实际≥120Hz面板与FrameTimeline/SurfaceFlinger时间；API34软件AVD只做兼容性验证。

## 约束和禁止项

遵守`R/control2/CLOUD-ONLY.md`：本机只Git、源码/文档、Python AST/文件/归档/hash、GitHub编排；禁止本机编译、格式器、应用、媒体、设备、socket和浏览器。操作前写方案、读源码、核换行；精确add/commit --only，不丢用户WIP，不全目录暂存；只报现实问题。代理任务必须先写详细`control2/tasks/*.md`再派发，明确参考路径、唯一写集、临时逻辑复现、原回归和不派生代理；运行期间不发消息，完成后先读全文报告再整合。
