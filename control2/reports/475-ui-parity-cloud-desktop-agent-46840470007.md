# 475 · 桌面壳与四主页独立复验

**判定：FAIL。** 宽、窄两端的「默认线路」空卡均未复现旧横断层，但磨砂左侧仍明显偏暗，是同版对图与取样均能确认的 UI 实差。协助子标题、铃铛红点、工作站默认落页和更多工具的入口通过本轮覆盖的状态；非空最近项、副屏等的证据边界另列。

## 版次与范围

- 固定 SHA `3ec11ab5f4b1baa1cf15e7665ca8da2adfff1188`，[Actions 46840470007](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46840470007) attempt 1，GitHub artifact ID `15583959759`。40 份对图元数据与各自 app 元数据吻合，均为 `DesktopRoot`；40 张拼图按单侧宽度切开，与原型、正式的单图逐像素一致，左原型右正式。对图元数据所列 36 个原型文件逐一重算 SHA-256，均与唯一参考树匹配。
- `P/` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`，含 `注意事项.md`。`F/` = 正式树 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix` 的 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`，所有正式行号取自固定 SHA 的 `git show`。`E/` = 本原稿同目录的 `qa/test-results/`。不验连接窗、账号窗和远控会话。
- 桌面矩阵是 `1440×900` 和 `960×640`，深浅、登录前后各四页，共 32 组；`mine` 在桌面是「设置」。实看八组：浅色宽窗全部设备、协助、设置和登录后服务器，宽窄浅色未登录服务器，以及深色通知/菜单/副屏组、默认工作站/更多工具组。其余状态用原始 PNG 像素、ARIA、可信动作和 DTO 查验。云端汇总为 118 通过、5 失败；5 个失败是手机引导、扫码以及横屏键位/操作用例，分区判定不取自汇总。DTO 为 `prototype_demo`，不证明原生能力。

## 确认实差

**默认线路空卡：样式，中，UI 可单改。** `P/js/page-servers.js:31` 及 `P/css/route.css:22`、`:49`、`:88` 把灰阶图直接交给 CSS 的 `backdrop-filter` 与白色渐变；`F/desktop/DesktopServersPage.kt:89`、`:114` 使用 `F/theme/PrototypeRouteBackground.kt:103`、`:127`、`:169` 的单独模糊与镜像采样，再叠 `F/theme/PrototypeRouteGlass.kt:53` 的白色渐变。固定 blob 中的 `prototype_landscape.png` 与原型图 SHA-256 相同，卡外玻璃上方取样只差约 0.3–0.4，明显的偏暗集中在玻璃内。保持现有圆角和连续过渡，校准两端的底图采样与叠层即可，不依赖线路或账号。

取 `E/parity-matrix-{desktop,compact}-{Light,Dark}-{signed-out,success}-servers` 八组 PNG，均确认为空卡。下表 `原→正` 是对齐玻璃坐标后的 8 位明度 `Y′=0.2126R+0.7152G+0.0722B`，四种主题/登录组合在对应采样区结果相同。上、下分别为玻璃内 `y=[12,23)`、`[114,131)`；左、中分别为玻璃内宽的 `[9%,16%)`、`[47.5%,54.5%)`，避开字、按钮及圆角。单侧原图卡顶 `y=131`，正式 `y=134`。

| 视口 / 卡宽 | 上左 | 上中 | 下左 | 下中 | 中下部横带均值 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1440×900 / 820 px | 105.9→79.3 | 52.0→41.8 | 104.2→76.6 | 82.7→76.9 | 86.97→75.21 |
| 960×640 / 636 px | 101.3→72.5 | 49.5→39.7 | 104.5→77.3 | 84.0→80.3 | 87.79→77.48 |

左侧两带低 26.6–28.8 个灰阶，宽窄对图都能看出；并非整张图统一降亮。另按旧断层坐标复测本版：宽窗 `x=550…1040`、`y=324→325`，原型 `93.603→93.813`，正式同绝对行 `83.016→83.240`；窄窗 `x=380…767`、`y=325→326`，原型 `95.093→95.064`，正式 `85.492→85.595`。移到正式卡内对齐行后，邻行差宽/窄约 `0.004/0.160`；对齐中下部横带 `y=275…331`（正式加 3）的最大邻行差是 `0.741/0.840`。目视也未见硬灰线。旧报告只用于定位断层坐标，表中数值均来自 46840470007。

## 已复验的页面与入口

| 项目 | 双侧定位与同版结果 |
| --- | --- |
| 桌面壳、全部设备 | `P/js/desktop-shell.js:38`、`:68`、`P/js/desktop-pages.js:66`、`P/css/desktop.css:91` ↔ `F/desktop/DesktopShell.kt:113`、`:181`、`:281`、`F/desktop/DesktopDevicesPage.kt:52`。`desktop-Light-success-devices` 对图的侧栏、添加设备条、电脑 4（含本机）及手机与平板 1、在线/离线与详情入口俱在；同用例 `interactions.jsonl:2` 可信命中全部设备，未登录矩阵 ARIA 保留「还没有可控设备」「去登录」。 |
| 远程协助 | `P/js/desktop-pages.js:129`、`P/css/desktop.css:574` ↔ `F/desktop/DesktopAssistPage.kt:53`、`:58`、`:108`。浅色登录后对图中两标题可见；宽窄×深浅×登录前后八组 app ARIA 都有 `heading "本设备"`、`heading "远控伙伴设备"`。原型快照标为三级，Compose 快照只有 heading 角色，不能据此确认原生读屏层级。登录后可读出总开关及两个来源开关名；逐来源名称见 `F/desktop/business/DesktopApprovalDialogs.kt:75`。正式显示设备 ID、批准提示和接收设置，未把原型验证码包装成实际支持。 |
| 服务器 | `P/js/page-servers.js:31`、`:94`、`P/注意事项.md:83` ↔ `F/desktop/DesktopServersPage.kt:46`、`:89`。左右均有默认线路、登录、我的服务器及添加入口；未登录卡写「去登录」，登录后空卡写「查看」。正式侧栏的「待选设备」和卡内查询提示与 0 条路线的快照一致，未用原型演示数据补数。空卡磨砂见实差。 |
| 设置 | `P/js/desktop-pages.js:173`、`:185`、`P/css/desktop.css:725`、`P/css/motion.css:281` ↔ `F/desktop/DesktopSettingsPage.kt:32`、`:55`、`:160`。`desktop-Light-success-mine` 对图常规行、标签与浅色选中蓝晕在位。`E/parity-overlays-desktop-settings-secondary-tabs/interactions.jsonl:5`、`:8`、`:11` 分别可信命中线路、安全、关于，配套 ARIA/图证为相应页。平台受限控件见下。 |
| 铃铛、通知与菜单 | `P/js/desktop-shell.js:38`、`:118`、`:153`、`P/css/desktop.css:52` ↔ `F/desktop/DesktopShell.kt:213`、`F/desktop/DesktopPopovers.kt:55`、`:190`、`:235`。32 组矩阵的两侧铃铛红点均在标题栏同一相对位置，红色像素包围盒 `x=W−267…W−261, y=14…20`，主色 `#FF5147`，登录前后无回退。`E/parity-scenes-desktop-notices-and-menu/interactions.jsonl:5`、`:9` 命中通知、菜单，`:6`、`:10` 为面板外可信点击；对图显示通知空态和原型七项菜单对应的入口次序。通知数据差见下。 |
| 默认工作站、更多工具 | `P/js/desktop-shell.js:18`、`P/js/desktop-pages.js:24`、`:215`、`P/css/desktop.css:382` ↔ `F/desktop/DesktopModel.kt:297`、`:415`、`F/desktop/DesktopDevicePage.kt:82`、`:100`、`F/desktop/business/DesktopDeviceDialogs.kt:101`。`E/parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation/desktop-initial-device-pair.png` 的正式侧尚未点侧栏，已落在「演示工作站」并显示绑定信息；两侧均默认首台在线设备。该用例 `interactions.jsonl:3`、`:6`、`:8` 可信点击更多工具、关闭、全部设备，随后断言已离开详情（固定 `.github/ui-parity/parity-overlays.spec.mjs:28`）。更多工具对图与 ARIA 均有七行，在线设备的「远程开机」为禁用；工具条末端分隔线两侧均高 18 px，弹窗首行分隔两侧均到 `x=929`。 |
| 手机作副屏入口 | `P/js/desktop-shell.js:104`、`P/css/desktop.css:829`、`P/注意事项.md:251` ↔ `F/desktop/DesktopPopovers.kt:144`、`:171`。`E/parity-scenes-desktop-notices-and-menu/interactions.jsonl:13` 可信点击标题栏入口；`desktop-secondary-screen-pair.png` 与 ARIA 证实说明、无在线设备、离线演示手机及布局方向入口在位。两侧说明都是一句，正式明确标注未接入。 |

## 缺证与依赖

- **非空最近项（缺同版图和动作）。** 八组协助快照都是「还没有记录」，桌面/窄窗 79 份正式 ARIA 未找到「清除记录」或最近项图标操作。源码可核对：`P/js/desktop-pages.js:142`、`:299` 的收藏、ID 回填、删除及清空，对应 `F/desktop/DesktopAssistPage.kt:136`、`:177`；正式星标区分「收藏／取消收藏」，叉号名为「删除」，ID 显示并可回填。需用非空历史补同版对图、读屏名与点击，不以空态替代。
- **非空默认线路（缺同版图）。** 八张服务器主卡均空；另两个桌面默认线路用例在选择目标前及浏览工作站后，比较元数据仍均为 `available_route_count=0`、`effective_route_id=null`。`P/js/page-servers.js:44` ↔ `F/desktop/DesktopServersPage.kt:107` 的非空线路样式、本次测速与实时变化要有非空投影再验。
- **通知列表（缺非空事件；样式可单改，分类与时间需数据）。** `P/js/desktop-shell.js:118`、`P/css/desktop.css:902` 的三条通知是样例，有图标和时间；`F/desktop/DesktopPopovers.kt:190` 的云端状态是「远程协助请求 0／暂无新通知」，有消息时源码也只用 `PopEmpty` 绘文字。需用实际事件或明确标识的非空夹具验行样式。红点按两边现存规则常亮，不据此证明存在未读通知或未读状态变更。
- **副屏（能力依赖；未验在线分支）。** `P/js/desktop-shell.js:108`、`:201` 只演示副屏；正式 `F/desktop/DesktopPopovers.kt:147`、`:167`、`:175` 在线行和布局方向均走未接入提示。现有图只覆盖离线，不能验可用态、布局或触控；入口可在 UI 标清，实际能力需副屏/平台实现。
- **工具动作和 Windows 设置（平台/能力依赖）。** `P/js/desktop-pages.js:214`、`:271` ↔ `F/desktop/DesktopDevicePage.kt:94`、`F/desktop/business/DesktopDeviceDialogs.kt:114`、`:144`：工具弹窗开关已证，文件传输、终端、重启等在正式仍走 `Unsupported`，快速启动也只说明未接入；可单独标清不可用样式，实际功能需对应接口。`P/js/desktop-pages.js:185` ↔ `F/desktop/DesktopSettingsPage.kt:55`、`:75`、`:83`：浏览器图的开机启动/防休眠明确不可用；固定原生 `desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:64`、`:127` 有 Windows 设置端口接线，需要原生证据验读写。自动更新等正式禁用项不按原型开关外观判作功能已支持。

FAIL
