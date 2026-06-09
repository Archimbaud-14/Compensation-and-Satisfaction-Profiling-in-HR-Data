# 📝 Note: Compensation and Satisfaction Profiling in HR Data

## Methodology

### 1. Data Loading
- Loaded `WA_Fn-UseC_-HR-Employee-Attrition.csv`: 1470 employees.
- Focused on median statistics for compensation to prevent outlier distortion.

## Key Findings
| Metric | Insight |
|--------|---------|
| Income | R&D has the highest median income ($5420), followed by Sales ($4975). |
| Correlation | Income and JobLevel are highly correlated (0.95). |
| Satisfaction | Years at company has virtually no correlation with job satisfaction (0.03). |

## 💡 4 Compensation & Benefits Insights
1. **Salary Progression is Level-Driven:** With a 0.95 correlation between JobLevel and MonthlyIncome, compensation is strictly hierarchical rather than tenure-based.
2. **Tenure Doesn't Equal Happiness:** The lack of correlation between YearsAtCompany and JobSatisfaction means long-term employees aren't necessarily happier.
3. **Overtime Impact:** Overtime has a minor but negative impact on both JobSatisfaction and WorkLifeBalance.
4. **WLB Normalcy:** The vast majority of the company falls into WorkLifeBalance level 3, showing a generally healthy baseline.

## Technical Stack
- **Python 3.13**: pandas, matplotlib, seaborn
*Analysis completed June 2026*
