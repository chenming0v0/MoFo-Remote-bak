# 503 · 候选过期文案、桌面账号说明与输入法键排

对照 [3ec11ab 六区复验](../reports/466-ui-parity-cloud-acceptance.md#46840470007)。在 `codex/ui-parity-fix` 的隔离工作树内修订；唯一基准为 `C:/Users/HEI/Desktop/MoFo-Remote(3)`（含 `注意事项.md`）。`6c99128` 的云端取证继续独立运行，不覆盖、不取消。

| 范围 | 确认的实差 | 处理与复验 |
| --- | --- | --- |
| 双端选线路窗 | 原型 `js/page-device.js:89` 的不可用行不宣称可连接。正式 `ui/integration/UiProjection.kt:33` 已标记过期和禁拨，`UiModelProjection.kt:34` 仍拼接查询时的「可连接 · 30 秒内有效」。 | 让字幕和徽标共用 UI 投影的过期判断；到期仅保留实际传输说明和「已过期／重新查询」。双端云用例断言到期前、到期以及重查后三态文案，并保留禁拨、重查拿到新候选、人工确认和取消的原验收。 |
| 桌面「我的账号」 | 原型 `js/modal-auth.js:144` 与 `css/components.css:359` 的说明不会把「显示」拆成两个字；正式 `ui/desktop/business/DesktopAccountDialogs.kt:55` 的左右留白使「显示」拆行。 | 对齐说明实际可用宽度；复看桌面说明完整、字色和行间距，其余账号动作及密码隐藏不变。 |
| 手机远控输入法 | 原型 `js/phone-session.js:328`、`css/remote.css:989` 的第二排每侧内缩 4.5%，正式 `ui/session/RemoteKeyboardPanel.kt:280` 固定 `20.dp`。 | 第二排保留与全宽同中心，宽度用 91%；复量横屏截图的两侧留白，保留输入、发送及键盘权限判定。 |

修改前核对 Kotlin 实际路由及布局，并检查 `git ls-files --eol`；提交前查 UTF-8/LF 和 `git diff --check`。只在云端运行应用和测试；固定新 SHA 下载取证，再发六区独立复验。真实网络、控制权限及引擎不改，不推 `dev`、不合并。
