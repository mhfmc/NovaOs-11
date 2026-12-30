# Nova OS 12

一个仿 Windows 11 的桌面操作系统外壳（Electron 桌面程序），带液态玻璃（Liquid Glass）渲染层、可自由移动的任务栏，以及外部 .exe 应用导入能力。

## 启动

方式一：双击目录里的 `start-nova-os-12.bat`

方式二：在本目录执行

```bash
npm install     # 首次需要，已安装过可跳过
npm run start:plain
```

> 程序是一个普通窗口应用，不会替换或修改你的真实系统。建议按 `F11` 全屏，体验更接近真机。

## 已完成的能力

### 桌面外壳
- 开机动画 → 锁屏 → 登录 → 桌面，完整启动链路
- 虚拟文件系统（C:\ 下用户目录、回收站、新建/重命名/移动/删除/搜索/属性），数据落盘持久化
- 桌面图标：网格吸附、自由拖动、框选、右键菜单、剪切/复制/粘贴、排序、刷新
- 壁纸系统：9 套程序化生成壁纸（同一份数据同时驱动 CSS 与玻璃折射源），支持自定义图片、亮度压暗、自动轮换
- 深浅色主题 + 强调色、圆角、动效开关，全部即时生效

### 液态玻璃（本项目的核心）
- `base.css` 负责多层 backdrop-filter 毛玻璃、边缘高光、指针跟随的镜面反射
- `glass.js` 用 WebGL 在玻璃**边缘带**做真实折射：把桌面场景（壁纸 + 窗口 + 任务栏）离屏渲染成场景贴图，按圆角矩形 SDF 求法线做折射位移 + 色散（RGB 分离）+ 高光 + 焦散波纹
- 设置 → 个性化 → 玻璃模式可在 `liquid / acrylic / solid` 之间切换，折射强度、色散、模糊、饱和度、高光全部可调

### 窗口管理
- 8 向缩放、拖拽移动、双击标题栏最大化、最小化/还原/关闭动画
- 贴边吸附（上=最大化，左右=半屏，四角=1/4 屏）+ 最大化按钮悬停出现 Win11 布局快照面板
- 层叠放置、焦点管理、`Alt+Tab` 切换器、`Win+方向键` 贴边
- 会话恢复：下次开机自动还原上次打开的窗口与位置

### 可移动任务栏（你特别要求的）
- 可停靠 **上/下/左/右** 四边，自动切换横/竖排
- 可以 **取消停靠**，变成桌面上一个自由悬浮的玻璃小组件，任意位置拖拽，靠近屏幕边缘时自动吸附回停靠
- 悬浮态可拉伸宽度、居中/左对齐、小/中/大图标、自动隐藏
- 开始、搜索、任务视图、小组件、固定与运行中的应用（带运行指示灯与角标）、托盘（网络/音量/电池）、时钟、通知中心、显示桌面
- 托盘点击 = 快速设置面板（滑块 + 磁贴）；时钟点击 = 日历 + 通知中心

### 内置应用
| 应用 | 说明 |
|---|---|
| 文件资源管理器 | 侧边栏、面包屑、4 种视图、详情面板、搜索、真实磁盘浏览（Electron 模式） |
| 记事本 | 多标签、字数统计、查找替换、保存/另存、支持打开真实文本文件 |
| 计算器 | 标准/科学、计算历史记录、键盘输入 |
| 终端 | **v2 重写**：命令注册表 + `help/man/which`、别名、Tab 补全、管道 `|`、重定向 `> >>`、持久历史；约 70 条命令，含 `perf/fx/motion/update/embed/mirror/widget/install` |
| 照片 | 图片浏览、旋转/缩放、设为壁纸 |
| 时钟 | 世界时钟、闹钟、定时器、秒表 |
| 画图 | 画笔/橡皮/直线/矩形/椭圆、调色板、撤销重做、保存到文件系统 |
| 浏览器 | **真正的 Microsoft Edge**：独立 profile 的真实 Edge 进程嵌入窗口内，CDP 驱动导航/历史/标题；Edge 不可用时回退内置标签页浏览器 |
| 应用中心 | 内置应用管理 + **导入本地 .exe** + 固定/卸载 |
| 任务管理器 | 进程列表、CPU/内存实时曲线、结束任务 |
| 设置 | 系统 / 个性化 / 应用 / 账户 / 网络 / 时间 / 隐私 / 更新 / 关于 九个页面 |

### 外部 .exe 应用导入
应用中心 → 「导入本地应用」→ 选择 `.exe`：
- 记录路径并生成桌面图标与任务栏入口
- 可自选图标图片、重命名、开机固定
- 启动前弹确认框，确认后通过子进程真实启动该程序
- 卸载只是从系统里移除条目，不会删除你的原始文件

### 文件夹型应用（绿色版 / Electron / 游戏）怎么启动
这类程序不是"一个 exe"，而是"一个目录"：启动时要读**自己旁边**的 dll、`.asar`、配置和资源。直接双击能跑、由别的进程拉起来就崩，几乎都是**工作目录（cwd）不对**。Nova OS 的启动器对此做了三件事：

1. **应用中心 →「选择文件夹…」**：直接选程序所在目录，Nova OS 递归扫描（深度 ≤3，跳过 `locales`、`node_modules`、`.git` 等），列出里面的 `.exe` 并**按可能性排序**——与文件夹同名的 +6、位于根目录的 +3、体积 >30MB 的 +2（Electron / .NET 主程序通常很大）、<200KB 的 −3（多为 stub / helper），并过滤 `unins*`、`*setup*`、`crashpad*`、`*helper*`、`ffmpeg`、`node` 等辅助程序
2. **入口选择面板**：多于一个候选时列出相对路径与大小让你点选；只有一个则自动采用
3. **记录 `cwd = 所选目录`**，之后每次启动（内置嵌入、镜像、外部打开、任务管理器再启动）都以该目录为工作目录；参数按引号切分，支持含空格路径

已经导入的应用，可在应用中心点 **「启动设置」** 随时改名称 / 入口 exe / 工作目录 / 参数。工作目录留空时自动回退为 exe 所在目录。

### 为什么有些程序"没被嵌进来"而是弹了个 Windows 窗口
`spawn` 的进程常常**不是最终建窗口的那个进程**：单实例应用会把请求转交给已运行的实例然后自己退出，启动器 / 更新器会重新拉起真正的主体。只按 pid 找窗口就永远找不到，于是回退成普通 Windows 窗口。现在 `nova:embed-open` 在 pid 匹配失败后会**按可执行文件路径匹配窗口**（`QueryFullProcessImageNameW` 比对规范化路径），并记下真正的属主 pid 用于关闭与诊断。

## 快捷键

| 按键 | 作用 |
|---|---|
| `Win` / `Ctrl+Esc` | 开始菜单 |
| `Win+E` | 资源管理器 |
| `Win+D` | 显示桌面 |
| `Win+L` | 锁屏 |
| `Win+I` | 设置 |
| `Win+方向键` | 窗口贴边布局 |
| `Win+Z` | 任务栏菜单（停靠/悬浮/大小） |
| `Alt+Tab` | 窗口切换 |
| `Alt+F4` | 关闭当前窗口 |
| `Ctrl+Shift+Esc` | 任务管理器 |
| `F11` | 全屏 |

## 数据位置

- 应用数据（文件系统、设置、任务栏布局、更新记录）：`%APPDATA%/nova-os-12/novaos-state.json`
  - 从旧版 `NovaOS 11` 升级时，主进程会在首次启动把 `%APPDATA%/novaos-11/novaos-state.json` 及 update-backup / edge-profile 等子目录**复制**到新目录（原目录保留，不删除；复制失败则继续用旧目录）
- 想恢复出厂设置：退出程序后删除上面那个 json 文件即可
- 你的真实文件不会被写入或删除，外部程序只做启动

## 已知限制

- 这是运行在系统之上的**桌面环境模拟**，不是替换 Windows 的内核；`导入 .exe` 是真的启动程序，但不是把它们塞进一个新系统
- 液态玻璃的折射来自离屏场景贴图，边缘带之外由 CSS 毛玻璃负责；关闭硬件加速时会自动降级为 `acrylic`
- 浏览器应用嵌入的是真实 Edge 进程；极少数程序（分层窗口 / GPU 合成）嵌入可能空白，此时浏览器会**自动升级到镜像模式**（画面完整渲染，CDP 导航照常），也可手动切换或「外部打开」逃逸
- 音量/网络是模拟状态；**CPU、内存、磁盘、显卡、电池、主机名、系统版本、进程列表均为真实数据**（主进程 `os` 模块 + 一次合并的 PowerShell CIM 查询，浏览器预览模式下退化为估算值并在界面上标注）

## 目录结构

```
main.js            Electron 主进程：窗口、持久化、文件对话框、启动外部程序、真实磁盘读取、Edge 进程与 CDP 调试端口
preload.js         contextBridge 暴露给渲染层的受控接口
node/              embed(SetParent/koffi) adb sysinfo edge(Edge 定位与启动参数)
src/index.html     外壳骨架与脚本装配顺序
src/css/           base（令牌+玻璃） / shell（任务栏、开始、锁屏、小组件） / window / apps
src/js/
  util icons themes store fs glass overlay notify core
  wm taskbar start panels desktop lock deskwidgets bootscreen
  apps apps-explorer apps-tools apps-media edgeapp apps-widgets apps-store apps-settings apps-phone shortcuts
tools/selftest.js  jsdom 自检：启动链路、12 个应用、文件系统 CRUD、主题、任务栏模式切换
```

## 新增功能（第二轮：真实 Edge / 嵌入成功率 / 自定义组件）

### 1. 浏览器换成真正的 Microsoft Edge
- 浏览器应用不再用 iframe 壳：启动一个**独立 profile 的真实 msedge.exe**，嵌进 Nova OS 窗口
- 前进 / 后退 / 刷新 / 主页 / 页面标题全部通过 Edge 自带的 **CDP 调试协议**驱动（主进程预留调试端口，渲染层走浏览器端点 WebSocket + 多标签扁平会话）
- **`--remote-allow-origins=*` 是必需的**：Chromium 111+ 会拒绝携带 Origin 头的 CDP WebSocket 握手，而外壳渲染层（`file://` 页面）一定带 Origin——缺这个 flag 就会报「CDP 连接失败」并一路回退到内置浏览器。端口仅绑 127.0.0.1、每次随机、profile 隔离、随窗口销毁
- `Target.setAutoAttach(flatten)` 必须在连上后立刻调用，否则永远收不到 `attachedToTarget`，会话为空会导致启动挂起
- **三级引擎链，自动升级**：嵌入（SetParent + 剥离分层样式，键盘鼠标直达）→ 嵌入后校验尺寸与子窗口身份，失败自动升级 → 镜像（Edge 独立顶层窗口压到外壳之下，捕获画面 + 转发点击与键盘，**CDP 在两种模式下都可用**，地址栏与导航不中断）→ Edge 不存在时回退内置标签浏览器并注明原因
- 镜像模式的键盘为最佳努力转发（WM_KEYDOWN/WM_CHAR，提交后的字符包括中文可达；IME 组词预览不转发），URL 输入始终走 CDP
- 窗口右上角：模式徽标（嵌入/镜像）、「镜像/嵌入」手动切换、「诊断」回读嵌入状态、「外部打开」交给系统 Edge
- 所有外部链接（`nova:open-external`）也优先用 Edge 打开；`NOVA_EDGE` 环境变量可指定 msedge.exe 路径

### 2. 嵌入成功率（"虚拟环境"思路的落地）
- 兼容模式 `strip`：嵌入前剥离 `WS_EX_LAYERED / WS_EX_TRANSPARENT / WS_EX_NOACTIVATE`——分层窗口作为子窗口不绘制的根源
- 镜像模式：不重定父，捕获真实窗口画面 + 把点击坐标换算回客户区转发，对 GPU 合成程序也有效
- Edge 的独立 `--user-data-dir` 就是"隔离环境"：自带 profile、缓存与进程组，不碰你的真实 Edge 会话

### 3. 自定义组件模板（组件工作室）
- 开始菜单新增「组件工作室」：名称、图标、尺寸（1–4 格）、7 种类型
- 类型：文本、时钟、图片（URL 或本地路径）、链接组（网址或应用 id）、清单（勾选持久化）、计数器（步长/上下限，数值持久化）、网页（自定义 HTML srcdoc）
- 保存后自动进入系统菜单：组件面板「钉到桌面」条、桌面右键 → 小工具，全部与内置组件并列
- 桌面已放置的自定义组件可拖拽、可与其它组件合并（叠放/并排），行为与内置组件一致

## 新增功能（第一轮：面板层级 / 桌面组件 / 开关机动画 / 托盘）

## 手机助手（USB 投屏 + 实时控制）

插入 USB 后在 Nova OS 内显示 Android 手机画面并直接操作。

- 画面：`adb exec-out screencap -p` 抓帧 → PNG dataURL，约 3–6 fps（取决于机型）
- 控制：`adb shell input tap/swipe/keyevent/text`，坐标按设备物理分辨率换算
- 帧循环注册在 `Perf` 上，窗口最小化 / 后台 / 息屏时自动停帧
- 需要电脑装有 Android Platform Tools；自动查找 `NOVA_ADB_DIR`、`ANDROID_HOME`、
  `ANDROID_SDK_ROOT`、`LOCALAPPDATA\Android\Sdk`、常见安装目录与 `PATH`
- 手机需开启「USB 调试」；`unauthorized` 状态会在界面里提示
- **iPhone 无法通过 USB 投屏**（Apple 镜像协议为私有，Windows 端无可用接口）

## 在 Nova OS 窗口内打开导入的应用

导入的 `.exe` 默认停靠在 Nova OS 自己的窗口里（标题栏、外框、任务栏按钮都是 Nova OS 的），
而不是跳到 Windows 桌面。实现是 Win32 `SetParent` 真嵌入：

- 主进程 `node/embed.js` 用 [koffi](https://koffi.dev) 调 `user32.dll`：
  枚举窗口 → 按 PID 找到目标 → 去掉 `WS_CAPTION/WS_THICKFRAME/WS_POPUP`、加 `WS_CHILD`
  → `SetParent` 到外壳窗口 → 按 DOM 矩形 `MoveWindow`
- 窗口移动 / 缩放 / 最小化时跟随；关闭 Nova OS 窗口会 `WM_CLOSE` 并把窗口还给桌面
- **需要 `npm install` 装上 koffi**（`optionalDependencies`，装不上不影响启动）
- 失败自动降级为 Windows 系统窗口，并在通知里报出失败的具体步骤
- **三级嵌入策略**（设置 → 系统 → 性能 → 嵌入兼容模式，默认 auto）：
  1. `strip`——嵌入前清除 `WS_EX_LAYERED / WS_EX_TRANSPARENT / WS_EX_NOACTIVATE`（对普通窗口是 no-op，对分层窗口是最大的成功率提升）
  2. `plain`——原始 SetParent
  3. `mirror`——程序保留自己的顶层窗口（分层 / GPU / DirectX 都能正常绘制），Nova OS 捕获其画面压到外壳之下，并把点击坐标换算回客户区转发
- 分层窗口会**尝试嵌入**并在工具条与标题栏标注 ⚠ 合成窗口，可能不绘制
- **「技术上是子窗口」≠「画得出来」**：Electron / CEF / 覆盖层类程序通过 DirectComposition 合成，画面绑定在原来的顶层 HWND 上，重定父后 `GetParent` / 样式 / 矩形 / 可见性全部正常，客户区却是一片纯黑。针对这个坑：
  - 启动时自动追加 `--disable-direct-composition`（设置 → 系统 → 性能 → 嵌入时降级 GPU 合成，默认开），让 Chromium 系把画面画进窗口本身
  - 判定文案改用**剥离前的原始 exStyle**（strip 会清掉 layered 位，实时读会误报"状态正常"）
  - 一键**不重启**切镜像：`embed.detach` 把窗口原样退回桌面（进程与窗口状态不变）→ 压到外壳之下 → 捕获画面并转发点击 / 键盘
- **启动时序（解决"有时拿不到画面，要重试几次"）**：`nova:embed-open` 不再"看到可见窗口就 `SetParent`"，而是依次做四步
  1. **找对窗口**：先按 pid，失败再按可执行文件路径匹配（应对单实例交接 / 启动器重启），并多等约 1.4 秒取**面积最大**的可见窗口（避开闪屏）
  2. **等它真的可用**：`waitReady()` 轮询到尺寸达标且消息队列应答（`SendMessageTimeoutW(WM_NULL, SMTO_ABORTIFHUNG)`）才动手——太早重定父时合成表面还不存在，应用会直接丢掉这次尺寸变更，于是永远黑
  3. **合并输入队列**：`AttachThreadInput`，否则能点不能打字
  4. **验证画面真的来了**：`PrintWindow` 抓一帧交给 `isBlank()` 判断。判据是**颜色多样性**而不是亮度——未绘制的表面是「一整块纯色」，而深色主题应用（Steam ToolBox 约 30,30,32）那块的纯色**并不是黑色**，用亮度阈值会误判成"有画面"（这正是曾经"明明全黑却说不空"的原因）；真实界面必然包含文字/边框/图标，色桶数远超阈值。判为空白就 `SetWindowPos(SWP_FRAMECHANGED)` + `RedrawWindow(RDW_UPDATENOW|RDW_ALLCHILDREN)` 强制重绘再试，最多 5 次
  只要**没有确认拿到画面**（`blank` 或 `unknown`）就自动切镜像，不再要求"必须判成 blank 才降级"；对**原本分层或从交接进程接管**的窗口，直接跳过视频捕获改用 PrintWindow（DWM 合成正是失败点，而 PrintWindow 会强制应用自己渲染）。工具条保留 **「重试画面」** 按钮手动触发同一套流程
- **键盘需要合并输入队列**：`SetParent` 之后绘制与鼠标命中测试都跟几何走，照常工作；但键盘只投递给**前台窗口所在线程输入队列**里的焦点窗口，外来的子窗口属于另一个线程，于是"能点不能打字"。嵌入时调用 `AttachThreadInput(我们的UI线程, 目标线程, TRUE)` 合并队列（这也是中文 IME 能进到应用里的前提），退出嵌入时解除。部分系统的 `user32.dll` **不按名导出 `DetachThreadInput`**，因此解除用文档等价的 `AttachThreadInput(…, FALSE)`；这两个符号都按**可选绑定**处理，缺失只会降级键盘接管，不会让整个嵌入模块起不来
- 工具条上会显示键盘状态（已接管 / 直连 / 未接管+原因）；**点击工具条会把键盘交回 Nova OS**，否则外壳快捷键会失效。镜像模式下按键通过 `WM_KEYDOWN`/`WM_CHAR` 转发
- **控件必须放在子窗口够不到的地方**：嵌入的 HWND 即使一个像素都不绘制，仍然按几何区域吞掉命中测试。浮在程序上方的 DOM 面板看得见却点不动（`pointer-events` 是 DOM 概念，管不到另一个进程的窗口），所以「重新诊断 / 切换到镜像 / 外部打开」全部放在程序接入区**上方的独立工具条**里；另有 `Ctrl+Alt+M`（切镜像）/ `Ctrl+Alt+E`（外部打开）兜底
- 镜像来源优先按 **HWND 直接匹配**（Windows 上 Electron 的 source id 就是 `window:<句柄>`），匹配不到再退回窗口名差分，仍失败就列出全部窗口让用户手选
- **兜底：`node/cap.js` 用 `PrintWindow(PW_RENDERFULLCONTENT)` 逐帧抓取**。`desktopCapturer` 有时根本不把窗口列为来源（受保护 / 未枚举 / 被外壳盖住），而 PW_RENDERFULLCONTENT 正是微软为 DirectComposition / Chromium 窗口提供的离屏渲染接口——这条路径完全不依赖系统窗口枚举。canvas 同样转发点击
- **detach 之后必须先把窗口压到外壳之下**，再显示任何选择面板：它刚从子窗口变回顶层窗口时正好盖住我们自己的工具条，旧顺序让选择器不可见、任何点击都变成"点外面"从而取消镜像
- `findWindowForPid` 会**多等约 1.4 秒并选面积最大的可见窗口**：启动器先画闪屏、后建主窗口，抓住闪屏正是"参数全对却全黑"的另一种成因
- detach 后窗口重为顶层，`MoveWindow` 的语义从「父窗口相对」变成「屏幕绝对」，切换时用分离前读到的屏幕矩形复位
- 嵌入窗口左上角的诊断面板会实时回读 style/exStyle/矩形/可见性/父窗口，标题栏显示一行判定
- 不支持：管理员权限程序、DirectX 独占全屏、UAC 弹窗、无可见窗口的程序

## 性能调度器

`src/js/perf.js` 统一托管所有渲染与定时任务，后台 / 息屏 / 空闲时自动降载。

| 档位 | 帧率 | 玻璃层数 | DPR 上限 | 场景镜像 |
|---|---|---|---|---|
| 省电 | 12 | 8 | 1.0 | 0.34 |
| 均衡（默认） | 30 | 16 | 1.5 | 0.44 |
| 最佳画质 | 60 | 26 | 2.0 | 0.50 |

运行状态（由主进程 `powerMonitor` + 窗口事件驱动）：

- `live` 活跃 → 满帧
- `steady` 可见但 8 秒无操作 → 帧率 ×0.4，定时器 ×3
- `parked` 最小化 / 失焦 / 锁屏 → 停止动画，定时器 ×10
- `halted` 系统挂起 → 全部停止

设置 → 系统 → 性能 可切换档位；电池供电 + 节电模式会自动降一档。

## 测试

```bash
npm test
```

- `tools/selftest.js` 启动链路与 13 个应用
- `tools/perftest.js` 性能调度器 18 项（档位 / 状态 / 定时器托管 / 帧间隔）
- `tools/adbtest.js` adb 命令拼装与输出解析 32 项（含注入防护）
- `tools/embedtest.js` SetParent 嵌入机制端到端 68 项（自建屏幕外窗口 + GetParent/样式/矩形读回断言；兼容 strip 清除 LAYERED 位；镜像 clickAtScreen 坐标换算；detach 退回桌面且保留进程；findWindowForPid 避让闪屏；PrintWindow 取帧与缩放；processImage / findWindowForImage 进程身份匹配；AttachThreadInput 输入队列；responds / waitReady / repaint / isBlank 就绪与画面校验）。**在 Windows 上"一项都没跑"会被判为失败**——曾因一个未导出的符号让模块整体绑定失败，却被报成 all checks passed
- `tools/edgetest.js` Edge 集成 13 项（args 拼装 / 路径识别 / 版本解析 / NOVA_EDGE 注入 / CDP 必需 flag）
- `dragtest / layouttest / insettest / accounttest / uitest` 原有回归
- `tools/terminaltest.js` **终端 v2 功能测试 29 项**：在 jsdom 里真实打开终端、逐条输入命令并断言输出——`echo / help / man / write / cat / ls | grep / alias / unalias / which / calc / tree / history`，含重定向落盘、未知命令必须报错、别名持久化，以及动画预算属性在启动时确实写入
- `tools/updatetest.js` **更新包内核 35 项**（真实落盘）：路径白/黑名单、`../` 逃逸拒绝、清单校验与注入拒绝、版本比较、单层目录自动展开、apply 前先备份、rollback 还原、node_modules 与 .exe 绝不被写入
- `tools/featuretest.js` 176 项断言（面板层级 / 桌面组件合并 / 开关机动画 / 托盘交互 / 浏览器回退 / 自定义组件全链路 / 黑屏嵌入逃逸口 / 文件夹型应用与启动参数 / 键盘输入队列 / 启动就绪与画面恢复 / 更新窗口渲染与安全边界 / 终端 v2 装载顺序 / 动画预算样式确有牙齿）
## 本轮新增

### 1. 面板层级修正
快速设置、日历、通知中心、搜索等浮层由 `Overlay` 统一挂 z-index 8100，
不再被应用窗口盖住（此前 `popover`/`toggle` 完全没设 z-index，落在 `#layer-windows` 之下）。

### 2. 桌面小组件 + 合并 + macOS 堆叠
- 8 种可钉到桌面的组件：时钟、天气、日历、系统监控（真实 CPU/内存/磁盘）、便签、快捷启动、音乐、照片
- 入口：小组件面板底部「钉到桌面」，或桌面右键 → 小工具
- 拖动一个组件到另一个上 → 选择**叠放**（点击/滚轮切换，带圆点指示）或**并排**（拼成一张多栏卡）
- 组件的刷新循环走 `Perf`，后台/息屏自动降频
- 选中 ≥2 个桌面文件 → 右键「组合成堆叠」：Mac OS 风格的扇形堆叠瓦片，双击展开成网格，
  右键可展开 / 打开全部 / 重命名 / 松开。**文件不会被移动或删除**，堆叠只是桌面视图

### 3. 开关机动画
- 6 套内置动画（纯 CSS/Canvas，零素材）：环形、品牌光扫、粒子汇聚、波纹扩散、故障风、螺旋加速
- 开机 / 关机可分别设置，时长 0.9–9s 可调
- 可导入本地 **视频 / 动图 / 图片**作为开机或关机动画（复制到 userData/boot-media，上限 64 MB），导入后优先于内置动画
- 可替换 logo 图片、改标语文字、指定强调色（留空则跟随主题）
- 设置 → 开关机动画 里可即时预览；「快速启动」开关跳过开机动画

### 4. 托盘可交互
- 网络 / 音量 / 电池三个图标**各自独立可点**，分别打开网络列表、音量混合器、电源面板
- 网络：开关 Wi-Fi、选择接入点（记住所选 SSID）
- 音量混合器：主音量 + 每个运行中应用的独立音量（持久化）+ 静音
- 电源：电池环形进度、充电状态、三档电源模式（直接映射性能档位）、节电开关、重启/关机/锁定
- 图标本身显示实时状态（断开变暗、静音、低电量红色、充电呼吸点），面板有进出场动画与按压反馈

## 第四轮：动画性能 / 终端 v2 / 离线更新包

### 1. 动画性能优化
之前的调度器只管"定时器与帧回调"，但**没管 CSS 本身**：`.win.animating *` 把几何过渡挂到窗口每个后代节点上，任务栏图标有 `infinite` 呼吸动画，桌面图标有 40 个 stagger——这些合成器工作跟 JS 帧率无关，调度器降档也停不下来。

现在把预算真正下发到样式层：

| 机制 | 做法 | 效果 |
|---|---|---|
| 档位属性 | `Perf.init()` 与每次 `notify()` 写 `html[data-fx=eco/balanced/quality]`、`data-fx-level` | 同一份调度器决策同时驱动 JS 与 CSS |
| 外壳闲置 | `level` 非 live 时切 `html.fx-idle` | 所有 `infinite` 动画（呼吸、加载点、旋转）直接 `animation: none`，hover 位移与阴影取消 |
| eco 档 | `data-fx="eco"` | 去掉 stagger 延迟、hover 位移/box-shadow、回弹 overshoot |
| 窗口动画 | `.win.animating *` → `.win.animating` | 拖动/缩放时不再让每个后代都 transition 几何 |
| 开机动画 | 画布 DPR 受 `Perf.dprCap()` 限制、粒子数按档位 fps 缩放、走 `Perf.onFrame/offFrame` | 粒子从每帧 140 次 `fill()` 批处理成 **1 次路径 1 次 fill**；外壳停帧时画布循环也停 |

> 自动化验证：`terminaltest` 断言启动后 `data-fx` 确有值、外壳被判定为闲置时 `fx-live` 让位给 `fx-idle`；`featuretest` 断言 motion.css 里不存在 `.win.animating *` 规则、`fx-idle` 规则确实包含 `animation: none` 与 `transform: none`。
>
> **顺带修掉一个真缺陷**：`applyFx()` 原先只被 `notify()` 调用，而 `tick()` 里的 `notify()` 被 `if (level() !== 'live')` 挡着——桌面正常活跃时档位属性**永远不会写入**，整套动画预算等于空转。现在 `Perf.init()` 结束时主动调一次。

### 2. 终端 v2（`src/js/apps-terminal.js`，替换 apps-tools.js 里的旧终端）
旧终端是一张 30 条的硬编码命令表，`help` 列表和实际命令会走偏。新版改成**注册表**：每条命令带 `usage` + `desc`，`help / man / which / Tab 补全`全部从同一张表生成。

- **shell 语义**：引号分词、`;` 顺序执行、管道 `|`（配 `head/tail/wc/sort/uniq/grep`）、重定向 `>` 与 `>>` 写进虚拟文件系统
- **别名**：`alias ll=ls` / `unalias ll` / `which ll`，与命令历史一起持久化（`Store`），重启仍在
- **编辑键**：Tab 补全命令与文件名、↑↓ 翻历史、Ctrl+C 取消当前行、Ctrl+L 清屏
- **新增命令组**：`perf [eco|balanced|quality]`、`fx`、`motion on|off`、`boot`、`ver`（真实版本）、`update [zip|文件夹]`、`embed list|detach`、`mirror`、`widget list|add|clear`、`install <exe>`、`uninstall <id>`、`screenshot`、`say`、`ps/taskkill/top/free/df/env/uname`
- 底部状态条实时显示当前路径、窗口数、**调度器实际档位与帧间隔**、版本号

> 自动化验证：`terminaltest.js` 29 项，逐条真敲真断言（不是 grep 源码）。
> 过程中测出一个真 bug 并已修：命令不存在时 `runSegment` 走的是提前 `return`，只把 `err` 交给调用方却没打印，而调用方只在管道中间段才报失败——**单条未知命令完全静默无输出**。

### 3. 安装更新包（离线，Nova OS 内部读取）
`node/updater.js` + 主进程 `nova:update-*` + `src/js/update.js` 的"更新安装"窗口 + 设置 → 更新 重写。

流程：**应用内选择 .zip 或已解压文件夹 → 解析清单与文件清单 → 预览将写入/被拒绝的路径 → 安装并刷新版本号 → 提示重启 → 可回滚**。

安全边界（都在主进程，渲染层拿不到）：

- **白名单**只允许更新 `src/ node/ tools/ assets/ main.js preload.js index.html package.json README.md LICENSE start-novaos.bat start-nova-os-12.bat`；`node_modules/ .git/ dist/ *.exe *.dll userData` 一律拒绝，未知顶层目录拒绝，`../` 逃逸拒绝
- `nova:update-apply` **不接收任何渲染层参数**，只用主进程里暂存的 `stagedPlan`，装完立即置空；落盘前二次校验路径仍在应用根目录内
- 写入前整份备份到 `userData/update-backup/<时间戳>`，`回滚上一次更新` 直接还原
- 版本从包内 `nova-update.json` 读取（校验格式，拒绝注入），没有清单则回落 `package.json`

**版本号刷新**：安装成功后写 `state.updateInfo`，于是

- 设置 → 更新 的当前版本、构建号、更新历史（真实时间/文件数/字节数）
- 系统 → 关于 的版本行
- 任务栏/终端里的 `ver`

全部换成新值，不再是原来那个硬编码的 `版本 1.0.0 · 构建 26100` 和三条编造的历史记录。

> 自动化验证：`updatetest.js` 35 项，含**真实落盘**的安装与回滚、`node_modules/` 与 `evil.exe` 确认未被写入、`../../../../outside.js` 被拒。
>
> 需你真机确认：`.zip` 解包走 PowerShell `Expand-Archive`，失败回落 Windows 11 自带 `tar.exe`——沙箱里 `powershell.exe` 无法 spawn（ENOENT），所以**压缩包这一条路径只做了逻辑测试，未实跑**；已解压文件夹的完整链路是真机同款代码，已实测通过。

## 第五轮：Edge 窗口打不进字（键盘修复）

**根因**：镜像模式下按键走 `Native.embedKey` → `PostMessage(WM_KEYDOWN / WM_CHAR)`。Chromium 的文本输入不在这条路上：它的字符由**浏览器进程自己的消息循环 + 自身焦点/IME 状态**决定，对别的环境贴进来的合成按键基本无视。所以画面完整、点击有效，**唯独打字没反应**（旧代码注释里也写着 "best effort"）。另外键盘转发原本只在 `st.mode === 'mirror'` 生效，嵌入模式下没有任何兜底。

**修法**：我们已经持有 Edge 页面的 CDP 会话，改用 CDP 的 Input 域注入——这也是 Puppeteer/Playwright 的做法，与 OS 焦点、线程输入队列、消息循环全都无关。

| 输入 | 走法 |
|---|---|
| 字母 / 数字 / 标点 / 功能键 | `Input.dispatchKeyEvent`：`keyDown`（带 `text`）+ `keyUp` |
| 中文等输入法 | 隐藏焦点钩子接收 `compositionend` → `Input.insertText` |
| `Ctrl+A/C/V/X/Z/F`、`Ctrl+方向键` | 透传（CDP `modifiers` 位：Alt1 Ctrl2 Meta4 Shift8） |
| `Ctrl+T/W/L/R`、`Alt+Tab`、`Meta+*` | **不抢**，仍归外壳与系统 |

两个坑值得记下：

1. **不能再补发 `char` 事件**。`keyDown` 带 `text` 时 Chromium 已经落字，再发一次 `char` 会变成 `aabbcc`——第一次探针就是这么暴露的。
2. **焦点钩子不能用 `display:none`**。那样输入法根本不跟你合成；现在是 1px 透明、可聚焦、`pointer-events:none` 的 sink，点一下 Edge 画面即接入，工具条「键盘」按钮显示接入状态。

**验证**（真机同代码，Edge 159.0.4402.72）：

```
node tools/edgekey.js     →  19 passed, 0 failed
```

它把渲染层里真实的 `EdgeKeys.cdpKeyOf` 取出来，用它产出的载荷去驱动真实 Edge 的输入框，断言：`nova12[]-` 逐字符落进页面、Backspace 删掉一格、Enter 触到页面处理器、`Ctrl+A` 带着 Ctrl 标记到达、`Ctrl+T` 确认**没有**注入页面、`Input.insertText` 写入「中文输入」、并且**窗口不在前台时照样打进字**（镜像模式正是这个场景）。

npm 链里另有 `featuretest` 的 F10 段 13 条静态断言（含"不得再发 char 事件""钩子不得 display:none"这类会复发的坑）；`edgekey.js` 因为会弹真实 Edge 窗口，所以不进 `npm test`，用 `npm run keytest` 手动跑。

