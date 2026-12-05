# 467 · 手机主页四页云端复验

先读 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/tasks/466-ui-parity-cloud-review.md`。分区沿用 `460-ui-parity-phone-home.md`，以 `460-ui-parity-phone-home-agent.md` 及总表 A 项为索引。

- 看 `phone-*` 与 `landscape-*` 主矩阵（四页、登录前后、深浅色）；逐一核对外壳、底栏、安全区、我的设备过滤和分组、服务器卡、我的头部与设置，以及远程协助的独有状态。核对「刷新设备／加载更多」实际是否出现以及端内加载可达性。
- 原型 `js/{pages,page-servers,assist,app,core,data}.js` 与 `css/{shell,pages,components,route,tokens}.css`；实现 `ui/phone/Phone{Shell,DevicesPage,AssistPage,ServersPage,MinePage,Components,Model}.kt`、`phone/business/Phone{AssistModals,ApprovalModal,SettingsModals}.kt`、`integration/` 与 `theme/`。只查主页和主页独有弹窗，不查登录账号弹窗、共用选线、引导、扫码及远控面板。
- 短 ID/验证码及受控批准作为本区共享业务议题单列，勿假称已实现。重点判断「我的」首屏任何身份下不露出已登录账号密码，账号弹窗安全归 469。
