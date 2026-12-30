# Nova OS 12

> 一个用 **Electron** 打造、仿 **Windows 11** 体验的桌面操作系统外壳（Web Desktop Shell）。
> 当前版本 **12.1.3**（内部构建 **26570**）。

它不是虚拟机、也不会改动你的真实系统——它是一个普通窗口程序，却完整模拟了一台"电脑"：开机动画 → 锁屏登录 → 桌面 → 可移动任务栏 → 窗口管理 → 一整套内置应用，并在其上做了本项目最有辨识度的东西——**用 WebGL 实时折射的"液态玻璃"**。

---

## 目录

- [它有什么](#它有什么)
- [核心亮点](#核心亮点)
- [内置应用](#内置应用)
- [设置（12 个页面）](#设置12-个页面)
- [系统架构](#系统架构)
- [技术栈](#技术栈)
- [快速开始](#快速开始)
- [打包成 EXE](#打包成-exe)
- [离线卡密授权](#离线卡密授权)
- [离线更新包](#离线更新包)
- [性能优化](#性能优化)
- [壁纸系统](#壁纸系统)
- [测试](#测试)
- [说明与限制](#说明与限制)

---

## 它有什么

一条完整的桌面生命周期：**开机动画 → 锁屏 → 登录 → 桌面 → 关机/重启动画**，全部可自定义。桌面之上是可自由停靠/悬浮的**任务栏**、**开始菜单**、**搜索**、**任务视图**、**小组件**、**通知中心**与**快速设置面板**。窗口支持缩放、贴靠、快照布局、`Alt+Tab`、会话恢复。文件系统是**虚拟的**（`C:\` 用户目录、回收站、新建/重命名/移动/删除/搜索/属性，落盘持久化），同时在 Electron 下可**浏览真实磁盘**。

## 核心亮点

- **液态玻璃（Liquid Glass）**：`glass.js` 用 WebGL 把"桌面场景"（壁纸 + 所有窗口 + 任务栏）离屏渲染成场景贴图，在玻璃表面的**边缘带**按圆角矩形 SDF 求法线做真实折射位移、色散（RGB 分离）、高光与焦散波纹；`base.css` 负责多层 `backdrop-filter` 毛玻璃与指针跟随的镜面反射。设置里可在 `液态 / 亚克力 / 不透明` 之间切换，折射、色散、模糊、饱和、高光全部可调。
- **可移动任务栏**：停靠上/下/左/右自动横竖切换，也可取消停靠变成桌面上自由拖拽的玻璃组件，靠近边缘自动吸附回位。
- **外部程序导入与嵌入**：应用中心可导入本地 `.exe` 或**文件夹型绿色软件**（递归扫描并按"最像主程序"排序），启动前确认、以子进程真实拉起；支持把外部窗口**嵌入**到 Nova OS 的窗口里。
- **Windows 11 同款细节**：剪贴板历史（`Win+V`）、专注助手、资源管理器标签页与标签记忆、`Win+方向键` 贴靠、最大化按钮悬停出现布局快照。

## 内置应用

| 应用 | 说明 |
|---|---|
| 文件资源管理器 | 侧边栏、面包屑、多视图、详情面板、搜索、标签页（`Ctrl+T/W/Tab`）、真实磁盘浏览 |
| 设置 | 12 个页面（见下） |
| 应用中心 | 内置应用管理 + 导入本地 `.exe`/文件夹 + 固定/卸载 |
| 终端 | 命令注册表、`help/man/which`、别名、Tab 补全、管道 `|`、重定向 `>`、持久历史；约 70 条命令 |
| 记事本 | 多标签、字数统计、查找替换、打开/保存真实文本 |
| 计算器 | 标准/科学、历史记录、键盘输入 |
| 画图 | 画笔/橡皮/形状、调色板、撤销重做、存到文件系统 |
| 照片 | 图片浏览、旋转缩放、设为壁纸 |
| 时钟 | 世界时钟、闹钟、定时器、秒表 |
| 手机助手 | 通过 **USB(adb)** 显示并控制 Android 手机（`screencap` 取画面、`input` 回操作） |
| 任务管理器 | 进程列表、CPU/内存实时曲线、结束任务 |
| 组件工作室 | 自定义桌面小组件（图片/文本/清单/计数器/网页/链接组…） |
| 浏览器 | 优先嵌入**真实 Microsoft Edge**（独立 profile + CDP 驱动）；不可用时回退内置标签页浏览器 |
| 关于 / 属性 | 系统信息与文件属性 |

## 设置（12 个页面）

系统 · 个性化 · 应用 · 账户 · 网络和 Internet · 时间和语言 · 隐私和安全性 · **Windows 更新** · 下载管理 · **授权与激活** · 开关机动画 · 关于本机

---

## 系统架构

代码为纯前端渲染层 + Electron 主进程 + Node 原生能力三层，无框架、无打包器，直接以 `<script>` 组织，便于整体阅读与"一句话改一处"。

```
nova-os-12/
├── main.js / preload.js     Electron 主进程与受控 IPC（Native 桥）
├── node/                    主进程原生模块
│   ├── updater.js           离线更新包：清单解析 / 安全分类 / 计划 / 应用 / 回滚
│   ├── license.js           卡密离线验签（与渲染层等价）
│   ├── embed.js / cap.js    外部窗口嵌入、屏幕/窗口截图（原生 FFI）
│   ├── edge.js              真实 Edge 进程与 CDP
│   ├── adb.js               手机助手（adb 画面/输入）
│   └── sysinfo.js           主机信息
├── src/
│   ├── index.html           外壳装配入口
│   ├── css/                 base.css（玻璃/主题变量）· shell.css（外壳）· window.css
│   └── js/                  渲染层子系统（全局对象）
│       ├── core.js          Version / Settings / Store / Wallpaper / 启动装配
│       ├── wm.js            窗口管理（应用启动失败也在这里兜底显示）
│       ├── apps.js / apps-*.js  应用注册与各内置应用
│       ├── glass.js         WebGL 液态玻璃
│       ├── perf.js          性能档位与自动降载
│       ├── themes.js / icons.js / util.js
│       ├── desktop.js / taskbar.js / start.js / panels.js / overlay.js / notify.js
│       ├── lock.js / boot.js / bootscreen.js / motion.js
│       ├── fs.js / store.js / accounts.js / license.js / update.js
│       ├── deskwidgets.js / cliphist.js / shortcuts.js / switcher / sysinfo.js …
├── tools/                   测试与辅助脚本（见「测试」）
└── electron-builder.yml     打包配置
```

渲染层以一组全局子系统协作：`WM · Apps · Settings · Store · FS · Glass · Perf · Themes · Accounts · License · Update · BootScreen · Lock · Taskbar · Start · Search · Notify · Overlay · QuickSettings · DeskWidgets · ClipHistory · Motion · Power · System · Native · Version`。

## 技术栈

- **Electron ^33**（Chromium + Node）；**electron-builder ^26** 打包；**jsdom** 驱动无头功能测试。
- 渲染层：原生 HTML/CSS/JS + **WebGL**（玻璃折射）+ CSS `backdrop-filter`。
- 原生能力：Node 侧通过 FFI 做外部窗口嵌入与截图；`adb` 驱动手机助手；CDP 驱动真实 Edge。

---

## 快速开始

```bash
npm install            # 首次
npm run start:plain    # 普通窗口启动（建议按 F11 全屏）
# 或双击目录里的 start-nova-os-12.bat
```

> 首次运行会进入**离线卡密激活**页（见下）。程序是普通窗口应用，不会替换或修改你的真实系统。

## 打包成 EXE

```bash
npm run dist           # electron-builder，产出到 ../nova-os-12-exe
```

配置见 `electron-builder.yml`，可产出三种形态：

| 形态 | 说明 | 能否用「离线更新包」就地升级 |
|---|---|---|
| NSIS 安装版 `NovaOS-Setup-*.exe` | 安装向导、快捷方式 | ❌ 代码在只读 `app.asar` 里 |
| 便携版 `NovaOS-Portable-*.zip`（asar） | 解压即用 | ❌ 同上 |
| **可写版**（`asar:false`） | `resources/app/` 是真实目录 | ✅ 更新包能真正覆盖生效 |

> 未做代码签名，首次运行 Windows SmartScreen 会拦一次，点"仍要运行"即可。

## 离线卡密授权

- 启动进入激活页，输入卡密即可；卡密由**独立的发卡工具**（`outputs/nova-cardgen`）用私钥签发，**私钥绝不随应用分发**。
- 卡密支持：**有效天数 / 永久**、**绑定本机机器码**（换机失效）、到期提醒。
- 验签在渲染层与 Node 侧各有一份等价实现，离线可用。管理入口：**设置 → 授权与激活**。

## 离线更新包

Nova OS 内部即可读取更新包，无需外部工具：

- **格式**：一个 `.zip` 或已解压文件夹，内含要覆盖到"应用根目录"的文件，外加可选清单 `nova-update.json`：
  ```json
  { "version": "12.1.3", "build": "26570", "name": "…", "notes": "…", "date": "…", "minFrom": "…" }
  ```
- **安全策略**：只允许写 `src/ node/ tools/ assets/ index.html main.js preload.js package.json` 等已知源码树；**拒绝** `node_modules`、`.exe/.dll/.sys`、`.git`、用户数据等受保护路径；应用前会**列出将写入的文件**并**备份被替换的内容**，支持一键**回滚**。
- **生效前提**：更新是把文件覆盖到 `appRoot`，因此**必须运行在可写目录**（可写版 `asar:false`，或从源码文件夹 `start-nova-os-12.bat`）。asar 打包版只读，只能刷新显示的版本号、改不动代码。
- **版本口径**：更新页显示的"当前版本"与"新版本/低于当前版本"标签使用**同一个有效版本**（以运行版本为准，仅被更高且待重启的已装更新覆盖），避免自相矛盾；安装后需**重启**才全部生效。

## 性能优化

- **性能档位**（设置 → 系统 → 性能档位）：`超级省电(2.0 新增) · 省电 · 均衡 · 最佳画质`，分别控制帧率、DPR、玻璃层数、动效倍率、波纹开关。
- **自动降载等级**：`live / steady / parked / halted`——可见且活跃时满帧，一段时间无操作自动降载，最小化/失焦/省电进一步降载，锁屏/挂起/关机时完全停绘。所有周期性工作统一走 `Perf.every()/Perf.onFrame()`，无需各处手写节流。

## 壁纸系统

- 内置 **9 套程序化生成壁纸**（同一份数据同时驱动 CSS 渐变与玻璃折射源），另有大量强调色主题。
- 支持**自定义图片**、亮度压暗、自动轮换。
- **壁纸比例**（12.1.3）：`智能填充 / 填充 / 适应 / 拉伸 / 铺满高度`。默认 **智能填充**——整图完整清晰居中 + 同图放大模糊铺底，**无黑边、不变形**，解决非 16:9 图片被裁切放大的问题。

## 测试

`npm test` 串联 14 个套件（无需 GUI，jsdom + Node）：

```
licensetest · selftest · perftest · adbtest · embedtest · edgetest ·
featuretest(261) · terminaltest · updatetest · dragtest · layouttest ·
insettest · accounttest · uitest
```

- `featuretest` 在 jsdom 里装配整个外壳并断言关键交互与"无运行时异常逃逸"。
- `updatetest` 单测更新器的清单解析、路径分类、计划、应用与回滚。
- `licensetest` 覆盖卡密签发/验签/绑定/到期。

## 说明与限制

- 这是**桌面外壳模拟**，不是真正的操作系统内核；"应用"是 Nova OS 内运行的窗口程序，外部 `.exe` 通过子进程/嵌入桥接。
- 玻璃折射、外部程序嵌入、真实 Edge、adb 手机助手等依赖 Electron 与 Windows 原生能力，纯浏览器环境下会降级或不可用。
- 更新包就地升级要求可写安装目录；分发用 EXE 建议同时提供可写版或引导从源码文件夹运行。

---

<sub>旧版详细规格说明保留在 `README.legacy.md`。</sub>
