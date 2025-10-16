# Students-interest-in-education
Understanding the Decline in Student’s Interest in Education

#  Student Motivation and Educational Engagement Research Report

## 1. Problem Statement
In recent years, many students have shown a declining interest in education, which has negatively impacted their academic performance and future opportunities.  
Factors such as ineffective teaching methods, poor learning environments, lack of parental/peer support, financial barriers, and limited access to resources contribute to this issue.  

Without targeted interventions, the trend may continue to grow, leading to reduced student engagement, lower academic outcomes, and broader societal challenges such as unemployment and reduced innovation.

---

## 2. Research Questions
1. What are the main factors contributing to the decline in students’ interest in education?  
2. How do demographic variables (age, gender, education level) influence student motivation and academic performance?  
3. What is the relationship between learning environments (teaching style, facilities, peer influence) and student engagement?  
4. To what extent do personal and external challenges (financial stress, lack of resources, mental health) affect study habits and motivation?  
5. What strategies or interventions do students believe would improve their interest and performance in education?

---

## 3. Project Objective
The objective of this project is to collect, analyze, and interpret data on students’ learning experiences and motivation to uncover the key factors contributing to the decline in educational interest.

### Goals:
- Understand root causes of declining student interest in education.  
- Measure the impact of environmental, social, and personal factors on performance.  
- Provide actionable recommendations for schools, educators, and policymakers.  
- Develop evidence-based interventions such as:
  - Mentorship programs  
  - Digital learning platforms  
  - Improved school facilities  

---

## 4. Tools Used
| Tool | Purpose |
|------|----------|
| **Google Forms** | Data Collection |
| **Microsoft Excel** | Data Cleaning |
| **SQL** | Data Analysis |
| **Power BI** | Visualization and Insights |

---

## 5. Methodology and Data Collection

### 5.1 Data Source
A structured Google Survey Form was distributed online among students across various educational levels. The questionnaire covered demographics, study habits, financial challenges, learning preferences, mentorship, and mental health.

### 5.2 Survey Instrument
Captured six key domains:
1. **Demographics** – Age, Gender, Education Level  
2. **Academic Outcome** – Current Grade, Study Hours  
3. **Learning Environment** – Teaching clarity, peer support, resource adequacy  
4. **Personal/External Challenges** – Financial stress, mental health, access to resources  
5. **Motivation** – General interest level (Scale: 1–5)  
6. **Interventions** – Desired mentorship, stress services, and open feedback  

### 5.3 Data Collection Summary
- **Target Audience:** High School, Undergraduate, and Graduate students  
- **Distribution:** Social media & WhatsApp  
- **Sample Size:** 41 responses  
- **Collection Period:** Oct 1–2, 2025  

### 5.4 Data Cleaning Steps (Excel)
| Step | Action | Rationale |
|------|---------|-----------|
| 1 | Checked for missing values | Ensured no nulls interfered with averages |
| 2 | Removed Naira symbols | Standardized for SQL import |
| 3 | Converted multi-select to binary columns | Allowed SUM aggregation |
| 4 | Standardized Likert scales | For accurate AVG() in SQL |
| 5 | Renamed columns (snake_case) | Improved SQL readability |

---

## 6. Data Analysis (SQL and Statistics)

### 6.1 Key Metrics
- **AVG()** → Central tendency for motivation  
- **COUNT() / SUM()** → Demographic counts and ranking factors  
- **GROUP BY** → Demographic comparisons  
- **CASE WHEN** → Encoded categorical responses numerically  

### 6.2 Query Logic Summary
| RQ | SQL Logic | Purpose |
|----|------------|----------|
| RQ1 | `SUM(challenge_factor) / COUNT(*)` | Rank top 5 barriers |
| RQ2 | `AVG(motivation_level) GROUP BY education_level, gender` | Compare demographics |
| RQ3/4 | `AVG(motivation_level) GROUP BY challenges_teaching` | Correlate environment with motivation |
| RQ5 | `COUNT(mentorship_helpfulness)` | Measure demand for support |

---

## 7. Key Findings and Recommendations

### 7.1 Summary Insights
1. **Extracurricular Interest:** Moderate engagement; low awareness.  
2. **Career Goals:** Majority clear about goals, minority need mentorship.  
3. **Study Duration:** Low (0–5 hrs weekly) → low motivation.  
4. **Mental Health by Gender:** Males report higher struggles.  
5. **Parental Communication:** Weak → emotional disconnect.  
6. **Preferred Learning:** 52% physical, 48% digital → hybrid needed.  
7. **Financial Challenges:** Heaviest among undergraduates.  
8. **Mentorship:** Strong positive effect on motivation.  
9. **Challenges by Age:** 21–28 age group struggles more.  
10. **Influence Pressure:** Higher among young females (13–20).  

---

### 7.1.1 RQ1: Primary Drivers of Decline
- **Top 3:** Financial stress, Teaching style, and School resources  
- **Mental Health:** Close secondary factor  
- **Peer Influence:** Minimal contribution  

### 7.1.2 RQ2: Demographics Influence
- Undergraduates show higher motivation than others.  
- Gender and age have minimal influence → universal solutions preferred.  

### 7.1.3 RQ3–RQ4: Relationship Analysis
| Factor | Strength | Finding | Implication |
|---------|-----------|----------|--------------|
| Facilities | Positive | Better facilities = better engagement | Invest in infrastructure |
| Financial Stress | Moderate | Affects motivation but not grades | Risk of burnout |
| Resource Access | Strong Positive | High motivation when resources available | Address resource gaps |
| Teaching Style | Weak Positive | Needs improvement | Innovate pedagogy |
| Parental Support | Average | Moderate influence | Encourage family engagement |
| Mental Health | Average | Ongoing challenge | Require consistent support |

### 7.1.4 RQ5: Student Demand for Interventions
- **Mental Health Services:** 82.93% would use if available  
- **Mentorship:** 46.34% believe it’s highly helpful  

---

## 7.2 Recommendations

| Category | Action | Data Justification |
|-----------|---------|--------------------|
| **Welfare & Financial** | Introduce financial aid and subsidies | Financial stress = top barrier |
| **Support Systems** | Provide mental health & mentorship services | High student demand |
| **Learning Environment** | Upgrade teaching methods and facilities | Directly linked to engagement |

---

## 8. Deliverables
-  Cleaned Dataset (CSV)  
-  SQL Queries  
- Power BI Dashboard  
-  Full Report  
-  Presentation (10 slides)

---

## 9. Conclusion
This project provides a **data-driven view** of declining student motivation.  
Key challenges include financial stress, poor mentorship access, weak parental involvement, and mental health concerns.  

Implementing targeted interventions—such as **mentorship programs, hybrid learning models, and financial/emotional support**—will promote a more engaging, inclusive, and supportive learning environment.

---

## 10. Challenges
1. Short data collection period → small sample size.  
2. Limited participation from secondary school students → skew toward higher education data.  

---

*Author: [Olagbuyiro kehinde faith]*  
*Date: October 2025*  

