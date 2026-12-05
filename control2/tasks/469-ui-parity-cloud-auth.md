# 469 · 登录与账号云端复验

先读 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/tasks/466-ui-parity-cloud-review.md`。以 `462-ui-parity-auth-accounts.md`、对应报告和台账 C 项为索引。

- 看两端登录方式、官方表单和详情、Tailscale 授权等待与 Auth Key、添加/编辑服务器与指纹核对、我的账号和显示身份。核对移动/桌面弹窗、按钮顺序、错误态、滚动和跨弹窗回退。不检查主页或扫码取景，扫码确认后的指纹表单可在本区佐证。
- 原型 `js/modal-auth.js`、`js/page-servers.js` 与 `css/{pages,components,shell}.css`；实现 `ui/phone/business/Phone{Auth,Server,Account}Modals.kt`、`desktop/business/Desktop{Auth,Server,Account}Dialogs.kt`、`desktop/DesktopModals.kt` 及相关登入调用。包括所有保存密码显示入口的反向验证：只在登录时输入，不展示已登录账号的密码；不得恢复历史显隐门禁，也不要在报告输出示例密钥或密码。
