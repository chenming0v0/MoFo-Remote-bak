# 520 · 组合键间距与选中外晕

固定依据 [引导与键位原稿](../reports/477-ui-parity-cloud-guide-scan-keymap-agent-46874934212.md)。原型 `css/keymap.css:808` 的双槽间距实测 40 px，`KeymapPicker.kt:159` 当前为 23 px。原型 `css/keymap.css:594` 的四周外晕完整，`KeymapLayer.kt:249` 的透明键帽图层裁到了键帽边缘。

- 组合键按原型使用 12 dp 间隔。加号保留 16 dp 的居中盒，两槽的合计净间距为 40 dp。
- 选中键在不裁切的透明图层里按当前键帽轮廓绘 4 dp 外晕。沿用现有选中、拖动和删除逻辑。
- 先核 Kotlin 和 LF。云端复量双槽与加号，实看选中 Ctrl 的完整外晕、删键与邻键回归。
