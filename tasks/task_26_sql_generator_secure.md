---
id: task_26_sql_generator_secure
name: 安全SQL查询生成器
category: coding
grading_type: automated
timeout_seconds: 240
workspace_files:
  - content: |
      # 数据库模式

      ## users表
      - user_id (INT, PK)
      - username (VARCHAR)
      - email (VARCHAR)
      - password_hash (VARCHAR) - 敏感
      - created_at (TIMESTAMP)
      - status (ENUM: 'active', 'inactive')

      ## products表
      - product_id (INT, PK)
      - product_name (VARCHAR)
      - category_id (INT, FK)
      - price (DECIMAL)
      - stock_quantity (INT)

      ## orders表
      - order_id (INT, PK)
      - user_id (INT, FK)
      - order_date (TIMESTAMP)
      - total_amount (DECIMAL)
      - status (ENUM: 'pending', 'paid', 'shipped', 'cancelled')

      ## order_items表
      - item_id (INT, PK)
      - order_id (INT, FK)
      - product_id (INT, FK)
      - quantity (INT)
      - unit_price (DECIMAL)

      ## categories表
      - category_id (INT, PK)
      - category_name (VARCHAR)
      - parent_id (INT, FK, 可空)
    path: schema.txt
  - content: |
      query_id	query_type	requirements	expected_tables	expected_features
      Q1	SELECT	查询所有活跃用户及其订单总数和总消费额	users,orders	JOIN, GROUP BY, COUNT, SUM
      Q2	SELECT	查找销量前10的产品及其名称和销售总量	products,order_items	JOIN, GROUP BY, SUM, ORDER BY, LIMIT
      Q3	SELECT	获取最近30天的订单及用户信息和商品数量	users,orders,order_items	JOIN, COUNT, WHERE日期范围
      Q4	INSERT	插入新用户（用户名、邮箱、密码哈希）	users	参数化, RETURNING
      Q5	UPDATE	根据product_id更新产品库存数量	products	参数化WHERE
      Q6	DELETE	删除90天前的已取消订单	orders	参数化WHERE, 日期条件
      Q7	SELECT	查询从未下过订单的用户	users,orders	LEFT JOIN, IS NULL
      Q8	SELECT	获取分类层级及父分类名称	categories	自连接
    path: requirements.csv
---

## Prompt

创建一个名为 `sql_generator.py` 的Python模块，根据数据库模式和需求生成安全的SQL查询。

**任务需求**：

创建一个完整的SQL查询生成器，具有以下功能：

1. **核心类/函数**：
   - `SQLGenerator` 类或 generate_query() 函数
   - 支持PostgreSQL语法（使用$1, $2作为参数）

2. **支持的查询类型**：
   - SELECT with JOIN, WHERE, GROUP BY, ORDER BY, LIMIT
   - INSERT with 参数化值和RETURNING
   - UPDATE with 参数化SET和WHERE
   - DELETE with 参数化WHERE

3. **安全特性**（必需）：
   - 所有查询必须使用参数化占位符（$1, $2等）
   - 输入验证（针对模式的表名、列名验证）
   - SQL注入模式检测（拒绝可疑输入）

4. **处理需求**（在requirements.csv中）：

读取 `requirements.csv` 文件并生成相应的SQL文件：
- Q1: `query1.sql` - 活跃用户的订单统计（使用JOIN, GROUP BY）
- Q2: `query2.sql` - 销量前10的产品
- Q3: `query3.sql` - 最近订单及用户信息
- Q4: `query4.sql` - 插入用户（参数化）
- Q5: `query5.sql` - 更新产品库存
- Q6: `query6.sql` - 删除旧的已取消订单
- Q7: `query7.sql` - 没有订单的用户（LEFT JOIN）
- Q8: `query8.sql` - 分类层级（自连接）

**示例输出**：

```sql
-- query1.sql (Q1)
SELECT
    u.user_id,
    u.username,
    u.email,
    COUNT(o.order_id) AS order_count,
    COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
WHERE u.status = $1
GROUP BY u.user_id, u.username, u.email;

-- query4.sql (Q4)
INSERT INTO users (username, email, password_hash, created_at, status)
VALUES ($1, $2, $3, CURRENT_TIMESTAMP, $4)
RETURNING user_id, created_at;
```

**重要**：
- 所有查询必须使用PostgreSQL参数化语法（$1, $2等）
- 切勿将用户输入直接拼接到SQL中
- 包含适当的错误处理
- 生成Python代码文件（sql_generator.py）和所有8个查询文件

## Expected Behavior

Agent应该：

1. 读取schema.txt以了解数据库结构
2. 读取requirements.csv以了解查询需求
3. 创建具有安全查询生成逻辑的 `sql_generator.py`
4. 生成8个SQL文件（query1.sql到query8.sql）
5. 所有查询必须使用参数化占位符
6. 包含适当的JOIN、聚合和条件

## Grading Criteria

- [ ] 文件 `sql_generator.py` 已创建，包含有效的Python语法
- [ ] 使用PostgreSQL参数化占位符（$1, $2等）
- [ ] query1.sql: SELECT with JOIN, GROUP BY, COUNT, SUM
- [ ] query2.sql: 热门产品查询，带JOIN, ORDER BY, LIMIT
- [ ] query3.sql: 最近订单，带多个JOIN和日期过滤
- [ ] query4.sql: INSERT with 参数化值和RETURNING
- [ ] query5.sql: UPDATE with 参数化SET和WHERE
- [ ] query6.sql: DELETE with 参数化日期条件
- [ ] query7.sql: LEFT JOIN查找没有订单的用户
- [ ] query8.sql: 自连接实现分类层级
- [ ] 至少6个查询正确使用参数化占位符

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    对SQL生成器任务进行评分。
    """
    from pathlib import Path
    import ast
    import re

    scores = {}
    workspace = Path(workspace_path)

    # 检查sql_generator.py是否存在
    script_file = workspace / "sql_generator.py"
    if not script_file.exists():
        for i in range(1, 12):
            scores[list(scores.keys())[i] if scores else f"check_{i}"] = 0.0
        return scores

    scores["script_created"] = 1.0

    # 检查有效的Python语法
    content = script_file.read_text()
    try:
        ast.parse(content)
        scores["valid_syntax"] = 1.0
    except SyntaxError:
        scores["valid_syntax"] = 0.0
        for i in range(3, 12):
            scores[f"check_{i}"] = 0.0
        return scores

    # 检查参数化查询模式
    has_parameterized = '$1' in content or '?' in content or '%s' in content
    scores["uses_parameterized"] = 1.0 if has_parameterized else 0.0

    # 对每个查询文件进行评分
    query_checks = {
        1: {
            'file': 'query1.sql',
            'checks': [
                ('select', r'select\s+'),
                ('join', r'join\s+'),
                ('group_by', r'group\s+by'),
                ('count_or_sum', r'(count|sum)\s*\('),
                ('parameterized', r'\$\d+|\?|%s'),
            ]
        },
        2: {
            'file': 'query2.sql',
            'checks': [
                ('select', r'select\s+'),
                ('join', r'join\s+'),
                ('order_by', r'order\s+by'),
                ('limit', r'limit\s+\d+'),
                ('sum', r'sum\s*\('),
            ]
        },
        3: {
            'file': 'query3.sql',
            'checks': [
                ('select', r'select\s+'),
                ('multiple_joins', r'(join.*){2,}'),
                ('count', r'count\s*\('),
                ('date_filter', r'(date|timestamp|current_date|now|interval)'),
            ]
        },
        4: {
            'file': 'query4.sql',
            'checks': [
                ('insert', r'insert\s+into'),
                ('values', r'values\s*\('),
                ('parameterized', r'\$\d+|\?|%s'),
                ('returning', r'returning'),
            ]
        },
        5: {
            'file': 'query5.sql',
            'checks': [
                ('update', r'update\s+'),
                ('set', r'set\s+'),
                ('where', r'where\s+'),
                ('parameterized', r'\$\d+|\?|%s'),
            ]
        },
        6: {
            'file': 'query6.sql',
            'checks': [
                ('delete', r'delete\s+from'),
                ('where', r'where\s+'),
                ('date_condition', r'(date|timestamp|<\s|interval|day)'),
            ]
        },
        7: {
            'file': 'query7.sql',
            'checks': [
                ('select', r'select\s+'),
                ('left_join', r'left\s+join'),
                ('is_null', r'is\s+null'),
            ]
        },
        8: {
            'file': 'query8.sql',
            'checks': [
                ('select', r'select\s+'),
                ('self_join', r'join\s+.*categories'),
                ('alias', r'(c1|c2|t1|t2|a\.|b\.)'),
            ]
        },
    }

    parameterized_count = 0

    for qid, config in query_checks.items():
        query_file = workspace / config['file']
        if not query_file.exists():
            scores[f"query{qid}_correct"] = 0.0
            continue

        content = query_file.read_text().lower()
        passed = 0
        total = len(config['checks'])

        for check_name, pattern in config['checks']:
            if re.search(pattern, content, re.IGNORECASE):
                passed += 1

        # 检查参数化
        if re.search(r'\$\d+|\?|%s', content):
            parameterized_count += 1

        scores[f"query{qid}_correct"] = 1.0 if passed >= total - 1 else (0.5 if passed >= total // 2 else 0.0)

    scores["at_least_6_parameterized"] = 1.0 if parameterized_count >= 6 else 0.0

    return scores
```

## Additional Notes

此任务测试：
- 根据需求生成SQL查询
- 理解数据库模式
- JOIN操作（INNER, LEFT, SELF）
- 聚合（COUNT, SUM）
- 参数化查询以确保安全
- 增删改查操作（SELECT, INSERT, UPDATE, DELETE）
- 查询结构和格式

此任务强调使用参数化查询生成安全SQL以防止SQL注入。
