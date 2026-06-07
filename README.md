# 🤖 Data Analyst Career Intelligence Agent

An AI-powered career assistant built with **n8n** that helps aspiring and working Data Analysts navigate their career — from job hunting to interview prep to salary negotiation.

This agent uses a multi-tool architecture where an AI orchestrator intelligently routes user questions to 7 specialized tools: ATS Keyword Extractor, Skill Gap Analyzer, Project Recommendation Engine, Interview Question Generator, Learning Roadmap Generator, Resume Bullet Generator, and Salary Insight Tool — all connected via OpenRouter/OpenAI and a Window Buffer Memory for contextual conversations.

---

## 🛠️ Built With

- **n8n** — workflow automation platform
- **OpenRouter / OpenAI** — LLM backbone
- **LangChain Agent** — tool orchestration
- **7 Inline AI Tools** — specialized career intelligence modules

---

## 🏗️ Architecture

```
Chat Trigger
      ↓
AI Agent
 ├─ OpenRouter Chat Model
 ├─ Simple Memory
 ├─ ATS Keyword Extractor
 ├─ Skill Gap Analyzer
 ├─ Resume Bullet Generator
 ├─ Project Recommendation Engine
 ├─ Interview Question Generator
 ├─ Learning Roadmap Generator
 └─ Salary Insight Tool
      ↓
Respond To Chat
```

---

## 💬 Example Conversations

---

### 🗓️ "Give me a 12 week learning roadmap"

> **Agent Response:**

| Week | Focus Area | Topics | Deliverable |
|---|---|---|---|
| 1-2 | SQL Fundamentals | SELECT, WHERE, JOINs, GROUP BY, subqueries, CTEs, window functions | Query a real dataset (e.g., Chinook, AdventureWorks) |
| 3-4 | Python for Data Analysis | Pandas, NumPy, data cleaning, EDA, visualization (Matplotlib/Seaborn) | Jupyter notebook with full EDA on Kaggle dataset |
| 5-6 | Excel & Spreadsheets | PivotTables, VLOOKUP/XLOOKUP, Power Query, dashboards, advanced formulas | Interactive dashboard in Excel |
| 7-8 | Data Visualization (Power BI / Tableau) | Data modeling, DAX/calculated fields, storytelling, publishing | 3-page published dashboard with filters & drill-through |
| 9 | Statistics & A/B Testing | Descriptive/inferential stats, hypothesis testing, confidence intervals, p-values | A/B test analysis report with statistical rigor |
| 10 | Machine Learning Basics | Regression, classification, clustering, model evaluation, scikit-learn | End-to-end ML project (predict churn / sales) |
| 11 | Portfolio Project | Customer Segmentation, Sales Forecasting, Churn Analysis, Marketing Attribution | Polished GitHub repo + 1-page case study |
| 12 | Interview Prep & Soft Skills | SQL whiteboarding, case studies, behavioral (STAR), salary negotiation | Mock interview + tailored resume |

> 💡 **Pro Tip:** Spend 15-20 hrs/week. Document everything on GitHub. Write 1 LinkedIn post/week about what you learned.

---

### 💰 "What salary can I expect as an entry level data analyst in India?"

> **Agent Response:**

| Percentile | Annual CTC (₹) | Monthly In-Hand (est.) | Top Locations |
|---|---|---|---|
| 10th (Low) | ₹3.5 – 4.5 LPA | ₹25k – 32k | Tier-2 cities, non-tech companies |
| 25th | ₹4.5 – 6 LPA | ₹32k – 42k | Bangalore, Pune, Hyderabad (startups) |
| 50th (Median) | ₹6 – 8.5 LPA | ₹42k – 58k | Bangalore, Mumbai, Delhi NCR, Hyderabad |
| 75th | ₹8.5 – 12 LPA | ₹58k – 80k | Top product companies, fintech, consulting |
| 90th (High) | ₹12 – 18+ LPA | ₹80k – 1.1L+ | FAANG, quant firms, high-growth unicorns |

**Key Salary Drivers:**

| Factor | Impact on Offer |
|---|---|
| Location | Bangalore/Mumbai pay 20-35% premium over Tier-2 |
| Company Type | Product > Consulting > Services > Captive/IT |
| Stack Mastery | SQL + Python + Tableau/Power BI = baseline; +ML/Cloud = premium |
| Domain | Fintech, E-commerce, SaaS pay more than traditional IT |
| Certifications | Google Data Analytics, Microsoft PL-300, AWS add ~5-10% |
| Internships/Projects | 2+ real projects + 1 internship can push you to 75th percentile |

> 💡 **Negotiation Baseline:** Ask for ₹7-9 LPA if you have a strong portfolio + SQL/Python fluency in Bangalore/Mumbai.

---

### 🎯 "Generate interview questions for a data analyst role"

> **Agent Response:**

**SQL (Most Tested)**

| Difficulty | Question | What They're Testing |
|---|---|---|
| Easy | Write a query to find the 2nd highest salary per department. | Window functions (ROW_NUMBER, RANK) |
| Easy | Difference between INNER JOIN vs LEFT JOIN vs FULL OUTER JOIN. | Join logic & null handling |
| Medium | Find customers who ordered in 3 consecutive months. | LAG/LEAD, date arithmetic, gaps-and-islands |
| Medium | Calculate 7-day rolling average of daily revenue per product. | Window frames (ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) |
| Hard | Detect fraud: users with >5 failed logins in 10 minutes. | Complex time-window logic, self-joins or window functions |
| Hard | Optimize a slow query: SELECT * FROM orders JOIN customers... | Indexing, execution plans, partitioning, query tuning |

**Python / Pandas**

| Difficulty | Question |
|---|---|
| Easy | How do you handle missing values in a DataFrame? Show 3 methods. |
| Easy | Difference between apply(), map(), applymap() and vectorized operations. |
| Medium | Given a messy CSV with mixed date formats, write code to parse and standardize. |
| Hard | Optimize a Pandas pipeline processing 50M rows — memory & speed strategies. |

**Business Case / Product Sense**

| Difficulty | Question |
|---|---|
| Easy | DAU dropped 15% week-over-week. How do you investigate? |
| Medium | Netflix wants to reduce churn. What metrics would you track? |
| Hard | Design a metric to measure 'search relevance' for an e-commerce platform. |

**Behavioral (STAR Format)**

| Question | STAR Framework Hint |
|---|---|
| Tell me about a time you found an insight that changed a decision. | S: Stale dashboard → T: Automate + find anomaly → A: Built alert → R: Saved ₹20L/quarter |
| Describe a project with messy data. How did you clean it? | S: 50 CSV files → T: Unify → A: Python ETL + validation → R: 90% time saved |
| How do you handle conflicting stakeholder requests? | S: Marketing vs Finance → A: RICE scoring + data → R: Aligned on single source of truth |

---

## 🚀 How to Import & Run

1. Clone this repo
2. Open [n8n](https://n8n.io) (cloud trial or self-hosted)
3. Import `da_career_agent_fixed.json`
4. Add your **OpenRouter** or **OpenAI** API key to the Chat Model node
5. Click **Save** → **Publish** → open the chat and start asking!

---

## 📌 Try These Prompts

- `"Give me a 12 week learning roadmap"`
- `"What salary can I expect as an entry level data analyst in India?"`
- `"Generate interview questions for a data analyst role"`
- `"Recommend 5 portfolio projects for a fresher"`
- `"Analyze my skills against this job description: [paste JD]"`
- `"Convert my experience into ATS-optimized resume bullets"`

---


MIT
