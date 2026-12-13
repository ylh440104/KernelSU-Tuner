# 更新日志
版本号与 `module.prop` 中的 `version` 一致，括号内为 `versionCode`。

## v3.6.2 (30062)

防护脚本读进程命令行时会卡住。

- `wipeshield.sh` 用 `tr '\0' ' '` 把 `/proc/<pid>/cmdline` 里的分隔符换成空格。如果目标进程正好在退出，读取可能拿不到 EOF，`tr` 就一直挂着不返回。
- 现在这层调用套了 `timeout 2`，两秒拿不到结果直接杀掉，不会累积。`timeout` 不存在时退回原样。

## v3.6.1 (30061)

读内核节点、扫进程时不再大量 fork 进程。

- `read1()`、`bk_save()`、`restore_pattern()`、`display.sh` 取值原来都是 `head -n 1 | tr -d`，一条要 fork 两个进程。全部换成 shell 内建的 `read`，一个进程都不产生。
- 这样一来，即使某个内核节点读取时卡住，也不会有 `tr` 或 `head` 变成孤儿留在后台烧 CPU。
- `wipeshield` 的进程扫描先用 `read` 读 `/proc/<pid>/comm` 做预筛，只对 shell 类和危险命令的进程才去读完整命令行。实测 816 个进程时，每轮需要读命令行的从 816 个降到 7 个。
- `wipeshield` 扫描间隔从 2 秒改为 30 秒。

如果之前已经有残留的进程，重启才能清掉。

## v3.6.0 (30060)

WebUI 打开时的白屏。

- `html` 元素之前没有背景色，只有 `body` 有。WebView 在 `body` 渲染出来之前显示的是根元素的默认白色，所以每次打开都会闪一下。现在 `html` 和 `body` 用同一个底色，并加了 `color-scheme: dark`。
- 加了 `theme-color`，WebView 的加载背景也走深色。
- 语言跳转原来写在 `body` 末尾的脚本里，如果之前切过英文，会先完整加载一遍中文页再跳转，白屏翻倍。现在放到 `head` 里并且用 `location.replace`，只加载一次，也不会多出一条历史记录。
- 首次 `load()` 改成 `setTimeout(load, 0)`，让浏览器先把界面画出来，再去拉状态。

## v3.5.9 (30059)

开机时会重复应用三四次。

- 日志显示开机后 `已应用预设` 出现了三次：`initrc` 一次、`service.sh` 一次、`appwatch` 首次检测又一次。每次都要遍历写入几十个节点，叠在一起就是开机后那一段卡。
- 现在用 `/proc/sys/kernel/random/boot_id` 做标记，同一次开机只应用一次，谁先跑到谁执行，其余的跳过。
- `appwatch` 启动时把 `last` 初始化成当前基准档，不再因为“首次检测到默认档”而多跑一次 `apply`。
- `post-fs-data` 每次开机清理上一次的标记文件。

## v3.5.8 (30058)

应用策略关不掉，这才是卡顿的主因。

- `initrc` 里的 `KernelSU-Tuner_watch` 直接调用 `appwatch.sh run`，绕过了 `start` 里的开关检查。所以即使 `APPWATCH=0`，前台应用轮询照跑不误。现在 `run_loop` 自己检查开关，关着就立刻退出。
- 原来每 3 秒执行一次 `dumpsys activity activities`，这是 Android 最重的系统命令之一，会持有 ActivityManager 的锁。返回手势、启动微信、打开 WebUI 都要抢这把锁，所以全都慢一拍，而且是周期性发作。间隔改成 10 秒，并且先用轻量的 `dumpsys window`，取不到再退回。
- 日志里能看到 `APPWATCH=0` 但仍有“默认 -> performance”的记录，就是这个原因。

## v3.5.7 (30057)

IO 调度器把三星的 `ssg` 换成了 `none`。

- IO 调度器现在只替换老旧调度器（`cfq`、`deadline`）。厂商自带的 `ssg`、`none`、`mq-deadline`、`bfq`、`kyber` 一律不动。三星手机的默认是 `ssg`，之前被换成 `none`，所有磁盘读写都受影响，表现就是点什么都要慢一拍。
- 每次应用到 IO 部分会先把调度器恢复成记录里的原值，再决定要不要改。所以装上新版并应用一次，被改坏的 `ssg` 会自动回来，不用手动回滚。
- `read_ahead_kb` 大幅下调：省电 128、均衡 256、性能 512、游戏 1024。之前性能档写 2048，默认才 128，预读太多反倒拖慢随机读。
- 性能档优先保留 `walt`。三星默认用 `walt`，之前被换成 `performance`，功耗上来之后更容易撞温度墙。
- 关掉开关会真正还原。`CPU_GOV`、`CPU_FREQ`、`IO_SCHED`、`READ_AHEAD` 关闭后，会把对应节点恢复成最初记录的值。之前的做法只是不再写，已经改掉的值回不来，所以切开关看不出效果。

## v3.5.6 (30056)

三星 S25 Ultra 卡顿的两个真正原因。

- 均衡档不再修改 CPU 调度器。三星默认用的是 `performance`，被改成 `schedutil` 之后整机明显慢一拍。省电档仍然会改，性能档和游戏档仍然是 `performance`。
- IO 调优只对真实存储设备生效。之前会遍历 `/sys/block` 下所有设备，一台机器上光是 `loop` 就有 160 个，加上二十几个 `dm-*`，每次应用要写近四百个节点。现在跳过 `loop`、`dm`、`ram`、`zram`、`sr`。

## v3.5.5 (30055)

几个开关在关闭时会反过来改动系统设置。

- 温控解锁关着的时候，会把所有 `thermal_zone` 强制设成 `enabled`。本来没开解锁，等于每次应用都把所有降频限制重新拉起来。现在关着就不碰。
- 关闭 IPv6 的开关关着的时候，会主动把所有网卡设成 `disable_ipv6=0`。如果所在网络 IPv6 不通，系统会先试 IPv6 再回退，反而变慢。现在关着就不碰，卸载脚本也一样。
- DNS 优化里的性能档会把系统私有 DNS 指向 `dns.google`，国内直接解析不了。改成 `opportunistic`，有加密就走加密，没有就用运营商 DNS，不会再断网。均衡和省电档不再动这项设置，之前会把用户自己配的私人 DNS 关掉。

## v3.5.4 (30054)

修掉一个会让设备严重卡顿的 bug。

- CPU 频率上下限按列表顺序取首尾值当范围，内核如果按降序给出频率表，最大值和最小值会算反，结果把核心全锁在最低频率。现在改成实际比较大小。这是三星 S25 Ultra 那台机器卡顿的原因。
- 调度器候选里补上 `walt` 和 `sugov_ext`，高通和三星的机器之前匹配不到，这个开关等于没生效。
- `watermark_scale_factor` 从 150 降到 100，150 会让内核过早开始回收内存。
- 开机自动 TRIM 默认关闭。大容量闪存上 fstrim 会占满 IO，开机一分多钟内明显卡顿。
- 均衡档不再限制 GPU 的最高性能等级，之前砍到中间档。
- 清掉 `tuner.sh` 里三对重复定义的函数和重复执行的频率限制代码。

## v3.5.3 (30053)

安全加固。

- 自定义参数不再允许写入几个能直接毁设备或执行任意代码的节点：`/proc/sysrq-trigger`、`/proc/sys/kernel/core_pattern`、`/proc/sys/kernel/modprobe`、`/proc/sys/kernel/hotplug`、`/sys/kernel/uevent_helper`、`/proc/kcore`、`/proc/kmem`、`/proc/mem`、`/proc/kmsg`。
- 防格机补上几类之前漏掉的擦除命令：`blkdiscard`、`sgdisk --zap`、`mke2fs`、`fdisk`、`parted`，以及 `dd` 写 `/dev/mmcblk`、`/dev/nvme`。路径里的 `..` 也不再能绕过白名单。
- 配置备份导入时，值里的换行符会被压成空格，之前可以用它往 `config.conf` 里塞额外配置行。
- `appwatch.sh set` 现在校验包名和预设名，之前带 `|` 的包名会污染规则文件。
- WebUI 里从 DOM 属性读回再拼进命令的地方（删除规则、删除自定义参数）也加了转义。

## v3.5.2 (30052)

修掉几处底层问题。

- 配置写入全部改成原子替换。`tuner.sh`、`display.sh`、`wipeshield.sh`、`action.sh` 之前用 `sed -i` 加追加的写法，写到一半中断会把 `config.conf` 写坏。
- WebUI 里拼进命令行的用户输入现在统一转义。自定义参数、备份导入、预设名称、应用级参数这几处之前只是简单加单引号，输入里带单引号会破坏命令。
- `tuner.sh` 和 `cfg.sh` 用了同一个锁目录 `.lock`，同时运行会互相等最多 150 秒。`cfg.sh` 改用 `.cfglock`。

## v3.5.1 (30051)

修复几个实际问题。

- 看门狗不再强行拉起已关闭的功能。`autopilot`、`guard`、`appwatch`、`wipeshield` 的 `start` 现在先检查对应开关，关掉就是关掉。
- 语言选择现在真的会被记住。两个界面启动时都会读 `localStorage`，上次选了英文就直接进英文界面。
- 发布的 ZIP 现在包含全部文件。之前缺 `module.yaml`、图标、README、LICENSE 和 CHANGELOG。
- 补上双语的文档说明。
- 去掉 `module.yaml` 开头的注释行。

## v3.5.0 (30050)

WebUI 支持中英双语切换。

- 新增 `webroot/index.en.html`，英文界面完整版。
- 两个界面右上角都有切换按钮，点击即可在中文和英文之间切换，选择保存在 localStorage。
- 英文界面由 PR #4 提供，内容原样采用。

## v3.4.2 (30042)

作者字段改为 ylh440104。

- `module.prop` 的 `author` 与 `module.yaml` 保持一致。

## v3.4.1 (30041)

修复 WebUI 无法加载。

- 修复 `webroot/index.html` 里的语法错误：一段字符串字面量被换行拆成了三行，导致整个 script 解析失败，WebUI 完全打不开。
- 清理真正的重复代码：`CPU_FREQ` 开关行、`zoneRow` 行、以及「内核扩展调优」和「守护进程」两张卡片及其脚本块各多出一份。
- 补回上一版误删的两处：`p-live` 面板的开标签，以及「变更预览」卡片（脚本仍在引用其中的 `drRun` 按钮）。

## v3.4.0 (30040)

内核扩展调优、配置版本化、SELinux 规则、看门狗。

- 新增 `bin/kernel.sh`，覆盖之前没碰过的几块：
  - devfreq 总线与内存控制器调频，四档各配一套 governor
  - KSM 内存去重、THP 透明大页、`vm.page-cluster`
  - schedtune 的 boost、prefer_idle 和 uclamp.min
  - TCP 三层缓冲 `tcp_rmem` / `tcp_wmem`、`netdev_max_backlog`、`netdev_budget`
  - 触控 boost（cpu_boost、msm_performance、cpu_input_boost）
  - 文件系统上限 inotify / file-max / nr_open / protected_*
- 新增 `bin/watchdog.sh`：周期性检查四个守护进程，掉线自动拉起。
- 新增 `bin/cfg.sh`：配置读写统一走原子替换，并带 SCHEMA 版本号与自动迁移。
- 新增 `sepolicy.rule`：为 init 补齐写入 sysfs / procfs / devfreq / cgroup 等节点所需的 SELinux 规则。
- 新增定时 TRIM（`TRIM_INTERVAL`，单位天）与低电量自动切省电（`BATT_PROFILE` / `BATT_LOW`）。
- 修复：安全模式触发时用追加方式写 `SAFEGUARD=0`，会在配置里产生重复键。
- 修复：`bootfail` 计数器清空后留下空文件，改为统一写 `0`。
- WebUI 工具页增加内核扩展开关组、看门狗控制和 devfreq 查看。

## v3.2.0 (30020)

配置备份、CPU 频率上下限、LMK 与 ZRAM 调优。

- 新增 `bin/backup.sh`：把选项、per-app 规则、自定义参数、白名单导出为一个 JSON 文件；导入时按 key 合并，不在备份里的配置保持不变。
- 预设现在会写 `scaling_max_freq` / `scaling_min_freq`，取值从内核实际支持的频率表里挑最接近的一档。省电 10-45%，均衡 20-75%，性能 45-92%，游戏 60-100%。
- `custom.sh` 写入前会读节点旁边的 min/max（也支持 `节点名_max` 这种命名），超范围直接拒绝，可用 `force` 绕过。
- 新增 LMK 调优：`min_free_kbytes` 按内存容量分档，`lowmemorykiller/minfree` 按预设设置，另调 `watermark_scale_factor` 与 `watermark_boost_factor`。
- 新增 ZRAM 大小设置：zram0 尚无大小时按内存 75% 分配，限制在 256MB 到 8GB 之间，随后 mkswap 与 swapon。已有大小不动。
- 温控解锁不再一刀切关掉所有 zone，改由 `THERMAL_ZONES` 选择，默认 `cpu,gpu`。新增 `tuner.sh zones` 列出所有温控区。
- 智能驾驶支持系统省电模式联动，以及按时间段强制预设，跨天区间可用。
- WebUI 增加对应开关、温控区选择器和时间段输入。

## v3.1.0 (30010)

CPU 频率上下限、防砖回滚、防格机防护。

- 新增 CPU 频率上下限控制（`freq_pick()` 按百分比从可用频率表取最接近值）。
- 新增防砖机制：`post-fs-data.sh` 累加启动计数，`boot-completed.sh` 成功后清零，连续三次失败自动回滚并写入 `disable`。
- 新增 `bin/wipeshield.sh`，三种模式监控格机类操作：增强模式检测到即终止，普通模式先询问，不防护只记日志。
- `module.prop` 增加 `updateJson`，管理器可提示更新。
- WebUI 增加防护页，共 8 个标签。

## v3.0.3 (30003)

模块 ID 对齐注册记录。

- `module.prop` 与 `module.yaml` 的 id 统一为 `KernelSU-Tuner`，与 KernelSU Modules 的注册 ID 一致。
- 同步修改模块安装路径、initrc 文件名与服务名。
- 运行时数据目录 `/data/adb/ksu_tuner` 保持不变，避免已安装用户丢配置。

## v3.0.2 (30002)

修复发布流程。

- 补齐 `module.yaml`，通过官方 JSON Schema 校验。
- 增加模块图标。
- 启用 release immutability。
- 修复上传时未带 `base_tree` 导致仓库文件被覆盖的问题。

## v3.0.0 (30000)

四功能整合版。

- 新增 `bin/appwatch.sh`：按前台应用自动切换预设，前台包名识别带三级回退链。
- 新增 `bin/custom.sh`：任意 `/sys` `/proc` 节点读写，带路径白名单与按项还原。
- 新增 `initrc/KernelSU-Tuner.rc`：init 常驻服务，比 `service.sh` 启动更早。
- 新增 `bin/display.sh`：刷新率与触控采样率调节。
- 动作按钮升级为六态循环，WebUI 扩展为七个标签。

## v2.0.0 (20000)

三大守护子系统。

- 新增 `bin/autopilot.sh`：读取温度、息屏、充电状态自动切换预设，带冷却滞回状态机。
- 新增 `bin/guard.sh`：充电上限保护，自适应五类控制节点。
- 新增 `bin/appctl.sh`：应用待机管理，Standby Bucket 分档与白名单。
- 新增 GPU 调频与 DNS 优化。
- 引入 `KSU_SYS` 环境变量注入点，便于不刷机测试。
- WebUI 升级为五个标签。

## v1.0.0 (10000)

首个版本。

- 核心引擎 `bin/tuner.sh`，支持 apply / fast / monitor / revert / status / set / get / list / trim / log 等子命令。
- 四档预设：省电、均衡、性能、游戏。
- 覆盖 CPU 调度器、IO 调度器、预读、VM、网络、ZRAM 压缩、温控、printk、SELinux、IPv6、动画缩放、TRIM、日志抓取。
- 所有写入前先备份原值，设备不支持则跳过。
- 单文件 WebUI。
