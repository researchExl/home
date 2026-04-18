# ResearchPro Hub — Market Research Excellence Platform

## Project Overview
A comprehensive, professional-grade static website built exclusively for **market researchers** and **survey companies**. ResearchPro Hub serves as the industry's most detailed knowledge platform covering all aspects of quantitative research, qualitative research, project management, data collection, questionnaire design, tools, and analytical techniques.

---

## Completed Features

### 🏠 Homepage (index.html)
- Full hero section with animated research dashboard visualization
- Live statistics ticker bar with method/topic scroll
- 6-section navigation card grid linking to all major sections
- Quantitative vs. Qualitative comparison module with decision matrix
- 6-step research lifecycle/process timeline
- Tabbed quick reference library:
  - **Formulas tab:** 6 key research formulas (Sample Size, NPS, CSAT, Response Rate, MOE, Cronbach's Alpha)
  - **Glossary tab:** 25 searchable market research terms with live filter
  - **Rating Scales tab:** Visual Likert, NPS, Semantic Differential, Purchase Intent scale guides
  - **Ethics tab:** 6 ethics frameworks (ESOMAR, GDPR, MRS, COPPA standards)
- Industry benchmarks grid (6 key benchmarks)
- Contact form with validation and success state
- Sticky navigation with dropdowns + mobile hamburger menu
- Professional footer with standards body links

### 📊 Quantitative Research (quantitative.html)
- Complete survey types reference table (7 methods, CAWI/CATI/CAPI/Omnibus etc.)
- Sampling methods guide (probability vs. non-probability)
- **Interactive Sample Size Calculator** with real-time formula calculation
- Measurement scales (Nominal/Ordinal/Interval/Ratio) with statistical implications
- Quantitative question types (accordion: single-select, multi-select, rating, ranking, numeric, conjoint)
- Statistical analysis methods table (10 techniques with application guide)
- Live Chart.js satisfaction score distribution visualization
- Advanced techniques: Key Driver Analysis, Market Segmentation, Brand Equity, Pricing
- Reporting standards section with best practices

### 💬 Qualitative Research (qualitative.html)
- Complete qualitative methods overview table (7 methods)
- Focus groups: planning, recruitment, moderation techniques, session timeline visualization
- In-Depth Interviews: use cases, interview styles, probing techniques
- Ethnography & observational research frameworks
- **Discussion Guide Design** — full template sample with annotated structure
- Analysis & coding section (accordion): Thematic Analysis (Braun & Clarke), Framework Analysis, Grounded Theory, AI-assisted analysis
- Online qualitative methods (OFG, OBB, diary studies)
- Reporting best practices: verbatims, visualization, insight generation

### 🗂️ Project Management (project-management.html)
- Research brief writing: elements, common failures, and golden rules
- Full project phases table (7 phases with activities, deliverables, duration, responsibility)
- Timeline planning: method-specific timelines and risk factors
- Stakeholder management: client-side, agency-side, communication cadence
- Vendor management (accordion): panel suppliers, qualitative recruiters, translation/localization
- Quality assurance: quant QA checklist + qualitative QA checklist
- Research budget management table (cost categories with %)
- Risk management: high-risk situations + mitigation strategies

### 🗃️ Data Collection & Questionnaire (data-collection.html)
- 10 Commandments of Questionnaire Design (visual grid)
- 3 design principles: Clarity, Logical Flow, Mobile-First
- Screener design: best practices and common errors
- **Professional Question Writing** — before/after error correction table (7 error types)
- Bias prevention guide (6 bias types with prevention strategies)
- Survey flow & logic (accordion): skip logic, piping/carry-forward, attention checks
- Online panel management: how panels work + quality red flags + ESOMAR 28
- Fielding strategies: soft launch, response rate optimization, field monitoring
- Data cleaning checklist + data weighting guide

### 🔧 Tools & Techniques (tools-techniques.html)
- Survey platforms: Enterprise, Mid-Tier, Specialized (12+ platforms reviewed)
- **Radar chart comparing 4 major platforms** across 6 capability dimensions
- Statistical analysis software table (7 tools: SPSS, R, Python, Excel, Q, Displayr, SAS)
- Qualitative tools: Online qual platforms + QDA software (NVivo, ATLAS.ti, Dedoose, MAXQDA)
- AI tools section: Question design AI, Transcription AI, Insight AI
- **AI Decision Framework table** — when to use AI vs. human analyst
- Data visualization: chart type selection guide + 6 visualization tools
- **Live Brand Tracker line chart** (6-wave trend simulation)
- Advanced techniques (accordion): IPA/Quadrant Analysis, SEM, Perceptual Mapping, TURF, A/B Testing
- Reporting & storytelling tools + insight principles
- Full research technology landscape comparison table

---

## Site Architecture

```
index.html                    ← Homepage & hub
quantitative.html             ← Quantitative research guide
qualitative.html              ← Qualitative research guide
project-management.html       ← PM guidelines
data-collection.html          ← Questionnaire & fielding guide
tools-techniques.html         ← Research tools & analytics
css/
  style.css                   ← Complete design system
js/
  main.js                     ← Interactivity & behavior
README.md                     ← This file
```

---

## Functional Entry Points

| URL | Description |
|-----|-------------|
| `index.html` | Main homepage |
| `index.html#compare` | Quant vs Qual comparison |
| `index.html#resources` | Quick reference library (tabs) |
| `index.html#contact` | Contact form |
| `quantitative.html` | Quantitative research guide |
| `quantitative.html#sampling` | Sample size calculator |
| `quantitative.html#analysis` | Statistical methods & chart |
| `qualitative.html` | Qualitative research guide |
| `qualitative.html#discussion-guide` | Discussion guide template |
| `qualitative.html#focus-groups` | Focus group best practices |
| `project-management.html` | PM guide |
| `project-management.html#brief` | Research brief guidelines |
| `data-collection.html` | Questionnaire design |
| `data-collection.html#bias` | Bias prevention guide |
| `data-collection.html#fielding` | Fielding strategy guide |
| `tools-techniques.html` | Tools & techniques |
| `tools-techniques.html#ai-tools` | AI tools in research |
| `tools-techniques.html#comparison` | Technology landscape table |

---

## Technical Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom design system with CSS variables, flexbox, grid, responsive media queries
- **JavaScript (Vanilla)** — Accordion, tabs, scroll animation, counter animation, glossary filter
- **Chart.js** (CDN) — Bar chart, line chart, radar chart
- **Font Awesome 6.4** (CDN) — Icon library
- **Google Fonts** (CDN) — Inter + Playfair Display

---

## Design System

- **Primary:** #4f46e5 (Indigo)
- **Secondary:** #06b6d4 (Cyan)
- **Accent:** #8b5cf6 (Violet)
- **Success:** #10b981 (Emerald)
- **Warning:** #f59e0b (Amber)
- **Dark:** #0f172a

---

## Industry Standards Referenced

- **ESOMAR** — European Society for Opinion and Market Research
- **MRS** — Market Research Society (UK)
- **AMSRS** — Australian Market and Social Research Society
- **CASRO** — Council of American Survey Research Organizations
- **ISO 20252** — Market, opinion, and social research standard
- **GDPR / CCPA** — Data privacy compliance
- **COPPA** — Children's privacy protection

---

## Features Not Yet Implemented

- User authentication / member login area
- Downloadable template library (PDF/DOCX)
- Interactive discussion guide builder (form-based tool)
- Research budget calculator with exportable cost plan
- Community forum for market researchers
- Newsletter/subscription signup with backend
- Multi-language support

---

## Recommended Next Steps

1. **Template Library** — Add downloadable research templates (screener, discussion guide, research brief templates)
2. **Research Calculator Suite** — Expand beyond sample size to: LOI estimator, fieldwork cost estimator, confidence interval calculator
3. **Knowledge Base Search** — Full-text search across all pages
4. **Video Content Integration** — Embed tutorial videos for each method
5. **Professional Community** — Add researcher forum/discussion boards (requires backend)
6. **Industry News Feed** — Live feed from ESOMAR, MRS, research industry news sources
