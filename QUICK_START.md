# Quick Start Guide

## Setup (One-time)

```bash
# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook
```

## Running the Analysis

1. **Open** `retail_sales_complete.ipynb` in Jupyter

2. **Place** `retail_store_sales_.csv` in the same directory as the notebook

3. **Run all cells** using Kernel > Restart & Run All (or Shift + Ctrl + Enter)

4. **Wait** for completion (~2-3 minutes)

5. **Check outputs**:
   - Console output with key metrics
   - 8 sets of visualizations
   - 4 CSV files with detailed results

## What Gets Generated

✓ Cleaned dataset (CSV)
✓ Analysis summary (CSV)
✓ Category breakdown (CSV)
✓ Customer metrics (CSV)
✓ Professional visualizations (PNG in notebook)

## Project Highlights

### Data Coverage
- **Time Period:** 2022-2025 (3 years)
- **Transactions:** 12,576
- **Customers:** 2,500+
- **Categories:** 7 product types
- **Locations:** 2 (Online, In-store)
- **Payment Methods:** 3 types

### Analysis Sections
1. ✓ Data Cleaning & Quality Check
2. ✓ Exploratory Data Analysis
3. ✓ Statistical Summaries
4. ✓ Category Performance
5. ✓ Location Comparison
6. ✓ Payment Method Analysis
7. ✓ Discount Impact
8. ✓ Customer Segmentation
9. ✓ Temporal Trends
10. ✓ Recommendations

## Key Outputs

### Visual Insights
- Sales distribution histogram
- Revenue by category bar chart
- Payment method pie charts
- Monthly trend lines
- Day-of-week patterns
- Customer lifetime value scatter plot
- Top customer rankings

### Numeric Insights
- Total revenue
- Average transaction value
- Customer lifetime value
- Discount effectiveness
- Category rankings
- Location performance
- Temporal patterns

## Troubleshooting

**Issue:** ModuleNotFoundError
**Solution:** Run `pip install -r requirements.txt`

**Issue:** File not found
**Solution:** Ensure `retail_store_sales_.csv` is in the working directory

**Issue:** Plots not showing
**Solution:** Make sure matplotlib is installed: `pip install matplotlib`

## Output Files Description

| File | Purpose | Contains |
|------|---------|----------|
| retail_store_sales_cleaned.csv | Clean dataset | 12,5XX rows, all columns |
| analysis_summary.csv | Key metrics | Total revenue, avg transaction, etc. |
| category_analysis.csv | Category breakdown | Revenue, count, discount % per category |
| customer_metrics.csv | Customer analysis | Lifetime value, frequency, dates |

## Next Steps

After running the analysis:

1. **Review** the visualizations and statistics
2. **Check** the recommendations section
3. **Export** cleaned data for further analysis
4. **Share** findings with stakeholders
5. **Plan** actions based on insights

## Documentation

- **README.md** - Full project documentation
- **Notebook comments** - Explanations for each section
- **QUICK_START.md** - This file

---

**Ready?** Open Jupyter and run `retail_sales_complete.ipynb`! 🚀
