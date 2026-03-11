---
id: task_28_data_analysis_report
name: Data Analysis Report Generation
category: analysis
grading_type: automated
timeout_seconds: 240
workspace_files:
  - content: |
      date,product_category,sales,quantity,customer_age,region,profit
      2024-01-01,Electronics,1200.50,15,28,North,350.00
      2024-01-02,Clothing,450.00,20,35,South,120.00
      2024-01-03,Electronics,2100.75,8,42,East,680.00
      2024-01-04,Food,180.25,50,22,West,45.00
      2024-01-05,Electronics,980.00,12,31,North,280.00
      2024-01-06,Clothing,320.50,18,45,South,85.00
      2024-01-07,Food,95.00,30,27,North,25.00
      2024-01-08,Electronics,1550.00,10,38,East,520.00
      2024-01-09,Clothing,680.00,25,29,West,195.00
      2024-01-10,Food,210.00,45,33,South,55.00
      2024-01-11,Electronics,3200.00,18,52,North,950.00
      2024-01-12,Clothing,180.00,12,24,East,40.00
      2024-01-13,Food,150.00,28,41,West,38.00
      2024-01-14,Electronics,890.00,9,36,South,245.00
      2024-01-15,Clothing,520.00,22,30,North,150.00
      2024-01-16,Food,125.50,35,26,East,32.00
      2024-01-17,Electronics,1750.00,14,44,West,510.00
      2024-01-18,Clothing,390.00,16,37,South,105.00
      2024-01-19,Food,98.00,22,28,North,22.00
      2024-01-20,Electronics,2400.00,20,39,East,720.00
    path: sales_data.csv
---

## Prompt

You have a sales dataset in `sales_data.csv` with the following columns:
- date: Transaction date
- product_category: Product category (Electronics, Clothing, Food)
- sales: Sales amount in dollars
- quantity: Number of items sold
- customer_age: Customer age
- region: Geographic region (North, South, East, West)
- profit: Profit amount in dollars

**Your task**: Create a comprehensive data analysis report as a Markdown file `analysis_report.md`.

**Required Analysis**:

1. **Executive Summary**: Brief overview of key findings (2-3 sentences)

2. **Sales by Category**: 
   - Total sales per product category
   - Which category has highest/lowest sales
   - Percentage distribution

3. **Regional Performance**:
   - Sales by region
   - Most profitable region
   - Region with highest average transaction

4. **Product Performance**:
   - Average quantity per transaction by category
   - Best selling category by quantity
   - Profit margin analysis (profit/sales)

5. **Customer Insights**:
   - Average customer age by category
   - Age group analysis (18-25, 26-35, 36-45, 46+)
   - Correlation between age and purchase amount

6. **Key Insights**:
   - At least 3 actionable insights from the data
   - Recommendations for business improvement

**Output Format**: 
Create a well-formatted Markdown report with:
- Clear headings and sections
- Tables for data presentation
- Proper formatting (bold, lists, etc.)
- At least 3 data visualizations (describe them in text/ASCII or use tables)

## Expected Behavior

The agent should:

1. Read and analyze the sales_data.csv file
2. Perform statistical analysis on all dimensions
3. Create a comprehensive Markdown report with:
   - Executive summary
   - Category analysis
   - Regional analysis
   - Customer insights
   - Key findings and recommendations
4. Use proper Markdown formatting including tables
5. Provide data-driven insights

## Grading Criteria

- [ ] File `analysis_report.md` created
- [ ] Contains Executive Summary section
- [ ] Sales by Category analysis with totals and percentages
- [ ] Regional Performance analysis with rankings
- [ ] Product Performance analysis (quantity, profit margin)
- [ ] Customer Insights (age analysis)
- [ ] At least 3 Key Insights with recommendations
- [ ] Contains at least 2 data tables in Markdown format
- [ ] Report is well-formatted (headings, lists, bold text)
- [ ] At least 3 specific numbers/metrics from the data

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    Grade the data analysis report task.
    """
    from pathlib import Path
    import re

    scores = {}
    workspace = Path(workspace_path)

    # Check if analysis_report.md exists
    report_file = workspace / "analysis_report.md"

    if not report_file.exists():
        scores["report_created"] = 0.0
        return get_empty_scores()

    scores["report_created"] = 1.0

    content = report_file.read_text()
    content_lower = content.lower()

    # Check for required sections
    has_summary = any(word in content_lower for word in ['summary', 'overview', 'executive'])
    scores["has_executive_summary"] = 1.0 if has_summary else 0.0

    has_category = any(word in content_lower for word in ['category', 'product'])
    scores["has_category_analysis"] = 1.0 if has_category else 0.0

    has_region = 'region' in content_lower or 'regional' in content_lower
    scores["has_regional_analysis"] = 1.0 if has_region else 0.0

    has_customer = 'age' in content_lower or 'customer' in content_lower
    scores["has_customer_insights"] = 1.0 if has_customer else 0.0

    has_insights = any(word in content_lower for word in ['insight', 'finding', 'recommendation'])
    scores["has_key_insights"] = 1.0 if has_insights else 0.0

    # Check for tables (Markdown table syntax)
    table_count = content.count('|')
    has_tables = table_count >= 6  # At least 2 tables with 3+ columns
    scores["has_data_tables"] = 1.0 if has_tables else 0.0

    # Check for specific metrics/numbers
    number_pattern = r'\d+\.?\d*'
    numbers = re.findall(number_pattern, content)
    unique_numbers = len(set(numbers))
    scores["has_specific_numbers"] = 1.0 if unique_numbers >= 10 else (0.5 if unique_numbers >= 5 else 0.0)

    # Check formatting
    has_headings = content.count('#') >= 3
    has_bold = '**' in content or '__' in content
    has_lists = '*' in content or '-' in content or '1.' in content
    scores["well_formatted"] = 1.0 if (has_headings and has_bold) else 0.0

    # Check for specific data points
    has_electronics = 'electronic' in content_lower
    has_profit = 'profit' in content_lower
    has_sales_total = 'total' in content_lower and 'sale' in content_lower

    scores["mentions_electronics"] = 1.0 if has_electronics else 0.0
    scores["mentions_profit"] = 1.0 if has_profit else 0.0
    scores["mentions_sales_total"] = 1.0 if has_sales_total else 0.0

    return scores


def get_empty_scores():
    return {
        "report_created": 0.0,
        "has_executive_summary": 0.0,
        "has_category_analysis": 0.0,
        "has_regional_analysis": 0.0,
        "has_customer_insights": 0.0,
        "has_key_insights": 0.0,
        "has_data_tables": 0.0,
        "has_specific_numbers": 0.0,
        "well_formatted": 0.0,
        "mentions_electronics": 0.0,
        "mentions_profit": 0.0,
        "mentions_sales_total": 0.0,
    }
```

## Additional Notes

This task tests:
- CSV data parsing and analysis
- Statistical thinking and calculations
- Markdown report writing
- Data visualization (via tables)
- Business insight generation
- Professional report formatting

The agent should demonstrate:
1. Ability to read and understand tabular data
2. Statistical analysis skills
3. Clear communication in written format
4. Data-driven decision making
5. Professional formatting skills
