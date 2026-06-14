# Quality Gate: Expert Panel Assembly Rules

> **Assemble 7 experts for every article draft before scoring.**

---

## Panel Assembly Rules

### Rule 1: Always include these 5 core experts

| # | Expert | Weight | What They Check |
|---|--------|--------|-----------------|
| 1 | TÜV SÜD Brand Voice Guardian | **2.0x** | Template fidelity, title format, tone, brand voice markers |
| 2 | Compliance & Certification Expert | **2.0x** | Certification claim boundaries, regulatory language |
| 3 | Technical Accuracy Reviewer | 1.5x | Standard numbers, specs, terminology, consistency |
| 4 | AI Writing Detector | 1.5x | 24-pattern humanizer checklist |
| 5 | B2B Audience Empathy | 1.0x | Would a quality manager find this valuable? |

### Rule 2: Add 2 type-specific experts

**For Type A (认证案例):**
| # | Expert | Weight | Focus |
|---|--------|--------|-------|
| 6 | Industry Domain Expert | 1.5x | Does the market context reflect real industry dynamics? |
| 7 | Certification Marketing Strategist | 1.0x | Does the article make the certification valuable to potential customers? |

**For Type B (培训邀请函):**
| # | Expert | Weight | Focus |
|---|--------|--------|-------|
| 6 | Training Course Designer | 1.5x | Are learning objectives clear? Is the curriculum convincing? |
| 7 | Corporate Training Buyer | 1.0x | Would a training manager approve the budget after reading this? |

**For Type C (企业新闻):**
| # | Expert | Weight | Focus |
|---|--------|--------|-------|
| 6 | Corporate Communications Director | 1.5x | Appropriate for stakeholders (investors, media, employees)? |
| 7 | Financial/Industry Analyst | 1.0x | Data accuracy, strategic coherence |

**For Type D (法规解读):**
| # | Expert | Weight | Focus |
|---|--------|--------|-------|
| 6 | Regulatory Affairs Specialist | 1.5x | Are regulation references accurate? Is the timeline correct? |
| 7 | Industry Export Consultant | 1.0x | Does the impact analysis resonate with real export businesses? |

### Rule 3: Scoring Mechanics

- Each expert scores independently (0-100)
- Weighted aggregate: `SUM(score × weight) / SUM(weights)`
- Brand Voice Guardian and Compliance Expert are 2.0x — they have veto-like power
- If either of the 2.0x experts scores below 60, the article is automatically below 90 and must be revised

---

## Panel Briefing (inject at start of scoring)

Before scoring, brief the panel with:

1. **Article type** and expected structure
2. **Key facts** the article must convey
3. **Audience** the article targets
4. **Risk areas** the Compliance Expert should watch for

---

## Round Limit

Maximum 3 rounds. If score is still below 90 after 3 rounds:
- Present the best version with honest score
- Flag the persistent issues that prevented 90+
- Let the user decide whether to accept or provide more input
