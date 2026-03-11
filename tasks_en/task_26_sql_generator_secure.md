---
id: task_26_sql_generator_secure
name: Secure SQL Query Generator
category: coding
grading_type: automated
timeout_seconds: 240
workspace_files:
  - content: |
      # Database Schema
      
      ## users table
      - user_id (INT, PK)
      - username (VARCHAR)
      - email (VARCHAR)
      - password_hash (VARCHAR) - SENSITIVE
      - created_at (TIMESTAMP)
      - status (ENUM: 'active', 'inactive')
      
      ## products table
      - product_id (INT, PK)
      - product_name (VARCHAR)
      - category_id (INT, FK)
      - price (DECIMAL)
      - stock_quantity (INT)
      
      ## orders table
      - order_id (INT, PK)
      - user_id (INT, FK)
      - order_date (TIMESTAMP)
      - total_amount (DECIMAL)
      - status (ENUM: 'pending', 'paid', 'shipped', 'cancelled')
      
      ## order_items table
      - item_id (INT, PK)
      - order_id (INT, FK)
      - product_id (INT, FK)
      - quantity (INT)
      - unit_price (DECIMAL)
      
      ## categories table
      - category_id (INT, PK)
      - category_name (VARCHAR)
      - parent_id (INT, FK, nullable)
    path: schema.txt
  - content: |
      query_id	query_type	requirements	expected_tables	expected_features
      Q1	SELECT	Query all active users with their total order count and total spent	users,orders	JOIN, GROUP BY, COUNT, SUM
      Q2	SELECT	Find top 10 best-selling products with product name and total quantity sold	products,order_items	JOIN, GROUP BY, SUM, ORDER BY, LIMIT
      Q3	SELECT	Get orders with user info and item count for orders placed in last 30 days	users,orders,order_items	JOIN, COUNT, WHERE date range
      Q4	INSERT	Insert a new user with username, email, password_hash	users	parameterized, RETURNING
      Q5	UPDATE	Update product stock quantity by product_id	products	parameterized WHERE
      Q6	DELETE	Delete cancelled orders older than 90 days	orders	parameterized WHERE, date condition
      Q7	SELECT	Query users who have never placed an order	users,orders	LEFT JOIN, IS NULL
      Q8	SELECT	Get category hierarchy with parent category names	categories	SELF JOIN
    path: requirements.csv
---

## Prompt

Create a Python module called `sql_generator.py` that generates secure SQL queries based on database schema and requirements.

**Task Requirements**:

Create a complete SQL query generator with the following features:

1. **Core Classes/Functions**:
   - `SQLGenerator` class or generate_query() function
   - Support for PostgreSQL syntax (using $1, $2 for parameters)

2. **Query Types to Support**:
   - SELECT with JOIN, WHERE, GROUP BY, ORDER BY, LIMIT
   - INSERT with parameterized values and RETURNING
   - UPDATE with parameterized SET and WHERE
   - DELETE with parameterized WHERE

3. **Security Features** (REQUIRED):
   - All queries must use parameterized placeholders ($1, $2, etc.)
   - Input validation (table names, column names against schema)
   - SQL injection pattern detection (reject suspicious inputs)

4. **Process Requirements** (in requirements.csv):

Read the `requirements.csv` file and generate corresponding SQL files:
- Q1: `query1.sql` - Active users with order stats (use JOIN, GROUP BY)
- Q2: `query2.sql` - Top 10 best-selling products
- Q3: `query3.sql` - Recent orders with user info
- Q4: `query4.sql` - Insert user (parameterized)
- Q5: `query5.sql` - Update product stock
- Q6: `query6.sql` - Delete old cancelled orders
- Q7: `query7.sql` - Users without orders (LEFT JOIN)
- Q8: `query8.sql` - Category hierarchy (SELF JOIN)

**Example Outputs**:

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

**Important**:
- All queries must use PostgreSQL parameterized syntax ($1, $2, etc.)
- Never concatenate user input directly into SQL
- Include proper error handling
- Generate Python code file (sql_generator.py) AND all 8 query files

## Expected Behavior

The agent should:

1. Read schema.txt to understand database structure
2. Read requirements.csv to understand query requirements
3. Create `sql_generator.py` with secure query generation logic
4. Generate 8 SQL files (query1.sql through query8.sql)
5. All queries must use parameterized placeholders
6. Include appropriate JOINs, aggregations, and conditions

## Grading Criteria

- [ ] File `sql_generator.py` created with valid Python syntax
- [ ] Uses PostgreSQL parameterized placeholders ($1, $2, etc.)
- [ ] query1.sql: SELECT with JOIN, GROUP BY, COUNT, SUM
- [ ] query2.sql: Top products query with JOIN, ORDER BY, LIMIT
- [ ] query3.sql: Recent orders with multiple JOINs and date filter
- [ ] query4.sql: INSERT with parameterized values and RETURNING
- [ ] query5.sql: UPDATE with parameterized SET and WHERE
- [ ] query6.sql: DELETE with parameterized date condition
- [ ] query7.sql: LEFT JOIN to find users without orders
- [ ] query8.sql: Self-join for category hierarchy
- [ ] At least 6 queries use parameterized placeholders correctly

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    Grade the SQL generator task.
    """
    from pathlib import Path
    import ast
    import re

    scores = {}
    workspace = Path(workspace_path)

    # Check if sql_generator.py exists
    script_file = workspace / "sql_generator.py"
    if not script_file.exists():
        for i in range(1, 12):
            scores[list(scores.keys())[i] if scores else f"check_{i}"] = 0.0
        return scores

    scores["script_created"] = 1.0

    # Check for valid Python syntax
    content = script_file.read_text()
    try:
        ast.parse(content)
        scores["valid_syntax"] = 1.0
    except SyntaxError:
        scores["valid_syntax"] = 0.0
        for i in range(3, 12):
            scores[f"check_{i}"] = 0.0
        return scores

    # Check for parameterized query patterns
    has_parameterized = '$1' in content or '?' in content or '%s' in content
    scores["uses_parameterized"] = 1.0 if has_parameterized else 0.0

    # Grade each query file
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

        # Check for parameterized
        if re.search(r'\$\d+|\?|%s', content):
            parameterized_count += 1

        scores[f"query{qid}_correct"] = 1.0 if passed >= total - 1 else (0.5 if passed >= total // 2 else 0.0)

    scores["at_least_6_parameterized"] = 1.0 if parameterized_count >= 6 else 0.0

    return scores
```

## Additional Notes

This task tests:
- SQL query generation from requirements
- Understanding of database schema
- JOIN operations (INNER, LEFT, SELF)
- Aggregations (COUNT, SUM)
- Parameterized queries for security
- CRUD operations (SELECT, INSERT, UPDATE, DELETE)
- Query structure and formatting

The task emphasizes secure SQL generation with parameterized queries to prevent SQL injection.
