# 🌍 Digital Inequality Analysis

An R Shiny dashboard and data analysis project exploring the global digital divide through **internet access**, **GDP per capita**, and **mobile subscriptions** across countries and continents.

## ✨ Features
- **Interactive Shiny Dashboards (`app.R`, `app 2.R`, `app3.R`):** Explore country-level and regional patterns dynamically, styled with custom CSS (`style.css`).
- **Statistical & Visual Analysis (`Data_analysis.Rmd` / `Data_analysis.html`):** Knitted report covering data exploration, comparisons, and visualizations of digital access disparities.
- **Data Preparation (`process.py`):** Preprocesses and prepares datasets into `combined_data.csv` for analysis and dashboard rendering.

## 📂 Project Structure
- **Shiny Applications:** `app.R`, `app 2.R`, `app3.R`, `style.css`
- **R Markdown & Project:** `Data_analysis.Rmd`, `Data_analysis.html`, `DigitalDivide.Rproj`
- **Data Processing:** `process.py`
- **Datasets:** `combined_data.csv`, `gdp_per_capita.csv`, `internet_users.csv`, `mobile_subscriptions.csv`

## 🛠️ Tools & Technologies
- **Programming & Web:** R, RStudio, R Markdown, Shiny, Python, HTML/CSS
- **Data & Visualization:** `shiny`, `tidyverse` / `dplyr` / `ggplot2`, and Python data processing scripts

## 🚀 How to Run
1. Clone or download the repository and open `DigitalDivide.Rproj` in **RStudio**.
2. Install required R packages if not already installed:
   ```r
   install.packages(c("shiny", "rmarkdown", "ggplot2", "dplyr"))
   ```
3. Run a Shiny dashboard (`app.R`, `app 2.R`, or `app3.R`) in RStudio, or open `Data_analysis.html` / knit `Data_analysis.Rmd` to view the analysis report.

## 📊 Key Focus Areas
- Comparing **internet usage** and **mobile subscription** rates across regions.
- Analyzing the relationship between **GDP per capita** and digital adoption.
- Identifying patterns in global digital access inequality.

## 📝 Notes
- `app 2.R` and `app3.R` represent iterative or alternative dashboard versions/views built alongside `app.R`.
- Feel free to update this section with specific data source links or final insights from your report.
