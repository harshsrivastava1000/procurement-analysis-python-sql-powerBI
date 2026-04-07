# Procurement Analysis | Supplier, Pricing & Inventory Insights

_Analyzing procurement data to understand supplier contribution, pricing efficiency, and inventory behavior to support cost optimization and operational decisions using Python, SQL, and data visualization tools._

---

## Table of Contents
- <a href="#overview">Overview</a>  
- <a href="#business-problem">Business Problem</a>  
- <a href="#dataset">Dataset</a>  
- <a href="#tools--technologies">Tools & Technologies</a>  
- <a href="#project-structure">Project Structure</a>  
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>  
- <a href="#exploratory-data-analysis-eda">Exploratory Data Analysis (EDA)</a>  
- <a href="#research-questions">Research Questions</a>  
- <a href="#hypothesis">Hypothesis</a>  
- <a href="#key-insights">Key Insights</a>  
- <a href="#dashboard">Dashboard</a>  
- <a href="#how-to-run-this-project">How to Run This Project</a>  
- <a href="#final-recommendations">Final Recommendations</a>  
- <a href="#author--contact">Author & Contact</a>  

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

This project analyzes procurement and supply chain data to uncover patterns in supplier performance, pricing strategies, and inventory efficiency. The goal is to generate insights that help optimize purchasing decisions, reduce costs, and improve overall profitability.

---

<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

Inefficient procurement strategies and over-dependence on a few suppliers can lead to increased costs, inventory inefficiencies, and supply chain risks. This project aims to:

- Top Vendors by Sales & Purchase Contribution  
- Profit Margin Comparison: High vs. Low-Performing Vendors
- Impact of Bulk Purchasing on Cost Savings
- Identifying Vendors with Low Inventory Turnover
- Brands for Promotional or Pricing Adjustments

---

<h2><a class="anchor" id="dataset"></a>Dataset</h2>

The dataset includes:

- Begin Inventory  
- End Inventory  
- Purchases  
- Purchase Prices  
- Sales  
- Vendor Invoice  
- Vendor Sales Summary  

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Python (Pandas, NumPy)  
- Matplotlib & Seaborn  
- SQL (CTEs, Joins, Aggregations)  
- Jupyter Notebook
- Power BI(Visualisation)  
- GitHub  

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

- procurement-analysis/
- data/
- notebooks/Exploratory Data Analysis.ipynb
- notebooks/Vendor Performance Analysis.ipynb
- images/
- ProcurementAnalysisReport.docx
- README.md

---

<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- Handling missing values  
- Removing outliers  
- Filtering inconsistent data:
  - Gross Profit ≤ 0  
  - Profit Margin ≤ 0  
  - Total Sales Quantity = 0  
- Feature engineering:
  - Unit Purchase Price  
  - Profit Margin  
  - Stock Turnover  
  - Order Size categories  

---

<h2><a class="anchor" id="exploratory-data-analysis-eda"></a>Exploratory Data Analysis (EDA)</h2>

- Supplier contribution (Pareto analysis)  
- Purchase vs sales relationship  
- Profit margin distribution  
- Freight cost variability  
- Inventory turnover patterns  

---

<h2><a class="anchor" id="research-questions"></a>Research Questions</h2>

1. Which suppliers contribute most to procurement costs?  
2. How does bulk purchasing impact unit cost?  
3. Are pricing strategies affecting profitability?  
4. How efficient is inventory turnover?  
5. What differentiates high-performing and low-performing suppliers?  

---

<h2><a class="anchor" id="hypothesis"></a>Hypothesis</h2>

1. Bulk purchasing reduces unit cost significantly  
2. Procurement is highly concentrated among a few vendors  
3. Inventory turnover is directly linked to sales efficiency  

---

<h2><a class="anchor" id="key-insights"></a>Key Insights</h2>

- Top 10 suppliers contribute ~65% of total purchases, indicating dependency risk  
- Bulk purchasing reduces unit cost by ~72%  
- Some products show zero sales, indicating inventory inefficiencies  
- Freight costs vary significantly, suggesting logistics inefficiencies  
- Low-performing suppliers have higher margins but lower sales  

---

<h2><a class="anchor" id="dashboard"></a>Dashboard</h2>

- Dashboard will show:
  - Supplier Contribution (Pareto Analysis)  
  - Purchase vs Sales Trends  
  - Profit Margin Comparison  
  - Inventory Turnover Insights  
  - Cost & Pricing Analysis  

![Procurement Dashboard](images/dashboard.png)

---

<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository  
git clone https://github.com/harshsrivastava1000/procurement-analysis-python-sql-powerBI.git  

2. Install dependencies  
pip install pandas numpy matplotlib seaborn scipy  

3. Open Jupyter Notebook  

4. Run the notebooks  

---

<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Optimize pricing for low-sales, high-margin brands
- Diversify vendors to reduce dependency risk
- Use bulk purchasing to lower costs
- Clear or reduce slow-moving inventory
- Improve marketing for low-performing suppliers.
- Enhance profitability and operational efficiency. 

---

<h2><a class="anchor" id="author--contact"></a>Author & Contact</a></h2>

**Harsh Srivastava**  
- Data Analyst  
- GitHub: https://github.com/harshsrivastava1000  
- Linkedin: https://linkedin.com/in/harshsrivastava993 
