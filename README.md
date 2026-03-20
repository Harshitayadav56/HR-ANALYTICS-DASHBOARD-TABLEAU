# 📊 HR Analytics Dashboard (Tableau)

## 🔍 Project Overview
This project presents an interactive HR Analytics Dashboard built using Tableau to analyze employee data and uncover insights related to attrition, workforce distribution, and job satisfaction.

The dashboard is designed to help understand patterns in employee behavior and support better HR decision-making.

## 🎯 Objective
Analyze employee attrition trends  
Identify key factors affecting employee retention  
Provide insights for improving workforce management  

## 🛠 Tools Used
Tableau Public  

## 📂 Dataset
HR Analytics Dataset (Kaggle)

## ⚙️ Step-by-Step Process
### 1. Data Preparation
Imported HR dataset into Tableau  
Checked for missing values and data consistency  
Converted data types where necessary  

### 2. Data Modeling & Calculated Fields
Created multiple calculated fields to derive meaningful metrics:

**Attrition Count**  
COUNT of employees where Attrition = "Yes"

**Active Employees**  
Total Employees - Attrition Count  

**Attrition Rate (%)**  
(Attrition Count / Total Employees) × 100  

**Age Groups (Bins)**  
Created bins to group employees into age categories  

**Employee Distribution Metrics**  
Used aggregation functions to analyze workforce trends  

👉 These calculated fields helped in building dynamic KPIs and insights.

### 3. Dashboard Design
Designed a comprehensive dashboard including:

📊 KPI Cards (Employee Count, Attrition Count, Attrition Rate, Active Employees, Avg Age)  
📉 Department-wise Attrition (Pie Chart)  
👥 Employee Distribution by Age Group (Histogram)  
😊 Job Satisfaction Rating (Heatmap)  
🎓 Education Field-wise Attrition (Bar Chart)  
⚖️ Attrition by Gender across Age Groups (Donut Charts)  

### 4. Filters & Interactivity
Applied **Education Field as a global filter** across all visualizations  
Enabled users to dynamically explore data based on education background  
Improved dashboard interactivity and usability  

### 5. Insights Derived
Higher attrition observed in the Sales department  
Majority of employees fall within the 25–35 age group  
Job satisfaction varies significantly across roles  
Certain education fields show higher attrition  
Overall attrition rate is approximately 16%  

## 💡 Key Learnings
Building calculated fields for business metrics  
Designing interactive dashboards in Tableau  
Applying filters for better user experience  
Converting raw data into actionable insights  

## 🚀 Future Improvements
- Add predictive analysis for attrition  
- Include salary and experience-based insights  
- Improve dashboard design with advanced visual elements  

## 🤝 Feedback
Feel free to explore the project and share your feedback!
