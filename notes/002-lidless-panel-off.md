# 从一次蓝屏到可用工具：Lidless 内屏熄屏开发记录

Lidless · [GitHub ↗](https://github.com/Yang-YTY123/screen-off-keep-awake)

## 起因

夜里跑推理任务，笔记本内屏一直亮着。需求只有三条：开盖使用、内屏连背光一起断电、机器保持全速运行若干小时；外加一条隐含要求——任何键按下去一次就得亮，不能出现"亮一秒又黑"。

现有工具都卡在这几条上。锁屏类工具把灭屏和锁屏绑在一起，亮屏时先撞上锁屏界面，人脸解锁完成后又被灭屏逻辑接管，键盘在两次翻转之间完全失聪；那一晚事件日志里是反复的 `LockApp.exe` 挂起（Application Hang，事件 1002）。把锁屏摘掉的版本则直接调 `SendMessage(HWND_BROADCAST, WM_SYSCOMMAND, SC_MONITORPOWER, 2)`，灭屏瞬间整机用户态停摆，日志时间戳出现 79 秒、171 秒、468 秒的空洞，期间按键无效、USB 设备重复枚举。亮度归零的方案只是把画面调暗，背光没断。

所以这个项目的第一个实验不是写界面，而是搞清楚这台机器上"关屏"到底走的哪条路。

![Lidless 主窗口：待机中，设置区与上次会话](../assets/lidless-main.png)

*主窗口。状态、上次会话、设置都在一屏内；界面里没有"锁屏"入口。*

## 选型：先证伪几条直觉路线

先把"系统提供了什么"列清楚，逐条实测，能证伪的直接划掉：

| 路线 | 实测结果 |
| --- | --- |
| 广播 `SC_MONITORPOWER` | 每次投递都触发一次"进入新型待机"，事件 506 的原因写的是 `SC_MONITORPOWER`；投递期间整机冻结 79～468 秒 |
| 只给自家窗口发 `SC_MONITORPOWER` | 面板确实断电（0.4 秒内），但仍进新型待机，冻结 305 秒到 81 分钟不等，取决于多久有人碰键鼠 |
| 自己再发 `SC_MONITORPOWER(-1)` 唤醒 | 唤醒阶段触发 TDR 复位失败，蓝屏 `0x00000116`（参数 `0xffffffffc000009a`、`4`），dump 与 WER 报告可查 |
| DDC/CI 的 VCP 0xD6（DPMS） | 内屏走 eDP，`GetVCPFeature` 一律返回 `0xC0262582`（I2C 传输失败） |
| legacy 视频 IOCTL | `\\.\LCD` 能打开，`IOCTL_VIDEO_*` 全部 `ERROR_NOT_SUPPORTED`（50） |
| CCD 零路径（`SetDisplayConfig`） | 禁用唯一显示器被拒，`ERROR_INVALID_PARAMETER`（87） |
| `DisplaySwitch.exe /external` | 无外接屏时是空操作，屏幕从未熄灭 |
| `ES_AWAYMODE_REQUIRED` | S0 机型直接忽略，冻结照旧 |

关键的一步是把"谁导致的"定位到事件日志：`Kernel-Power` 的 506 事件消息里直接写着原因。命令式关屏是 `SC_MONITORPOWER`，空闲超时关屏是 `Idle Timeout`。前者会真进待机，后者只是一次"尝试"，被 `ES_SYSTEM_REQUIRED` 拦住后系统继续全速跑——同一条通知、两种语义，差别决定整个架构。

于是引擎倒过来：不命令系统关屏，而是把当前电源计划的"关闭屏幕"超时临时改成 2 秒，让系统自己走空闲路径断电，同时全程持有保活请求。实测 506 的原因变成 `Idle Timeout`，被保活请求中止，用户态无空洞；唤醒由真实输入完成，不碰显示电源状态机。

## 实现方式

### 会话状态机

待机中 → 倒计时中 → 熄屏中 → 已结束，四个状态驱动全部界面。真正熄屏的入口只有一条：读当前 AC/DC 的超时值 → 备份到 `%LOCALAPPDATA%\Lidless\video-idle-backup.txt` → 写入 2 秒 → 轮询 `CONSOLE_DISPLAY_STATE` 电源通知，看到 0 才算成功。17 秒内没看到就回滚并把失败原因写回界面，绝不把"已熄灭"当默认值显示。

写入超时后要立刻 `SetThreadExecutionState(ES_CONTINUOUS | ES_DISPLAY_REQUIRED)` 再立刻清掉，强制系统按新超时重新计时；否则旧计时器还在跑，实际生效时间会随机漂到几秒到十几秒。加上这一步，熄屏耗时从 0.7～7 秒的抖动收敛到 2.5～3.7 秒。

![倒计时界面：大字倒计时与当前快捷键](../assets/lidless-countdown.png)

*倒计时只做一件事：让人看清还剩几秒、以及防误触模式下该按什么。*

### 保活：两套请求一起发

`SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED)` 和 `PowerCreateRequest` + `PowerSetRequest(PowerRequestSystemRequired)` 同时持有，跑在独立线程上。前者影响遗留的空闲计时器，后者是现代待机判定的一部分；只发一个，在部分机型上会被合并请求抵消。10 分钟浸泡里每秒一次的心跳最大间隔 1.014 秒，说明这两套请求确实把待机挡在门外。

### 唤醒：先武装，再判断

轮询 `GetLastInputInfo`（80 ms 一次）和低层键盘钩子并行。两条约束：

一是武装时机。熄屏生效前的那三秒里，任何输入都会被 `SessionController` 当成"结束会话"，所以唤醒源要等自己观察到面板熄灭之后才开始上抛事件；否则点"开始熄屏"的那次点击会立刻把会话关掉。

二是判定顺序。钩子先跑，命中快捷键就上抛 `HotkeyPressed` 并结束会话；没命中才按普通输入处理。防误触模式下普通输入只显示提示界面，不结束会话。

### 取消与回滚

熄屏等待期和会话收尾共用一个信号量，原实现里结束按钮要排队等到 17 秒超时才有反应。改成 `CancellationTokenSource.CreateLinkedTokenSource` 之后，结束按钮先取消等待、再拿信号量，实测 0.21 秒返回待机；取消路径里先把电源计划恢复，再回到待机。

被强杀的情况靠备份文件兜底：启动时发现 `video-idle-backup.txt` 存在就恢复并删除，所以任务管理器里结束进程不会把系统留在 2 秒超时上。

### 意外中断检测

每 20 秒写一次带时间戳的心跳。正常结束删文件；下次启动比对心跳与本次开机时间，不一致就显示"上次会话于 [时间] 意外中断，误差不超过 20 秒"。用两个时间戳夹逼，所以只敢说误差范围，不虚报到秒。

### 防误触与锁屏

默认开启。误触不是结束会话，而是点亮一个纯黑底、中央白字的提示界面，10 秒后自动重新熄灭；任何一次新的输入都重新显示提示，不设"忽略窗口"。原始实现里有一个 30 秒冷却期，出发点是防止压键导致背光频闪，实测下来体验更糟：冷却期内的输入被代码直接丢弃，但系统已经因为这次输入把面板点亮了，于是出现"屏幕亮着、没有任何提示、几秒后自己灭"的状态。去掉冷却，改为"每次输入都重新计时"。

锁屏是另一个坑。`Win+L` 之后安全桌面盖住一切应用窗口，此时点亮面板只会显示锁屏界面本身，白白亮 10 秒。用 `WTSRegisterSessionNotification` 订阅会话锁定/解锁：锁定期间输入只记一次日志、不点亮、不结束会话；解锁时重新挂载键盘钩子并清空按键状态，避免解锁后第一次按键因为残留状态被判成"已按下"。

![防误触提示界面：纯黑底、居中大字与关闭说明](../assets/lidless-overlay.png)

*防误触提示界面。全屏、纯黑、只有快捷键和一行说明，10 秒后自动回到熄灭。*

### 其余工程细节

单实例用命名 Mutex 加命名管道，第二个实例把 `show-status` 发给第一个实例后退出；已经在熄屏中时，它会弹出"已稳定运行 X 小时 X 分"和结束按钮。退出即退出，没有托盘图标，也不拦截关闭确认。定时关机是会话级的：设定后写进日志，任何唤醒都会取消计划并弹窗告知，计划不跨会话存活。

界面用 Avalonia 11 + .NET 10，一套 XAML 跑三个平台，Windows 后端单独实现。中英双语走资源文件（328 个键，zh/en 各一份 JSON，启动时嵌入程序集），键缺失时回退到键名并记日志，不抛异常。切换语言时，XAML 里 `{loc:Tr Key}` 绑定的是每个键各自的 `INotifyPropertyChanged` 对象——早期直接绑定索引器 `[Key]`，Avalonia 不会为索引器失效重绘，界面上只有少数被 ViewModel 驱动的控件变了语言。

![英文界面：同一套布局，文案全部来自 en 资源](../assets/lidless-en.png)

*切到英文后的主界面。除语言按钮外没有残留中文。*

## 构建与运行

面向想自己改代码或复现实验的人。需要 Windows 11 x64 和 .NET 10 SDK（只跑不改的话，装 .NET 10 桌面运行时即可）。

```powershell
git clone https://github.com/Yang-YTY123/screen-off-keep-awake.git
cd screen-off-keep-awake

# 编译并直接跑起来（在项目目录里执行）
cd src/Lidless
dotnet build -c Release
dotnet run -c Release

# 回到仓库根，跑单元测试（36 个）
cd ../..
dotnet test tests/Lidless.Tests/Lidless.Tests.csproj -c Release

# 打一个自包含单文件
dotnet publish src/Lidless/Lidless.csproj -c Release -r win-x64 `
  --self-contained true -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=none `
  -o dist
```

发布出来的 `Lidless.exe` 约 94 MB，自带运行时，目标机不需要装 .NET。仓库 Release 页有打包好的 zips，校验值随 Release 说明一起给出。

注意两点：构建输出和 `dist` 目录已被 `.gitignore` 排除，别把它们提交进去；跑测试时如果 `dist\Lidless.dll` 正在被运行中的程序占用，`dotnet build` 会报 `MSB3027`，先把进程关掉。

## 它值得用的地方

**面板是真断电，不是调暗。** 判据是 `CONSOLE_DISPLAY_STATE` 电源通知变成 0，而不是"看起来黑了"。2.5～3.7 秒完成，17 秒失败会明确报错并回滚。

**熄屏期间机器全速。** 保活请求挡住新型待机，10 分钟浸泡的最大心跳间隔 1.014 秒；真人按键一次唤醒、无回黑，实测 16 分钟会话一次结束。

**不锁屏、不要管理员、不写注册表。** 除了临时改当前电源计划的两项超时（会话结束或下次启动时恢复），不碰系统设置；没有服务、没有驱动、没有托盘。

**失败是可见的。** 手机投屏之类的程序会持续持有显示请求，此时熄屏不会生效；15 秒后界面给出原因并点名疑似进程，而不是假装成功。

**单文件、双语、可回滚。** 94 MB 自包含 exe，中英切换即时生效；强杀进程后下次启动自动恢复电源计划。

## 测试

单元测试 36 个，覆盖时区/时长格式化、资源键对齐（XAML 里引用的键必须存在）、语言检测表、缺键兜底、状态机迁移、锁屏期输入忽略。端到端在真机上跑：三条红线分别验证熄屏耗时、10 分钟负载连续性、真人按键一次唤醒；失败路径用持 `ES_DISPLAY_REQUIRED` 的假进程验证 17 秒回滚；意外中断用强杀进程验证心跳比对。

没有自动化覆盖的部分：`Win+L` 真锁屏（解锁要输 PIN，只能手工验）、拖拽与对话框交互、macOS/Linux 实现（只保证编译，没有真机）。

## 限制

只处理内屏，外接显示器不管。熄屏有 2～4 秒延迟，这是 OS 空闲计时器的粒度决定的。锁屏之上无法显示防误触提示，锁定期间输入会被静默忽略（保持熄灭）。macOS/Linux 是同一套架构的自然延伸，但没有在那两个系统上做过真机验证。

代码和发布包在 [Yang-YTY123/screen-off-keep-awake](https://github.com/Yang-YTY123/screen-off-keep-awake)，最新版本 v1.0.1。
