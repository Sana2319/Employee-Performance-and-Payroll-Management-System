
# AI-Powered Employee Performance and Payroll Management System

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![VBA](https://img.shields.io/badge/VBA-Automation-512BD4?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Analytics](https://img.shields.io/badge/Data-Analytics-orange?style=for-the-badge)

## 📌 Project Overview

The **AI-Powered Employee Payroll Management System** is an interactive Excel-based analytics solution designed to simplify payroll management, workforce monitoring and HR decision-making.

The project combines traditional Excel analytics with Artificial Intelligence through the Google Gemini API, allowing users to interact with employee payroll data using natural-language questions.

It transforms employee records into meaningful business insights through interactive dashboards, automated calculations, data visualisation and AI-powered analysis.

---

## 🎯 Project Objectives

- Automate employee payroll analysis.
- Monitor workforce performance and attendance.
- Analyse departmental payroll expenses.
- Track employee bonuses, deductions and overtime.
- Transform raw data into actionable business insights.
- Enable natural-language interaction with payroll data.
- Reduce dependency on manual reporting and calculations.

---

## 🚀 Key Features

| Feature | Description |
|---|---|
| Payroll Management | Analysis of monthly, gross and net salaries |
| HR Dashboard | Interactive workforce and payroll visualisation |
| Data Cleaning | Structured and standardised employee records |
| Department Analysis | Department-wise payroll and workforce comparison |
| Attendance Tracking | Working days, present days and leave analysis |
| Performance Analysis | Employee performance score evaluation |
| Overtime Analysis | Employee and departmental overtime tracking |
| Bonus & Deductions | Analysis of additional payments and deductions |
| AI Chatbot | Natural-language interaction with payroll data |
| VBA Automation | Automated API requests and chatbot operations |
| Chat History | Automatic storage of questions and AI responses |

---

## 🤖 AI-Powered Payroll Chatbot

The project integrates Google Gemini AI directly into Microsoft Excel using VBA and REST API communication.

Unlike traditional Excel dashboards, users can ask questions in natural language without manually applying filters, creating formulas or building pivot tables.

### Chatbot Preview

<!-- ![AI Chatbot](screenshots/ai-chatbot.png) -->

### Sample Questions

- Which employee has the highest monthly salary?
- Who are the top five highest-paid employees?
- Which department has the highest payroll expenses?
- Which employee has the highest average performance score?
- How many unique employees are there?
- Which employee has taken the most leaves?
- Compare payroll expenses between different years.
- Which employee has received the highest total bonus?

### AI Chatbot Capabilities

- Individual employee analysis
- Department-wise comparisons
- Salary and compensation analysis
- Attendance and leave analysis
- Workforce performance insights
- Month-wise and year-wise comparisons
- Natural-language business reporting

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Raw Employee Data] --> B[Data Cleaning]
    B --> C[Cleaned Employee Dataset]
    C --> D[Payroll Calculations]
    D --> E[KPI Metrics]
    E --> F[Interactive Dashboard]
    C --> G[VBA Automation]
    H[User Question] --> G
    G --> I[Google Gemini API]
    I --> J[AI Generated Response]
    J --> K[Excel Chatbot Interface]
    K --> L[Chat History]
```

---

## 📂 Dataset Structure

The employee payroll dataset includes the following attributes:

| Category | Data Fields |
|---|---|
| Employee Information | Employee ID, Employee Name |
| Organisation | Department, Location, Job Role |
| Employment | Joining Date |
| Time Period | Month, Year |
| Attendance | Working Days, Present Days, Leave Days |
| Compensation | Monthly Salary, Gross Salary, Net Salary |
| Additional Payments | Bonus, Overtime Hours |
| Deductions | Salary Deduction |
| Performance | Performance Score |
| Cleaned Attributes | Cleaned Department, Cleaned Location |

Each record represents an employee's monthly payroll information.

---

## 📈 Key Performance Indicators

| KPI | Business Purpose |
|---|---|
| Total Employees | Workforce size monitoring |
| Total Gross Payroll | Overall compensation expenditure |
| Total Net Payroll | Employee take-home compensation |
| Total Bonus | Additional compensation monitoring |
| Total Deductions | Payroll deduction analysis |
| Attendance Rate | Workforce attendance evaluation |
| Total Leave Days | Employee absenteeism analysis |
| Total Overtime | Additional working hours monitoring |
| Average Performance | Workforce performance evaluation |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Excel | Data management and analysis |
| VBA | Automation and API integration |
| Google Gemini API | Artificial Intelligence |
| REST API | Communication with Gemini |
| JSON | API request and response handling |
| Pivot Tables | Data summarisation |
| Excel Charts | Data visualisation |
| Excel Formulas | Payroll and KPI calculations |
| GitHub | Project documentation and distribution |

---

## 📸 Project Screenshots

### 1. Employee Payroll Dashboard

<!-- ![Dashboard](screenshots/dashboard.png) -->

### 2. Cleaned Employee Dataset

<!-- ![Cleaned Data](screenshots/cleaned-data.png) -->

### 3. KPI Analysis

<!-- ![KPI Analysis](screenshots/kpi-analysis.png) -->

### 4. AI Chatbot Interface

<!-- ![Chatbot Interface](screenshots/ai-chatbot.png) -->

### 5. AI-Generated Payroll Insights

<!-- ![AI Response](screenshots/ai-response.png) -->

---

## 📥 Installation and Setup

### Prerequisites

- Microsoft Excel Desktop for Windows
- VBA macro support
- Active internet connection
- Google Gemini API key

### Step 1: Download the Project

Download the following file from this repository:

**Employee_Payroll_Presentation.xlsm**

### Step 2: Open the Workbook

Open the downloaded file using Microsoft Excel Desktop.

Review the VBA code and enable macros.

If Windows blocks macros in the downloaded file:

1. Right-click the downloaded Excel file.
2. Select Properties.
3. Select Unblock, if available.
4. Click Apply and reopen the workbook.

### Step 3: Generate a Gemini API Key

Visit:

https://aistudio.google.com/apikey

Generate your personal Gemini API key.

### Step 4: Configure the API Key

Choose either of the following methods.

#### Method 1: Excel Configuration

1. Navigate to the `AI_Chatbot` worksheet.
2. Enter your Gemini API key in cell `B3`.
3. Confirm the Gemini model configured in cell `B4`.

#### Method 2: Windows Environment Variable (Recommended)

1. Open Windows Environment Variables.
2. Create a new user variable.
3. Enter the variable name:

   `GEMINI_API_KEY`

4. Set your personal API key as its value.
5. Completely restart Microsoft Excel.

### Step 5: Start Using the Chatbot

1. Navigate to the `AI_Chatbot` worksheet.
2. Enter your question in cell `B6`.
3. Click **Ask Gemini**.
4. View the generated response in cell `B9`.

---

## 🔐 Security and Privacy

- The Gemini API key is not included in the public repository.
- Users must configure their own API credentials.
- Windows environment variables are recommended to avoid storing credentials inside the workbook.
- Never commit personal API keys to GitHub.
- Employee-level information is transmitted to Gemini when a question is submitted.
- Use only synthetic or appropriately authorised employee data.
- API usage is subject to Google's applicable pricing, quotas and terms.

---

## 💼 Business Use Cases

This project demonstrates potential applications in:

- Human Resource Management
- Payroll Management
- Workforce Analytics
- Business Intelligence
- Financial Reporting
- Employee Performance Monitoring
- Management Decision Support
- AI-Assisted Business Analytics

---

## 🔮 Future Enhancements

- Automated monthly payroll reports
- Predictive workforce analytics
- Employee attrition prediction
- Payroll anomaly detection
- Role-based access control
- Automated PDF report generation
- Advanced AI-powered recommendations
- Local calculation engine for improved numerical accuracy
- Power BI dashboard integration
- Database connectivity

---

## 📚 Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis
- Business Intelligence
- Dashboard Development
- HR and Payroll Analytics
- Advanced Microsoft Excel
- VBA Programming
- REST API Integration
- Artificial Intelligence Integration
- Prompt Engineering
- Business Process Automation
- Data Visualisation
- Technical Documentation

---

## ⭐ Support

If you find this project useful, consider giving the repository a star.

---

**Built with Microsoft Excel, VBA and Google Gemini AI.**
