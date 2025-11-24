# Data Professional Survey - Power BI Dashboard

A Power BI analysis of data professional survey data, providing insights into salaries, job satisfaction, and career trends.

## 📊 Project Overview

Analyzes survey responses from data professionals to uncover:
- Salary distributions across roles and experience levels
- Job satisfaction metrics (6 key factors)
- Career transition patterns into data roles
- Demographic and industry trends

## 🔧 Data Transformation

**Source**: Excel file → Power BI import model

**Key Transformations:**
- Cleaned job titles, countries, and industries by removing parenthetical text
- Extracted programming languages from detailed descriptions
- Processed salary ranges (e.g., "100k-150k" → Average Salary = 125k)
- Handled special cases ("225+" → 225k)
- Removed unnecessary technical columns (Browser, OS, Location data)

## 📈 Data Model

**Main Table**: `Data Professional Survey`
- 24 columns including calculated `Average Salary`
- 6 satisfaction metrics scored 1-10
- Demographic and career information

**Date Table**: `LocalDateTable`
- Automatic date hierarchy (Year → Quarter → Month → Day)
- Connected to survey completion dates
