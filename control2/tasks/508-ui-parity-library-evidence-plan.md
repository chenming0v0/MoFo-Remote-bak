# 508 · 非空收藏和最近连接取证

基于 [手机主页](../reports/467-ui-parity-cloud-phone-home-agent-46845111085.md) 和 [桌面](../reports/475-ui-parity-cloud-desktop-agent-46845111085.md) 的终稿。实现使用 `codex/ui-parity-fix`，原型与规则只读。以下用例只在 GitHub Actions 的预览中运行。

- 仅在明确指定测试场景时往预览的内存存储写入两条 `device-library` 样本。使用正式存储合同加载记录，通过同一 UI 真点回填、删除、取消收藏与清除记录。原型侧只用评审适配器预置两条状态，之后走原型自己的按钮和回填。各自使用当前支持的设备 ID 格式。
- 手机对图覆盖非空最近、点选伙伴回填、非空收藏、取消收藏后的空态。桌面覆盖非空最近、回填、单删和清除、收藏页具名图标及取消收藏。保留前后图、ARIA、可信点击与无连接请求断言。
- 取证基于正常页面和弹窗，不改 `DeviceLibrary`、身份规则、请求协议或引擎。原型 `js/assist.js:154` 与 `js/desktop-pages.js:117` 对照正式 `PhoneAssistModals.kt:46`、`DesktopAssistPage.kt:134` 和 `DesktopDevicesPage.kt:273`。发现的确切可见差在后续同版报告中列出。
