---
name: tuvsud-marketing-post
description: >-
  Write TÜV SÜD WeChat Official Account posts in authentic brand voice. Covers
  3 article types: 认证案例 (南德议质), 培训邀请函, 企业新闻. Auto-detects type,
  interviews user for details (or extracts from source materials), drafts with
  strict templates, runs Humanizer + Expert Panel Quality Gate (90+), and
  iterates until approved. Triggers on: "写一篇南德公众号文章", "南德议质",
  "TÜV南德微信推文", "认证案例文章", "培训邀请函", "企业新闻稿", "write TUV SUD
  WeChat post", or when user provides TÜV SÜD certification/training/corporate
  news details.
---

# TÜV SÜD WeChat Marketing Post Writer

Write WeChat Official Account posts for TÜV SÜD Greater China in the authentic
brand voice — professional, authoritative, precise. Every post must read as if
written by the TÜV SÜD China marketing team, not an AI.

**Covers 3 article types — auto-detected from context:**
- **Type A: 认证案例** (南德议质) — Certification/award announcement
- **Type B: 培训邀请函** — Training course invitation
- **Type C: 企业新闻** — Corporate news / financial report / partnership
- **Type D: 法规解读** (南德议质) — Regulatory update / industry insight / knowledge service

---

## Workflow Overview (8 Steps)

```
Step 1 → TYPE DETECT   Auto-detect article type from user input
Step 2 → GATHER        Interactive interview OR auto-extract from source material
Step 3 → DRAFT         Strict template fill — no creative deviation
Step 4 → IMAGES        Ask user: placeholder markers OR AI searches + suggests images
Step 5 → HUMANIZE      24-pattern AI detection + rewrite
Step 6 → QUALITY GATE  Expert Panel scoring (7 experts, 90+ to pass, max 3 rounds)
Step 7 → REVIEW        Present full article + scoring history → wait for user approval
Step 8 → TUNE          Iterate based on user feedback
```

**Golden rule: Never skip steps 5-6. They are mandatory quality gates.**

---

## Step 1: TYPE DETECT

Read the user's request and classify into one of three types:

### Detection rules

| Signal | Article Type |
|--------|-------------|
| 认证/获证/颁证/证书/测试/检测 + 客户/产品名 | **Type A — 认证案例** |
| 培训/课程/审核员/报名/邀请函/开班 | **Type B — 培训邀请函** |
| 财年/业绩/营收/任命/合作/战略/签约/里程碑 | **Type C — 企业新闻** |
| 法规/指令/条例/标准更新/生效/实施/解读/合规 + 行业影响 | **Type D — 法规解读** |

If ambiguous, ask the user: "这是认证案例、培训邀请函、企业新闻、还是法规解读？"

Once detected, note the type and proceed to Step 2.

---

## Step 2: GATHER — Two Modes

### Mode 1: Interactive Interview (no source material)

Ask the user point-by-point using the interview guide for the detected type.
See `references/interview-*.md` files.

**Critical rule:** Ask questions ONE at a time. Do not flood the user with
a list of questions. Each answer informs the next question. When you have
enough to write the article, confirm "信息收集完毕，开始撰写" and move to Step 3.

### Mode 2: Auto-Extract (user provides source material)

When the user provides a URL, document, press release, or raw notes:

1. Extract all key facts relevant to the article type
2. Present a structured summary for user confirmation:
   ```
   ## 已提取的信息确认

   | 字段 | 提取值 |
   |------|--------|
   | 客户名称 | ... |
   | 产品名称 | ... |
   | ... | ... |

   以上信息是否正确？确认后开始撰写。
   ```
3. Only proceed after user confirms.

### Interview paths by type

- **Type A**: Load `references/interview-certification-case.md`
- **Type B**: Load `references/interview-training-invitation.md`
- **Type C**: Load `references/interview-corporate-news.md`

---

## Step 3: DRAFT — Strict Template Fill

Load the template for the detected type from `templates/`. Follow the template
**exactly** — same paragraph order, same transitions, same boilerplate.

### Templates

| Type | Template File |
|------|--------------|
| Type A — 认证案例 | `templates/certification-case.md` |
| Type B — 培训邀请函 | `templates/training-invitation.md` |
| Type C — 企业新闻 | `templates/corporate-news.md` |
| Type D — 法规解读 | `templates/regulatory-insight.md` |

### Boilerplate (NEVER MODIFY)

All articles end with the standard TÜV SÜD footer.

**For Type A:** Include customer profile + TÜV SÜD profile + CTA footer.
**For Type B:** CTA footer only (no about-TÜV-SÜD paragraph).
**For Type C:** TÜV SÜD profile + CTA footer.
**For Type D:** TÜV SÜD profile + CTA footer.

See `references/boilerplate-tuvsud-profile.md` and `references/boilerplate-cta-footer.md`.

### Naming convention

On first mention of any organization, use:
`全称（以下简称"简称"）`

Example: `TÜV南德意志集团（以下简称"TÜV南德"）`

See `references/boilerplate-naming-convention.md` for the full rule.

### Draft checklist (self-check before Step 5)

- [ ] Title follows the correct prefix format (南德议质｜... or 邀请函｜...)
- [ ] Dateline format: `城市 日期，` (e.g., `中国/深圳 近日，`)
- [ ] Location tag: `上海` in the metadata position
- [ ] All abbreviations defined on first use
- [ ] Customer name, product name, certification standard spelled correctly
- [ ] No fabricated numbers or quotes
- [ ] Boilerplate footer matches article type
- [ ] CTA: "您可点击"阅读原文"..." is present

---

## Step 4: IMAGES — Placeholder or AI Image Search

After the draft is written, handle images BEFORE proceeding to Humanize and Quality Gate.

### Ask the user (mandatory):

```
📷 图片处理方式？

A) 插入占位符（如 [图片：描述]）— 适合后续人工配图
B) AI 搜索配图 — 我根据文章内容搜索合适图片并插入 URL/描述
C) 两者结合 — 占位符 + AI 给出图片建议
```

### Mode A: Placeholder Markers (default)

Insert image placeholders throughout the article using the format:

```
[图片：简短描述 — 建议尺寸/比例]
```

Placeholder rules:
- One placeholder per major section transition
- Description is concise (5-15 Chinese characters)
- Include suggested image type when helpful: `[图片：信息图 — PPWR时间线]`
- Certification case articles typically need 5-6 placeholders
- Training invitations: 3-4 placeholders
- Corporate news: 4-5 placeholders

### Mode B: AI Image Search

When the user selects AI search:

1. Identify 4-6 image slots from the article structure
2. For each slot, search for relevant images using available tools:
   - Browser search for news/event photos (e.g., "EU PPWR regulation official journal")
   - TÜV SÜD official website / media gallery for brand images
   - Public domain image sources for generic illustrations
3. For each image found, provide: URL, source, suggested caption
4. Mark images the user must provide themselves with `[图片：需品牌方提供 — ...]`

**Important:** Only use images you can actually verify exist. If a search
returns no results, fall back to a placeholder. Never fabricate image URLs.

### Mode C: Combined

Insert placeholders AND append an "AI配图建议" section at the end:

```
### 📷 AI 配图建议
1. 封面图：[描述] — 建议来源：[URL或搜索关键词]
2. ...
```

### Image Placement Guidelines (all modes)

| Position | Type A (认证案例) | Type B (培训邀请函) | Type C (企业新闻) |
|----------|------------------|-------------------|-------------------|
| After title | 颁证仪式合影 | 课程主题图 | 事件主视觉 |
| After lead paragraph | 产品/证书图 | — | 核心数据信息图 |
| Mid-body | 技术测试场景 | （列表项间不需要） | 时间线/流程图 |
| Before boilerplate | 认证标志 | — | 实验室/工作场景 |
| Footer | TÜV南德品牌图 | TÜV南德品牌图 | TÜV南德品牌图 |

---

## Step 5: HUMANIZE — Mandatory AI Detection Pass

Before sending to Expert Panel, run the Humanizer checklist to catch AI-sounding
language. This is a lighter, faster filter that catches obvious AI patterns
before the deeper Expert Panel review.

### Banned Vocabulary (never use these in TÜV SÜD posts)

delve, tapestry, landscape (abstract), leverage (use "利用"), multifaceted,
nuanced, pivotal, realm, robust (use "稳健" or "可靠"), seamless, testament,
transformative, underscore, utilize (use "使用"), whilst, keen, embark,
comprehensive, intricate, commendable, meticulous, paramount, groundbreaking,
innovative, cutting-edge, synergy, holistic, paradigm, ecosystem, Additionally,
crucial, enduring, enhance, fostering, garner, highlight (verb), interplay,
showcase, vibrant, valuable, profound, renowned

### TÜV SÜD-Specific Banned Patterns

- No "In today's rapidly evolving world..." openings
- No "As we all know..." or "It is widely recognized that..."
- No "I'm excited to share..." or "We're thrilled to announce..."
- No emoji in body text (title emoji like ｜ is acceptable)
- No exclamation marks in body text (title is OK)
- No "In conclusion..." or "To sum up..."
- No fabricated executive quotes — only use real quotes from source material

### Quick Scan (self-check)

1. ☐ No banned vocabulary words
2. ☐ No generic AI openings
3. ☐ No emoji/exclamation in body
4. ☐ No fabricated quotes
5. ☐ Chinese flows naturally (not translated-from-English feel)
6. ☐ Paragraphs are 2-4 sentences (not walls of text)

If any pattern is detected, rewrite that section immediately. Do not proceed
to Step 5 with known AI-sounding language.

---

## Step 6: QUALITY GATE — Expert Panel Review

This is the core quality mechanism, adapted from ericosiu/ai-marketing-skills.

### Panel Assembly

Assemble a panel of **7 experts** tailored to the article type. Load panel
assembly rules from `references/panel-assembly.md`.

### Panel composition (per type)

| Expert | Role | Weight |
|--------|------|--------|
| **TÜV SÜD Brand Voice Guardian** | Checks alignment with existing WeChat article style | 2.0x |
| **Compliance & Certification Expert** | Verifies certification claims, standard numbers, regulatory boundaries | 2.0x |
| **Marketing Copywriter (CN)** | Evaluates readability, flow, and persuasiveness in Chinese | 1.5x |
| **Technical Accuracy Reviewer** | Checks product specs, test parameters, standard references | 1.5x |
| **B2B Audience Empathy** | Would a quality manager / compliance officer find this valuable? | 1.0x |
| **AI Writing Detector** | Flags remaining AI patterns (24-item checklist from Humanizer) | 1.5x |
| **Header + Hook Judge** | Title scroll-stopping power, CTA effectiveness | 1.0x |

### Scoring Rubric

Use rubrics from `references/`:
- `references/rubric-compliance.md` — Certification claim boundaries
- `references/rubric-technical-accuracy.md` — Standard numbers, test parameters
- `references/rubric-brand-voice.md` — TÜV SÜD WeChat style alignment
- `references/rubric-humanizer.md` — 24 AI-detection patterns (detailed)

### Scoring Loop

**Target: 90/100. Max 3 rounds.**

Each round produces:

```
## Round [N] — Score: [WEIGHTED AVG]/100

| Expert | Score | Key Feedback |
|--------|-------|--------------|
| [Name] | [0-100] | [One-line rationale] |
| ... | ... | ... |

**Aggregate:** [weighted average]
**Top 3 weaknesses:** [ranked]
**Changes made:** [specific edits]
```

Rules:
- Scores must be honest. No padding to 90.
- Brand Voice Guardian and Compliance Expert are weighted 2.0x.
- If aggregate < 90: fix top 3 weaknesses → next round.
- If aggregate ≥ 90: finalize → Step 7.
- After 3 rounds, if still < 90: present best version + honest score + note on
  what's holding it back.
- Show ALL rounds in output — the iteration trail builds trust.

---

## Step 7: REVIEW — Present to User

Output format:

```
## 🏆 Final Article — [TYPE] — Score: [XX]/100 ✅

### 文章信息
- **类型**: 认证案例 / 培训邀请函 / 企业新闻
- **标题**: [完整标题]
- **预计阅读时间**: X 分钟
- **字数**: X 字

---

[FULL ARTICLE TEXT — ready to paste into WeChat editor]

---

### 迭代历史
<details>
<summary>📊 Expert Panel 评分记录 (N rounds)</summary>

[All round tables from Step 5]

</details>

### 发布前检查清单
- [ ] 标题格式正确
- [ ] 客户名称/产品名称已确认
- [ ] 技术标准编号已验证
- [ ] 双方代表姓名/职位已确认
- [ ] 日期/地点已确认
- [ ] Boilerplate 完整
- [ ] 图片已就位或 placeholder 已标注
- [ ] CTA 链接待补充
```

Wait for user approval. Do NOT claim the article is final until the user says
"确认" or "可以发布".

---

## Step 8: TUNE — Iterate Based on Feedback

When the user provides feedback:
1. Identify the specific issue (tone, accuracy, structure, wording)
2. Fix ONLY what the user flagged — do not change unrelated sections
3. Run a one-round Quality Gate re-score on the changed section only
4. Present the revised article
5. Repeat until user says "确认"

---

## Reference Files

### Templates (strict article structures)
- `templates/certification-case.md` — 认证案例模板
- `templates/training-invitation.md` — 培训邀请函模板
- `templates/corporate-news.md` — 企业新闻模板
- `templates/regulatory-insight.md` — 法规解读模板
### Interviews (interactive question guides)

- Type A: `references/interview-certification-case.md`
- Type B: `references/interview-training-invitation.md`
- Type C: `references/interview-corporate-news.md`
- Type D: `references/interview-regulatory-insight.md`

### Boilerplate (NEVER MODIFY)
- `references/boilerplate-tuvsud-profile.md` — 关于TÜV南德意志集团
- `references/boilerplate-cta-footer.md` — 联系我们 CTA
- `references/boilerplate-naming-convention.md` — 命名规范

### Quality Gate
- `references/panel-assembly.md` — Expert panel assembly rules
- `references/rubric-compliance.md` — Compliance rubric
- `references/rubric-technical-accuracy.md` — Technical accuracy rubric
- `references/rubric-brand-voice.md` — Brand voice rubric
- `references/rubric-humanizer.md` — AI detection rubric

### Style Reference
- `references/style-examples.md` — 6 articles structural analysis

---

## Quick Reference: Article Type Decision Tree

```
User says: "写一篇关于XX的文章"
         │
         ├── Mentions 认证/证书/测试/检测/颁证?
         │   └── TYPE A: 认证案例
         │       模板: templates/certification-case.md
         │       采访: references/interview-certification-case.md
         │
         ├── Mentions 培训/课程/报名/审核员?
         │   └── TYPE B: 培训邀请函
         │       模板: templates/training-invitation.md
         │       采访: references/interview-training-invitation.md
         │
         ├── Mentions 法规/指令/生效/实施/解读?
         │   └── TYPE D: 法规解读
         │       模板: templates/regulatory-insight.md
         │       采访: references/interview-regulatory-insight.md
         │
         └── Mentions 业绩/合作/任命/战略/财年/签约?
             └── TYPE C: 企业新闻
                 模板: templates/corporate-news.md
                 采访: references/interview-corporate-news.md
```

---

## Post-Publishing (Future Enhancement)

After the article is published on WeChat:
1. Record the publish date, title, article type, and permanent link
2. After 7 days, pull read count, share count, like count
3. Compare against baseline for the same article type
4. Identify what worked (headline patterns, topics, length) and feed back
   into the templates
