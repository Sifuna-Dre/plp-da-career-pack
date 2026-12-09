# DATA ANALYST INTERVIEW PREPARATION
**Candidate: Deirdre Sifuna**

## PART 1: TECHNICAL INTERVIEW QUESTIONS AND ANSWERS

### 1. What is data analysis, and why is it important?

**Answer:**

Data analysis is the process of collecting, cleaning, transforming and examining data to identify useful information, patterns and trends.

It is important because it helps organisations make informed decisions, understand customer behaviour, measure performance, identify problems and improve business strategies.

For example, in my PesaPap Growth Analytics project, I analysed transaction data to understand user activity, product performance and acquisition channels.

### 2. What is data cleaning, and why is it necessary?

**Answer:**

Data cleaning is the process of identifying and correcting inaccurate, incomplete, duplicated or inconsistent data.

It is necessary because poor-quality data can produce misleading analysis and incorrect conclusions.

In my PesaPap project, I used Python and pandas to:
- Identify duplicate records.
- Validate user and transaction IDs.
- Handle missing and invalid values.
- Check transaction amounts.
- Exclude transactions dated before user registration.

This helped produce a cleaner dataset for analysis.

### 3. What is the difference between SQL and Python in data analytics?

**Answer:**

SQL is primarily used to retrieve, filter, join and summarise data stored in relational databases.

Python is a programming language that can be used for data cleaning, statistical analysis, automation and visualisation.

In my PesaPap project, I used SQLite and SQL to analyse transaction and user information. I used Python, pandas and Matplotlib for data cleaning, analysis and visualisation.

Both tools complement each other in data analytics.

### 4. What is a KPI, and which KPIs did you use in your project?

**Answer:**

A Key Performance Indicator (KPI) is a measurable value used to evaluate how effectively an organisation is achieving a particular objective.

In my PesaPap project, I analysed:
- Total transaction value.
- Number of valid transactions.
- Number of active users.
- Average transaction value.
- User activity and acquisition performance.

The analysis identified 8,263 valid transactions worth KES 10,956,778 and 2,716 unique transacting users.

These indicators helped explain platform activity and transaction performance within the synthetic dataset.

### 5. What is A/B testing, and how did you use it?

**Answer:**

A/B testing is an experimental method used to compare two versions of a product, feature or experience to determine which performs better against a defined metric.

In my PesaPap project, I compared Group A and Group B using conversion rates.

The results were:
- Group A conversion rate: approximately 10.46%.
- Group B conversion rate: approximately 13.81%.
- Absolute improvement: approximately 3.34 percentage points.
- Relative improvement: approximately 31.96%.
- P-value: approximately 0.0052.

Since the p-value was below 0.05, the difference was statistically significant at the 5% level.

I recommended considering a controlled rollout of Group B, subject to operational checks. The dataset was synthetic, so the findings demonstrate analytical methods rather than actual business performance.

---

## PART 2: BEHAVIOURAL INTERVIEW — STAR STORIES

STAR means:
- **S — Situation:** Explain the context.
- **T — Task:** Describe what needed to be achieved.
- **A — Action:** Explain what you personally did.
- **R — Result:** Describe the outcome.

### STAR STORY 1: Solving a data-quality problem

**Question:** Tell me about a time you faced a challenging problem and how you solved it.

**Situation:** During my PesaPap Growth Analytics capstone, I worked with user, transaction and experiment datasets containing 18,000 raw records.

**Task:** I needed to prepare reliable datasets for analysis while identifying invalid, duplicated and inconsistent records.

**Action:** I used Python and pandas to inspect the datasets, validate identifiers, check transaction amounts, remove duplicates and verify transaction dates against user registration dates. I also developed a reusable cleaning function and documented the cleaning process.

**Result:** I produced a cleaned transaction dataset containing 8,263 valid transactions, which I used for SQL analysis, exploratory analysis and dashboard reporting.

### STAR STORY 2: Communicating findings using data

**Question:** Tell me about a project where you used data to provide useful insights.

**Situation:** In my Student Performance EDA project, I worked with student performance data to investigate factors associated with academic outcomes.

**Task:** I needed to identify meaningful patterns and present findings that could support learner-support decisions.

**Action:** I used Python and pandas to analyse attendance and study hours, calculate performance measures and create visualisations. I examined the relationship between study hours and average scores and prepared evidence-based findings and recommendations.

**Result:** The analysis identified a correlation of 0.704 between study hours and average scores. I used the findings to support recommendations for learner support, while recognising that correlation does not establish causation.

---

## PART 3: INTERVIEW TIPS

1. Understand the projects listed on your CV.
2. Be honest about your experience level.
3. Explain your reasoning, not just the tools you used.
4. Practise explaining SQL joins, data cleaning, KPIs and A/B testing.
5. When discussing a project, explain the problem, your approach and the result.
6. Do not claim that synthetic project results represent real company performance.
7. If you do not know an answer, explain what you understand and how you would approach learning it.

## PART 4: PERSONAL INTRODUCTION

**Question: Tell me about yourself.**

My name is Deirdre Sifuna, and I am an aspiring Data Analyst based in Nairobi, Kenya. I have developed practical skills in Python, SQL, data cleaning, exploratory data analysis, statistical analysis and dashboard development through hands-on projects.

I have worked on projects including PesaPap Growth Analytics, where I analysed transaction data and conducted an A/B test, and a Student Performance EDA project, where I investigated factors associated with academic performance.

I also hold Microsoft Azure Fundamentals and Cisco Introduction to Cybersecurity certifications. I am passionate about using data to solve problems and support better decision-making, and I am looking forward to growing my career in data analytics.

---

**Career objective:** To secure an entry-level Data Analyst opportunity where I can apply my technical skills, contribute to data-driven decisions and continue developing professionally.
