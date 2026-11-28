# HR Analytics Dashboard | Power BI

![Dashboard](images/dashboard.png)

## 📌 Project Overview
This project analyses **1,470 employees** to understand why people leave and what the workforce looks like. The interactive Power BI dashboard tracks headcount, attrition and demographics, and shows which groups are at the highest risk of leaving.

## 🎯 Objectives
- Measure overall attrition and workforce profile
- Find the departments, roles, age groups and pay bands with the highest attrition
- Test how overtime, satisfaction, experience and promotion relate to leaving
- Recommend practical retention actions

## 📂 Dataset
- **Records:** 1,470 unique employees, 38 columns (Age, AgeGroup, Attrition, Department, JobRole, SalarySlab, MonthlyIncome, OverTime, JobSatisfaction, TotalWorkingYears, and more)
- **Data cleaning:** removed 10 duplicate employee records (1,480 → 1,470), corrected the `TravelRarely` typo to `Travel_Rarely`, and noted 57 blanks in `YearsWithCurrManager`

## 🛠️ Tools
Power BI Desktop · DAX · Power Query · Excel

## 📊 Key Metrics
| Metric | Value |
|---|---|
| Total Employees | 1,470 |
| Active Employees | 1,233 |
| Employees Who Left | 237 |
| **Attrition Rate** | **16.1%** |
| Average Age | 36.9 years |
| Average Experience | 11.3 years |

## 🔍 Detailed Analysis

### 1. Department
| Department | Employees | Leavers | Attrition % |
|---|---|---|---|
| Sales | 446 | 92 | **20.6%** |
| Human Resources | 63 | 12 | 19.0% |
| Research & Development | 961 | 133 | 13.8% |

R&D has the most leavers (56% of all attrition) simply because it is the biggest department. **Sales has the highest rate**, so rate and count tell different stories.

### 2. Age Group
| Age Group | Employees | Attrition % |
|---|---|---|
| 18-25 | 123 | **35.8%** |
| 26-35 | 606 | 19.1% |
| 36-45 | 468 | 9.2% |
| 46-55 | 226 | 11.5% |
| 55+ | 47 | 17.0% |

Young employees leave the most. The 26-35 group holds almost half (49%) of all leavers because it is the largest group.

### 3. Salary Slab
| Salary Slab | Employees | Attrition % |
|---|---|---|
| Up to 5k | 749 | **21.8%** |
| 5k-10k | 440 | 11.1% |
| 10k-15k | 148 | 13.5% |
| 15k+ | 133 | **3.8%** |

The lowest slab holds **69% of all leavers**. Leavers earn about **₹4,787** a month on average, against **₹6,833** for stayers, roughly 30% less.

### 4. Job Role
| Job Role | Attrition % |
|---|---|
| Sales Representative | **39.8%** |
| Laboratory Technician | 23.9% |
| Human Resources | 23.1% |
| Sales Executive | 17.5% |
| Research Scientist | 16.1% |
| Healthcare Representative / Manufacturing Director | 6.9% |
| Manager | 4.9% |
| Research Director | 2.5% |

Sales Representatives are the highest-risk role by a wide margin. Senior roles rarely leave.

### 5. Overtime (strongest single driver)
| Overtime | Employees | Attrition % |
|---|---|---|
| Yes | 416 | **30.5%** |
| No | 1,054 | 10.4% |

Employees working overtime are **about 3 times** more likely to leave. The effect is strongest for Sales Representatives (66.7% with overtime) and Laboratory Technicians (50.0%).

### 6. Job Satisfaction and Work-Life Balance
- Job satisfaction 1 (lowest): **22.8%** attrition, against **11.3%** at level 4.
- Work-life balance 1 (poorest): **31.2%** attrition, the highest of any level.
- Environment satisfaction 1: 25.4%, against about 13.5% at levels 3-4.

### 7. Experience and Tenure
| Total Working Years | Attrition % |
|---|---|
| 0-2 | **43.9%** |
| 3-5 | 19.2% |
| 6-10 | 15.0% |
| 11-20 | 11.5% |
| 20+ | 7.7% |

Employees in their **first year at the company** leave at **34.9%**, falling to 8.1% after 10 years.

### 8. Other Drivers
- **Marital status:** single employees leave at 25.5%, against 12.5% for married and 10.1% for divorced.
- **Job level:** level 1 leaves at 26.3% and holds 60% of all leavers.
- **Stock options:** employees with no stock options leave at 24.4%, against 9.4% with level 1.
- **Business travel:** frequent travellers leave at 24.9%, against 15.1% for rare travellers.
- **Gender:** male 17.0% and female 14.8%, a small gap.
- **Pay rises:** the average hike is almost identical for leavers and stayers (15.1% vs 15.2%), so rises alone are not keeping people.

## 💡 Key Insights
1. Overall attrition is **16.1%** (237 of 1,470 employees).
2. **Overtime is the biggest warning sign**: 30.5% attrition vs 10.4%.
3. The typical leaver is **young, single, low-paid and early-career**: under 30, in the up-to-5k slab, at job level 1, with under 3 years of experience.
4. **Sales Representatives (39.8%)** and **Laboratory Technicians (23.9%)** are the highest-risk roles.
5. **Sales** has the highest department rate (20.6%), even though R&D has the most leavers.
6. The first year at the company is the highest-risk period.

## ✅ Recommendations
- **Cap and monitor overtime**, starting with Sales and Laboratory Technician teams.
- **Review pay for entry-level and up-to-5k employees** and for Sales Representatives.
- **Strengthen onboarding and mentoring** in the first 12 months.
- **Offer stock options or retention bonuses** to junior staff, since those with none leave at 24.4%.
- **Act on low job satisfaction and work-life balance scores** with surveys and follow-up.
- **Set promotion paths** for level 1 employees.
- **Track attrition rate, not just count,** by department and role every month.


