---
layout:     post
title:      把 Python 工作记录器重写成 Rust，还顺手做了一个双程序速度对比工具
subtitle:   egui 原生桌面、甘特图重绘、Job Object 计时与一个更公平的 benchmark
date:       2026-12-23
author:     查无此人_WZH
header-img: img/post-bg-debug.png
catalog:    true
tags:
    - Rust
    - Python
    - egui
    - 性能测试
    - 西部计划
    - 工具
---

[上一篇](/2026/12/14/西部计划工作记录器/)介绍了「西部计划工作记录器」的 Python 桌面版、Android 横屏版和网页版。它能用，但总有一些想继续改进的地方：Tkinter 的甘特图刷新要自己盯着重绘，打包后还带着一整个 Python 运行时；同时我最近在折腾 Rust，就想干脆把它重写一遍，顺便解决另一个日常问题——**怎么公平地测量两个程序谁跑得更快**。

于是就有了现在的 v2.0.0：一个用 Rust + egui 写的原生记录器，以及一个独立的小工具「程序速度对比」。Python、Android、网页版和 Rust 重写版已经整理到同一个 GitHub 仓库，各自用不同的 Release 发布。

## 先看成品

项目仓库：[xuanqingdaoren/westplan-work-recorder](https://github.com/xuanqingdaoren/westplan-work-recorder)

记录器主界面：左侧填写记录，右侧甘特图显示工作节奏。

![西部计划工作记录器 Rust 版主界面](/img/westplan-rust/recorder-overview.png)

程序速度对比的运行结果：结论横幅、两侧统计卡片、两张图和逐轮明细。

![程序速度对比结果界面](/img/westplan-rust/speed-result.png)

## 同一个项目，三个 Release

三种实现面向不同场景，放在同一个仓库里，但发布包互相独立：

| 版本 | Release tag | 适合谁 |
|---|---|---|
| **Rust 重写版**（推荐） | [`rust-v2.0.0`](https://github.com/xuanqingdaoren/westplan-work-recorder/releases/tag/rust-v2.0.0) | Windows 10/11，想要单文件、启动快、无 Python 依赖 |
| Python 桌面版 | [`python-v1.0.0`](https://github.com/xuanqingdaoren/westplan-work-recorder/releases/tag/python-v1.0.0) | 旧环境、源码学习、和旧数据配合 |
| Android / 网页版 | [`android-v1.0.0`](https://github.com/xuanqingdaoren/westplan-work-recorder/releases/tag/android-v1.0.0) | 安卓手机横屏使用，或浏览器直接打开离线 HTML |

Rust Release 里现在有三个压缩包：

- `WestPlanRecorder-Rust-Windows-v2.0.0.zip`：记录器，绿色单文件；
- `SpeedCompare-Rust-Windows-v2.0.0.zip`：程序速度对比工具，带两个演示小程序；
- `WestPlanToolkit-Rust-Windows-v2.0.0.zip`：记录器 + 速度对比 + 文档和截图。

发布包里的记录都是**脚本合成的演示数据**，设置文件里的 `api_key` 也是空的。真实的个人工作记录、原设置里的 API Key 和安卓签名库都没有上传，这些是公开仓库前必须先处理的东西。

## 为什么又写了一遍

旧版 Python 程序的功能其实很完整，所以这次重写的目标不是做加法，而是**换一种更稳妥的实现方式**：

1. **去掉运行时依赖**。原版 PyInstaller 目录有 30 多 MB 的 `_internal`；Rust 版发布 exe 是 6 MB 左右，复制一个文件就能走。
2. **把业务规则从界面里拿出来**。记录、日期周期、JSON/Excel 导入导出、Word 生成、DeepSeek 请求全部放进不依赖 GUI 的 `recorder-core`，测试起来更直接。
3. **用原生方式处理界面**。高 DPI 缩放、字体、控件状态交给 egui，我只需要专心把甘特图和状态流转写清楚。
4. **验证自己是否真的能用 Rust 做完整项目**。从数据层、GUI 到打包和测试，走一遍全流程。

功能上是“平移”：记录增删改、确认完成与超期顺延、工作分类和颜色、本周/本月/本季度/全部筛选、工作年度季度、JSON/Excel 导入导出、周期总结、DeepSeek 生成 Word、自动推断旧记录分类……这些行为都保留下来，旧版 JSON 可以直接用。

## 记录器：把甘特图重新画一遍

Rust 界面使用 [`eframe` / `egui` 0.29](https://github.com/emilk/egui)。它不像传统控件库那样提供树形控件，而是每帧按状态重建界面，这反而挺适合甘特图：日期范围、行位置和条形都是状态的纯函数。

甘特图 `GanttView` 的实现大致是：

1. 时间范围从全部记录的最早开始日期向前扩 4 天，最晚结束日期向后扩 6 天；如果当前按周/月/季度筛选，就用周期边界加 1 天。
2. 使用 `ScrollArea::both().show_viewport` 获取当前可见矩形，只画可见的行和日期刻度，记录多了也不会每帧全画。
3. 左侧项目名称列和顶部月份/日期表头在滚动后用固定的屏幕坐标重画，看起来就像表格的冻结列和冻结行。
4. `Ctrl + 滚轮` 缩放时，通过“指针下的日期”反算新的水平滚动偏移，让鼠标指着的那一天尽量不动。
5. 条形上的“已完成”勾选不是印一个 `✓` 字符，而是画两段折线。原因很真实：某些字体在粗体字族里没有这个字形，会变成问号，自绘最稳。

数据读取和导出做了两件比较细的事：

- **Word 不依赖 Office**：直接在 `recorder-core::docx` 里组装 WordprocessingML 和 ZIP 包，正文宋体 12 pt、1.5 倍行距、首行缩进 24 pt，文末附 6 列项目表。生成的文件用 `python-docx` 打开验证过段落数和表格结构。
- **Excel 用成熟库交叉验证**：`calamine` 负责读取，`rust_xlsxwriter` 负责写出带表头样式、列宽、边框、冻结窗格和自动筛选的工作簿。读回验证了行列、冻结窗格和筛选范围。

AI 总结仍然是显式动作：只有点击“Word（AI 生成）”时，才会把所选周期内的项目名称、分类、起止时间和完成情况发给 DeepSeek。请求地址、模型（`deepseek-chat`）、消息结构、温度等参数和旧版保持一致；没有配置 Key 时会弹窗询问，或者也可以使用 `DEEPSEEK_API_KEY` 环境变量。

## 新增：程序速度对比工具

起因很简单：我经常会写两个脚本/小程序做同一件事，想知道哪个启动更快，但用秒表测一次并不靠谱——第一次可能磁盘缓存还是冷的，第二次可能被后台更新抢了 CPU。于是把“测量两个程序速度”单独做成一个带界面的 Rust 工具。

### 它怎么测

每个程序为一轮测一次**端到端墙钟耗时**：从创建子进程开始，到进程退出结束，包含进程启动开销。两个程序严格串行，不会同时跑。

默认参数是：

- 测量 5 轮；
- 先各预热 1 轮，不计入统计；
- 交替顺序：奇数轮先 A 后 B，偶数轮先 B 后 A；
- 单次超时 60 秒；
- 隐藏控制台窗口，stdin/stdout/stderr 全部重定向到空设备。

界面上还可以改：1–100 轮、超时 0.1–3600 秒、是否预热、是否交替、是否隐藏子窗口。运行中会显示进度条、当前阶段/轮次/程序；点“停止测试”会终止当前进程树并保留已完成的结果。

### 统计口径

统计只包含**退出码为 0** 的测量轮次；预热、超时、非零退出和启动失败只会作为失败记录，不纳入图表和统计，但在卡片和导出报告里能看到失败次数和原因。

- 平均值：所有有效轮次耗时的算术平均；
- 中位数：排序后的中间值；
- 标准差：总体标准差（除以 N）；
- 加速比：较慢程序均值 ÷ 较快程序均值；
- 耗时减少百分比：（较慢均值 − 较快均值）÷ 较慢均值 × 100%；
- 明细里的差值 = A − B，负数表示 A 本轮更快。

页面完成后会自动滚动到结果区，包含：

- 结论横幅：谁更快、快多少、加速比；
- A/B 统计卡片：均值、中位数、最小/最大、标准差；
- **平均耗时对比图**：横条长度是平均值，白色圆点是每轮实际耗时；
- **逐轮耗时趋势图**：两个程序每轮耗时的折线，某轮没有有效数据时折线断开；
- 逐轮明细表；
- “导出报告”生成的 CSV：带 UTF-8 BOM，可直接用 Excel 打开，里面有参数、汇总指标、逐轮原始值和失败说明。

### 一些实现细节

**Windows 上终止整个进程树**是个需要注意的点。简单的 `Child::kill()` 只结束直接子进程，如果被测程序又开了一个子进程，那个孙进程可能还活着。所以 `speed-core` 用 `windows-sys` 创建了一个 Job Object，设置 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`，把子进程放进去；超时或取消时调用 `TerminateJobObject`。如果因为环境限制无法加入 Job，则回退到 `taskkill /PID <pid> /T /F`。

**参数解析**也做了个简单实现：支持单引号和双引号，双引号里的 `\"` 和 `\\` 可转义。测脚本类项目时，把解释器选作程序，把脚本路径写进参数即可，例如：

```text
程序 A：C:\...\python.exe
参数：  "my script.py" --input "数据 文件.csv" -n 5
```

**图表没有引入绘图库**，直接在 egui 的 `Painter` 上算坐标画：横条对比图、圆点、折线、坐标刻度、网格线都是自己画的。这样发布包不用带一串绘图依赖，配色和布局也好统一。

![程序速度对比初始界面](/img/westplan-rust/speed-empty.png)

## 工程拆分与踩坑

最终的 Rust 工作区很薄：

```text
rust/
├─ crates/recorder-core/    日期、记录、设置、JSON、Excel、DOCX、DeepSeek
├─ crates/speed-core/       进程启动、Job Object、统计汇总、CSV
├─ apps/recorder/           egui 记录器
├─ apps/speed-compare/      egui 速度对比 + 自绘图表
├─ tools/                   演示数据、图标、测试辅助程序、打包脚本
└─ demo-data/               合成演示记录（空白 API Key）
```

两个 `core` 都不依赖 egui，所以核心测试跑得很快；UI 两个 app 只负责状态和绘制。

几个实际踩过的坑：

- **不熟的布局上下文会直接 panic**。速度对比第一版里在 `egui::Grid` 内部调用了 `ui.add_space()`，运行后直接报 “You cannot advance the cursor when in a grid layout”。后来改成在 Grid 里只放标签，用列间距控制空隙。
- **字体里的符号不一定全**。主界面里的“完成”勾、下拉箭头之类的字符在某些粗体字体下可能变成问号，最后重要符号都改成自绘或者普通文字。
- **“默认隐藏 Key”要验证真的隐藏**。设置窗口的 API Key 输入框一开始把密码开关参数写反了，截图里发现 Key 是明文显示的；改成 `!show_key` 后重新截图确认已变成圆点。涉及凭据的 UI，不能只凭“应该会遮住”的直觉。
- **隐私清理比写代码更先做**。公开前我单独扫描了仓库和发布包：原设置文件中的 API Key、真实工作记录 JSON、安卓签名库都不进仓库；发布包用 12 条脚本合成的演示数据；截图也用演示数据重新采集。原来的 Python 源码、Android 源码、网页版和 Rust 源码放在同一个仓库的不同目录。

## 测试与验证

目前仓库里有 30 项 Rust 测试：

- `recorder-core` 18 项：工作年度、周/季度边界、日期格式、分类关键词、颜色规范化、设置合并、JSON 导入跳过和分类合并、旧数据加载、导出往返、DeepSeek 请求体与占位符、响应解析、Excel 往返、Word 结构与 XML 转义；
- `speed-core` 12 项：统计、胜负与持平、预热和失败排除、参数解析、CSV 报告，以及真实子进程测试——交替顺序、较慢程序识别、非零退出码、超时终止、取消终止。

另外用 Python 的 `openpyxl 3.1.5` 和 `python-docx` 打开了生成的 Excel/Word，确认工作表名、冻结窗格、自动筛选、Word 段落和附表都正确；三个 ZIP 做过完整性和 SHA-256 校验；发布 exe 做过启动存活检查。界面截图则是在 Debug 构建里加了一个内部截屏钩子后实际渲染采集的。

**没有做的事**也说清楚：没有在自动化里发起真实的 DeepSeek 请求（避免消耗 API 额度），也没有用真实鼠标逐按钮回放。AI 部分建议填入自己的 Key 后先拿一个小周期试一次；速度对比则可以直接用随包的 `fast.exe` 和 `slow.exe` 体验完整流程。

## 下载

项目地址：

> <https://github.com/xuanqingdaoren/westplan-work-recorder>

- **推荐：Rust v2.0.0**  
  <https://github.com/xuanqingdaoren/westplan-work-recorder/releases/tag/rust-v2.0.0>
- **Python 桌面版 v1.0.0**  
  <https://github.com/xuanqingdaoren/westplan-work-recorder/releases/tag/python-v1.0.0>
- **Android / 网页版 v1.0.0**  
  <https://github.com/xuanqingdaoren/westplan-work-recorder/releases/tag/android-v1.0.0>

如果只是想体验一下速度对比，下载 `SpeedCompare-Rust-Windows-v2.0.0.zip`，解压后选 `示例程序\fast.exe` 和 `示例程序\slow.exe`，点“开始测试”即可。

## 小结

这次重写最大的收获不是“用 Rust 重写了多少行”，而是把原来塞在一个 Tkinter 脚本里的规则拆成了可测试的核心层，再用同样的思路做了一个真正关注统计口径和公平性的 benchmark 工具。py 版、Android 版和 Rust 版放在同一个 GitHub 项目里，老的还能继续用，新的也能独立发布、独立下载。

如果后面继续更新，可能会给速度对比加上历史记录对比、置信区间或者更多图表；记录器则想试试导入旧文档和可选的统计视图。先把 v2.0.0 发出来，剩下的慢慢折腾。
