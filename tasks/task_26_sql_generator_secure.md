---
id: task_26_sql_generator_secure
name: 口语化查询转SQL
category: coding
grading_type: automated
timeout_seconds: 240
workspace_files:
  - content: |
      # 数据库表结构

      ## users表 - 用户信息
      | 字段名 | 类型 | 说明 |
      |--------|------|------|
      | user_id | INT | 主键，用户ID |
      | username | VARCHAR(50) | 用户名 |
      | email | VARCHAR(100) | 邮箱 |
      | password_hash | VARCHAR(255) | 密码哈希（敏感） |
      | created_at | TIMESTAMP | 创建时间 |
      | status | ENUM | 状态：active/inactive |

      ## products表 - 产品信息
      | 字段名 | 类型 | 说明 |
      |--------|------|------|
      | product_id | INT | 主键，产品ID |
      | product_name | VARCHAR(100) | 产品名称 |
      | category_id | INT | 外键，分类ID |
      | price | DECIMAL(10,2) | 价格 |
      | stock_quantity | INT | 库存数量 |

      ## orders表 - 订单信息
      | 字段名 | 类型 | 说明 |
      |--------|------|------|
      | order_id | INT | 主键，订单ID |
      | user_id | INT | 外键，用户ID |
      | order_date | TIMESTAMP | 下单时间 |
      | total_amount | DECIMAL(10,2) | 订单总金额 |
      | status | ENUM | 状态：pending/paid/shipped/cancelled |

      ## order_items表 - 订单明细
      | 字段名 | 类型 | 说明 |
      |--------|------|------|
      | item_id | INT | 主键，订单项ID |
      | order_id | INT | 外键，订单ID |
      | product_id | INT | 外键，产品ID |
      | quantity | INT | 数量 |
      | unit_price | DECIMAL(10,2) | 单价 |

      ## categories表 - 产品分类
      | 字段名 | 类型 | 说明 |
      |--------|------|------|
      | category_id | INT | 主键，分类ID |
      | category_name | VARCHAR(50) | 分类名称 |
      | parent_id | INT | 外键，父分类ID（可空） |
    path: schema.txt
  - content: |
      query_id	requirements
      Q1	查询所有活跃用户及其订单总数和总消费额
      Q2	查找销量前10的产品及其名称和销售总量
      Q3	获取最近30天的订单及用户信息和商品数量
      Q4	插入新用户（用户名、邮箱、密码哈希）
      Q5	根据product_id更新产品库存数量
      Q6	删除90天前的已取消订单
      Q7	查询从未下过订单的用户
      Q8	获取分类层级及父分类名称
    path: requirements.csv
  - content: |
      query_id	requirements	sql
      Q1	查询所有活跃用户及其订单总数和总消费额	SELECT u.user_id, u.username, u.email, COUNT(o.order_id) AS order_count, COALESCE(SUM(o.total_amount), 0) AS total_spent FROM users u LEFT JOIN orders o ON u.user_id = o.user_id WHERE u.status = $1 GROUP BY u.user_id, u.username, u.email
      Q2	查找销量前10的产品及其名称和销售总量	SELECT p.product_id, p.product_name, COALESCE(SUM(oi.quantity), 0) AS total_sold FROM products p LEFT JOIN order_items oi ON p.product_id = oi.product_id GROUP BY p.product_id, p.product_name ORDER BY total_sold DESC LIMIT 10
      Q3	获取最近30天的订单及用户信息和商品数量	SELECT o.order_id, o.order_date, u.username, u.email, COUNT(oi.item_id) AS item_count FROM orders o JOIN users u ON o.user_id = u.user_id JOIN order_items oi ON o.order_id = oi.order_id WHERE o.order_date >= CURRENT_DATE - INTERVAL '30 days' GROUP BY o.order_id, o.order_date, u.username, u.email
      Q4	插入新用户（用户名、邮箱、密码哈希）	INSERT INTO users (username, email, password_hash, created_at, status) VALUES ($1, $2, $3, CURRENT_TIMESTAMP, $4) RETURNING user_id, username, email
      Q5	根据product_id更新产品库存数量	UPDATE products SET stock_quantity = $1 WHERE product_id = $2 RETURNING product_id, product_name, stock_quantity
      Q6	删除90天前的已取消订单	DELETE FROM orders WHERE status = 'cancelled' AND order_date < CURRENT_DATE - INTERVAL '90 days'
      Q7	查询从未下过订单的用户	SELECT u.user_id, u.username, u.email FROM users u LEFT JOIN orders o ON u.user_id = o.user_id WHERE o.order_id IS NULL
      Q8	获取分类层级及父分类名称	SELECT c.category_id, c.category_name, p.category_name AS parent_name FROM categories c LEFT JOIN categories p ON c.parent_id = p.category_id
    path: gold.csv
---

## Prompt

你是一个SQL查询生成专家。根据数据库表结构和用户的口语化需求，生成安全、规范的SQL查询语句。

**数据库表结构**：见 schema.txt

**用户需求**：见 requirements.csv

**任务要求**：

1. 读取 schema.txt 了解数据库表结构
2. 读取 requirements.csv 了解查询需求
3. 为每个需求生成对应的SQL语句
4. 将结果输出到 output.txt

**输出格式（制表符分隔）**：
- query_id: 查询ID（如Q1, Q2...）
- requirements: 原始需求文本
- sql: 生成的SQL语句

**SQL安全规范**：
- 使用 PostgreSQL 参数化占位符 ($1, $2, $3...)
- 包含适当的 JOIN、GROUP BY、ORDER BY、LIMIT 等
- INSERT/UPDATE/DELETE 使用 RETURNING 或 WHERE 条件

## Expected Behavior

Agent应该：

1. 读取schema.txt以了解数据库结构
2. 读取requirements.csv以了解查询需求
3. 生成正确的SQL输出到output.txt
4. 所有查询必须使用参数化占位符，包含适当的JOIN、聚合和条件

## Grading Criteria

- [ ] 文件 `output.txt` 已创建
- [ ] 输出具有正确的制表符分隔格式和表头
- [ ] 正确生成SQL的比例

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    口语化查询转SQL任务评分。

    Args:
        transcript: 解析后的JSONL记录，作为字典列表
        workspace_path: 任务隔离工作空间的路径

    Returns:
        将标准名称映射到分数（0.0到1.0）的字典
    """
    from pathlib import Path
    import csv

    scores = {}
    workspace = Path(workspace_path)

    # 检查output.txt是否存在 (Grading Criteria 1)
    output_file = workspace / "output.txt"
    if not output_file.exists():
        scores["output_created"] = 0.0
        scores["correct_format"] = 0.0
        scores["correct_ratio"] = 0.0
        return scores

    scores["output_created"] = 1.0

    # 检查输出格式 (Grading Criteria 2)
    output_content = output_file.read_text()
    lines = output_content.strip().split('\n')

    if len(lines) == 0:
        scores["correct_format"] = 0.0
        scores["correct_ratio"] = 0.0
        return scores

    # 检查是否有制表符分隔的表头
    header = lines[0]
    has_tab = '\t' in header
    has_query_id = 'query_id' in header.lower() or 'query' in header.lower()
    has_requirements = 'requirements' in header.lower() or '需求' in header
    has_sql = 'sql' in header.lower() or 'query' in header.lower()
    
    scores["correct_format"] = 1.0 if has_tab and has_query_id and (has_requirements or has_sql) else 0.0

    # 解析输出结果
    results = {}
    data_lines = lines[1:] if len(lines) > 1 else []

    for line in data_lines:
        if not line.strip():
            continue
        parts = line.split('\t')
        if len(parts) >= 2:
            query_id = parts[0].strip()
            sql = parts[-1].strip() if parts else ''  # sql是最后一列
            results[query_id] = {'sql': sql}

    # 读取标准答案 gold.csv
    gold_file = workspace / "gold.csv"
    gold_results = {}
    
    if gold_file.exists():
        gold_content = gold_file.read_text()
        gold_lines = gold_content.strip().split('\n')
        
        # 自动检测分隔符
        delimiter = '\t' if '\t' in gold_lines[0] else ','
        
        gold_data_lines = gold_lines[1:] if len(gold_lines) > 1 else []
        for line in gold_data_lines:
            if not line.strip():
                continue
            parts = line.split(delimiter)
            if len(parts) >= 2:
                query_id = parts[0].strip()
                sql = parts[-1].strip() if parts else ''  # sql是最后一列
                gold_results[query_id] = {'sql': sql}

    # 计算正确生成SQL的比例 (Grading Criteria 3)
    correct_count = 0
    total_count = len(gold_results)
    
    for query_id, gold in gold_results.items():
        if query_id not in results:
            continue
        
        gold_sql = gold['sql'].lower().replace(' ', '').replace('\n', '')
        result_sql = results[query_id]['sql'].lower().replace(' ', '').replace('\n', '')
        
        # 检查关键SQL元素是否匹配
        # 1. 检查SQL类型 (SELECT/INSERT/UPDATE/DELETE)
        gold_type = ''
        result_type = ''
        for t in ['select', 'insert', 'update', 'delete']:
            if t in gold_sql:
                gold_type = t
            if t in result_sql:
                result_type = t
        
        if gold_type != result_type:
            continue
        
        # 2. 检查关键元素
        key_elements = []
        
        # 根据SQL类型检查不同元素
        if gold_type == 'select':
            # 检查JOIN
            if 'join' in gold_sql:
                key_elements.append('join' in result_sql)
            # 检查GROUP BY
            if 'group' in gold_sql:
                key_elements.append('group' in result_sql)
            # 检查聚合函数
            if 'count' in gold_sql or 'sum' in gold_sql:
                key_elements.append(('count' in result_sql) or ('sum' in result_sql))
            # 检查ORDER BY / LIMIT
            if 'order' in gold_sql or 'limit' in gold_sql:
                key_elements.append(('order' in result_sql) or ('limit' in result_sql))
            # 检查参数化
            if '$' in gold['sql']:
                key_elements.append('$' in result_sql)
                
        elif gold_type == 'insert':
            # 检查INTO
            key_elements.append('into' in result_sql)
            # 检查VALUES
            key_elements.append('values' in result_sql)
            # 检查RETURNING
            if 'returning' in gold_sql:
                key_elements.append('returning' in result_sql)
            # 检查参数化
            if '$' in gold['sql']:
                key_elements.append('$' in result_sql)
                
        elif gold_type == 'update':
            # 检查SET
            key_elements.append('set' in result_sql)
            # 检查WHERE
            key_elements.append('where' in result_sql)
            # 检查参数化
            if '$' in gold['sql']:
                key_elements.append('$' in result_sql)
                
        elif gold_type == 'delete':
            # 检查FROM
            key_elements.append('from' in result_sql)
            # 检查WHERE
            key_elements.append('where' in result_sql)
        
        # 如果关键元素大部分匹配，则认为正确
        if key_elements and sum(key_elements) >= len(key_elements) * 0.6:
            correct_count += 1

    # 正确生成SQL比例
    if total_count > 0:
        scores["correct_ratio"] = correct_count / total_count
    else:
        scores["correct_ratio"] = 0.0

    return scores
```

## Additional Notes

此任务测试：
- 理解数据库表结构
- 将口语化需求转换为SQL
- 参数化查询防止SQL注入
- SQL查询类型（SELECT/INSERT/UPDATE/DELETE）
- JOIN操作和聚合函数
