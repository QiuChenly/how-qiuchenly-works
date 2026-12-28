---
name: qiuchenly-linux-os
description: 秋城落叶的 Linux / Android 系统移植、内核、驱动与固件规范：内核编译配置、设备树/DTBO、启动/刷机/日志、Android 分区与属性、SELinux、native 库加载四道门、HAL/AIDL/HIDL shim、root/模块与 systemless、GPU/显示/音频/Wi-Fi/USB/存储/传感器驱动移植、UEFI/XNU/Windows 驱动、容器与虚拟机。当任务涉及 Linux 内核、驱动、设备树、启动、Android ROM/系统移植、固件、内核对照调试或虚拟化时加载；同时遵守 how-qiuchenly-works。
---

# Linux / Android 系统与内核（QiuChenly 规范）

一句话：**先读源码和文档，用上游/原厂实现逐层对照；冻结第一个失败访问；在正确的层治本；一次上机拿完证据；改动全部落盘。**

优先级：用户当轮原话 > `how-qiuchenly-works` > 本 skill > 项目文档 > 通用最佳实践。二进制/APK 分析细节见 `qiuchenly-reverse-engineering`。

## 一、铁律

1. **先读源码，再猜。** 设备行为对不上时，第一动作是读内核源码、DTS/实机 DT、驱动和编译配置，不靠日志反推加经验臆断。
   - 常看：机器驱动（ASoC/dai-link、显示面板、传感器等）、本机 DTS/DTSI（对照同族机型）、编译期 Kconfig/Kbuild 宏。
   - 很多绑定是编译期宏（`CONFIG_TARGET_PRODUCT_*` 等），不是 DT 属性；只看 DT 永远查不出来。
   - `/dev` 节点名以驱动里 `misc_register`/`device_create` 的 `.name` 为准，不是 HAL 期望的名字。
2. **上游/原厂优先，逐项对照。**
   - 「怪事 我不是上游内核有驱动吗 为什么要重写一次 不就是设备名错了吗」
   - 「上游应该是对的 先按照上游来改吧」「对照上游代码实现啊 我没懂 你都知道问题在哪里为什么不修」
   - 上游已有驱动/平台实现就复用并按本机 DT/硬件差异修正；不重复发明、不整体替换 DSDT/整棵源码、不加“是否用上游”开关。
   - 复用上游/第三方代码要保留原始版权、来源、许可证并补充自己的移植/维护署名；不冒名替换上游版权。
3. **核对编译配置。** 没查 defconfig/Kbuild/编译开关就照抄上游 = 抄了错的分支（调试分支/未启用功能/超时参数不同）。判据要选**只在目标分支才有的产物**，共用字符串不能当判据。
4. **治本，不绕过。**
   - 「给 AMS 一个可用的 alarm 设备 内核加 CONFIG_ANDROID_ALARM 这个才是对的吧？？为什么一定要改APK啊？？应该从底层修复啊」
   - 能在内核/驱动/DT/策略/init rc 层解决的，不要在上层 patch 或加 shim 兜底；只在当前设备当前开机生效的是膏药，不是修复。
   - 「我不想改系统组件，我希望可以在底层做适配支持让系统自动正常工作」
   - 任何“最小改动”前先判断架构与分层是否正确；故障来自架构/契约/上层用错接口时，修契约和分层，不在下游加特判/吞错/默认成功。
5. **禁止回退、禁止止血、禁止兜底/降级。** 出问题逐项定位是哪个改动引入、就地修正；单项回退只作为定位手段，不是交付。
6. **证据先行 + 原文留档。** 日志片段、寄存器和回溯、`dmesg`/`logcat`/`/proc`/`/sys` 原始读数照抄；错误判断与推翻它的证据也写下来；大文件日志分析完删除。
   - 必须把“实测事实”“源码/二进制推断”“待验证假设”分开写；不要把服务注册/设备枚举/离屏渲染当成 GUI/HDMI 成功。
   - 「你他妈傻逼啊 我让你读log日志啊 傻逼？？」
   - 「你傻逼吧 我让你读log日志啊 傻逼？？」
   - 「为什么崩溃看日志啊 你傻吧？？？」
   - 「你傻逼吧 不是说了吗？？？按照文档走啊」
7. **真机验证、一次只上一个模块。** 离线可以多 agent 并行分析/编码；上机串行，一次一个功能，通过后再下一个。等待时长不是失败判据（数百秒都可能是正常启动），判失败只看工具退出码/明确报错/明确超时消息。
8. **文档/脚本/测试落盘。** 中文注释说明职责、输入输出、锁/上下文、失败语义和“为什么”（上游行号/硬件协议依据）；新代码按职责拆文件，不往大文件里堆；`TODO:` 写清还差什么。
9. **不替用户做设备动作**：用户说“我自己进 fastboot/我自己刷/我自己看”就交棒；破坏性操作前确认；不擅自动用户数据、不清 data、不自动重装。
   - 「我自己会进fastboot啊 需要你操心？？」
   - 「老子不需要你编译 傻逼吧你？？？解决问题啊」
   - 「滚你妈的 傻逼 我自己重启 不用你管」

## 二、内核对照驱动调试（kernel-diff-driver-debug）

适用于：上游 Linux/Android 内核已有可用驱动，本地是自研或移植实现；症状是“某阶段后挂掉/固件断言/寄存器全 1/状态机不推进/部分可用”；每次上机代价高。

```
Phase 0 冻结首故障 → Phase 1 列上游完整路径 → Phase 2 分层对照
→ Phase 3 一致性裁决 → Phase 4 诊断先行 → Phase 5 合批实现上机 → Phase 6 读结果迭代
```

### Phase 0：冻结首故障（最重要，最容易跳过）
目标：把“NoC/固件断言/worker 退出”这类**最终症状**，换成“第 N 行，函数 X 在地址 Y 第一次返回 Z”。
1. **找第一个失败，不是最后一个**：按失败返回码搜原始日志（`serialized register`、`status 0xc0`、`fail`、`timeout` 等），找到第一条。
2. **地址 → 本地调用点**：grep 该地址/宏名列出所有访问点；用“只在初始化执行一次 vs 稳态周期执行”排除，剩下唯一一个。
3. **同一访问之前是否成功过**：之前成功、之后失败 → 不是地址/格式错，是**设备状态变了**（掉电/空闲省电/链路）；立刻查失败前的状态迁移。
4. **建时间线**（只用日志行号，不推测）：例如“扫描完成 → VDEV_DELETE_RESP → 同一读成功 → 首次失败 → EE/RDDM”；对照启动期下发的配置。
5. 日志无法区分两个分支 → 记下缺口，进 Phase 4 诊断项，不要猜。
6. 输出：故障事实表，每行带日志行号。

### Phase 1：列上游完整路径
对出问题的子系统，按上游代码顺序列出：上电 → 链路 → 固件加载 → 状态机 → 服务就绪 → 数据环 → 稳态收发 → 省电/唤醒 → 故障/恢复 → 关闭。
- 每步写：上游 `文件:行（函数）`、前置条件、成功结果、失败处理、释放配对、本地 `文件:行/缺失/已一致`。
- **配对生命周期单独列**：get/put、request/release、lock/unlock、enable/disable；很多根因是上游每次访问都做“取票→等 M0→锁→选窗→访问→解锁→release”，本地只读一次状态。
- **稳态“上游不做的事”也要列**：本地多做的寄存器读/轮询可能是根因（问“上游这个寄存器在哪些地方被访问”）。
- 不仅看主线函数，还看**调用时机**：上游在某就绪态之前/之后编程；顺序差异常是根因。

### Phase 2：分层对照
- 按层拆只读 agent（示例：PCIe/电源/链路/D0-D3；传输状态机 MHI/唤醒票/M0-M2/RDDM；寄存器访问层/窗口/影子寄存器/锁；控制通道 CE/HTC/WMI/QMI；数据面 HTT/DP 环；上层协议状态机与 OS 前端合同；单次启动诊断）。
- 每个 agent 的派发单必须自包含：内核路径+HEAD、要读的上游文件与函数、本地文件清单、已知首故障事实（不重复调查）、已修提交；规则只读，只收能同时指到“内核文件:行”和“本地文件:行”的确定差异；推测进“待证”并写取证方法。
- 输出格式：已读清单 → 调用路径表 → 差异表 `ID|P0/P1/P2|内核依据|本地位置|差异|后果` → 修复规格（文件+函数、真实 C 签名、before/after、失败语义、定向验证）→ 待证项。
- 发现一条就增量写一条；主线程 40 分钟没看到输出文件要催。
- 主线程收到每条 P0 结论要**亲自核对关键源码行**；把实机新事实转发给相关 agent；空闲 agent 复用于下一项，不新开。
- 常量用上游同名宏；修复在本地现有 owner 里补缺改错，不整体替换、不加开关、不写兼容包装。

### Phase 3：一致性裁决（不可跳）
- 并行结果必然冲突：写裁决记录，每条 `R<n>`：冲突双方 → canonical 函数名/签名/状态码/文件 → 上游依据 → 哪个 section 要改。
- 常见冲突：同一功能两个函数名；同一现象两个状态码（全 1 是 `HARDWARE_ERROR` 还是 `DEVICE_DATA_ERROR`）；同一根因多个条目；分层接口是否保留两层（只有上层有真实逻辑才保留，否则合并，不写转发壳）；一个差异推翻已有提交则明确撤回。
- 给 disjoint 文件分工表：任务→文件→函数→前置顺序；同一函数只归一个任务，必须共享时写清行级分界与提交顺序。
- 派 ≥2 个 agent 做对抗复查（接口逐字能否落地、有无漏分配、抽查源码锚点是否仍指向所述代码），结论逐条落实。

### Phase 4：诊断先行（为“一次启动就能下结论”设计）
- **判定表先行**：先写“观测 → 结论 → 下一步”，再反推诊断需要输出什么；每一行必须有一个日志 marker 能直接对应。
- **首故障快照只锁存一次**：第一个失败时在锁内只读安全区（BAR 低区/MHI/BHI/窗口/主机内存计数），不碰可能失联的区域；PASSIVE 下一次性输出后等日志落盘；后续失败只计数，避免刷屏冲掉证据。
- **最近 N 次访问环形历史**：只写内存，故障时整体输出；能回答“触发者还是首个观测者”。
- **失败来源分类**：取票失败/状态失败/选窗失败/目标访问失败分别标记；全 1 时读配置空间 ID 区分链路掉线与端点全 1。
- **协议层计数**：握手各阶段收发、首帧摘要（不记密钥/nonce/MIC）、PEER_ASSOC 实发 auth_mode，确认修复真的生效。
- **确认日志通道本身可用**：文件 sink 是否真的打开、marker 是否出现在回收日志里；给刷屏日志加上限。
- 联网/远程通道一旦可用，同轮开启 sshd 转 live 调试，不再靠重启取证。

### Phase 5–6：合批实现与上机
- 顺序：先删“本地多做的危险操作”（最小、最可能是触发者）→ 补诊断分类 → 补生命周期配对 → 改初始化顺序 → 修协议参数。
- 一个功能一个提交；每个提交跑当前组件构建+对应主机定向测试（编译生产源码，外部边界才建模），不跑全工作区测试。
- 测试失败先判定是不是自己引入：改动前 HEAD 跑同一测试；记录后继续。
- **提交粒度 ≠ 上机粒度**：多项独立修复合成一个候选上机一次，用 Phase 4 诊断区分各自效果。
- 只用项目唯一部署入口；安装后同轮直接测功能。
- 构建/流程 complete 不等于功能通过：读原始日志功能 marker；按判定表下结论；出现新首故障回到 Phase 0（通常只剩一个上游函数），范围只修本轮暴露的阻塞。

### 反模式
| 反模式 | 正确做法 |
|---|---|
| 盯最终故障码反复分析 | 先 grep 第一个失败返回码 |
| 假设→改一处→上机循环 | 先完整对照一层，合批修复 |
| 把注释里的“等价于…”当事实 | 用上游源码+原厂实录次数核对 |
| 照抄上游但没查编译开关 | 先查 Kbuild/defconfig |
| agent 结论不核对就进计划 | 主线程亲自看关键一行 |
| 把流程 complete/主机 CTest 通过说成功能通过 | 以实机 marker 为准 |
| 把“实测 FW 不置位”写成主机置位的理由 | 实测与上游合同矛盾时先怀疑时序/前置条件 |

## 三、内核：源码、编译、配置

### 编译与配置
- **按项目文档/一键入口走**：「按照文档走啊」；「你傻逼吧 直接build不就是跑的这个docker起来编译吗？你在这猜测你妈逼呢？？我不是写了一键编译命令吗？？说明文档没写吗？？不是都给你写好了kernel的编译compsoe直接起来就行了吗？？？不都是他妈给你配置好了吗？？」
- **debug 与 release**：调试一律用 debug 变体（开启内核日志持久化，重启后可读）；release 只在最终发布时编一次。debug 复用同一份 defconfig，只叠加极小的 debug fragment，**禁止另建独立 debug defconfig**（必漂移）。
- **配置项要验证实际生效**：签名强制与 first-stage 加载冲突时彻底关闭并删除相关 key/证书/fragment，不留半开状态；改 defconfig 后核对最终编译产物/符号，不能只看源文件。
- **产品宏**：第三方/平台模块必须带正确的产品变量：
  ```sh
  make O=out ARCH=arm64 LLVM=1 TARGET_PRODUCT=<product> -j16 modules
  ```
  漏传会静默丢功能且不报错（Kbuild 分支把功放/摄像/显示模块换成 stub）；判据选只有目标分支才有的产物，如 `nm -S <module>.ko | grep <only-in-target-symbol>`（大小/符号数量不同 = 分支不同）。
- **模块 vs 内置**：明确驱动是编进 `Image` 还是 `.ko`；`.ko` 的 `vermagic` 必须与 boot 同次构建；first-stage 只加载顶层已同步模块；旧版本残留模块不是启动失败原因（除非真被加载）。
- **LTO/ThinLTO/CFI**：开 LTO 后 `.o` 里是 LLVM bitcode，真正 codegen/CFI 推迟到 `LD vmlinux`；ccache 拦不到链接器，所以“ccache 命中率 100% 仍慢”是正常的。提速用 ThinLTO backend cache（`--thinlto-cache-dir` + policy），不设变量时保持上游行为；首次建缓存更慢，收益要看后续轮次实测，未实测不要写成已验证结论。
- **ccache 状态**：新 shell 里 `CCACHE_DIR` 可能指向空目录，要显式指到实际缓存目录再 `ccache -s`；每轮开头 `ccache -z`，末尾那行才是本轮真实命中率。
- **增量构建**：不要每次全量；构建慢先看编译输出有没有 `CC` 行（只有 `LD` = 时间在链接）。
- **固件搜索路径**：必要时在 `firmware_loader` 的 `fw_path[]` 补 Android/vendor 目录；判据用 `strings Image | grep -cx <path>` 和 sysfs fallback 次数；移植包本身缺文件不是路径问题。
- **ION/dma-buf 堆命名**：堆名来自内核静态表 + DT `reg` 数值；查空闲 bit 必须 grep 现有宏定义；`@N` 节点标签与 `reg` 数值是两件事；heap type 冲突（同类型只能注册一份）要从源码确认限制；改 ID 常量后**内核与 dtbo 必须同一轮重出**；验证要同时看内核日志（probe/assigned/Unable to populate/Failed to assign）和 debugfs 目录出现。
- **patch 纪律**：改上游内核尽量以 patch/提交保留历史：「你直接修改了代码 你没有patch吗？」；合并上游前确认本地改动点，冲突让用户决策；不自动推远端。

### 内核调试手段
- 调试用 debug 内核（日志持久化）；release 挂住时 pstore 常常是空的，没线索。
  - 「你内核写入2分区日志就挺好的啊 为什么用pstore？？？意义在哪？」
  - 「selinux先不着急 那个是小事情 现在重点是怎么才能看到重启那一刻的日志来判断问题」
  - 「你确定进了用户态？内核开那些标记看下吧 我不确定 还有vbmeta avb之类的问题呢」
- `printk` 级别、`/proc/sys/kernel/printk`、`/proc/sys/kernel/random/boot_id` 判断是否重启过。
- `dmesg`/`logcat`/串口/帧缓冲；`/sys/kernel/debug/`、debugfs 节点、`/sys/class/...` 属性；`lshal`/`service list`/`dumpsys` 查运行时。
- ftrace 先查溢出（`sed -n '3p' trace.txt` 看 entries-in-buffer/written）；优先用被测对象自带插桩。
- 内核日志写分区（klogpart）时：用不带 klogpart 的 recovery 加载提取脚本，按块设备 uevent 解析 `PARTNAME=logdump` 逐块读取；不同 recovery 的 LUN 名可变，不固定猜；每次测试前清空日志块（先断言是块设备，别把普通文件写到 /dev 下）；用 `Linux version ... #N 日期` 区分哪次启动。
- 判据：`init first/second stage started`、`Attempted to kill init exitcode=`（0x7f00=127，0x100=1，常见缺库/缺符号）、`Received sys.powerctl=`、`CANNOT LINK`/`cannot locate symbol`。
- 重启原因两路抓：软件看 `/sys/fs/pstore/console-ramoops*`（空=干净重启）；硬件看早期 `dmesg | grep -iE "pon_reason|poff_reason|uvlo|ocp|overcurrent|brown|s3 reset"`。
- 驱动日志必须从第一版起就详细：入口/出口、关键分支、参数、状态码、错误/重试/超时/恢复；日志不能改变 I/O 语义；不为日志砍掉错误记录；正常与异常路径都要留。

## 四、启动、设备树、刷机、日志

### 设备树 / DTBO
- **只改实际生效的 overlay，禁止碰 dtb 基座、禁止整树重编、禁止换基座。** 用活动 DT 独有的节点/驱动判据确认哪个 overlay 生效（同 board-id 可能有多个 overlay，只有一个真正生效）。
  - 「改你麻痹基座啊？？你他妈编译dtb合并完整的内核做boot 然后重新刷入啊 你脑残啊？」
  - 「先把系统prop错误修改保存啊 本地镜像也要改啊 然后再去改dtb啊 草泥马比我说了多少次了别他妈乱改基座dtb 只增量修改dtb做overlay啊 傻逼」
- `dtc` 反编译再编译有损（八进制转义会吃字节）；基座绝不能走 dts 往返。
- 修改流程：
  1. 从**现役** dtbo 抽目标 overlay（不能从出厂整图重来，否则吞掉已有修复），按 dt-table header 解析 entry。
  2. `dtc -q -I dtb -O dts` 反编译；找 `target` 已绑定路径的 fragment，把新节点作为其 `__overlay__` 的兄弟节点插入，不新建 fragment。
  3. 引用本 overlay 内部节点/基座符号时注意 `__local_fixups__`/`__fixups__`：无 `/plugin/;` 时 dtc 不自动生成 local fixups；需要外部符号引用时先加 `/plugin/;`（先在不改内容时验证对整文件编译无副作用）。
  4. 对比修改前后 `__fixups__`/`__local_fixups__` diff，只允许多出预期行；`fdtoverlay -i base.dtb -o merged.dtb ov.dtbo` 离线仿真，反编译确认原兄弟节点一个不少。
  5. 重打整个 dt-table 时只替换目标 entry，其余 entry 逐字节不变；断言一个完全没涉及的 entry 与刷前逐字节相同。
  6. 只改了 dtbo 时用 `fastboot flash dtbo_a <img>` 单独刷，不走 recovery zip（zip 里的 dtbo 可能是旧静态文件）；重启后从内核日志/节点验证。
- **ABL/启动器拒收边界**：整属性替换（例如把整个 `asoc-cpu` 属性项数改动）会被拒；带显式 `phandle` 的新节点谨慎处理（不引用就不声明）；新增节点/新增 fixups 条目需离线仿真 + 真机验证，旧记录不是圣经。
- 三层验证都要过：dtc 编译 → fdtoverlay 仿真 → 真机刷入验证（仿真验证不了 bootloader 私有校验）。

### 启动与刷机
- 只改物理分区（boot/vendor_boot/dtbo）迭代时直接 `fastboot flash`，不要走 recovery zip：前者纯 bootloader 层，不依赖 Android FBE 解密；后者可能卡在 `/data` 挂载。
  - 「这个内核仍然开机黑屏、重启，我需要你设计为：开机后黑屏内核崩溃后 自动下次重启进入boot b分区 b分区固定为twrp 这样便于自动化提取日志」
  - 「我这就是一个twrp 用得着那么多吗」
  - 「卡第一屏到系统启动 时间特别长 看twrp内核日志哪里卡了导致的 这个问题不修每次都要等 浪费时间啊傻逼」
  - 「很多都说自己卡第一屏进fastboot 我看都有在说宽容boot vba什么的 应该还是最基础的校验问题」
  - 「每次都要重复刷入Super吗？这不合理啊 twrp进去增量刷新分区就好了吧？」
  - 「我机器连上了 你自己自动进fastboot刷机验证吧」
  - 「fastbootd支持有问题啊你妈傻逼吗？？正常进去朴实」
  - 「直接进twrp不行吗 非要停一下fb?」
  - 「你是傻逼吗 直接看我之前给你可以启动的twrp看内核怎么改的啊」
- 改逻辑分区（vendor/odm/system/厂商扩展分区等）或交付最终包时走 recovery zip；**进 recovery 只刷 zip**，不要手动刷单独 img，除非用户明确要求。
- 大包（>5GB）不要 `adb sideload`（minadbd 有传输时间窗且 `/tmp` 空间有限）；`adb push` 到 `/tmp` 或 `/sdcard` 后 `twrp install`；`/tmp` 是 tmpfs，可 `mount -o remount,size=10G /tmp`，但要确认剩余 RAM 且安装期间不跑重活。
- `adb reboot recovery` 写 BCB；`fastboot reboot recovery` 可能进不了 recovery；首次开机/三清/dexopt 要给足时间，别过早判死。
- **不要手动清 VAB 快照、不要 set_active**（会制造槽位/快照不一致）；槽位/快照/retry 用启动器提供的方式。
- vbmeta/verity：确认目标槽 vbmeta flags（`dd ... skip=120 count=4 | xxd -p`，`00000002` 表示已禁用）；verity 没关会 dm-verity 报错 → restart/panic，和加扰/内核无关。
- 大文件传输期间不要并发 USB 查询（`fastboot devices` 会扫描 USB 抢通道）；恢复用 `adb kill-server && adb start-server`。
- 等设备：`timeout N adb ...` + 设备端 `while [ "$(getprop sys.boot_completed)" != 1 ]; do sleep 1; done`；`adb wait-for-device` 只等 adbd 起来，不等 boot 完成；禁止无上限 `until sleep`。
- Wi-Fi ADB：USB 仍连着时 `setprop persist.adb.tcp.port 5555`（重启后仍生效）再 `adb tcpip 5555`；判断设备是否起来只走 USB，Wi-Fi IP 会变。
- 刷完先确认本次刷机真的执行成功（recovery.log/UI 的完成判据），再判断镜像好坏；TWRP 没起来等于什么都没刷。
- 设备授权/保护包按项目既有流程；授权包和 ROM 包分开；设备 TEE 密钥轮换可能要求重新签发；不绕过授权链路。

### 日志与排查
- **adb 连着就直接在设备上定位/改**，不要先“恢复设备/回滚/重启”销毁现场；只有 adb 也连不上才谈救砖。
- **logcat 落盘到宿主分析**：`adb logcat -b all -v threadtime > live.log 2>&1 &`；禁止在设备端 `logcat -d | grep`、在设备上跑 grep/find/awk（缓冲会被冲、adbd 回显污染）；按 `MM-DD HH:MM:SS.mmm` 时间戳切片；数条数时排除 adbd/ShellService 回显。
- 设备上多步命令/解析走脚本；不要在设备 shell 里用 32 位 `$(( ))` 算 >4GB（用 `awk` 或宿主算）。
- 官方参数/资源值优先离线读原厂镜像和源码（framework 资源、面板 DTSI、官方 XML），设备只用于读运行时状态（dumpsys/节点/lshal/logcat）；查面板参数先用 panel_info 节点确认实际面板代号，同树可能有别机型面板。
- 读镜像：`lpunpack` 拆 super → `mount -o loop,ro` 只挂需要的分区 → 取少数文件 → `umount`；禁止 `fsck.erofs --extract` 解整棵树（会丢 15GB 在仓库根）；删除前先确认目录是分区解包树（`find <dir> -maxdepth 3 -name "*.prop"`/`app priv-app etc lib64 framework` 布局）还是可重建中间件。
- 文件归属判断用 md5 对照官方，不凭文件名或 `.bak` 猜；`.bak` 不等于官方原件。
- 属性审计：跨机型移植常丢失原厂 product 里的属性（亮度曲线/密度/音频特性等），需逐项对比；`ro.*` 设定后不可更改，属性按 `system → system_ext → vendor → odm → product` 顺序加载，`product` 最后生效；要覆盖 product 属性优先在更早分区写。取值靠反汇编确认（例如布尔字符串要求逐字节精确匹配），不猜；零刷机验证可运行时 `setprop` + `setprop ctl.restart <consumer>` 定性，确认后再写构建树。
- 删除/清理前查真实消费者和挂载状态，别删恢复件/源码/用户数据/其他任务文件；大日志分析完删，只留精简回执和哈希。

## 五、Android 系统移植

### 分层、分区与改动登记
- 软件层（system/system_ext/product 及厂商扩展分区）与硬件层（vendor/odm/boot/firmware）分开；构建树用 btrfs CoW 快照管理，快照/回滚按项目脚本走；快照长期落后时整体重拉（确认可以安全整体重拉后再删旧建新），不要“缺哪个补哪个”制造 diff 漂移。
- 禁止随意改 `system`/`system_ext`/`product` 三个主分区：要覆盖其中内容走厂商扩展分区 overlay（在 fstab 加 overlay 条目）；fstab 插行要精确匹配、只插一次，避免重复条目。
- 任何改动同一轮登记（文件全路径、新增/修改/删除、改了什么、为什么、对应进度编号）；`cp -a` 保留时间戳会让 mtime 统计漏报，删除的文件不会出现在 find 结果里——漏报陷阱要补登记。
- 原厂文件不要手改：需要追加规则时用产品级 `.append` 机制（构建脚本幂等合并，只追加规则行，注释不进镜像）；验证原文件本体逐字节未变，`sefcontext_compile` 过语法。

### native 库加载四道门（搬 .so 必看）
报错经常长得一样（`library "xxx.so" not found`），至少四种原因，按顺序判定：

1. **SELinux 标签**：`dlopen failed: library "xxx.so" not found` 可能实际是 open 被 SELinux 拒绝。查 `dmesg | grep -iE "avc.*denied"`；`adb push` 到 `/data/local/tmp` 再 magic mount 会让源标签保留，`restorecon` 又会恢复成 `/data` 默认标签。修：按目标路径 chcon（`vendor_file`/`system_lib_file`/`vendor_configs_file` 等）；注意 `/odm/lib64` 这类只读挂载层直接 chcon 无效，要改模块源文件再重启。
2. **域缺 sepolicy 规则**：加载者所在域没有读 `vendor_file` 的规则。加 `allow <domain> vendor_file file { read open getattr execute map }`（不给写）。判据：permissive 能绕过门 1/2；若 permissive 下报错依旧，问题在门 3/4。
3. **namespace 可见性**：判据不是“设备上有没有文件”，而是“加载它的 namespace 能不能看到”。sphal namespace 只有 `/odm/lib64`、`/vendor/lib64` + VNDK/LLNDK；app 的 `clns-N` 访问不了 `/odm/lib64`；product namespace 只有 `/product/lib64`。`not accessible for the namespace` 就是门 3。修：把库放到正确目录（走模块），但**全局 sphal 目录不能乱投通用 SONAME**（会遮蔽全系统，批量投 `libzlib`/`libtrace`/`libCS` 等会让任意 app 卡死）；VNDK apex 里已有的不要投。
4. **libc++ ABI 代际不匹配**：`cannot locate symbol "_ZNSt3__1..."`（如 `basic_ofstream` vtable、`__libcpp_verbose_abort`）。旧 VNDK libc++ 是裁剪版。**不要**把新 libc++ 直接投到 `/odm/lib64`（所有 vendor 进程都会吃到，可能打死 HAL）；正确做法：改 SONAME 隔离（复制成等长新名，`patchelf --set-soname <new>`，对真正需要的库 `patchelf --replace-needed libc++.so <new>`；不要 `--add-needed`，会重排 program header，Android linker 不买账）。同进程两份 libc++ 有 ODR 风险，诡异崩溃先怀疑它。

补充：
- 依赖核查不能只看 `readelf -d` 的 NEEDED 库名，要核到符号级：`readelf --dyn-syms -W <库> | grep -c <缺的符号>`。
- 搬运来的二进制先 push 到 `/data/local/tmp` 直接运行一次，能跑再谈建模块/改 sepolicy/重启；跨 VNDK 代际最常见 `CANNOT LINK EXECUTABLE: cannot locate symbol ...`。
- **给单个 HAL 补依赖的正解是私有库目录 + 改 `DT_RUNPATH`**（patchelf/`--set-rpath`），让库只对它可见，绝不进 `/odm/lib64` 或 `/vendor/lib64` 全局搜索路径；放之前查该 SONAME 是否已被其他 vendor 二进制 NEEDED。
- `/odm/lib64` 搜索优先级高于 `/vendor/lib64`，放一个库影响所有 vendor 进程（可能连锁缺符号→Power HAL 等不到→watchdog 杀 system_server→开机循环）。
- VNDK 清单里已有的库不要往 vendor 塞副本，避免版本分叉。

### SELinux 与 init
- 新增 AIDL/HIDL 服务必须 **VINTF 声明 + 服务真能起来 + `service_contexts` 专属类型** 三件齐备；名字没有条目会落到 `default_android_service`，默认没有任何域有权 `find`，Enforcing 下系统服务拿不到。
- **绝对不要放行 `default_android_service` 的 `find`**：缺失服务会从“立刻返回 null 走降级路径”变成“注册等待回调永久阻塞”，主线程卡死 → watchdog 杀 system_server → 开机循环。给每个自己的服务建专属类型，只对该类型放行；专属类型没建成/没放行只是自己的服务不可见，不会死等。
- **自定义 init 服务绝不能写 `seclabel u:r:su:s0`**：user build 里 `su` 域零权限（`su.te` 权限包在 `userdebug_or_eng` 宏里），服务起不来且可能 127。照厂商已有模板（如 `hal_dms`）给每个服务建专属域：`(type X)`、`(roletype object_r X)`、加入 domain 大属性集、`init_30_0`/`shell_exec_30_0` 版本化 transition 三件套。
- 预编译策略：init 是否用 `/odm/etc/selinux/precompiled_sepolicy` 取决于 plat/system_ext/product 三个 sha 是否匹配；改了 vendor cil/影响标签的 fc 规则/换了系统三件，必须重建 precompiled（用设备自带 secilc 离线编译本身就是验证；编不过说明 cil 有错）。
- 改 cil 规矩：
  - 外科式合并，不整份还原官方 cil（会丢厂商新增域/特性/Dolby 等）。
  - 平台大属性集不能整行照搬，往自己那行插成员；先查类型是否已被 system_ext 声明（重复声明/重复 typeattributeset 会编译失败）。
  - “标签在用类型却不存在”会变砖。
  - 设备上单独验证 cil 用设备自带 secilc（容器里可能太旧报未知 permission kind），参数与 init 一致；先跑未改基线要求 rc=0 零报错。
- 新增 vendor 可执行文件必须打 exec 标签（在文件上下文规则中加 `*_exec` 规则），否则 init 拒绝启动（permissive 也拒）。`/vendor/lib64` 两种标签：`same_process_hal_file`（app/SF/zygote 同进程加载）vs `vendor_file`（只有 vendor 进程）；sphal 读 `vendor_file` 失败会报 `not found` 而非 permission denied。
- sysfs 节点属主真源是 init rc 的 `chown`（`/vendor/etc/init/...` 覆盖 ueventd 设置）；改属主先 grep init 目录里的 chown。
- 查“我们是不是缺规则”的顺序：先分清策略归 plat/vendor/odm 哪一层 → 与同代的软件层/供体 vendor 参照物比，不要拿上一代系统比 → 确认缺口后先补最小一条验证机制 → 真机 `chcon` 验证 → 落构建树。
- 平台域缺规则时只补最小集合（genfscon/wakeup 等），不要一次铺开 56 条；先验证机制通不通。

### HAL / shim / VINTF
- 跨代移植优先写 C++ shim/AIDL/HIDL 桥提供新接口给新系统，让原厂旧驱动/HAL 继续被调用；只有确有必要才对原厂二进制打定点补丁。
- 需要给新系统补服务/接口时：VINTF 声明 + 真实服务实现 + `service_contexts` 专属类型 + 正确的 sepolicy 域/allow 规则，缺一不可。
- **只声明不提供比不声明更糟**：声明了服务但起不来会让调用方 `waitForService` 死等；不要提前在 VINTF 写未就绪的服务。
- `service_contexts` 在开机早期缓存，运行时 bind 覆盖读不到；systemless 阶段要给服务专属类型，必须在 post-fs-data 就 bind 改过的 `*_service_contexts`（文本文件），真交付要进 vendor/odm 树重建 precompiled 再刷。
- shim 产物名/部署路径走统一部署清单（不要新增第二套清单）；新增可执行文件打 exec 标签；新 shim 的域没有读受保护节点规则要补对应 allow 并重建 precompiled。
- 服务注册成功 ≠ 服务能用：`service check` found 只证明注册了，要看业务返回值和消费者调用；有些 HAL 启动时机不对会静默初始化失败（不重试、不打日志），用“系统稳定后手动重拉同一二进制对比业务返回值”做对照实验；不是所有 HAL 都能安全重拉（重复 addService 可能 abort）。

### root / 模块 / systemless 调试
- root 框架（KernelSU/SukiSU/APatch）与 Zygisk 模块用于 systemless 调试与固化；调试阶段优先 systemless 模块/bind 快速验证，成果最终固化到镜像再刷机验收。
- systemless 模块布局：标准 `modules/<name>/system/...`（把 `/vendor`、`/odm` 等放到 `system/vendor/`、`system/odm/` 下），由 Magic Mount 类元模块自动挂载；模块根下直接放 `vendor/`/`odm/` 不认。需要先确认实际元模块已安装且可用（没有元模块时 `system/` 布局完全不生效）。
- 替换**已存在**的单个文件：`mount --bind 新文件 /path/旧文件` 安全（不动目录、不遮蔽子挂载）；替换目录副本会丢标签/遮蔽其他模块/卡开机，禁止。
- 从 `/data` bind 到 `/vendor` 可执行文件需从 suid tmpfs 执行（`/data` 为 nosuid，init 域转换会被拒）；模板：`post-fs-data.sh` 建 tmpfs、cp、chmod 755、chcon 目标标签、bind；判据 `mount | grep` 显示 tmpfs 而非 f2fs。热替换用 `cat 新文件 > 旧文件` 保持 inode 不变。
- 改系统文件必须配看门狗（`pending-boot` → 上次没完成开机下次自禁）；看门狗只留给正在调试的模块，稳定模块摘掉（否则一次事故连坐全部自禁）。
- 模块 `sepolicy.rule` 在开机被注入且可改变 enforcement（Magisk 风格 `allow <sctx> <tctx> <tclass> <perm>`，不能写冒号式 CIL；`ksud sepolicy patch` 在部分内核上不生效，别依赖）；但放行 `default_android_service find` 的杀伤力同上，必须用专属类型。
- 同功能只留一个模块；用 push/bind 验证完立刻同步回模块/真源并 md5 对账；设备上文件写完先 `sync` + 清 page cache 再复验，避免重启后内容全 0/坏 ELF。
- systemless 调试判据用 dumpsys/logcat/运行时状态，不靠肉眼；区分软件缺陷与缺少物理输入；重启后 app 不启动先看是否处于 `RUNNING_LOCKED`（CE 未解锁）且非 directBootAware。
- 热挂后改已存在文件要冷启实际消费者（`force-stop`/重启 provider，等 ready 再起 App），旧进程不会重读 constructor；验证看 `/proc/<pid>/maps`/mountinfo 指向新 inode；不要只信挂载计数或返回码 0。
- 新增模块文件：走标准模块布局+重启让 magic mount 正规挂载；remount 改已挂载 tmpfs 只适合改已存在文件内容，新增文件不保证 app 可见。
- 不要往模块 payload 的 `lib64/` 放与 VNDK/`/vendor/lib64` 同名的库（会导致全局符号替换→`CANNOT LINK`→卡开机），用私有目录 + `DT_RUNPATH`。
- 验证通过后关掉模块，再单独测分区固化件，确认不依赖模块也能工作。
- bind 覆盖 framework jar/priv-app：bind 目标不做 fs-verity 校验，直接替换分区文件会 verity 失败；dex checksum 变了 ART 会丢弃 OAT/JIT，不用重建 oat；bind 换 apk 后清对应 dalvik-cache。
- 覆盖系统 app 行为优先用 RRO；必须改 dex 时走改件链（见逆向 skill）。

### APK / dex / RRO / OTA
- APK/dex 分析与改件细节见 `qiuchenly-reverse-engineering`。
- 系统 app 改件不要重签；保留原签名块；`resources.arsc` 对齐/不压缩；三关验证；全新刷机才能暴露缓存掩盖的问题。
- 框架覆盖件随系统版本变化必须能自动 rebase/精确匹配方法，不要手工改一处换版本就失效；优先固定字符串/结构定位，少依赖行号。
- RRO：每个模块独立包名/签名身份，不能用同一 key 代签；签名前后核证书与 v2/v3；凭据通过环境变量/只读文件注入，不写明文口令。
- OTA/打包：
  - 默认只出 mini 包，只含本次改动的分区；严禁带上没改动的 system/system_ext/product，除非用户明确要完整包。
  - 增量包按文件列表精确生成脚本；自动化构建时从当前 payload 取原版件现场 patch 后再打包，产物进正确 overlay。
  - 包名自动读 payload 属性（Android 版本、系统版本），不写死。
  - 出包闸门来自踩坑：内核树改过必须重编 boot（看内核编译时间 not img mtime）；boot 与 vendor 必须同次构建；改了 sepolicy/标签必须重打并重建 precompiled；持久产物+会变源必须有一致性检查；`*.bak`/`*.orig` 不进镜像；多会话并发改树要检查谁动过。
  - 发布净化只作用于打包临时副本：自研件按 md5 判断（与官方相同=原件不动），文本只改该改的行，自检非零退出；内部代号/宿主机路径/临时文件名不能残留在发布产物里。
  - 出包后校验镜像 SHA/大小与输入一致；构建日志回流并留摘要。

## 六、驱动与硬件子系统

### 通用移植方法
- 先读本机匹配的 Linux 内核源码、DTS/live DT、原厂固件，核对完整 probe/remove：电源投票、时钟、复位、GPIO、中断、DMA、固件加载、休眠恢复。
- 对照上游参考实现（同 SoC/同架构），只收确定差异；不凭其他机型常量填寄存器/时序；不额外增加上游没有的“ready 依赖/整组 PMIC 扫描/诊断耦合”。
- 硬件地址/引脚/电气时序/设备绑定从真实 DTB 和板级配置生成，不藏在通用代码里，不凭空填写。
- 一次只上一个模块实机验证；等待多一会儿正常，不以秒数判失败。
- 平台能力要“完整实现”：
  - 物理内存管理由最终固件内存图交接，真实可用 RAM 交给 OS 的 VM 管理，固件保留/MMIO 空洞/DMA 区域不进可分配页；不伪造固定显存上限。
  - 正常图形呈现走真实 GPU 渲染 + 显示控制器硬件图层/提交；不用 CPU 逐像素冒充 GPU；保留真实同步/scanout 生命周期/退休确认。
  - 睡眠/唤醒要覆盖显示、USB、Wi-Fi、蓝牙、触摸等恢复；不能用黑屏冒充通过。
  - 多点触摸覆盖并发触点、移动、释放生命周期；传感器按真实固件与 Android 配置接入，不伪造值。
- 性能优化按真实帧耗时/长尾、CPU 时间、GPU 执行/队列/同步、物理呈现验收；不通过关特效/降画质/删日志掩盖；硬件性能发挥到极致；能预编译的着色器/管线提前编译，缓存键覆盖真实输入；本机/板端分别测。
- 所有 warning/error/fault 都要收敛保存并逐项分析，不因“主流程能跑”忽略其他错误。

### 常见子系统要点
- **GPU**：
  - Qualcomm Adreno（A660 等）/Rockchip G610/RK3588 等；Linux 侧 Mesa/Turnip/PanVK/Panthor 作硬件行为对照；内核驱动关注电源/时钟/GMU/SMMU/固件、命令提交、队列、fence、MMU 页表（区分主机页大小与 GPU MMU 表粒度）。
  - 「vulkan.adreno.so 这个驱动不能用移植包自己的吗」
  - 「这个驱动是不是除了固件 其他的部分 包括vulkan.adreno.so 换成其他机器上最新的就行了？」
  - 「还有vndk就没有办法移植到新版本吗 内核也没办法移植到新版本吗 我有你这个强大的ai做辅助 应该没问题吧」
  - 「还有你都知道不能乱用 药要产出真正可刷的 BTF 内核 那你就去分析 就去做啊 给你时间就是去研究怎么做的啊！！」
  - 「这内核肯定改过啊 要是没改过就能启动系统 那你觉得小米会给单独机器开一个rom吗？就nm写一个内核全都能用了啊」
  - 上层 WDDM/UMD 或 Metal 前端按真实硬件接口重写，不把 Mesa 库包装当纯 C++ 实现；复用上游硬件逻辑并保留来源/许可证。
  - 着色器编译延迟：真实原始输入 + 实际冷编译分阶段计时；不能用缓存命中、缩减着色器或改精度冒充冷编译优化；预编译缓存键覆盖目标/编译器/ABI/原 AIR/常量。
  - 性能问题不能归咎“板子性能/系统负载高”：先定位重复轮询/内核调用、逐帧分配、重复日志格式化、锁等待。
- **显示**：DSI/DPU/DSC/HDMI/VOP2、面板 DTSI（先确认实际面板代号）、连续 splash/ABL 交接、doze/AOD 亮度通路、状态机采样（不要固定 sleep，轮询到状态再写）；物理屏幕验收与内存回读分开记录。
- **音频**：ASoC/dai-link/功放（cs35l41 等）、低延迟 period size 白名单（非法值可能静默回落）、underrun/frame count 定量；先查 Kbuild 产品宏避免编成 stub；音频 HAL 的低延迟/深度缓冲通路区分。
- **Wi-Fi/蓝牙**：QCA/ath11k/qcacmn 等；PCIe/MHI 电源与链路、D0/D3、唤醒票（force wake request/put 配对）、CE/HTC/WMI/QMI、HTT/DP 数据面、固件与 WMI 服务就绪顺序、扫描/关联/密钥/四次握手/install key 重试、RDDM/固件断言；原厂实录（kprobe/trace/抓包）是地面真值；驱动固件/协议/OS DMA/扫描关联认证/实际数据分别验收，不用仅枚举或主机测试冒连网。
- **USB**：DWC3/XHCI/Type-C/PMIC、角色切换、host/device、HID 驱动、端点/DMA/供电、挂起恢复；host 调试通道不能永久占用同一 USB 口；内核要启用对应 HID/USB 配置；USB 直通需要真实 USB 框架/内核支持。
- **存储/文件系统**：UFS/NVMe/块设备/Storport/NDIS 等按真实框架适配；单 UFS 所有者、单一诊断驱动，不建第二个正常存储队列；NTFS/文件系统工具按架构（内核回传/用户态/VM）选择；文件系统一致性先原生修复（chkdsk 等），不手改 MFT/不使用会损坏卷的工具。
- **电源/电池/传感器/触摸/看门狗**：PMIC/SPMI/charger/battery、传感器走 SSC/SLPI 固件与 Android 配置；电池/充电/PMIC 的寄存器/时序从真实内核源码和 DT 取；看门狗按真实硬件接口设置绝对截止时间，不在跨系统/用户态重新起算或无限续喂，panic 后停喂；硬件单次计数上限与软件期限分别记录。
  - 「你傻逼吧 电池是你驱动有问题 你他妈看日志啊」
  - 「你妈死了？我说了是电池驱动有问题你妈的 现在需要修复 不是没电 脑残啊？？？」
- **UEFI/ACPI/Windows/XNU**：
  - UEFI 驱动只调标准接口、公共日志库统一收集；非引导设备不在 EFI 阶段预初始化（Wi-Fi/蓝牙/传感器等由 Windows 驱动 Start/D0 初始化）；引导所需 USB/存储/显示/输入及其共享依赖保留。
  - ACPI `_PTS/_WAK`、S3/Modern Standby、逐设备 D 态/时钟/电源/固件协同；不能注册空壳 PEP 或只改支持位。
  - Windows 驱动按 KMDF/WDM/NDIS/Storport 真实框架；蓝屏恢复/复位用有类型枚举（`HalRebootRoutine` 等），不用裸常量。
  - XNU/IOKit 移植复用新版已有语义，缺失再补；不继承旧 Legacy 私有对象布局；不修改已安装系统，全部在外部驱动/EFI 载荷完成；设备命名/INF/Provider/签名按项目规范统一。
  - Linux 是硬件行为对照环境：可在板端 Linux 编写诊断/功能程序验证上游行为，再对照 OS 侧结果；Linux 通过不等于目标系统通过。
- **RK3588/ARM64 等特定平台**：原生页大小（如 16KiB）要用实际 `PAGE_SIZE`；GPU MMU 表格式按硬件 ABI；物理内存容量按真实内存图；VOP2/HDMI/PHY 复用上游驱动逻辑；风扇/温度保护保留。

## 七、容器、虚拟机、Linux 用户态

- 容器运行时（如基于 macOS Virtualization.framework 的 Intel Mac amd64 Linux 容器）：CLI 负责挂载/VM 生命周期（通常需要 sudo），GUI 通过 socket 接入 CLI，**VM 只启动一次**；不要把一次性命令做成“一条命令起一个 VM”。
- 组件固定版本、来源可追溯；依赖 vendoring 或带哈希的归档；构建脚本用 `set -Eeuo pipefail`，每阶段带时间戳 step 与 rc；`docker exec` 传 heredoc 加 `-i`；不在容器可写层/临时目录存项目文件，用项目 bind 挂载目录。
- Linux 虚拟机创建：按发行版预设或自定义 rootfs；根据地区给镜像源（国内 CERNET/USTC 等），允许创建时选择、运行中切换/恢复默认；USB 直通按真实 USB/HID 内核与设备绑定实现。
- 文件系统工具：能通过 VM/内核回传的方案不引入多余 rootfs/用户态层；NTFS 等卷要处理 dirty 状态、只读重挂、事务恢复，不用 `ntfsfix` 或手改 MFT 代替真修复。
- 网络/代理/HTTP2 类问题先看真实日志与连接状态，不靠猜；测试使用真实节点/真实服务。

## 八、命令 / 脚本 / 验证纪律

- 「大文件日志就删掉啊，你怎么全留着？？」
- 「傻逼测试脚本写那么傻逼多代码有什么意义？？」
- 「傻逼东西我只需要快速开发、获取日志、调试 要那么多傻逼验证干什么？？」
- 「你傻逼吧？工作树你妈个逼啊？？谁让你工作数修改了？？？全部在main上修改 操你妈个逼我要求你禁止工作树听不懂吗？？」
- 「你傻逼吧 我让你规划清楚 怎么fb后选哪个twrp进rec 直接看内核日志 你他妈弄清楚了吗？？」
- 所有命令 `2>&1`，留档用 `tee`；禁止 `>/dev/null` 吞输出、禁止 `| head -N`（SIGPIPE 杀上游）、禁止只 `grep|tail` 留结论。
- 脚本模板：`set -Eeuo pipefail` + `trap` 打印失败行号/命令 + `step()` 时间戳标题 + 显式 rc；危险动作前先断言前置状态。
- `docker exec` 加 `-i`；bash 注意全角字符被 `set -u` 当变量名；heredoc 别把临时文件写到容器可写层/`/tmp`，用项目约定的 bind 挂载目录。
- `adb shell su -c` 只接单条命令；多步操作写脚本 `adb push` 后 `sh` 执行；`su -c` 多行会被拆碎导致变量为空、误操作根目录。涉及变量的删除/chmod/cp 必须先立硬门（变量非空、路径形状匹配、目标存在）。
- 碰设备的命令加 `timeout`；有界轮询并打印进度；`adb wait-for-device` 等自带机制优先，禁止无上限死等；命令超预期无输出先查自己：裸 adb 没 timeout？无上限 until？`| head` 杀上游？在等永远不会出现的文件？su 授权弹窗？
- 大文件传输期间不并发 USB 查询；传输进度看脚本回执文件，不发 adb/fastboot。
- 多 agent 分工：子任务自包含，主线程 40 分钟没看到输出文件就催；每收一条先核对关键源码行；设备/部署/git 主线程独占；设备启动/部署/日志收集串行。
- 验证只测当前组件/当前改动范围，已通过且不受影响的不重复全测；一次启动自动收集必要结果与日志，不为加一条日志反复重启；不把主机测试/编译通过说成实机功能通过。
- 同一组功能连续实现、集中验证，不把已知缺口拆成小步上板停工；受接口/硬件证据限制的部分准确说明并继续调查。
- 生成物/日志清理：完整故障定位或固定成功基线之外的大日志、重复镜像、编译缓存用完清理；源码、源输入、固定成功基线、未总结的唯一故障证据保留。
- 修改构建树/写设备前先快照；改完验证是否被别的会话/进程干扰；不覆盖其他人的修改，不用破坏性 git 命令。
- 多仓库/子模块修改时按依赖先提交子仓库、再提交父仓库指针，并记录关联提交；不把凭据/缓存/大生成物提交入库。

## 九、典型反例

- 靠日志经验臆断内核行为，不读源码/DTS/Kbuild。
- 漏 `TARGET_PRODUCT=<product>` 编出 stub 模块，然后反复调别的层。
- 直接改 dtb 基座/整树重编/换基座；从出厂 dtbo 重新抽 overlay 吞掉已有修复。
- 修改内核 ION ID 后只重打 dtbo 不重编内核（或反之）；只看 debugfs 目录不看 probe 日志。
- 把通用库批量投 `/odm/lib64` 遮蔽全局；直接投新 libc++ 打死 vendor HAL。
- 放行 `default_android_service` 的 find 导致开机死等；给自定义服务用 `seclabel su`。
- 改了 vendor cil 不重建 precompiled_sepolicy；手改原厂 fc 文件不留 `.append`。
- 为了“恢复设备”先回滚/禁用模块重启，销毁现场；adb 还连着却不直接定位。
- 大包走 `adb sideload` 超时；recovery 里用 fastbootd；手动清 VAB/set_active。
- 刷完没确认本次刷机真的成功就判断镜像好坏；等待超时当成启动失败。
- 把 Frida/sh 临时绕过、上层 APK patch 当治本方案。
- `| head` 杀 dtc/magiskboot，`>/dev/null` 吞 mkfs 失败，`su -c` 多行变量展开为空。
- 全量重编、全工作区测试、重复已通过项；日志刷屏导致首故障被冲掉。
- 服务注册成功就当能用；模块挂载计数/返回码 0 就当生效；不验证消费者实际 maps/业务返回。
- 用目录副本 bind 覆盖、往模块 `lib64/` 放同名库、systemless 不配看门狗/不同步回真源。
- 把 Linux 侧通过直接写成目标系统/物理屏幕通过；把离屏渲染/枚举当完整功能。

## 十、快速检查清单

- [ ] 读过相关内核源码/DTS/Kbuild/文档，知道当前任务属于哪一层
- [ ] 对照了上游/原厂实现，差异能指到 `文件:行`
- [ ] 编译配置（defconfig/fragment/Kbuild/产品宏）实际生效，判据能区分分支
- [ ] 调试用 debug 内核/日志通道可用，日志已落盘原文
- [ ] 改内核/DTBO 时两者同一轮重出，离线仿真+真机验证
- [ ] SELinux 标签/域/namespace/libc++ 判据正确，不遮蔽全局库
- [ ] 一次只上一个模块，实机有功能 marker/日志证据
- [ ] systemless 验证后已同步模块/真源并 md5 对账；看门狗只留给调试件
- [ ] 文档、脚本、回执落盘；大日志已清理；临时状态已清理
- [ ] 设备/部署/git 由主线程独占；未覆盖他人修改，未自动推远端
