# TÜV SÜD WeChat Post Writer — AI Agent Skill

> AI 驱动的 TÜV 南德微信公众号文章写作技能。支持 Hermes Agent、Claude Code、ChatGPT、Cursor、Codex 等主流 AI Agent。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![AI Agents](https://img.shields.io/badge/AI%20Agents-Hermes%20%7C%20Claude%20%7C%20ChatGPT%20%7C%20Cursor%20%7C%20Codex-blueviolet)]()

## 功能

- 🏷️ **3 种文章类型**：认证案例（南德议质）、培训邀请函、企业新闻
- 🎯 **自动类型识别**：根据用户输入自动判断文章类型
- 📋 **严格模板填空**：遵循 TÜV 南德现有公众号文章风格，AI 只做内容填空
- 🎤 **交互式采访**：逐项引导用户提供所需信息，一次只问一个问题
- 🖼️ **图片处理**：支持占位符模式 / AI 搜索配图 / 两者结合
- ✅ **双层质量把关**：Humanizer 去 AI 味 + Expert Panel 7 位专家评分（90+ 放行）
- 📊 **可追溯迭代**：完整评分历史记录

## 工作流

```
Type Detect → Gather → Draft → Images → Humanize → Quality Gate → Review → Tune
     ↓           ↓        ↓        ↓         ↓           ↓          ↓        ↓
  识别类型    逐项采访   模板填空  配图处理   去AI味    7专家评分   用户审核   迭代优化
```

## 安装

支持所有兼容 `SKILL.md` 格式的 AI Agent。选择你的平台：

### Hermes Agent

```bash
git clone https://github.com/taoxee/tuvsud-wechat-post-writer.git \
  ~/.hermes/skills/marketing/tuvsud-marketing-post/
```

然后在对话中说 `写一篇南德公众号文章`，Skill 自动加载。

### Claude Code

**方式一：直接克隆到 skills 目录**

```bash
git clone https://github.com/taoxee/tuvsud-wechat-post-writer.git \
  ~/.claude/skills/tuvsud-marketing-post/
```

**方式二：npx skills（推荐）**

```bash
npx skills add taoxee/tuvsud-wechat-post-writer
```

使用：在 Claude Code 中输入 `/skill tuvsud-marketing-post` 或直接说 `写一篇TÜV南德微信公众号认证案例文章`。

### ChatGPT (Custom GPT)

1. 打开 [ChatGPT](https://chatgpt.com) → 创建 Custom GPT
2. 在 Instructions 中粘贴以下内容（SKILL.md 核心指令的精简版）：

````markdown
You are a TÜV SÜD WeChat Official Account post writer. Follow this workflow:

1. DETECT article type from user input:
   - Type A (认证案例): certification/award announcement → use template certification-case
   - Type B (培训邀请函): training invitation → use template training-invitation
   - Type C (企业新闻): corporate news → use template corporate-news

2. GATHER info: interview user ONE question at a time. For Type A ask:
   customer name → product → certification → test metrics → representatives → date/location

3. DRAFT following the strict template. NEVER modify the template structure.

4. HUMANIZE: run 24-pattern AI detection. Ban these words: delve, tapestry, leverage, robust, seamless, transformative, groundbreaking, innovative, cutting-edge, synergy, holistic, paradigm, ecosystem.

5. QUALITY GATE: score the draft with 7 experts (Brand Voice Guardian 2x, Compliance Expert 2x, Copywriter 1.5x, Technical Reviewer 1.5x, B2B Audience 1x, AI Detector 1.5x, Hook Judge 1x). Target 90/100, max 3 rounds.

6. REVIEW: present final article with scoring history. Wait for user approval.

Boilerplate (NEVER modify):
关于TÜV南德意志集团 — TÜV南德意志集团成立于1866年...
联系我们 — 您可点击"阅读原文"了解TÜV南德可提供的更多服务

Templates are in the Knowledge files attached to this GPT.
````

3. 将 `templates/` 和 `references/boilerplate-*.md` 文件上传为 Knowledge 文件
4. 保存并测试

### Cursor

```bash
git clone https://github.com/taoxee/tuvsud-wechat-post-writer.git \
  ~/.cursor/skills/tuvsud-marketing-post/
```

或在项目根目录的 `.cursorrules` 中添加：

```
当用户要求写 TÜV 南德公众号文章时，遵循 ~/.cursor/skills/tuvsud-marketing-post/SKILL.md 中的工作流。
```

### Codex (OpenAI)

```bash
git clone https://github.com/taoxee/tuvsud-wechat-post-writer.git \
  ~/.codex/skills/tuvsud-marketing-post/
```

### GitHub Copilot

将仓库克隆到任意位置，在 Copilot Chat 中使用 `@workspace` 引用：

```bash
git clone https://github.com/taoxee/tuvsud-wechat-post-writer.git ~/tuvsud-marketing-post/
```

对话示例：`@workspace ~/tuvsud-marketing-post/ 写一篇安克创新储能认证的南德公众号文章`

### 通用安装（任何支持 Markdown Skill 的 Agent）

```bash
git clone https://github.com/taoxee/tuvsud-wechat-post-writer.git ./tuvsud-marketing-post/
```

核心文件 `SKILL.md` 使用标准的 YAML frontmatter + Markdown 格式，可被任何支持 `SKILL.md` 规范的 AI Agent 读取。只需将整个目录放到 Agent 的 skills 搜索路径下即可。

---

## 兼容性说明

| AI Agent | 安装方式 | SKILL.md 支持 | template 加载 | 多轮对话 |
|----------|---------|--------------|-------------|---------|
| **Hermes Agent** | `~/.hermes/skills/` | ✅ 原生 | ✅ 自动 | ✅ |
| **Claude Code** | `~/.claude/skills/` 或 `npx skills` | ✅ 原生 | ✅ | ✅ |
| **ChatGPT** | Custom GPT + Knowledge files | ⚠️ 精简指令 | ⚠️ 手动上传 | ✅ |
| **Cursor** | `~/.cursor/skills/` 或 `.cursorrules` | ✅ | ⚠️ | ✅ |
| **Codex** | `~/.codex/skills/` | ✅ | ⚠️ | ✅ |
| **GitHub Copilot** | `@workspace` 引用 | ⚠️ 手动引用 | ⚠️ | ✅ |

> ⚠️ = 需要手动配置或功能受限。详细说明见上方各平台安装指南。

## 文件结构

```
tuvsud-marketing-post/
├── SKILL.md                          # 主入口（8步工作流）
├── templates/                        # 文章模板
│   ├── certification-case.md         # 认证案例
│   ├── training-invitation.md        # 培训邀请函
│   └── corporate-news.md             # 企业新闻
└── references/                       # 参考文件
    ├── interview-*.md                # 采访指南（×4）
    ├── boilerplate-*.md              # 不可变文本（简介/CTA/命名规范）
    ├── rubric-*.md                   # 评分标准（合规/技术/品牌/AI检测）
    ├── panel-assembly.md             # Expert Panel 组建规则
    └── style-examples.md             # 6篇真实文章风格分析
```

## 基于

- [ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills) — Expert Panel 评分体系
- TÜV SÜD 微信公众号 6 篇真实文章风格分析

## License

MIT
