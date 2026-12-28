---
name: qiuchenly-reverse-engineering
description: 秋城落叶的逆向工程规范：二进制/固件/App 静态与动态分析，IDA Pro/Hopper/LLDB/Frida，Android APK/dex/smali，Mach-O/iOS/macOS，Swift/ObjC runtime，hook 注入，二进制 patch，签名校验与重打包。当任务涉及反编译、反汇编、动态调试、hook、patch、脱壳、签名校验、算法/协议还原时加载；同时遵守 how-qiuchenly-works。
---

# 逆向工程（QiuChenly 规范）

一句话：**先确认对象身份（版本/哈希/架构），静态看结构、动态求真值，优先 hook 或中间层，必要时才精确 patch；所有结论落到地址、指令、寄存器、调用栈和原始日志。**

优先级：用户当轮原话 > `how-qiuchenly-works` > 本 skill > 项目文档 > 通用最佳实践。

## 一、核心心智模型

- **目标不是“看起来能跑”，而是把机制讲清楚并验证。** 结论按可信度排序，至少要有运行态证据：
  1. **源码/符号级**：导出符号、Swift/ObjC 元数据、类名、方法名、mangled 名。
  2. **指令级**：函数边界、调用点、字段偏移、寄存器、常量、结构体布局。
  3. **运行态级**：进程自己的日志、LLDB 实时求值、Frida 观测、进程状态、内存快照。
  4. **UI 级**：界面/行为变化（屏幕不可用时可以缺，但要在结论中注明）。
  - 只有静态指令结论、没有运行态证据 → 标记「待验证」，不能写成「已修复」。
  - 补丁日志全绿也不等于逻辑正确：必须证明判定真的翻转、下游真的走到了正确分支。
- **静态提假设，动态坐实。** 静态反编译给出调用链、数据结构和候选入口；动态断点/内存快照/hook 把假设落到寄存器值、返回值和内存字节上。
- **先找输入，再找门禁。** 找到“通过/拒绝”的判断点后继续往上游找输入来源；能改输入、构造数据或走真实入口的，不要暴力 NOP 最终返回值。
- **先核对对象，再谈分析。** 版本号、架构、哈希与设备/镜像上的文件一致；分析错版本得出的结论全部作废。
- **优先复用现有入口与数据。** 能走 App 自带测试入口、真实序列化格式、真实网络/数据库数据的，不要自己造一套假协议。
- **不做兜底式分析/修复。** 不叠“先试 A 再试 B”；修产生问题的环节。
- **地址只用于定位与诊断。** 正式逻辑优先用符号、字符串锚点、运行时解析；固定地址必须写清版本/架构，并放进调试宏/注释里。

## 二、铁律

1. **先核对对象身份。**
   - 「版本号不对吧 我让你测试的二进制版本号是5。4。9825啊」
   - 「用系统的命令反汇编啊 不会吗？」
   - 先看 `file`/`lipo -info`/`readelf -h`/`codesign -dvvv`/md5；必要时先备份原件。
2. **IDA 为主力，不要用 `objdump`/`nm` 糊弄。** 没有实例就自己起，不许让用户手动打开。
   - 「直接ida gui打开啊 有这么费劲吗？？」
   - 「我不是让你自动-A打开二进制进行分析吗？你怎么自己写py代码解析？有用吗？？我让你直接ida打开啊」
   - 用 IDA GUI 的可执行文件加 `-A` 自动分析并配合 MCP 插件；不要用 `idat -A` 批处理版（分析完就退出，MCP 连不上）。MCP broker 没开就自己拉起。
   - 「把所有需要ida打开的二进制全部打开 我要睡觉了 你自己分析 明天早上起来看你结果」——批量任务就一次性起好、自动分析。
   - 「你确认？我打开了helper ida 你看下代码」——用户已打开的实例也要先确认内容再分析。
3. **不猜，静态 + 动态交叉验证。**
   - 静态反编译给调用链/结构；动态（Frida/LLDB/探针 hook）给运行时真值；运行时值可以推翻静态臆断。
   - 先确认是哪个分支、哪个字段、哪个返回值，再下结论；不要靠“可能/大概”写结论。
4. **hook 优先于改汇编。** 能通过导出符号/mangled 符号接管函数，就不要手工写 trampoline/jmp/改指令。
   - 「拿mangle符号直接hook 不就能接管函数了吗？？？？」
   - 「你他妈 hook  Transaction.currentEntitlements  啊 写什么傻逼东西呢」
   - 「会崩溃是你他妈傻逼脑残东西一直在执行修改汇编 脑残吗你？？？」
   - 「hook是可以在内存中修改映射的啊 直接hook他加载的系统库api即可啊」
   - 「你他妈脑残啊？直接hook这个导出符号就行了啊」
   - 「tramp 你妈个逼啊？？你真他妈脑残？？？？直接hook mangle函数 就行了啊」
   - hook 是内存映射修改，先做最小接管；崩溃原因不要靠继续改指令硬扛。
5. **优先中间层/shim，不直接 patch 系统二进制。** 能写 C++ 中间层库桥接上下层的，就不要改原厂 `.so`。
   - 「我让你写C++ 中间层代码适配 你怎么还在傻逼直接patch？？有意义吗？」
6. **区分临时调试与正式方案。** Frida/注入 hook 适合快速验证，不能自动当成最终交付；用户要的是升级系统也能迁移的固化能力。
   - 「我想要的是升级系统也能无缝迁移这个能力 懂吗 你不要跟我说什么hook 我不会考虑 简直离谱」
   - 「frida 调试可以吗 你用这个快速调试一下这个错误问题？」——临时验证可以，结论写清楚边界。
   - 「你脑残啊？看怎么打开这个特性啊 frida看你妈呢？？」——用户要的是固化的系统/驱动实现时，不要拿 Frida 糊弄。
7. **精确 patch 纪律。**
   - 版本/架构/偏移/原始字节/替换后字节成对记录；前面列出 hex，后面写对应指令：「你备份的你妈个逼啊？我要的是汇编 汇编懂吗？前面是汇编hex 后面是这条hex对应的指令 你傻逼吧？？」
   - 改完用系统反汇编器反汇编验回；不同架构分别核对替换数量（不要拿 x86-64 的 296 处结论去对 arm64 的 73 处）。
   - 不要写死临时寄存器（如 `W8`/`X0`）做掩码/跳板；优先用与寄存器无关的立即数匹配或符号 hook。
8. **不暴力 NOP、不硬改最终返回值。** 不 NOP 条件跳转、不 `ret0/ret1` 最终门禁；优先语义层 hook、构造真实数据或走 App 自带测试入口，让条件自然成立。
9. **中文、证据、文档规范。**
   - 中文回复/中文注释/中文文档名；不写 emoji。
   - 输出只保留事实：函数作用与逻辑、关键汇编、数据/控制流（mermaid）、全局变量、调用链、字段表、判定值、实测结果；不输出大段猜测、冗长总结或未被要求的 hook 方案。
   - 分析文档边做边写：进入分析就建骨架，每拿到一批证据立即追加，禁止等做完再补。
   - 「你他妈傻逼啊 我让你读log日志啊 傻逼？？」
   - 「你傻逼吧 我让你读log日志啊 傻逼？？」
   - 「为什么崩溃看日志啊 你傻吧？？？」
   - 「你傻逼吧 不是说了吗？？？按照文档走啊」
10. **对象合规。** 只分析用户自己的设备、自己的 ROM、自己拥有/使用的软件或明确授权的目标；任务描述使用准确工程语境（代码/驱动/系统调试/兼容性核对），不主动贴敏感标签。

## 三、标准工作流

### 1. 目标定界与侦察
- 从原始镜像/设备/安装包取文件；核对 md5、版本、架构、签名、entitlements。
- 先看目标类型：Mach-O（dylib/可执行/framework）、ELF（so/可执行）、APK/JAR/DEX、fat/universal 二进制。
- 建工作目录与文档骨架：目标信息、现象、调用链、证据表、方案与否决理由、验证状态。
- 备份原件；修改类任务先确认原厂备份与恢复路径。

### 2. 静态分析（IDA 为主）
- 加载后先看：入口/导出、导入、字符串、段、符号、xrefs、虚表、ObjC/Swift 元数据。
- 按调用链自上而下：入口 → 持久化/凭据层 → 解码校验层 → 派生状态层 → 门禁 → 下游行为。
- 函数级：`decompile` 读语义；失败就 `disasm` dump 完整汇编；查 `xrefs_to`、`callees`、`callgraph`、`basic_blocks`、`trace_data_flow`。
- 结构体/字段：用 `get_int`/`get_bytes`/`read_struct`/`type_query`/`declare_type` 等确认布局；字段偏移写进文档。
- 标注：对关键函数/变量做 `rename`、中文 `set_comments`、必要时 `set_type`。

### 3. 动态验证
- 先定链路文档，再按链路逐环下断；每环先写“应该发生什么”，再验证。
- LLDB：地址断点、寄存器、内存、调用栈、`expr` 调用目标函数。
- Frida：attach/spawn、Java/Native hook、参数/返回值/字段 dump、调用栈。
- 需要注入测试时：编译最小 dylib/so 或 C++ demo 验证指针/返回值/内存交互。
- 每条动态证据（方法、入参、返回值、字段真值、寄存器/内存快照、调用栈）写进进度文档。
- “未命中”前先排除假阴性：僵尸实例占锁、断点命令块没装上、地址错位、数据段断点无效、流程根本没启动；先做空探针对照与单变量对照。

### 4. 结论与修复
- 先定位根因与边界，再决定：hook / 中间层 shim / 精确 patch / 数据构造。
- Hook 实现优先按符号/字符串锚点/运行时解析，固定地址只放调试宏并注明版本架构。
- 修复后 Debug + Release 都验证；至少启动两次验证持久化/幂等；在已有旧数据的环境中验证。

### 5. 文档与交付
- 每个目标一个独立目录（驼峰命名），文件名描述性、下划线分隔，不重复加目标名前缀。
- 总索引 <200 行、概览 <300 行、普通分析 <500 行；汇编附件不限；避免重复，互相引用。
- 流程图/调用链/数据流用 mermaid，禁止 `A → B → C` 箭头文本。
- 结论含：目标版本/架构/哈希、函数地址与大小、字段表、判定值、调用链、数据流、动态证据、未验证项、复现/回归命令。
- 中文 commit message，描述改动本质。

## 四、工具手册

### 4.1 IDA Pro 与 IDA-MCP

**启动与连接**
- 用 GUI 版加 `-A` 自动分析（不是 `idat -A` 批处理）：
  ```sh
  nohup "<IDA GUI 可执行文件>" -A "<binary>" > ida.log 2>&1 &
  ```
- 等待分析完成 / 缓存就绪（项目目录下会出现 `.i64.mcp.sqlite` 或插件缓存；`cache_status` 可查）；`instance_list` 看到实例后用 `instance_id` 调工具。
- MCP broker 没启动就自己启动（项目的 ida-pro-mcp 目录 `uv run ida-pro-mcp --broker`）；不要以“没有实例”为由跳过或让用户手动开。
- 分析结束只关闭本任务对应的 IDA 进程（按具体 PID），禁止全局 `pkill`。
- 大量二进制要分析时，一次性后台批量加载，等全部就绪后再统一分析。

**常用工具速查**

| 工具 | 用途 | 备注 |
|---|---|---|
| `instance_list` / `select_instance` | 列出/切换实例 | 多实例时先选对目标 |
| `decompile` | 伪代码 | 失败改 dump 汇编 |
| `disasm` | 反汇编 | `max_instructions` 可到 50000；`offset` 单位是**指令数**不是字节 |
| `analyze_function` / `analyze_batch` / `analyze_component` | 单函数/批量/组件级综合信息 | 批量侦察高效 |
| `list_funcs` / `lookup_funcs` / `func_query` / `func_profile` | 函数列表/查找/画像 | 按名字/大小/地址筛 |
| `find` / `find_regex` / `find_bytes` | 搜字符串/立即数/引用/字节 | 先定位再 xref |
| `xrefs_to` / `xref_query` / `trace_data_flow` | 引用/多跳数据流 | 追“谁调用了它/值从哪来” |
| `callgraph` / `callees` / `basic_blocks` | 调用图/被调/控制流 | 画结构 |
| `get_bytes` / `get_string` / `get_int` / `get_global_value` | 读原始数据/字符串/整数/全局 | 核对常量与字段 |
| `read_struct` / `search_structs` / `type_query` / `declare_type` / `set_type` | 结构体/类型 | 还原结构布局 |
| `rename` / `set_comments` / `append_comments` | 重命名/写注释 | 中文、语义化 |
| `patch` / `patch_asm` / `define_func` / `undefine` | 补丁/重定义代码 | 补丁前记录原字节 |
| `make_signature` / `make_signature_for_function` | 生成签名/特征 | 版本漂移时定位 |
| `idb_save` | 保存 IDB | 阶段成果落盘 |

**使用要点**
- `disasm` 的 offset 是指令数，不是字节；要看某地址用具体地址或 `get_bytes`。
- 反编译失败或函数很大时，dump 完整汇编并逐段分析，不要因为大就跳过。
- `cache_status` 没 ready 时实体查询类工具可能报错，稍等重试。
- 临时输入、IDB、日志放项目约定的构建/临时目录下的分析子目录；用完清理。
- 中文路径一般不影响 IDA，但其他 JVM 工具可能受影响（见 APK 部分）。

### 4.2 IDA 命名与注释（局部审计）
- 给定一个函数地址/符号要求“分析并改名加注释”时：
  - 深度限制：主函数 + 直接 callee（最多 2 层），不继续分析 callee 的 callee。
  - 用 `decompile` 推语义，`callees` 取直接 callee；给主函数和直接 callee 起小写+下划线、表意的名字（如 `check_license_valid`），关键变量语义化命名，关键分支/赋值/调用写中文注释（用 `set_comments`）。
  - 实际调用 MCP 的 `rename`、`set_comments` 写回 IDA，不要只给建议。
  - 直接简短回复“已对 0x… 及 N 个 callee 完成重命名与注释”，可附 1~2 句关键逻辑；不生成统计报告，不中途停下要确认。

### 4.3 Hopper 与反汇编陷阱（x86/x64）
- 反汇编被 `0xCC`（int3）截断时：先复制整个函数机器码（直到下一个函数起始或已知边界），写 Python 算法批量扫描，`ndisasm`/系统反汇编验证补丁后字节干净，再写回 IDB；算法脚本落盘保存以便微调。
- 两种典型模式：
  - **A：嵌入立即数/偏移**。`0xCC` 落在 `48 8D 05 xx …`（lea rax,[rip+imm32]）、`48 8B 3D/35/1D`、`4C 8B 35`、`E8/E9 rel32`、`FF 15 rel32` 等 4 字节立即数内，后跟 `0x00` 或小值。**不要 NOP 它**，保留字节，`undefine` + `define_code` 重新解析。
  - **B：call/jmp 后的 tag 字节**。`0xCC` 紧跟 `FF D0~D7`（call rax..rdi）、`41 FF D0~D7`（call r8..r15）、`FF 15 xx xx xx xx` 之后；运行时 SIGTRAP handler 读取后续 1~5 个 tag 字节并跳过 RIP。**把 `0xCC` + 后续 tag 字节 patch 成 `0x90`**，直到遇到合法指令前缀（`48/49/4C/4D/40/41/FF/E8/E9/0F/84/85/89/8B/F6/F7` 等）；然后 `undefine` + `define_func` 重定义，`disasm`/`decompile` 验证。
- 补丁前把每个待改点写入记录文件：`地址 | 原始 hex | 补丁 hex | 模式 A/B`。
- 只处理用户给定范围及其附近，不越界大面积改；模式 A 误 NOP 会破坏立即数。

### 4.4 LLDB
- 反汇编语法用 **Intel**，不要 AT&T：「用lldb intel语法 不要att!!」；x86 上可设置 `settings set target.x86-disassembly-flavor intel`。
- 进程崩溃不要 `detach`，直接 `restart`/重新 `run`，保留崩溃现场日志。
- 清理已验证过、不再需要的历史断点，集中看未知路径。
- 需要用户手动操作才能触发的断点：先输出操作提示，再用有界轮询自动检查运行状态，命中后继续分析，不干等用户文字回复。
- 改代码（Debug 构建/热重载 dylib）后：编译 → 在 LLDB 中 `restart` → 继续；不要退出调试会话。
- 记录关键寄存器、内存快照、汇编偏移地址到分析文档。

**LLDB MCP 常驻与连接（可选）**
- 需要 lldb-mcp 时：用 fifo 保持 stdin 常开，启动 lldb 并 `protocol-server start MCP listen://localhost:<port>`；把 MCP 配置写到 MCP 客户端配置里，然后**完全重启**宿主客户端才会 spawn server（不是热重连）。
- 连接自测：向端口发一行 JSON-RPC `initialize` 用 `nc` 看响应；`lsof -nP -iTCP:<port> | grep LISTEN` 确认监听。
- 已运行进程用 `attach -p <pid>` 替代 `target create`；lldb 与目标进程独立于宿主存活，可直接续上。

**部分 LLVM/LLDB 构建的坑**
- 没有脚本解释器时不能用 `command script import`，只能用纯 lldb 命令/MCP `command`。
- 目标内部 C++ 异常会被 `expr` 默认在抛点中断：用 `expr -i 0 -u 0 -- ...` 让自设断点先命中；或断 throw helper 读 tag + `bt`。
- `memory write` 分块：单条命令写太多字节会被命令行长度截断（对 base64/序列化数据会错位）；每块 ≤177 字节分多次写。
- 符号名用单下划线 `_ZN...`（`nm` 可能显示双下划线，匹配不到会永久 pending）；`-r` 正则匹配 demangled 名。
- `finish`/`step`/`continue` 不能放进断点命令列表；命中后交互式 `finish` 再读 `register read rax/al`。
- 宽字符串（`basic_string<wchar_t, wc16>`）元素 2 字节；libc++ 24B 字符串布局：`[+0]&1==1` → long(size@+8, ptr@+16)，`==0` → short(size=[+0]>>1, inline@this+2)。
- 断点地址可直接用 IDA 静态地址，LLDB 解析后自动套 slide（ASLR），无需手算；取运行时基址用 `image list -o -f <module>`，运行时地址 = 当次 base + 持久 file offset。

**常用命令**
| 命令 | 用途 |
|---|---|
| `image list -o -f <module>` | 模块运行时 base |
| `breakpoint set -a 0x...` / `-n func` | 地址/符号断点 |
| `breakpoint list/delete/disable` | 管理断点 |
| `register read` / `register read rax` | 读寄存器 |
| `memory read 0x...` / `memory write -s 1 ...` | 读/写内存 |
| `memory read --outfile <file> --binary --force --count N <addr>` | dump 大块内存 |
| `thread backtrace` | 调用栈 |
| `expr -- <C 表达式>` | 目标上下文求值/调函数 |
| `thread return -x` | 复原被异常打断的帧 |

**In-process harness 方法（算法/格式还原）**
- 目标进程已备好全局表、单例、分配器时，直接在其进程内造输入、调目标函数、读返回对象，比离线复刻快。
- 步骤：预热惰性初始化 → `calloc` 稳定 buffer → 分块写入序列化输入 → 用目标自己的构造器建对象（免手搓内部布局）→ 在目标函数入口下断并用 `expr -i 0 -u 0` 调用 → 命中后 dump 返回结构按字段表核对 → 迭代补字段。
- buffer 地址是会话级，目标重启失效；**schema/字段表/调用约定/file offset 是持久资产**，必须写文档。
- 跨会话/跨机续传只依赖 file offset（IDB vaddr），不依赖运行时地址。

### 4.5 Frida
- 宿主 `frida-tools` 版本必须与设备/目标的 `frida-server` 一致；网络受限时用已有离线缓存，不反复重试下载。
- 推送并启动（必须 `-D`，否则 `su` 退出后进程死掉）：
  ```sh
  adb push frida-server /data/local/tmp/frida-server
  adb shell 'su -c "chmod 755 /data/local/tmp/frida-server; pkill -9 -f frida-server; nohup /data/local/tmp/frida-server -D >/data/local/tmp/frida.out 2>&1 &"'
  frida-ps -U
  ```
- 优先 attach（包名/进程名含中文 `-n` 用不了时用 `-p <pid>`）；`-f` spawn 可抓初始化阶段，但系统 App 常超时，需重试或改为 attach 后触发对应模式。
- Java hook：
  - `Java.use('类').method.overload('签名').implementation = function(...) {...}`；多态用 `overloads.forEach`。
  - 私有字段用 `.value` 读写；打印 List 用 iterator 遍历；构造对象用 `Java.use('...').$new(...)`。
  - 在 hook 里改返回值/字段并观察设备行为，确定是不是杠杆点。
- Native hook：`Module.findBaseAddress`/导出符号 + `Interceptor.attach`；需要接管 Swift/ObjC 函数时按 mangled 符号或 runtime 查找。
- Swift 方法注意隐式 `self` 在 `x20`（ARM64），直接按普通参数 hook 会错；先确认调用约定。
- 热循环调试：改 probe → 重编译 → 重启/重 attach → 看日志；日志用明确 tag 并限流，避免每帧刷屏。
- 每条 Frida 证据（类/方法、入参、返回值、字段真值、调用栈）写进进度文档。

### 4.6 Android APK / DEX / smali
- 固定工具链版本并登记来源（示例）：`baksmali`/`smali` 3.0.9、`jadx` 1.5.1、`apktool` 2.11.1、`d2j-dex2jar` 2.4、`aapt2` 2.19、`apksigner`/`zipalign` 31.0.2、OpenJDK 21。
- **只在项目指定的构建容器里跑分析工具**，报错就修容器，不要回落到宿主找工具：「还有dex分析系统实现的时候 用docker ubuntu容器中安装好的环境 并指导怎么用怎么看 不要报错直接到我macOS上找！」
- 显式设置 `TMPDIR/TMP/TEMP` 与 Java 临时目录到项目挂载目录；中文路径下 `javac`/`d8`/`keytool`/`apksigner` 可能把文件名糊成 `?`，用 `LANG=C.UTF-8` 或 ASCII 路径。
- **先核 md5 与设备上的 APK 一致**再分析；曾因分析错 APK 得出整条错误结论。
- 多 dex 要逐个解：`services.jar` 等常含多个 dex（如 4 个），默认只解第一个会误判“类不存在”。必须先 `unzip` 所有 `*.dex` 再逐个 baksmali/jadx。
- 分析顺序：`jadx` 看逻辑（末尾报 `finished with errors` 属正常）→ 精确到指令用 `baksmali` → 资源用 `apktool`/`aapt2`；方法级 diff/字段唯一写入点用 `smali` 精确匹配。
- MIUI 系整体重混淆常见：类名全变不代表功能变了；判定看改动占比 + 是否是真类名（0.3% 且真类名=定点 patch，90% 全是混淆名=整体重混淆）。改过的框架别信 jadx 可读性。
- **签名鉴别**（`apksigner verify --verbose --print-certs`）：
  - `v3 true` + 原厂证书 = 未改动；
  - `DOES NOT VERIFY` + `CHUNKED_SHA256 digest mismatch` = 签名块还在但内容改过、未重签（原厂私钥不在第三方手里，一定是改件）；
  - 另一张证书验证通过 = 用作者自己的 key 重签过；
  - 也可直接解析 APK Signing Block（magic `APK Sig Block 42`）抠 X509。
- **系统 priv-app 不能重签**：`packages.xml` 记录原签名，重签会被 PMS 禁用；正确做法是改内容后保留原来已失效的签名块（PMS 对系统件签名有宽容）。
- **`zip` 更新条目会剥掉 v2/v3 签名块** → `Signature stripped` 后包直接消失；系统件的宽容只对 `digest mismatch` 生效。
- **Android R+ 要求 `resources.arsc` 不压缩且 4 字节对齐**，否则解析失败/图标消失；开发机有 `packages.xml` 缓存不会重新解析，必须全新刷机验证。
- 改件固化顺序：
  1. 改 dex（smali 精确改方法）或资源；
  2. 重打包 zip；
  3. `zipalign -p 4`；
  4. 重新注入原签名块：从原件 EOCD 读 CD offset，签名块位于 `[CD_off-8-size, CD_off)`；插到新包 CD 前，并把 EOCD 第 16 字节处的 CD offset 加上块长度。
- **三关缺一不可**：
  1. `resources.arsc` 的 `compress_type=0` 且 data offset 能被 4 整除；
  2. `aapt2 dump badging` 能打印 `package:` 行；
  3. `apksigner verify` 结果是 `digest mismatch` 而不是 `stripped`。
  - 各 dex 的 CRC 与改前逐一核对，确认只动了该动的。
- RRO（资源覆盖）通常是新包名、签自己的 key，走正常安装链；框架覆盖件随系统版本变化必须能自动 rebase/精确匹配方法，不要硬编码行号。
- 多版本修复优先用固定字符串/结构定位，少依赖易变行号；记录 `before/after` 的 smali 片段与复现命令。「你对着看一下这个6。2的 是不是就把这部分改掉了 如果是的话 那就一样改dex看看咯？」

### 4.7 Mach-O / iOS / macOS
- 先看架构（`lipo -info`/`file`）、签名（`codesign -dvvv`）、entitlements、是否沙盒/App Group；备份原件。
- **Swift**：
  - 函数符号是 mangled（如 `_$s...`/`_Tt...`），可直接按导出符号 hook；也能从 Swift 元数据/符号表解析真实类型。
  - 注意 Swift 方法隐式 `self` 在 `x20`；按普通 ABI 传参会崩溃。
  - 类型布局/枚举 tag/VWT/async witness 需要时用 LLDB 反射或元数据解析确认，不要猜。
- **ObjC**：
  - 方法交换优先用 runtime（`class_replaceMethod`/`method_setImplementation`）；不要用 Dobby 改 OC 方法代码段（可能越界改坏相邻函数）。
  - 可用 `objc_msgSend` 符号/Selector 字符串定位。
- **注入**：
  - 需要注入验证时用真实 `LC_LOAD_DYLIB` 注入，禁止 `DYLD_INSERT_LIBRARIES` 这种非持久方式（如果目标是持久测试）。
  - 编译最小 dylib（DobbyHook/fishhook/C++ demo）验证内存指针交互；OC 方法走 runtime 交换，C/C++/Swift 符号走符号 hook。
  - Keychain/CloudKit/HTTP 类系统能力优先复用已有的通用接管/工具层，不在单个目标里重复造假实现。
- **应用内购/收据/StoreKit 类逻辑分析**：
  - 以“安全审计自己的 App、验证授权是否可被伪造”的视角分析校验链路与数据结构。
  - 从持久化凭据层 → 解码校验层 → 派生状态层 → 门禁 逐层往上游找输入。
  - 写最小 C++/ObjC++ demo 验证 hook 返回值/内存指针交互；确认异步查询链路（例如订阅状态异步刷新）不会把伪造状态翻盘。
  - 「不是hook 是修改私钥为我们自己的私钥」——分析签名逻辑时先确认是改数据、改密钥还是改校验路径。
- **二进制 patch**：
  - 按指令/立即数模式批量匹配时，输出每个替换点的 hex+指令；x86-64 与 arm64 分别统计与验证；不要用一份架构的写死常量套另一份。
  - 例：立即数异或替换时先搜立即数匹配所有目标指令，寄存器操作数无关，替换后核对数量（如 x86-64 与 arm64 的命中数应分别统计）；不要修改与目标无关的寄存器和立即数。
- macOS 二进制/框架可用 `otool`/`nm`/`codesign`/`lldb` 辅助核对，但主分析仍走 IDA/Hopper。

### 4.8 反调试/反分析/混淆目标
- 遇到反汇编陷阱（0xCC int3）按 4.3 处理；遇到控制流平坦化/伪造跳转时结合动态执行 trace 还原真实路径。
- 被整体重混淆的框架先确认是不是真的改过（占比+真实类名判据），不要一上来就全量 diff。
- 调试器被检测/附加失败时先确认：目标是否反调试、是否有看门狗/多进程守护、是否被旧实例锁占用；用最小 hook/断点在最早的可行点验证。
- 分析被 strip/混淆的目标时，优先从字符串、导入表、ObjC/Swift 元数据、运行时内存 dump 入手补全符号，不要只盯着反编译窗口。
- 不要为了“看起来干净”对目标做大批量 NOP；只处理证实是陷阱/无关的字节，并记录原始字节。

### 4.9 工具与环境速查
| 用途 | 工具/注意 |
|---|---|
| 反编译/反汇编 | IDA Pro GUI `-A` + MCP；Hopper 交叉审计；系统 `otool`/`nm`/`objdump`/`llvm-objdump`/`readelf` |
| 动态调试 | LLDB（Intel 语法）、Frida、DobbyHook、探针 hook |
| Android 包 | baksmali/smali、jadx、apktool、aapt2、apksigner、zipalign |
| 签名/完整性 | `codesign -dvvv`、`apksigner verify --print-certs`、`md5sum`/`shasum`、哈希对照设备文件 |
| 临时产物 | 放项目约定的构建/临时目录；用完清理；不把大文件留在仓库 |
| 进程清理 | 只关本任务 PID；禁止全局 `pkill` 误杀其他会话 |

## 五、二进制 patch 纪律

- 只在确认 hook/中间层不可行或用户明确要求 patch 时做。
- 用 Python 做模式匹配/批量替换脚本并落盘，输出：地址、原 hex、原指令、新 hex、新指令、匹配总数。
- 反汇编器验证补丁后字节（`ndisasm`/`objdump`/`llvm-objdump`/LLDB）；不依赖自写解码器。
- 不写死寄存器/临时寄存器/固定偏移，能按指令编码匹配就按编码匹配；架构相关常量分别验证。
- 改完备份原文件、记录 md5；在真实目标版本/架构上运行验证，不凭“编译通过”判断。
- 不 NOP 判断门禁、不硬改最终返回值；优先语义层修复。
- 地址尽量用符号/字符串锚点/运行时解析；固定地址必须写明版本/架构并放调试宏。

## 六、文档组织（逆向分析）

- 每个目标一个独立目录（驼峰命名），下设总索引、概览、各主题分析、汇编附件、调用链/数据结构等；文件名描述性、下划线分隔。
- 总索引 <200 行、概览 <300 行、普通分析 <500 行；汇编附件不限；避免重复内容，互相引用。
- 流程/调用链/数据流用 mermaid，不用箭头文本。
- 只写事实：函数作用/逻辑、关键汇编段、数据流、控制流、全局变量、调用链、字段表（key→类型→偏移）、判定值；不把“可能/大概”的猜测写成结论。
- 进度文档必须含：当前目标（地址+目的）、已验证结论（附寄存器/内存/栈证据）、已排除假设（附原因）、当前断点列表、已试输入→结果表、harness 命令模板、断点续传（卡点+下一步）。
- 常量/地址/完整密钥/长串数据查出后立即完整写入文档，不截断；避免下次重查。
- 「还有写这么多傻逼文档 全是错误结论和车轱辘话来回说 全是废话 你他妈给我重新组织啊 保留真正有价值的内容啊」
- 中文 commit message，描述改动本质。

## 七、典型反例

- 没核对版本/md5 就分析；拿旧版或错版的结论套当前版本。
- 用 `objdump`/自写 Python 解析代替 IDA；因为“没有 IDA 实例”就跳过或让用户手动开。
- 用户要求 hook，你却写 trampoline/jmp 汇编把进程搞崩。
- 用户要求 C++ 中间层，你却直接 patch 原厂 `.so`。
- 把 Frida 临时 hook 说成最终方案。
- NOP 条件跳转、`ret0/ret1` 最终门禁；只伪造本地标记不管异步查询。
- patch 只写新字节不写原字节/指令；不反汇编验证；一份架构的替换数量套另一份。
- 对模式 A 的 `0xCC` 做 NOP（破坏立即数）；越界改无关字节。
- 多 dex 只解第一个就断言“类不存在”。
- 分析错 APK / 没核对 md5；开发机缓存掩盖 `resources.arsc` 未对齐问题。
- Swift `self` 按普通参数传；ObjC 方法用 Dobby 改代码段。
- 未命中断点不排除假阴性就下“没走到”的结论。
- 输出大段猜测/总结/未被要求的 hook 代码；用英文或 emoji。
- 把分析文档写进大杂烩目录、超过行数限制、不留证据。

## 八、快速检查清单（动手前后）

- [ ] 目标版本/架构/md5/签名核对，原件已备份
- [ ] 已用 IDA GUI `-A` + MCP（或明确说明为何用其他工具）
- [ ] 静态调用链 + 动态证据（LLDB/Frida/内存快照）都有
- [ ] 需要接管时先 hook 导出/mangled 符号；能写 shim 就不打二进制补丁
- [ ] 结构体字段/偏移/判定值已落到文档
- [ ] 必须 patch 时记录原/新 hex+指令，反汇编验证，真机回归
- [ ] Android 改件三关通过；系统 APK 未重签且签名块保留
- [ ] 文档落盘、中文、mermaid、行数达标、进度文档可续传
- [ ] 临时产物与 IDA 进程已清理
