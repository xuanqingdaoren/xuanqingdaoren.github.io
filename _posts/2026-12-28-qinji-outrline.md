---
layout:     post
title:      用 Tauri 2 + Rust 复刻「山海线」：秦迹 App 的离线地图与贴路轨迹实践
subtitle:   React + MapLibre + SQLite + OSRM，一台 Redmi 真机上的完整折腾记录
date:       2026-12-28
author:     查无此人_WZH
header-img: img/post-bg-desk.jpg
catalog:    true
tags:
    - Tauri
    - Rust
    - React
    - MapLibre
    - Android
    - 地图
    - 户外
---

平时出门走路、骑车总想留点记录，于是照着一款叫「山海线 Outrline」的 App 做了个自己的版本，取名「秦迹」。它现在已经能记录轨迹、导入 GPX、按行政区下载离线地图、分享带路牌的海报，甚至会把有点飘的 GPS 轨迹吸附到街道上。这篇文章记录一下项目里几个比较花时间的点，以及最后在真机上踩到的坑。

## 先看成品

- 项目仓库：[xuanqingdaoren/qinji](https://github.com/xuanqingdaoren/qinji)
- 安装包下载：[秦迹 v0.1.0 Release](https://github.com/xuanqingdaoren/qinji/releases/tag/v0.1.0)

![设置页](/img/qinji/settings.png)

![轨迹详情](/img/qinji/detail.png)

## 技术选型

这个项目用 Tauri 2 做 Android 容器，前端是 React 19 + TypeScript + Vite，地图用 MapLibre GL 6，数据存本地 SQLite（rusqlite）。选择 Tauri 主要是因为前端写界面快，同时又能直接写 Rust 处理 SQLite、GPX 解析这类逻辑；Android 原生侧再用 Kotlin 补一个前台服务，解决锁屏后继续定位的问题。

整个 App 只使用免费、无需 API Key 的公开服务：

| 用途 | 数据源 |
|---|---|
| 矢量街道底图 | OpenFreeMap |
| 地形卫星影像 | Esri World Imagery / World Hillshade |
| 离线街道瓦片 | OpenStreetMap.de |
| 行政区划边界 | 阿里云 DataV GeoAtlas |
| 轨迹贴路匹配 | OSRM Match API（routing.openstreetmap.de） |

## 1. 锁屏后继续定位

最早版本在息屏后轨迹就断了，排查发现是 Android Activity 生命周期与 WebView 的问题。Tauri 的默认 Activity 在 `onPause` 时会把 WebView 暂停，同时 Rust 侧也会暂停；更关键的是，自定义 Activity 里如果为了保活直接跳过 `super.onPause()`，会触发 `SuperNotCalledException` 导致崩溃。

最后的做法是：在 `WryActivity` / `TauriActivity` 中判断当前是否正在记录轨迹，只有记录期间才跳过 WebView 暂停与 Rust 暂停；`super.onPause()` 仍然照常调用，避免生命周期异常。定位本身交给 Android 前台服务 `TrackingService`，配合通知栏常驻，锁屏后也能持续拿到经纬度和海拔。真机锁屏 55 秒后确认仍在采集点位，进程没有崩溃。

采样频率按运动类型区分：步行 10 秒一个点，骑行 5 秒，摩托和驾车 2 秒，既省电又够画出合理的轨迹。

## 2. 按行政区下载离线地图

离线地图入口一开始放在图层选择面板里，后来发现应该和偏好设置放在一起，于是把它挪到了新增的「设置」页。下载方式也改成了按行政区划选择：

1. 从阿里云 DataV 的 `areas_v3/bound/{adcode}_full.json` 拉取行政区边界，前端递归计算 bbox，支持省 / 市 / 区县三级；直辖市会自动适配为市 → 区二级。
2. 根据层级设置缩放范围（省 7–12、市 8–15、区县 10–16），从最大级别往下试算瓦片数量，超过上限就降一级，估算占用按每张约 24KB。
3. 瓦片以 `z/x/y` 为键存进 IndexedDB，通过 MapLibre 自定义协议 `qinji-offline://tile/{z}/{y}/{x}` 读取；在线状态下则直接请求 OSM 瓦片，避免未下载区域出现空白。

实测新城区（z10–16）共 354 张瓦片，约 6.9 MB，下载进度、取消、清除缓存都能正常工作。记录轨迹时通过 `navigator.onLine` 判断：断网且本地存在离线瓦片时自动切到离线图层，网络恢复后切回原图层；没有下载过离线地图就保持原来的方式。

一个小细节：离线图层在在线和离线状态使用的是不同的瓦片源，所以地图样式缓存的 key 也要把网络状态算进去，否则从在线切到离线时 MapLibre 会认为样式没变而不重新加载。

## 3. 让轨迹贴合街道

手机 GPS 在楼宇之间漂移很常见，直接连线会横穿建筑，看起来非常离谱。项目里接入了 OSRM 的 Match API：

- 步行、骑行、摩托/驾车分别对应 `routed-foot`、`routed-bike`、`routed-car` 三个 profile；
- 每次最多提交 100 个点，带 `radiuses=40;...` 搜索半径；
- 记录过程中按 100 个点分块做增量匹配，尾段节流匹配，结束后再把剩余部分补全；
- 匹配结果按 `route_geometry` JSON 存进 SQLite 的新列，详情页如果有贴路几何就优先绘制它。

匹配不是万能的，所以做了两层兜底：单次请求超时 4.5 秒；结束保存时总等待不超过 6 秒，超时就中止请求，用已经匹配上的块加原始点拼回路线，保证结束记录不会被网络拖住。

顺带修了一个隐蔽的崩溃：详情页里 `useMemo` 写在了条件 `return` 之后，首次渲染走 loading 分支时 hooks 数量少了，等数据加载完就触发「Rendered more hooks than during the previous render」，整个页面直接白屏。把 `useMemo` 提到所有提前返回之前就恢复了，结束记录后 2 秒多就能进入详情。

## 4. 分享海报、贴纸与照片标注

分享这部分花了不少时间在细节上：

- 路牌支持经典纯色、毛玻璃、车牌三种样式；
- 自由贴纸使用透明背景，透明度可在 20%–100% 之间调整，位置可以拖动；
- 自定义照片分享保留原始尺寸、比例和格式，不做压缩，导出时沿用原图的扩展名；
- 导入带有拍摄时间的照片时自动读取 EXIF 时间，生成轨迹上的标注点，并支持把标注照片叠加到分享海报上。

## 5. 设置页与主题

设置页提供四套配色：纸墨、苍山、赤陶、夜岚。实现上不是换一套 CSS 文件，而是在 `html[data-theme]` 上覆盖一组 CSS 变量；切换语言则通过 `useSyncExternalStore` 订阅偏好设置，让组件实时刷新。头像用 Canvas 居中裁剪成 200×200 的 JPEG 后转 Data URL 存本地，显示在首页问候语旁边。

另外，Android WebView 里 `window.confirm` 是不可靠的，删除轨迹、放弃记录、清除离线缓存这类操作原本点了没反应。后来统一封装了一个 `confirmDialog`，在 Tauri 环境优先走原生 dialog 插件，真机上终于能正常弹出确认框了。

## 真机测试里的一些小插曲

- 在新疆石河子测试时，地图显示大片米色空地，一开始以为是离线协议回退失败，后来对比原始瓦片才发现是 OSM 在当地的数据本身就很稀疏，只有一条南路和少量道路。换到西安或石河子城区瓦片就正常了。
- 离线地图下载的是西安新城区，但测试设备人在石河子，断网后切到离线图层自然看不到那片区域的瓦片，这属于预期行为。
- 签名 APK 用的是本机 keystore，仓库和 Release 里只放签名后的安装包，密钥库和密码不会提交。

## 下一步

目前语言切换还没有覆盖详情页和分享面板的全部文案，历史朝代的疆域也只是示意多边形；后面打算把地图匹配的本地缓存做得更细一些，并看看能不能接入等高线数据，让骑行爬升的展示更完整。

如果你也在做类似的户外记录 App，或者对 Tauri + MapLibre 的组合感兴趣，欢迎到仓库里看看源码，也欢迎提 Issue 交流。
