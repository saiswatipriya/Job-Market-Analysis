# Job Market Analysis Dashboard & Insights

A data analytics project that transforms raw, unstructured job board data into an interactive business intelligence asset. This project utilizes a hybrid pipeline: **Python** for data engineering and regex-based text mining, and **Excel** for relational data modeling, pivot architectures, and interactive dashboard design.

---

## Project Structure

The repository is organized as follows:

```text
├── Job_Market_Analysis_Data.ipynb     # Google Colab notebook containing the Python ETL pipeline
├── Job_Market_Analysis_Data.xlsx      # Master workbook featuring the interactive Excel Dashboard 
├── dashboard.pdf                      # Stills/PDF export of the finalized visual dashboard
└── data_after_processing_python/
    └── Job_Market_Analysis_Data.xlsx  # Raw, untouched data immediately after Python export
```

---

## Project Workflow & Core Steps
To complete this project, the following structured pipeline was executed:
1. Data Acquisition: Sourced a comprehensive Glassdoor job listings dataset containing 2,253 distinct data professional roles.
2. Algorithmic Cleaning (Python): Developed text-parsing scripts to strip out formatting artifacts, isolate geographical data (City/State), and normalize messy string-based compensation windows into numerical values.
3. Keyword Mining: Automated text extraction within the long-form job descriptions to dynamically flag and tally targeted technical competencies.
4. Relational Assembly (Excel): Constructed robust formula-based joins using VLOOKUP to seamlessly blend the newly extracted text matrices with the main operational table.
5. Pivot Segmentation: Aggregated the structured records across categorical attributes to isolate top hiring sectors, track market maturity trends, and map average salaries against specific skill proficiencies.
6. Interface Engineering: Converted the backend tables into a functional, grid-free visual dashboard, unifying disparate charts through integrated master filter controls (Slicers).

---

## Tech Stack & Workflow Details

**Phase 1: Data Engineering (Python & Google Colab)**

* Libraries Used: pandas, numpy, openpyxl, re (Regular Expressions)
* ETL Actions:
- Cleaned string-based salary estimates (e.g., "$37K-$66K") and normalized them into standard numeric averages.
- Extracted company ratings embedded within text blocks.
- Developed a text-parsing loop utilizing Regex word boundaries (\b) to scan thousands of long-form job descriptions for critical tools (SQL, Python, Tableau, etc.).
- Structured the output into a normalized long-format table optimized for relational data modeling.

**Phase 2: Analytics & Dashboarding (Excel 2019 Mac)**

* Cross-Sheet Mapping: Developed VLOOKUP relational logic to join dimension tables and fact tables across sheets without standard Power Pivot Data Model dependencies.
* Aggregations: Designed multi-variable Pivot Tables to isolate top hiring sectors, track market maturity trends, and map average salaries against specific skill proficiencies.
* UI/UX Design: Formatted a seamless, grid-free canvas complete with summary KPI cards, consistent custom color palettes, and global interactive Slicers for real-time market filtering.

---

## Key Market Insights Summary
1. The Skill Gap: SQL is the undisputed baseline market entry requirement, outstripping alternative technical skills by a 2:1 margin. However, tool frequency does not equate to premium pay.
2. The Salary Premium: Niche data processing tools and core development languages like Spark and Python command the highest market average salaries ($75,711 and $74,632), outperforming standard corporate tools.
3. The Target Ecosystem: Over 90% of open positions reside within legacy corporates and modern tech-expansion organizations founded between 1980 and 2015. Recent startups (post-2015) account for a negligible share of active hiring volume.

---

## How to Interact with this Project
1. Review the Code: Open `Job_Market_Analysis_Data.ipynb` to inspect the clean data manipulation, column logic, and text parsing algorithms.
2. Explore the Data: Open `Job_Market_Analysis_Data.xlsx`. Head to the Dashboard tab and use the interactive State or Sector slicers to dynamically filter the charts and matrix heatmap in real-time.
3. Quick View: If you do not have Excel installed, open `dashboard.pdf` for a direct look at the final visual dashboard architecture.