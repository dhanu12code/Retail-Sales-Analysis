# Retail Sales Analysis and Customer Segmentation

## Project overview
This project analyses the UCI Online Retail transaction dataset. It covers data cleaning, sales KPIs, exploratory data analysis, visualizations, and customer segmentation using RFM analysis and K-Means clustering.

## Dataset
- Name: Online Retail
- Source: UCI Machine Learning Repository
- Official page: https://archive.ics.uci.edu/dataset/352/online+retail
- DOI: https://doi.org/10.24432/C5BW33
- License: CC BY 4.0
- Data period: 1 December 2010 to 9 December 2011
- 541,909 transaction line-items

The notebook downloads the data from UCI using `ucimlrepo`; you do not need to upload the 22.6 MB Excel file to this repository.

## Run the project
### Google Colab
1. Upload this repository to GitHub.
2. Open `Retail_Sales_Analysis.ipynb` in GitHub.
3. Click the **Open in Colab** badge at the top (or open Colab and use File > Open notebook > GitHub).
4. Run the cells from top to bottom.
5. The first run needs internet access to download the dataset.

### Local Jupyter
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `Retail_Sales_Analysis.ipynb` and run all cells.

## Project structure
```text
Retail-Sales-Analysis/
├── Retail_Sales_Analysis.ipynb
├── README.md
├── requirements.txt
└── outputs/
```

## Methods
- Data cleaning: remove cancelled invoices, non-positive quantities/prices, missing customer IDs, and invalid dates.
- Revenue: `Quantity * UnitPrice`.
- EDA: monthly revenue, top products, top countries, and business KPIs.
- Customer analytics: Recency, Frequency, Monetary (RFM).
- Machine learning: K-Means clustering on scaled, log-transformed RFM values.

## Important notes
- The dataset is denominated in British pounds (£).
- Cancellation invoices are excluded from the positive-sales analysis.
- Customer segmentation is unsupervised learning; cluster numbers are arbitrary labels, not customer rankings.
- Findings should be written from the notebook outputs after running the analysis.

## Citation
Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33.
