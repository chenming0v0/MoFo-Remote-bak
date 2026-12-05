# 468 · 设备详情与连接云端复验

先读 `C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/tasks/466-ui-parity-cloud-review.md`。以 `461-ui-parity-device-connect.md`、对应报告和台账 B 项为索引。

- 看双端在线、离线、设备详情、设备选线、默认线路、失败候选、进度、失败换线；主矩阵只用于确认入口，不能代替二级状态。追源码检查滚动按钮可达、错误映射、可用/禁用/超时候选、选中态及真实连接授权。记录每个场景的实际覆盖。
- 原型 `js/{page-device,modal-route,modal-misc,core}.js` 与 `css/{device,route,components}.css`；实现 `ui/phone/PhoneDevicePage.kt`、`phone/business/PhoneRouteModals.kt`、`desktop/{DesktopDevicePage,DesktopConnectModals}.kt`、`desktop/business/DesktopRouteDialogs.kt`、`integration/`。设备页只领 B 类共有业务、选线及连接；桌面独有详情布局、工具与菜单归 475，媒体接通后的面板归 476。
