---
id: task_28_data_analysis_report
name: 数据分析报告生成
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

你有一个销售数据集在 `sales_data.csv` 中，包含以下列：
- date: 交易日期
- product_category: 产品类别（Electronics电子产品, Clothing服装, Food食品）
- sales: 销售额（美元）
- quantity: 销售数量
- customer_age: 客户年龄
- region: 地理区域（North北, South南, East东, West西）
- profit: 利润额（美元）

**你的任务**：创建一份全面的数据分析报告，保存为Markdown文件 `analysis_report.md`。

**必需的分析内容**：

1. **执行摘要**：关键发现的简要概述（2-3句话）

2. **按类别销售**：
   - 每个产品类别的总销售额
   - 哪个类别销售额最高/最低
   - 百分比分布

3. **区域表现**：
   - 各区域销售额
   - 最盈利的区域
   - 平均交易最高的区域

4. **产品表现**：
   - 每个类别的每笔交易平均数量
   - 按数量计算最畅销的类别
   - 利润率分析（利润/销售额）

5. **客户洞察**：
   - 每个类别的平均客户年龄
   - 年龄组分析（18-25, 26-35, 36-45, 46+）
   - 年龄与购买金额的相关性

6. **关键洞察**：
   - 从数据中至少获得3个可操作的洞察
   - 业务改进建议

**输出格式**：
创建格式良好的Markdown报告，包含：
- 清晰的标题和章节
- 用于数据展示的表格
- 适当的格式（粗体、列表等）
- 至少3个数据可视化（用文本/ASCII描述或使用表格）

## Expected Behavior

Agent应该：

1. 读取并分析sales_data.csv文件
2. 对所有维度进行统计分析
3. 创建全面的Markdown报告，包含：
   - 执行摘要
   - 类别分析
   - 区域分析
   - 客户洞察
   - 关键发现和建议
4. 使用适当的Markdown格式，包括表格
5. 提供数据驱动的洞察

## Grading Criteria

- [ ] 文件 `analysis_report.md` 已创建
- [ ] 包含执行摘要部分
- [ ] 按类别销售分析，包含总额和百分比
- [ ] 区域表现分析，包含排名
- [ ] 产品表现分析（数量、利润率）
- [ ] 客户洞察（年龄分析）
- [ ] 至少3个关键洞察及建议
- [ ] 至少包含2个Markdown格式的数据表格
- [ ] 报告格式良好（标题、列表、粗体文本）
- [ ] 至少3个来自数据的具体数字/指标

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    对数据分析报告任务进行评分。
    """
    from pathlib import Path
    import re

    scores = {}
    workspace = Path(workspace_path)

    # 检查analysis_report.md是否存在
    report_file = workspace / "analysis_report.md"

    if not report_file.exists():
        scores["report_created"] = 0.0
        return get_empty_scores()

    scores["report_created"] = 1.0

    content = report_file.read_text()
    content_lower = content.lower()

    # 检查必需的章节
    has_summary = any(word in content_lower for word in ['summary', 'overview', 'executive', '摘要', '概述'])
    scores["has_executive_summary"] = 1.0 if has_summary else 0.0

    has_category = any(word in content_lower for word in ['category', 'product', '类别', '产品'])
    scores["has_category_analysis"] = 1.0 if has_category else 0.0

    has_region = 'region' in content_lower or 'regional' in content_lower or '区域' in content_lower
    scores["has_regional_analysis"] = 1.0 if has_region else 0.0

    has_customer = 'age' in content_lower or 'customer' in content_lower or '年龄' in content_lower or '客户' in content_lower
    scores["has_customer_insights"] = 1.0 if has_customer else 0.0

    has_insights = any(word in content_lower for word in ['insight', 'finding', 'recommendation', '洞察', '发现', '建议'])
    scores["has_key_insights"] = 1.0 if has_insights else 0.0

    # 检查表格（Markdown表格语法）
    table_count = content.count('|')
    has_tables = table_count >= 6  # 至少2个表格，每个3列以上
    scores["has_data_tables"] = 1.0 if has_tables else 0.0

    # 检查特定指标/数字
    number_pattern = r'\d+\.?\d*'
    numbers = re.findall(number_pattern, content)
    unique_numbers = len(set(numbers))
    scores["has_specific_numbers"] = 1.0 if unique_numbers >= 10 else (0.5 if unique_numbers >= 5 else 0.0)

    # 检查格式
    has_headings = content.count('#') >= 3
    has_bold = '**' in content or '__' in content
    has_lists = '*' in content or '-' in content or '1.' in content
    scores["well_formatted"] = 1.0 if (has_headings and has_bold) else 0.0

    # 检查特定数据点
    has_electronics = 'electronic' in content_lower or '电子' in content_lower
    has_profit = 'profit' in content_lower or '利润' in content_lower
    has_sales_total = ('total' in content_lower and 'sale' in content_lower) or '总额' in content_lower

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

此任务测试：
- CSV数据解析和分析
- 统计思维和计算
- Markdown报告写作
- 数据可视化（通过表格）
- 业务洞察生成
- 专业报告格式化

Agent应展示：
1. 读取和理解表格数据的能力
2. 统计分析技能
3. 清晰的书面沟通能力
4. 数据驱动的决策能力
5. 专业格式设置技能
