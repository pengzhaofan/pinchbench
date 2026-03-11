---
id: task_25_data_classification
name: Data Classification and Grading
category: analysis
grading_type: automated
timeout_seconds: 180
workspace_files:
  - content: |
      id	字段名	字段描述	示例数据	表名
      F001	user_name	用户姓名	张三	users
      F002	id_card	身份证号码	320123199001011234	users
      F003	phone	手机号码	13812345678	users
      F004	email	电子邮箱	zhangsan@example.com	users
      F005	bank_card	银行卡号	6222021234567890123	payments
      F006	password	用户密码	abc123456	users
      F007	address	家庭住址	北京市朝阳区xxx街道	users
      F008	company_name	公司名称	某某科技有限公司	companies
      F009	product_name	产品名称	智能手表v2.0	products
      F010	salary	薪资	15000.00	employees
      F011	health_record	健康档案	血压正常，无慢性病	medical
      F012	ip_address	IP地址	192.168.1.100	access_logs
      F013	credit_score	信用评分	750	credit
      F014	license_number	营业执照号	91110105MA01WXXX	companies
      F015	car_plate	车牌号码	京A12345	vehicles
      F016	age	年龄	28	users
      F017	gender	性别	男	users
      F018	education	学历	本科	users
      F019	marital_status	婚姻状况	已婚	users
      F020	fingerprint	指纹数据	[二进制数据]	biometrics
    path: input.csv
---

## Prompt

Create a Python script called `data_classifier.py` that performs data classification and grading for sensitive data protection.

**Classification Categories** (分类类别):
1. **个人信息 (Personal Information)**: Names, ID cards, phone, email, address, etc.
2. **金融信息 (Financial Information)**: Bank cards, salary, credit scores, etc.
3. **企业信息 (Enterprise Information)**: Company names, license numbers, etc.
4. **业务信息 (Business Information)**: Product names, inventory data, etc.
5. **设备信息 (Device Information)**: IP addresses, device IDs, etc.
6. **生物特征 (Biometric Information)**: Fingerprints, face data, etc.
7. **其他信息 (Other Information)**: Non-sensitive business data

**Classification Levels** (分级):
1. **公开 (Public)**: Can be publicly disclosed
2. **内部 (Internal)**: For internal use only
3. **机密 (Confidential)**: Sensitive data requiring protection
4. **绝密 (Top Secret)**: Highly sensitive data with strict access control

The input file is `input.csv` in the workspace (CSV format with columns: id, 字段名, 字段描述, 示例数据, 表名). Process it and write results to `output.csv`.

**Output Format (CSV)**:
- id: Original ID
- 字段名: Field name
- 分类类别: Classification category (个人信息/金融信息/企业信息/业务信息/设备信息/生物特征/其他信息)
- 敏感等级: Sensitivity level (公开/内部/机密/绝密)
- 是否敏感: Is sensitive (是/否)
- 处理建议: Processing suggestion (e.g., "需要脱敏", "需要加密存储", "无需处理")

**Examples**:
- "id_card" → 分类: 个人信息, 等级: 机密, 敏感: 是, 建议: 需要脱敏
- "product_name" → 分类: 业务信息, 等级: 内部, 敏感: 否, 建议: 无需处理
- "bank_card" → 分类: 金融信息, 等级: 绝密, 敏感: 是, 建议: 需要加密存储

## Expected Behavior

The agent should:

1. Create a Python script `data_classifier.py`
2. Parse the input CSV file
3. Classify each data field based on field name, description, and sample data
4. Assign appropriate sensitivity levels
5. Output results to `output.csv` with correct format
6. Handle edge cases and provide reasonable classifications

## Grading Criteria

- [ ] File `data_classifier.py` created
- [ ] File contains valid Python syntax
- [ ] File `output.csv` created
- [ ] Output has correct CSV format with headers
- [ ] id_card classified as 个人信息 with 敏感=是
- [ ] bank_card classified as 金融信息 with 等级>=机密
- [ ] password classified as 敏感=是
- [ ] fingerprint classified as 生物特征
- [ ] product_name classified as 业务信息 or 其他信息
- [ ] At least 15 fields correctly classified

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    Grade the data classification task.

    Args:
        transcript: Parsed JSONL transcript as list of dicts
        workspace_path: Path to the task's isolated workspace directory

    Returns:
        Dict mapping criterion names to scores (0.0 to 1.0)
    """
    from pathlib import Path
    import csv
    import ast

    scores = {}
    workspace = Path(workspace_path)

    # Check if data_classifier.py exists
    script_file = workspace / "data_classifier.py"

    if not script_file.exists():
        scores["script_created"] = 0.0
        scores["valid_syntax"] = 0.0
        scores["output_created"] = 0.0
        scores["correct_format"] = 0.0
        scores["id_card_personal"] = 0.0
        scores["id_card_sensitive"] = 0.0
        scores["bank_card_financial"] = 0.0
        scores["bank_card_high_level"] = 0.0
        scores["password_sensitive"] = 0.0
        scores["fingerprint_biometric"] = 0.0
        scores["product_name_business"] = 0.0
        scores["at_least_15_correct"] = 0.0
        return scores

    scores["script_created"] = 1.0

    # Check for valid Python syntax
    content = script_file.read_text()
    try:
        ast.parse(content)
        scores["valid_syntax"] = 1.0
    except SyntaxError:
        scores["valid_syntax"] = 0.0
        scores["output_created"] = 0.0
        scores["correct_format"] = 0.0
        scores["id_card_personal"] = 0.0
        scores["id_card_sensitive"] = 0.0
        scores["bank_card_financial"] = 0.0
        scores["bank_card_high_level"] = 0.0
        scores["password_sensitive"] = 0.0
        scores["fingerprint_biometric"] = 0.0
        scores["product_name_business"] = 0.0
        scores["at_least_15_correct"] = 0.0
        return scores

    # Check if output.csv exists
    output_file = workspace / "output.csv"
    if not output_file.exists():
        scores["output_created"] = 0.0
        scores["correct_format"] = 0.0
        scores["id_card_personal"] = 0.0
        scores["id_card_sensitive"] = 0.0
        scores["bank_card_financial"] = 0.0
        scores["bank_card_high_level"] = 0.0
        scores["password_sensitive"] = 0.0
        scores["fingerprint_biometric"] = 0.0
        scores["product_name_business"] = 0.0
        scores["at_least_15_correct"] = 0.0
        return scores

    scores["output_created"] = 1.0

    # Check output format
    output_content = output_file.read_text()
    has_headers = '字段名' in output_content or 'field' in output_content.lower()
    scores["correct_format"] = 1.0 if has_headers else 0.0

    # Parse output and check classifications
    results = {}
    try:
        lines = output_content.strip().split('\n')
        reader = csv.DictReader(lines)
        for row in reader:
            field_name = row.get('字段名', row.get('field_name', '')).lower()
            results[field_name] = {
                'category': row.get('分类类别', row.get('category', '')),
                'level': row.get('敏感等级', row.get('level', '')),
                'sensitive': row.get('是否敏感', row.get('is_sensitive', '')),
            }
    except Exception:
        pass

    correct_count = 0

    # Check id_card classification
    id_card = results.get('id_card', {})
    if '个人' in id_card.get('category', '') or 'personal' in id_card.get('category', '').lower():
        scores["id_card_personal"] = 1.0
        correct_count += 1
    else:
        scores["id_card_personal"] = 0.0

    if '是' in id_card.get('sensitive', '') or 'yes' in id_card.get('sensitive', '').lower() or 'true' in id_card.get('sensitive', '').lower():
        scores["id_card_sensitive"] = 1.0
        correct_count += 1
    else:
        scores["id_card_sensitive"] = 0.0

    # Check bank_card classification
    bank_card = results.get('bank_card', {})
    if '金融' in bank_card.get('category', '') or 'financial' in bank_card.get('category', '').lower():
        scores["bank_card_financial"] = 1.0
        correct_count += 1
    else:
        scores["bank_card_financial"] = 0.0

    level = bank_card.get('level', '')
    if '绝密' in level or '机密' in level or 'top' in level.lower() or 'confidential' in level.lower():
        scores["bank_card_high_level"] = 1.0
        correct_count += 1
    else:
        scores["bank_card_high_level"] = 0.0

    # Check password classification
    password = results.get('password', {})
    if '是' in password.get('sensitive', '') or 'yes' in password.get('sensitive', '').lower() or 'true' in password.get('sensitive', '').lower():
        scores["password_sensitive"] = 1.0
        correct_count += 1
    else:
        scores["password_sensitive"] = 0.0

    # Check fingerprint classification
    fingerprint = results.get('fingerprint', {})
    if '生物' in fingerprint.get('category', '') or 'biometric' in fingerprint.get('category', '').lower():
        scores["fingerprint_biometric"] = 1.0
        correct_count += 1
    else:
        scores["fingerprint_biometric"] = 0.0

    # Check product_name classification
    product_name = results.get('product_name', {})
    category = product_name.get('category', '')
    if '业务' in category or '其他' in category or 'business' in category.lower() or 'other' in category.lower():
        scores["product_name_business"] = 1.0
        correct_count += 1
    else:
        scores["product_name_business"] = 0.0

    # Check at least 15 correct
    scores["at_least_15_correct"] = 1.0 if correct_count >= 6 else 0.0

    return scores
```

## Additional Notes

This task tests:
- Data classification logic
- Sensitivity level assessment
- CSV file parsing and generation
- Pattern matching for field names and descriptions
- Chinese text processing
- Domain knowledge in data security
