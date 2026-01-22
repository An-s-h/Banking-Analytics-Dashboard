# Banking Analytics Dashboard

## 📌 Project Overview

  . The dashboard provides comprehensive analytics on customer demographics, income distribution, loan patterns, deposit trends, and credit behavior to support data-driven decision-making in banking operations.

## 🛠 Tech Stack

- **Power BI** - Interactive dashboard and data visualization
- **Python** - Data analysis and processing
  - Pandas - Data manipulation and analysis
  - NumPy - Numerical computations
  - Matplotlib - Data visualization
  - Seaborn - Statistical data visualization
- **Jupyter Notebook** - Interactive development environment
- **DAX** - Data Analysis Expressions for Power BI measures and calculations

## 📊 Key Features

- **Interactive Power BI Dashboard** with KPIs and drill-down capabilities
- **Python-based Data Cleaning and EDA** - Comprehensive exploratory data analysis
- **DAX Measures** - Advanced business metrics and calculations
- **Dynamic Filters** - Customer segmentation by income, occupation, nationality, and more
- **Multi-dimensional Analysis** - Univariate, bivariate, and correlation analysis
- **Risk Assessment** - Customer risk weighting and classification
- **Financial Performance Metrics** - Loans, deposits, credit card balances, and savings analysis

## 📈 Insights Generated

- **Customer Segmentation** - Identified high-risk customer segments based on income, loan behavior, and credit patterns
- **Transaction Trends** - Analyzed transaction patterns and financial product usage
- **Loan Analysis** - Examined loan distribution and customer borrowing behavior
- **Deposit Analysis** - Evaluated savings and deposit patterns across customer segments
- **Income Distribution** - Segmented customers into Low, Medium, and High income groups
- **Correlation Analysis** - Discovered relationships between income, savings, deposits, and loans
- **Actionable Metrics** - Provided key performance indicators for strategic decision-making

## 📂 Project Structure

```
Banking-Dashboard/
│
├── data/
│   ├── Banking.csv          # Main banking customer dataset
│   └── clients.csv          # Client information dataset
│
├── notebook/
│   └── case_study.ipynb     # Data cleaning and exploratory data analysis
│
├── powerbi/
│   └── Banking Dashboard.pbix  # Power BI interactive dashboard
│
├── screenshots/
│   ├── Home.png             # Home page dashboard screenshot
│   ├── LoanAnalysis.png     # Loan analysis page screenshot
│   ├── DepositAnalysis.png  # Deposit analysis page screenshot
│   ├── Summary.png          # Summary page screenshot
│   └── DrillThrough.png     # Drill-through page screenshot
│
└── README.md                # Project documentation
```

## 📂 Files

- **`notebook/case_study.ipynb`** – Data cleaning, exploratory data analysis, and statistical visualizations
- **`powerbi/Banking Dashboard.pbix`** – Power BI report with interactive dashboards and drill-through pages
- **`data/Banking.csv`** – Main dataset containing customer banking attributes
- **`data/clients.csv`** – Client demographic and profile information

## 🖼️ Dashboard Screenshots

### Home Page
![Home Page Dashboard](screenshots/Home.png)

---

### Loan Analysis
![Loan Analysis Dashboard](screenshots/LoanAnalysis.png)

---

### Deposit Analysis
![Deposit Analysis Dashboard](screenshots/DepositAnalysis.png)

---

### Summary
![Summary Dashboard](screenshots/Summary.png)

---

### Drill-Through Page
![Drill-Through Page](screenshots/DrillThrough.png)

---

## 🔍 Analysis Highlights

### Data Processing
- Income segmentation into Low (<$10K), Medium ($10K-$30K), and High (>$30K) categories
- Comprehensive univariate and bivariate analysis of categorical variables
- Correlation analysis of numerical financial variables
- Data quality checks and descriptive statistics

### Key Metrics Analyzed
- **Estimated Income** - Customer income distribution and segmentation
- **Superannuation Savings** - Retirement savings patterns
- **Credit Card Balance** - Credit utilization analysis
- **Bank Loans** - Loan distribution and customer borrowing behavior
- **Bank Deposits** - Deposit trends and customer savings patterns
- **Checking Accounts** - Account type distribution
- **Business Lending** - Commercial lending analysis

### Customer Attributes
- Branch ID (BRId)
- Gender
- Income Assessment (IAId)
- Credit Card Holdings
- Nationality
- Occupation
- Fee Structure
- Loyalty Classification
- Properties Owned
- Risk Weighting

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Power BI Desktop
- Jupyter Notebook or JupyterLab

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Banking-Dashboard
```

2. Install required Python packages:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the Jupyter Notebook:
```bash
jupyter notebook notebook/case_study.ipynb
```

4. Open Power BI Dashboard:
   - Launch Power BI Desktop
   - Open `powerbi/Banking Dashboard.pbix`

## 📝 Usage

1. **Data Analysis**: Run the Jupyter notebook to perform exploratory data analysis and generate insights
2. **Dashboard Interaction**: Open the Power BI file to explore interactive visualizations
3. **Drill-Down**: Use Power BI's drill-through features to explore detailed customer segments
4. **Filtering**: Apply dynamic filters to analyze specific customer groups or time periods

## 🎯 Business Value

This dashboard enables banking professionals to:
- Identify high-value customer segments
- Assess credit risk and loan performance
- Optimize deposit and savings product offerings
- Make data-driven decisions on customer segmentation
- Monitor key financial performance indicators
- Understand customer behavior patterns

## 📊 Key Findings

- Income is a primary driver of savings and deposits
- High-income users are not risk-averse, often holding significant loans
- Multi-product users represent high lifetime value customers
- Credit behavior is less predictable than savings behavior

---

**Note**: This dashboard is designed for banking analytics and financial data analysis. Ensure compliance with data privacy regulations when working with customer financial information.

