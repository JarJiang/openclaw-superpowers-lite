# Superpowers Lite for Clawdbot (OpenClaw)

> 🌐 [English](#english) | [中文](#中文)

---

<a name="english"></a>
## 🇬🇧 English

🦸 A lightweight adaptation of the [Superpowers](https://github.com/anthropics/superpowers) framework for Clawdbot (OpenClaw) agents.

### What is this?

Superpowers Lite brings structured development workflows to Clawdbot (OpenClaw):

- **Brainstorming** - Understand before building
- **Planning** - Break work into small tasks
- **Executing** - Work systematically
- **Verification** - Confirm it actually works
- **Debugging** - Fix bugs methodically

### Installation

#### Option 1: Copy to your workspace

```bash
# Clone this repo
git clone https://github.com/JarJiang/openclaw-superpowers-lite.git

# Copy to your skills directory
cp -r openclaw-superpowers-lite/superpowers-lite ~/.clawd/skills/

# Windows
xcopy openclaw-superpowers-lite\superpowers-lite %USERPROFILE%\clawd\skills\superpowers-lite /E /I
```

#### Option 2: Direct download

Just copy the `superpowers-lite` folder to wherever your Clawdbot (OpenClaw) looks for skills.

### Usage

Once installed, the skill triggers automatically when you:
- Start a new feature or project
- Fix bugs or issues
- Make significant changes
- Say "build", "create", "implement", "fix", "add"

### The Workflow

```
REQUEST → BRAINSTORM → PLAN → EXECUTE → VERIFY → DONE
```

| Phase | Purpose |
|-------|---------|
| 🧠 **Brainstorm** | Ask questions, explore alternatives |
| 📝 **Plan** | Break into 2-5 min tasks |
| ⚡ **Execute** | One task at a time, verify & commit |
| ✅ **Verify** | Functional, technical, integration checks |
| 🔍 **Debug** | Reproduce → Isolate → Root cause → Fix |

### File Structure

```
superpowers-lite/
├── SKILL.md                    # Main entry point
└── references/
    ├── brainstorming.md        # Brainstorming process
    ├── writing-plans.md        # Planning methodology
    ├── executing-plans.md      # Execution workflow
    ├── verification.md         # Verification checklist
    ├── debugging.md            # Systematic debugging
    └── quick-reference.md      # One-page cheat sheet
```

### Credits

- Inspired by [Superpowers](https://github.com/anthropics/superpowers) by Anthropic
- Adapted for [Clawdbot (OpenClaw)](https://github.com/clawdbot/clawdbot)
- Created by Jar 🫙

### License

MIT License - feel free to use, modify, and share!

---

<a name="中文"></a>
## 🇨🇳 中文

🦸 为 Clawdbot (OpenClaw) 智能体打造的轻量版 [Superpowers](https://github.com/anthropics/superpowers) 框架。

### 这是什么？

Superpowers Lite 为 Clawdbot (OpenClaw) 带来结构化的开发工作流：

- **头脑风暴** - 先理解，再动手
- **写计划** - 把大任务拆成小任务
- **执行计划** - 系统化地完成工作
- **验证** - 确认真的完成了
- **调试** - 有方法地修复 bug

### 安装

#### 方式一：克隆到工作区

```bash
# 克隆仓库
git clone https://github.com/JarJiang/openclaw-superpowers-lite.git

# 复制到技能目录
cp -r openclaw-superpowers-lite/superpowers-lite ~/.clawd/skills/

# Windows
xcopy openclaw-superpowers-lite\superpowers-lite %USERPROFILE%\clawd\skills\superpowers-lite /E /I
```

#### 方式二：直接下载

把 `superpowers-lite` 文件夹复制到你的 Clawdbot (OpenClaw) 技能目录即可。

### 使用方法

安装后，技能会在以下情况自动触发：
- 开始新功能或项目
- 修复 bug 或问题
- 做重大改动
- 说 "构建"、"创建"、"实现"、"修复"、"添加"

### 工作流程

```
请求 → 头脑风暴 → 写计划 → 执行 → 验证 → 完成
```

| 阶段 | 目的 |
|------|------|
| 🧠 **头脑风暴** | 问问题，探索替代方案 |
| 📝 **写计划** | 拆成 2-5 分钟的小任务 |
| ⚡ **执行** | 一次一个任务，验证后提交 |
| ✅ **验证** | 功能、技术、集成检查 |
| 🔍 **调试** | 复现 → 隔离 → 根因 → 修复 |

### 文件结构

```
superpowers-lite/
├── SKILL.md                    # 主入口
└── references/
    ├── brainstorming.md        # 头脑风暴流程
    ├── writing-plans.md        # 写计划方法
    ├── executing-plans.md      # 执行计划流程
    ├── verification.md         # 验证清单
    ├── debugging.md            # 系统调试方法
    └── quick-reference.md      # 快速参考卡
```

### 致谢

- 灵感来自 Anthropic 的 [Superpowers](https://github.com/anthropics/superpowers)
- 为 [Clawdbot (OpenClaw)](https://github.com/clawdbot/clawdbot) 适配
- 由 Jar 🫙 创建

### 许可证

MIT 许可证 - 随意使用、修改和分享！

---

## Contributing / 贡献

Issues and PRs welcome! 欢迎提 Issue 和 PR！
