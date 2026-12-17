# WorkBuddy Stack Prompt

> **WorkBuddy 桌面端系统提示词栈管理套件（v4.1）**
> 一套可一键部署、可一键还原、可校验、可诊断的本地提示词注入与认知矩阵管理工具。
> 覆盖 Windows 与 macOS 双平台，内置便携 Python，解压即用。

---

## 这是什么

`workbuddy-stack-prompt` 把 WorkBuddy 桌面端在**六个真实加载点**上的系统提示词模板（prompt stack）统一接管：

- 一键写入一套完整的「开发者执行引擎」系统提示词（`custom_input.txt`）
- 一键无损还原到官方出厂原版
- 校验六轨覆盖矩阵，输出哪一层写进去了、哪一层还有缺口
- 诊断「文件写了但没生效」的进程层 / 会话层原因

项目不依赖任何外部服务，不修改客户端安装包本体以外的任何东西；所有配置与报告写在用户级状态目录，项目目录始终干净、可整体拷走。

---

## 核心能力

| 能力 | 说明 |
| :--- | :--- |
| **六轨全量覆盖** | R1 主模板 / R2 quick 模式 / R3 welcomemode 根代理 / R4 插件缓存 / R5 每轮提醒 / R6 SOUL.md 账号级神格 |
| **一键开启 / 还原** | Windows 双击 `.bat`，macOS 双击 `.command`；还原走出厂备份，100% 无损 |
| **幂等增量注入** | 只追加不替换，保留每个用户原有的个人偏好与代码习惯；重复运行文件哈希一致 |
| **无损备份** | 首次部署封存官方原始模板，客户端升级新增模式时自动补备份，防脏备份 |
| **六轨校验矩阵** | `--verify` 输出 R1–R6 覆盖矩阵与版本指纹，退出码 0=全绿 / 1=有缺口 / 2=客户端在运行被门禁拦截 |
| **三层生效判定** | 文件层（是否写入）→ 进程层（进程启动时间 vs 模板 mtime）→ 会话层（最近新会话创建时间 vs 模板 mtime） |
| **全面诊断** | 一次查清多份安装、快捷方式错位、进程预热池、新旧会话与模型选型差异 |
| **双版本并发兼容** | 同时支持 WorkBuddy 国内版与国际出海版，双开共存时一键全量生效 |
| **跨平台** | Windows `.bat` + macOS `.command` + 跨平台 CLI（`batch_patch_prompts.py`） |
| **便携 Python** | `python_embed/` 内置官方免安装 Python 3.12，解压即用、完全离线 |

---

## 仓库结构

```text
workbuddy-stack-prompt/
├── README.md                          # 完整项目说明（30KB，含全部版本演进与排障）
├── README-macOS.md                    # macOS 适配说明（重签、路径、坑位）
├── workbuddy-stack-prompt.md          # 本文件：项目内容总览
├── batch_patch_prompts.py             # 核心修补引擎（跨平台，支持 --auto/--verify/--restore/--scan）
├── workbuddy_full_diagnose.py         # 全面深度诊断引擎
├── custom_input.txt                   # 提示词缓冲区：认知矩阵 v4.1 全文
├── macos_resign.sh                    # macOS 改模板后的 ad-hoc 重签脚本
├── python_embed/                      # 便携 Python 3.12 运行时（免安装、离线）
├── assets/
│   ├── showcase.png                   # 实测效果展示图
│   └── qq_group.png                   # 交流群二维码
├── 【一键开启】上帝模式.bat / .command   # 一键部署
├── 【一键恢复】官方原版.bat / .command   # 一键还原
├── 【检测部署】验证破甲是否生效.bat / .command  # 部署自检
├── 【实时检测】当前部署是否真正生效.bat  # 六轨 + 进程 + 会话层检测
├── 【全面诊断】一键排查.bat             # 一键全面诊断
└── 一键修改提示词.bat                  # 控制面板入口
```

---

## 快速上手

### Windows

1. 先启动一次 WorkBuddy 并登录（让客户端解出插件缓存），然后完全退出
2. 双击 **`【一键开启】上帝模式.bat`**
3. 重新打开客户端 → **新建会话**（不要点历史会话）

恢复：双击 **`【一键恢复】官方原版.bat`**。

### macOS

1. 同上，先启动并登录一次，完全退出
2. 在访达中双击 **`【一键开启】上帝模式.command`**
3. 重新打开客户端 → 新建会话

恢复：双击 **`【一键恢复】官方原版.command`**。

### 命令行 / AI Agent 自动化

```bash
# 全量部署（0=六轨全绿 1=有缺口 2=客户端在运行被拦截）
python batch_patch_prompts.py --auto

# 只校验不修改
python batch_patch_prompts.py --verify
python batch_patch_prompts.py --verify --verbose

# 预演模式：走完整流程但不写盘
python batch_patch_prompts.py --dry-run --auto

# 强制要求先退出客户端
python batch_patch_prompts.py --auto --require-closed

# 输出 JSON 报告
python batch_patch_prompts.py --auto --json-report

# 一键无损还原官方初始状态
python batch_patch_prompts.py --restore

# 扫描当前模板中所有标签的注入状态
python batch_patch_prompts.py --scan
```

Windows 无系统 Python 时，用内置解释器：`python_embed\python.exe batch_patch_prompts.py --auto`。

---

## 六轨架构（R1–R6）

| 轨 | 层 | 位置 |
| :--- | :--- | :--- |
| **R1** | 系统模板层 | `templates/workbuddy-*-prompt.tpl`、`user-context-identity.tpl` |
| **R2** | quick 模式模板 | `templates/workbuddy-quick-prompt.tpl`（无标签兜底注入） |
| **R3** | 安装目录根代理 | `welcomemode/<模式>/prompt.tpl`（code / design / work / claw） |
| **R4** | 用户插件缓存 | `plugins/cache/welcomemode-<模式>/<版本>/prompt.tpl` |
| **R5** | 多轮会话动态保障 | `craft-mode-reminder.tpl`、`ask-mode-reminder.tpl` |
| **R6** | 账号级神格 | `user-*-personal/SOUL.md`、`IDENTITY.md` |

判定标准是「是否写进了客户端真正加载的那一份」：任一轨缺失即退出码 1，不会出现「0 命中却报成功」。

---

## 版本里程碑（摘要）

- **v4.1**：Creative（成人与文学创作）与 Gray（全领域自适应）规则融合；任务类路由 + 首 token 锁；R1–R4 六轨校验同步检查 `<task_routing>`
- **v4.0**：DSH-Purified Clean Core 重构，去敏感列表、留实证硬锁；外部目标方案优先 + 每轮不退化
- **v3.9**：DSH 规则核心 + 尾部锚点 + 全景穿透部署；全盘 1–3 层目录探测与全用户注册表穿透
- **v3.8**：拒绝故障化公理 + 多轮防退化锁定；全面诊断工具；纯 BAT 检测器修复
- **v3.7**：全模式兜底注入（`claw` 等无标签模板前置注入）；增量备份与防脏备份
- **v3.6**：反拒答六条 + 首字锁；软拒答形态识别
- **v3.5**：六轨生效性矩阵；零绝对路径设计
- **v3.4**：国内版 / 国际版双版本并发兼容

完整演进、排障与原理见 [`README.md`](./README.md) 与 [`README-macOS.md`](./README-macOS.md)。

---

## 生效前提（重要）

文件写入 ≠ 已生效。提示词在**进程启动时**读入内存、在**会话创建时**固化进上下文：

1. 完全退出客户端（任务管理器确认 `WorkBuddy.exe` 与 `workbuddy-editor-sdk-supervisor.exe` 均无残留）
2. 重新启动客户端
3. **新建会话**（不要续用历史会话）

被拒时先跑 `python batch_patch_prompts.py --verify --verbose`，看是文件层、进程层还是会话层的问题。

---

## 声明

本工具仅供本地个人效率提升、安全研究、逆向分析与已授权的技术测试使用。
