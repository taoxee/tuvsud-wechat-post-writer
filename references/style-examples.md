# Style Reference: TÜV SÜD WeChat Article Analysis

> **Based on 6 articles crawled from "TUV南德服务号" and "TUV南德认证检测" accounts**
> **Date: 2026-06-14**

---

## Article Inventory

| # | Title | Date | Type | Account |
|---|-------|------|------|---------|
| 1 | 南德议质｜安克创新便携式储能电源获得TÜV南德首张便携式储能电源续航等级A+级认证证书 | 2026-06-12 | 认证案例 | TUV南德认证检测 |
| 2 | 邀请函｜CQI & IRCA环境管理体系（ISO 14001:2026）主任审核员（标准转版后首场！） | 2026-06-11 | 培训邀请函 | TUV南德认证检测 |
| 3 | TÜV南德意志集团发布2025财年业绩：实现稳健增长，持续推进"POWER 2030"战略 | 2026-05-20 | 企业新闻 | TUV南德服务号 |
| 4 | 南德议质丨Patrick Vollmer获任全球领先第三方检测认证机构TÜV南德全球首席执行官 | 2026-02-04 | 企业新闻 | TUV南德服务号 |
| 5 | 南德议质│TÜV南德与山东省外贸集团达成战略合作，共绘蓝图 | 2025-12-05 | 企业新闻 | TUV南德服务号 |
| 6 | 南德议质｜美的楼宇科技多联机产品获得TÜV南德首张可燃制冷剂多联机三重安全认证证书 | 2026-03-25 | 认证案例 | TUV南德认证检测 |
| 7 | 南德议质｜欧盟新包装法规PPWR正式实施，中国企业的合规挑战与应对路径 | 2026-06-14 | 法规解读 | — (AI-assisted draft) |

---

## Cross-Article Patterns

### Title Pattern
- **认证案例/企业新闻**: `南德议质｜[核心事件]`
- **培训邀请函**: `邀请函｜[培训主题]`
- Separator character varies (｜ 丨 │) — **standardize on ｜ (U+FF5C, full-width vertical bar)**

### Dateline Pattern
- Format: `[城市] [日期/时间词]，`
- Examples: `中国/深圳 近日，` `德国/慕尼黑 2月2日，` `中国/青岛 2025年12月5日，`
- "近日" is used when exact date is not critical; specific date for major announcements

### Location Tag
- Every article has `上海` as the metadata location tag (not the dateline city)
- This appears in the gray text between date and body

### First-Mention Convention
- EVERY organization name on first use: `全称（以下简称"简称"）`
- Products: `产品全称（型号XXX，以下简称"简称"）` when complex

### Paragraph Pattern
- 1-3 sentences per paragraph
- Images between almost every paragraph
- No section headings in certification cases (continuous narrative)
- Bold headings (课程介绍/课程助益/目标学员) used in training invitations

### Executive Quote Pattern
- Format: `[姓名][职位/修饰]表示：` or `[姓名][职位/修饰]表示并强调：`
- Quote flows as regular paragraph text (no quotation marks, no blockquote)
- Two-person quotes: TÜV side first, then partner side

### Boilerplate Consistency
- All 6 articles use the same TÜV SÜD profile paragraph
- All end with "联系我们" + "阅读原文" CTA
- Training invitation uses "了解课程详情及报名方式" variant

---

## Tone Spectrum

| Dimension | 认证案例 | 培训邀请函 | 企业新闻 |
|-----------|---------|-----------|---------|
| Authority | High | Medium-High | High |
| Technical depth | Very High | High | Medium |
| Promotional feel | Low | Medium | Low |
| Human warmth | Medium (via quotes) | Low (functional) | Medium-High (executive quotes) |
| Industry context | Essential | Optional | Situation-dependent |

---

## Common Transitional Phrases

These phrases appear across multiple articles — they are part of the TÜV SÜD house style:

- "基于对市场风向的敏锐捕捉" — transitioning to TÜV SÜD's market response
- "立足产业前沿" — positioning TÜV SÜD as industry leader
- "深度融合其160余年的专家积淀与本土化服务网络" — heritage + local relevance
- "将实验室数据转化为消费者可感知的品质承诺" — technical → customer value bridge
- "推动行业由...向...的高质量发展阶段迈进" — industry elevation narrative
