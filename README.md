# TÜV SÜD WeChat Post Writer — Hermes Agent Skill

> AI 驱动的 TÜV 南德微信公众号文章写作技能，基于 [Hermes Agent](https://hermes-agent.nousresearch.com)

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

```bash
# 克隆到 Hermes skills 目录
git clone https://github.com/taoxee/tuvsud-wechat-post-writer.git \
  ~/.hermes/skills/marketing/tuvsud-marketing-post/
```

## 使用

在 Hermes Agent 对话中说：

```
写一篇南德公众号文章：安克创新储能产品获得TÜV南德认证
```

Skill 会自动触发，逐项采访后完成写作。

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
