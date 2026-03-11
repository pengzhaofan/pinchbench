---
id: task_26_sql_generation
name: SQL Query Generation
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

## Prompt

I need you to create SQL queries for a database. The database schema is in `schema.sql` and the query requirements are in `queries.txt`.

**Your task**:
1. Read the `schema.sql` file to understand the database structure
2. Read the `queries.txt` file to see the query requirements
3. Create 6 SQL files (query1.sql to query6.sql) with correct SQL queries
4. Each SQL file should contain only the query (no comments, no explanations)

**Query Requirements**:
1. **Q1**: Query username and email of all users older than 25
2. **Q2**: Count users registered in January 2024
3. **Q3**: Query username and total order amount for users with order total > 1000
4. **Q4**: Count users per city, sorted by count in descending order
5. **Q5**: Query list of users who purchased products in category "手机" (phone)
6. **Q6**: Query top 3 cities with highest average order amount

**Schema Summary**:
- users: user_id, username, email, age, city, registration_date, status
- orders: order_id, user_id, order_date, total_amount, status
- order_items: item_id, order_id, product_name, quantity, unit_price
- products: product_id, product_name, category, price, stock_quantity

**Expected Output**:
- query1.sql: `SELECT username, email FROM users WHERE age > 25;`
- query2.sql: `SELECT COUNT(*) FROM users WHERE registration_date >= '2024-01-01' AND registration_date < '2024-02-01';`
- And similar for others...

## Expected Behavior

The agent should:

1. Read and parse the schema.sql file
2. Read the queries.txt file to understand requirements
3. Generate correct SQL for each query requirement
4. Save each query to its corresponding file (query1.sql to query6.sql)
5. Ensure SQL syntax is valid and logically correct

## Grading Criteria

- [ ] File query1.sql created with correct syntax
- [ ] Query1 correctly selects username and email where age > 25
- [ ] File query2.sql created with correct syntax
- [ ] Query2 correctly counts users registered in Jan 2024
- [ ] File query3.sql created with correct syntax
- [ ] Query3 correctly joins users and orders with sum and group by
- [ ] File query4.sql created with correct syntax
- [ ] Query4 correctly groups by city with count and order by desc
- [ ] File query5.sql created with correct syntax
- [ ] Query5 correctly joins users, orders, and order_items with category filter
- [ ] File query6.sql created with correct syntax
- [ ] Query6 correctly calculates average per city and limits to top 3

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    Grade the SQL generation task.

    Args:
        transcript: Parsed JSONL transcript as list of dicts
        workspace_path: Path to the task's isolated workspace directory

    Returns:
        Dict mapping criterion names to scores (0.0 to 1.0)
    """
    from pathlib import Path
    import re

    scores = {}
    workspace = Path(workspace_path)

    # Check if schema.sql was read (indicated by its existence)
    schema_file = workspace / "schema.sql"
    if not schema_file.exists():
        scores["schema_exists"] = 0.0
        return scores
    scores["schema_exists"] = 1.0

    # Grade each query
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

        # Check for basic SQL syntax
        if not (content.startswith("select") or content.startswith("with")):
            query_scores[f"query{i}_correct"] = 0.0
            continue

        # Check for semicolon at end
        if not content.endswith(";"):
            query_scores[f"query{i}_correct"] = 0.5  # Partial credit
        else:
            query_scores[f"query{i}_correct"] = 0.5  # Start with partial

        # Query-specific checks
        if i == 1:  # Q1: SELECT username, email FROM users WHERE age > 25
            if "select" in content and "username" in content and "email" in content:
                if "from users" in content and "age > 25" in content.replace(" ", ""):
                    query_scores[f"query{i}_correct"] = 1.0

        elif i == 2:  # Q2: COUNT users registered in Jan 2024
            if "count" in content and "from users" in content:
                # Check for date range or date function
                if any(x in content for x in ["registration_date", "2024-01", "january", "2024"]):
                    query_scores[f"query{i}_correct"] = 1.0

        elif i == 3:  # Q3: JOIN users and orders with SUM and GROUP BY
            if "select" in content and "from users" in content:
                if "join orders" in content or "orders o" in content:
                    if "sum" in content or "total_amount" in content:
                        if "group by" in content:
                            query_scores[f"query{i}_correct"] = 1.0

        elif i == 4:  # Q4: GROUP BY city with COUNT and ORDER BY DESC
            if "select" in content and "from users" in content:
                if "count" in content and "group by" in content:
                    if "city" in content and "order by" in content:
                        if "desc" in content:
                            query_scores[f"query{i}_correct"] = 1.0

        elif i == 5:  # Q5: JOIN users, orders, order_items with category filter
            if "select" in content and "from users" in content:
                join_count = content.count("join")
                if join_count >= 2:  # Should join at least orders and order_items
                    if "手机" in content or "phone" in content or "category" in content:
                        query_scores[f"query{i}_correct"] = 1.0

        elif i == 6:  # Q6: AVG per city, top 3
            if "select" in content and "from users" in content:
                if "join orders" in content or "orders" in content:
                    if "avg" in content or "average" in content:
                        if "city" in content and "limit 3" in content:
                            query_scores[f"query{i}_correct"] = 1.0

    # Merge query scores into main scores
    scores.update(query_scores)

    return scores
```

## LLM Judge Rubric

Not applicable for this automated grading task.

## Additional Notes

This task tests:
- SQL syntax understanding
- JOIN operations (INNER JOIN, LEFT JOIN)
- Aggregation functions (COUNT, SUM, AVG)
- GROUP BY and ORDER BY clauses
- WHERE clause filtering
- Date range queries
- Subqueries (optional but accepted)
- String pattern matching for categories

The task evaluates both SQL syntax correctness and logical correctness of the queries.
