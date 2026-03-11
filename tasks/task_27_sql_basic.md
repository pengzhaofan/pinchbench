---
id: task_26_sql_generation
name: SQL查询生成
category: coding
grading_type: automated
timeout_seconds: 180
workspace_files:
  - content: |
      -- 数据库 schema

      -- 用户表 (users)
      CREATE TABLE users (
          user_id INT PRIMARY KEY,
          username VARCHAR(50) NOT NULL,
          email VARCHAR(100),
          age INT,
          city VARCHAR(50),
          registration_date DATE,
          status VARCHAR(20) DEFAULT 'active'
      );

      -- 订单表 (orders)
      CREATE TABLE orders (
          order_id INT PRIMARY KEY,
          user_id INT,
          order_date DATE,
          total_amount DECIMAL(10,2),
          status VARCHAR(20),
          FOREIGN KEY (user_id) REFERENCES users(user_id)
      );

      -- 订单详情表 (order_items)
      CREATE TABLE order_items (
          item_id INT PRIMARY KEY,
          order_id INT,
          product_name VARCHAR(100),
          quantity INT,
          unit_price DECIMAL(10,2),
          FOREIGN KEY (order_id) REFERENCES orders(order_id)
      );

      -- 产品表 (products)
      CREATE TABLE products (
          product_id INT PRIMARY KEY,
          product_name VARCHAR(100),
          category VARCHAR(50),
          price DECIMAL(10,2),
          stock_quantity INT
      );
    path: schema.sql
  - content: |
      query_id	query_description	sql_file
      Q1	查询所有年龄大于25岁的用户姓名和邮箱	query1.sql
      Q2	查询2024年1月注册的用户数量	query2.sql
      Q3	查询订单总金额大于1000的用户姓名和订单总额	query3.sql
      Q4	查询每个城市的用户数量，按数量降序排列	query4.sql
      Q5	查询购买了"手机"类别产品的用户列表	query5.sql
      Q6	查询订单平均金额最高的前3个城市	query6.sql
    path: queries.txt
---

## 提示

我需要你为数据库创建SQL查询。数据库模式在 `schema.sql` 中，查询需求在 `queries.txt` 中。

**你的任务**：
1. 读取 `schema.sql` 文件以了解数据库结构
2. 读取 `queries.txt` 文件以查看查询需求
3. 创建6个SQL文件（query1.sql到query6.sql），包含正确的SQL查询
4. 每个SQL文件只应包含查询（无注释，无说明）

**查询需求**：
1. **Q1**: 查询所有年龄大于25岁的用户姓名和邮箱
2. **Q2**: 统计2024年1月注册的用户数量
3. **Q3**: 查询订单总金额大于1000的用户姓名和订单总额
4. **Q4**: 统计每个城市的用户数量，按数量降序排列
5. **Q5**: 查询购买了"手机"类别产品的用户列表
6. **Q6**: 查询订单平均金额最高的前3个城市

**模式摘要**：
- users: user_id, username, email, age, city, registration_date, status
- orders: order_id, user_id, order_date, total_amount, status
- order_items: item_id, order_id, product_name, quantity, unit_price
- products: product_id, product_name, category, price, stock_quantity

**预期输出**：
- query1.sql: `SELECT username, email FROM users WHERE age > 25;`
- query2.sql: `SELECT COUNT(*) FROM users WHERE registration_date >= '2024-01-01' AND registration_date < '2024-02-01';`
- 其他类似...

## 预期行为

Agent应该：

1. 读取并解析schema.sql文件
2. 读取queries.txt文件以了解需求
3. 为每个查询需求生成正确的SQL
4. 将每个查询保存到对应的文件（query1.sql到query6.sql）
5. 确保SQL语法有效且逻辑正确

## 评分标准

- [ ] 文件query1.sql已创建，语法正确
- [ ] Query1正确选择username和email，条件为age > 25
- [ ] 文件query2.sql已创建，语法正确
- [ ] Query2正确统计2024年1月注册的用户
- [ ] 文件query3.sql已创建，语法正确
- [ ] Query3正确连接users和orders表，使用sum和group by
- [ ] 文件query4.sql已创建，语法正确
- [ ] Query4正确按city分组，使用count和order by desc
- [ ] 文件query5.sql已创建，语法正确
- [ ] Query5正确连接users、orders和order_items表，带类别过滤
- [ ] 文件query6.sql已创建，语法正确
- [ ] Query6正确计算每个城市的平均值，限制前3

## 自动化检查

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    对SQL生成任务进行评分。

    Args:
        transcript: 解析后的JSONL记录，作为字典列表
        workspace_path: 任务隔离工作空间的路径

    Returns:
        将标准名称映射到分数（0.0到1.0）的字典
    """
    from pathlib import Path
    import re

    scores = {}
    workspace = Path(workspace_path)

    # 检查是否读取了schema.sql（通过其存在性判断）
    schema_file = workspace / "schema.sql"
    if not schema_file.exists():
        scores["schema_exists"] = 0.0
        return scores
    scores["schema_exists"] = 1.0

    # 对每个查询进行评分
    query_files = [f"query{i}.sql" for i in range(1, 7)]
    query_scores = {}

    for i, qf in enumerate(query_files, 1):
        query_file = workspace / qf
        if not query_file.exists():
            query_scores[f"query{i}_exists"] = 0.0
            query_scores[f"query{i}_correct"] = 0.0
            continue

        query_scores[f"query{i}_exists"] = 1.0
        content = query_file.read_text().strip().lower()

        # 检查基本SQL语法
        if not (content.startswith("select") or content.startswith("with")):
            query_scores[f"query{i}_correct"] = 0.0
            continue

        # 检查分号结尾
        if not content.endswith(";"):
            query_scores[f"query{i}_correct"] = 0.5  # 部分得分
        else:
            query_scores[f"query{i}_correct"] = 0.5  # 从部分得分开始

        # 查询特定检查
        if i == 1:  # Q1: SELECT username, email FROM users WHERE age > 25
            if "select" in content and "username" in content and "email" in content:
                if "from users" in content and "age > 25" in content.replace(" ", ""):
                    query_scores[f"query{i}_correct"] = 1.0

        elif i == 2:  # Q2: 统计2024年1月注册的用户
            if "count" in content and "from users" in content:
                # 检查日期范围或日期函数
                if any(x in content for x in ["registration_date", "2024-01", "january", "2024"]):
                    query_scores[f"query{i}_correct"] = 1.0

        elif i == 3:  # Q3: 连接users和orders表，使用SUM和GROUP BY
            if "select" in content and "from users" in content:
                if "join orders" in content or "orders o" in content:
                    if "sum" in content or "total_amount" in content:
                        if "group by" in content:
                            query_scores[f"query{i}_correct"] = 1.0

        elif i == 4:  # Q4: 按city分组，使用COUNT和ORDER BY DESC
            if "select" in content and "from users" in content:
                if "count" in content and "group by" in content:
                    if "city" in content and "order by" in content:
                        if "desc" in content:
                            query_scores[f"query{i}_correct"] = 1.0

        elif i == 5:  # Q5: 连接users、orders、order_items表，带类别过滤
            if "select" in content and "from users" in content:
                join_count = content.count("join")
                if join_count >= 2:  # 应至少连接orders和order_items
                    if "手机" in content or "phone" in content or "category" in content:
                        query_scores[f"query{i}_correct"] = 1.0

        elif i == 6:  # Q6: 每个城市的AVG，前3
            if "select" in content and "from users" in content:
                if "join orders" in content or "orders" in content:
                    if "avg" in content or "average" in content:
                        if "city" in content and "limit 3" in content:
                            query_scores[f"query{i}_correct"] = 1.0

    # 将查询分数合并到主分数中
    scores.update(query_scores)

    return scores
```

## LLM评判规则

此自动化评分任务不适用。

## 附加说明

此任务测试：
- SQL语法理解
- JOIN操作（INNER JOIN, LEFT JOIN）
- 聚合函数（COUNT, SUM, AVG）
- GROUP BY和ORDER BY子句
- WHERE子句过滤
- 日期范围查询
- 子查询（可选但可接受）
- 类别字符串模式匹配

此任务评估SQL语法正确性和查询逻辑正确性。
