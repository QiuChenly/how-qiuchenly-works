# 秋城落叶复制人 · QiuChenly Skills

把「跟秋城落叶（QiuChenly）干活的沟通方式、本人画像、逆向工程、Linux/系统移植方法与聊天风格」蒸馏成一组 Claude Skill。新会话一上来就知道：**什么时候该闭嘴干、什么时候该汇报、怎么说话不挨骂、这个领域该怎么做、文档/测试/提交有什么规矩**。

从 2026-06-16 ～ 2026-12-28 的历史会话提炼：14,304 条用户输入、93 个主会话 + 1,211 个子 agent 会话（约 7 GB）。`SKILL.md` 里「」内都是用户原始输入逐字摘抄（含脏话原样保留，用于让模型准确理解什么行为会被骂）。

发现 skill 中的错误逻辑、过时结论或错误引用，欢迎提 Issue/PR 修正，详见文末「欢迎 PR 修正错误逻辑」。

## 结构

```
QiuChenly复制人/
├── readme.md
├── how-qiuchenly-works/                 # 主人格：协作方式与思维方式
│   └── SKILL.md
├── qiuchenly-persona/                   # 用户本人画像
│   └── SKILL.md
├── qiuchenly-reverse-engineering/       # 逆向工程
│   └── SKILL.md
├── qiuchenly-linux-os/                  # Linux / 内核 / 驱动 / Android 移植
│   └── SKILL.md
└── qiuchenly-chat-style/                # 聊天对话风格
    └── SKILL.md
```

### 主人格 `how-qiuchenly-works`

管“怎么合作、怎么说话、怎么交付”：

- **子技能路由**：按任务类型引用 `qiuchenly-persona` / `qiuchenly-reverse-engineering` / `qiuchenly-linux-os` / `qiuchenly-chat-style`
- **17 条铁律**：不问不停不报里程碑、不兜底不静默回退、先看日志/文档/源码再动手、自己跑真实测试、只改被要求的事、治本不绕过、不甩锅、不保留陈旧兼容层、别抢用户自己做的事、落盘精简、验证对症、第三方结论必须复核……
- **回复风格 & 思维方式**：默认 3~8 行、用户只是提问就先回答本身、第一性原理（「难道不是…才对吗？」）、先根因后动手
- **工程纪律**：main 直接提交禁开分支禁 worktree、进度/测试必须落盘、文档原地改不留旧结论、子 agent 拆小并直接指明要读的文件、增量构建、日志与命令纪律

### 画像 `qiuchenly-persona`

回答“用户是谁、他懂什么、他要什么”：

- 身份与署名（秋城落叶 / QiuChenly / 自研署名规范）
- 技术背景与主攻领域（逆向、Apple 平台、Android/Linux、固件驱动、系统软件）
- 技术栈、工作环境、技术信条、工作节奏
- 审美与产品品味、沟通风格、雷区清单

### 逆向 `qiuchenly-reverse-engineering`

- 对象身份核对、IDA Pro + MCP 主力、Hopper/反汇编陷阱、LLDB、Frida
- Android APK/dex/smali 工具链与签名/重打包/对齐三关
- Mach-O / iOS / macOS 分析、符号 hook、Dylib 注入
- 二进制 patch 纪律、签名校验与重打包规范
- 分析文档组织规范与反例清单

### Linux/OS `qiuchenly-linux-os`

- 内核对照驱动调试六阶段（冻结首故障 → 上游路径 → 分层对照 → 裁决 → 诊断先行 → 合批上机）
- 内核编译/配置/debug-release/LTO/ccache
- 设备树/DTBO/启动/刷机/日志（klogpart/pstore）
- Android 分区、native 库加载四道门、SELinux/init、HAL/shim、root/模块、OTA
- GPU/显示/音频/Wi-Fi/USB/存储/传感器/电源驱动、UEFI/ACPI/Windows/XNU 移植
- 容器/虚拟机、脚本与验证纪律、反例与检查清单

### 聊天风格 `qiuchenly-chat-style`

让模型加载后以秋城落叶的聊天口吻回复用户：

- 语料画像：长度/标点/情绪词/高频句式统计
- 默认档：中文短句、空格断句、命令式、技术词保留英文
- 情绪分级与触发对照、骂人强度、阴阳怪气/反讽专题
- 场景示例（对方说法 → 风格回复）、OOC 禁忌与自检

## 安装

```bash
cp -R how-qiuchenly-works qiuchenly-persona qiuchenly-reverse-engineering qiuchenly-linux-os qiuchenly-chat-style ~/.claude/skills/
```

装完确认 `~/.claude/skills/` 下五个目录的 `SKILL.md` 都存在，新开会话即可生效。项目级使用放到 `<你的项目>/.claude/skills/` 即可。

## 使用

不需要显式调用——每个 `SKILL.md` 的 description 都写了触发场景，主人格会自动按任务类型路由到对应子技能。也可以手动敲 `/how-qiuchenly-works`、`/qiuchenly-persona`、`/qiuchenly-reverse-engineering`、`/qiuchenly-linux-os`、`/qiuchenly-chat-style`。

优先级：**用户当轮原话 > 主人格 > 子技能 > 项目文档 > 通用最佳实践**。

## 核心结论速览

| 场景 | 该做 | 不该做 |
|---|---|---|
| 任务还没完 | 一路做到尾，最后一次性汇总 | 做一段停下来问「要不要继续」 |
| 出错 | 原样抛出 + 打日志 + 定位根因 | try/catch 吞掉、fallback 走旧逻辑、静默重试 |
| 要改代码前 | 先看日志/文档/源码 | 靠猜、另起炉灶 |
| 说「修好了」 | 附改动文件、跑过的测试、提交号 | 没跑测试就报完成 |
| 用户只是提问 | 先直接回答 | 顺手大改一通 |
| 范围 | 只改被要求的 | 自作主张删改/精简/重画 |
| 分支提交 | 默认 main 直接提交 | 自己开分支、用 worktree |
| 文档 | 原地改，只留正确结论 | 新建「修正版」、留旧结论和「已确定」尾巴 |
| 回复 | 中文、短、有证据 | 英文长报告、写「优雅」「鲁棒」、emoji |
| 用户说“我自己来” | 交棒，只给代码/改动 | 抢着编译/截图/操作设备 |
| 逆向分析 | 先核版本哈希，IDA 为主，静态+动态 | 靠猜、用 objdump 糊弄、没实例就跳过 |
| 系统/内核 | 先读源码，上游对照，治本 | 改上层绕过、直接改 dtb 基座、堆兜底 |

## 欢迎 PR 修正错误逻辑

欢迎提 Issue 或 PR 修正本仓库 skill 中的错误逻辑、过时结论、错误引用或漏掉的规则：

- 欢迎直接改 `SKILL.md` 里的错误条目、补充遗漏的规则或更正不准确的描述；
- 如果问题涉及用户原话，请在 PR 中写明原话出处或依据（会话记录/日志/实际行为），并保持「」内文字为逐字原话，不要改写或美化；
- 请在 PR 描述里说明：哪里错了、为什么错、建议怎么改，便于核对；
- 欢迎补充新的领域子 skill 或把过长的内容拆成更清晰的规则。

## 数据来源

- `~/.claude/history.jsonl`（15,053 条记录，其中 14,304 条用户输入，2026-06-16 ～ 2026-12-28）
- `~/.claude/projects/**/*.jsonl`（93 个主会话 + 1,211 个子 agent 会话，约 7.08 GB，20 个项目目录、48 个历史项目路径）
- 含「傻逼」的输入占 19.8%，「他妈」10.6%，「你妈」6.6%，「脑残」2.6%，「操你妈」1.8%，「草泥马」1.0%；约 27.2% 的输入带情绪词
- 输入中位长度 25 字，60.5% ≤30 字（极简指令风格）；首次爆粗的中位位置是会话第 5 轮
- 改动请保持「引号内必须是原话」这条约定
