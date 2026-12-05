# 442：UI 独立分支持续云端验收

状态：已确认基线及原构建逻辑，开始独立云端闭环。

## 实施前方案

Owner：`codex-d924434d`，独立执行。全文读取任务442、CLOUD-ONLY、436/432完整MD与JSON、423/425/426报告；后续压缩重读任务。

- WR：`C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/root-442-ui-cloud`，分支`codex/ui-continuous-cloud`，基线`e96a3f4363f99ab4952223b0b424dc067682fca3`。
- WO：`C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-442-ui-cloud`，分支`codex/ui-continuous-shared`，基线`448b0868f376691f1ca1e7d1da038d687fb2708c`。
- 初始两树干净，暂存和工作区diff检查通过。两workflow和根构建文件均UTF-8/LF。根gitlink起始为`b6646467d70076b002da774a97a99b7ef2e5a03d`；子模块保持未初始化。
- P：`C:/Users/HEI/Desktop/MoFo-Remote(3)`只读。证据和临时Python脚本保存在`C:/Users/HEI/.fastctx/world/conversations/codex-d924434d/scratch`。

原逻辑：根commonMain/commonTest直接挂载正式共享源码；main来源校验先于主编译，test来源校验保留主输出依赖；Shared UI执行`:app:desktopTest`。根依次构建Wasm/测试、正式根Playwright、打包来源及像素证据。全部原门槛保持。

写集：WR的design-preview构建/来源验证及UI接线、accessibility专用测试/fixture和Demo批准夹具/回归；WO的commonMain ui/phone、desktop、theme、session及对应测试，公共CurrentStream测试仅按真实失败最小修复类型或调度前提。两workflow只添加指定精确分支push/非PR guard。公共domain/controller/input bridge只读；发现真实缺陷提供最小复现与delta。

1. 精确添加独立分支触发与guard；先提交并推Oreach，再将根gitlink精确更新为已推对象并推根。每次先查自动运行避免重复。
2. 锁定每轮run/head/attempt/checkout/gitlink，下载API、原日志及原始ZIP，核size/digest/CRC和源码hash。
3. 根据真实编译或XML失败建立临时Python复现；写集内修复后精确commit并持续同SHA云端复验。
4. 实际逐XML/方法核420/433首流barrier/428合同/D019/D025/423六项无障碍，以及全部共享/预览用例，无失败/错误/额外skip。源清单不代替执行。
5. 原168交互、157业务PNG、64组三联完整执行，逐张审图，含425手机竖图玻璃、离线底色、desktop/compact列表/添加行和滚动可达性。
6. 最终记录完整提交序列、两个精确SHA/gitlink、干净状态、每轮来源收据和实际完成边界，更新本MD与JSON，父报告不提交。

## 云端过程记录

1. WO `503c79671d5f469e90104d868543362c6f5361a0` 已先推；WR `c5d555327a51e23e2a49595e603ac73b05e018fe` gitlink 精确绑定该对象后推送。两项为精确workflow授权变更。
2. Shared UI run `46776595379` attempt 1 成功。原始artifact `15553927971`：142280 bytes，SHA-256 `42a21df93baf62b97108850e8389243d71f23e438fff4cf248063f7fdba32ce9`，API size/digest及ZIP CRC通过。53份XML逐方法365项全部passed，无缺失、额外项、失败、错误或skip。API head、实际checkout及Git tree均已匹配。
3. 根 run `46776737537` attempt 1 在Kotlin 2.4.21插件解析阶段失败，XML/PNG为0。固定插件POM当前HTTP200且同版本Shared UI成功，按授权rerun failed。
4. 同run attempt 2 已真实通过main/test来源门禁、共享生产和测试Kotlin/Wasm编译，并执行61份XML的392项：386 passed、6 failed、0 error、0 skipped、0 missing。失败仅为六项accessibility首次ComposeViewport装配等待。该attempt的artifact `15555008498`：194786 bytes，SHA-256 `0a9e8e9a3276299d03c212ac3a01764811a1bfc64a8bec71e1bfa293ff34e04e`，API/CRC通过。API仍列出attempt1旧artifact，已按failure.json的run_attempt排除旧产物，分开保留。
5. 根 `467af78a648c82466ef63dbe5c44deeb1b062aa3` 仅为专用accessibility夹具补充真实耗时、宿主尺寸/挂载/DOM诊断，保留10秒等待和原断言；已推并自动触发run `46778792657`。待实际DOM判定Skiko/WebGL/组合阶段，不能用XML报告时间推断实际等待耗时。

6. 诊断run `46778792657`实际宿主DOM全部显示WebGL2不可用，尺寸320×240且已挂载，真实等待10000–10008ms。修复根提交`4e97b20dea7edca5799431a733cb6201f9bbd423`新增`design-preview/karma.config.d/webgl.js`，保留原启动器名字，改Chrome基类并显式启用ANGLE SwiftShader。原六项测试内容逐字保持。
7. 新run `46780445897` attempt 1 的构建/Wasm测试步骤与来源装配均已成功，当前正在执行完整正式根交互/截图矩阵。等待最终原始归档核全部XML、168交互、157业务图、64组三联与逐张实际PNG。 当前官方run仍处该步骤，未取消或重复触发。

仍在持续云端闭环；本节为检查点。当前图片尚未下载审查，pixel_pass=false。
