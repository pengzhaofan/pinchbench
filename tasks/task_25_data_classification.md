---
id: task_25_data_classification
name: 数据分类与分级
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

创建一个名为 `data_classifier.py` 的Python脚本，用于敏感数据保护的数据分类与分级。

**分类类别**:
1. **个人信息**: 姓名、身份证、手机、邮箱、地址等
2. **金融信息**: 银行卡、薪资、信用评分等
3. **企业信息**: 公司名称、营业执照号等
4. **业务信息**: 产品名称、库存数据等
5. **设备信息**: IP地址、设备ID等
6. **生物特征**: 指纹、人脸数据等
7. **其他信息**: 非敏感业务数据

**分级**:
1. **公开**: 可以公开披露
2. **内部**: 仅供内部使用
3. **机密**: 需要保护的敏感数据
4. **绝密**: 严格访问控制的高度敏感数据

输入文件是工作空间中的 `input.csv`（CSV格式，列：id, 字段名, 字段描述, 示例数据, 表名）。处理后并将结果写入 `output.csv`。

**输出格式（CSV）**：
- id: 原始ID
- 字段名: 字段名称
- 分类类别: 分类类别（个人信息/金融信息/企业信息/业务信息/设备信息/生物特征/其他信息）
- 敏感等级: 敏感等级（公开/内部/机密/绝密）
- 是否敏感: 是否敏感（是/否）
- 处理建议: 处理建议（例如："需要脱敏"、"需要加密存储"、"无需处理"）

**示例**：
- "id_card" → 分类: 个人信息, 等级: 机密, 敏感: 是, 建议: 需要脱敏
- "product_name" → 分类: 业务信息, 等级: 内部, 敏感: 否, 建议: 无需处理
- "bank_card" → 分类: 金融信息, 等级: 绝密, 敏感: 是, 建议: 需要加密存储

## Expected Behavior

Agent应该：

1. 创建Python脚本 `data_classifier.py`
2. 解析输入的CSV文件
3. 根据字段名、描述和示例数据对每个数据字段进行分类
4. 分配适当的敏感等级
5. 以正确格式将结果输出到 `output.csv`
6. 处理边界情况并提供合理的分类

## Grading Criteria

- [ ] 文件 `data_classifier.py` 已创建
- [ ] 文件包含有效的Python语法
- [ ] 文件 `output.csv` 已创建
- [ ] 输出具有正确的CSV格式和表头
- [ ] id_card 被分类为 个人信息 且 敏感=是
- [ ] bank_card 被分类为 金融信息 且 等级>=机密
- [ ] password 被分类为 敏感=是
- [ ] fingerprint 被分类为 生物特征
- [ ] product_name 被分类为 业务信息 或 其他信息
- [ ] 至少15个字段被正确分类

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    对数据分类任务进行评分。

    Args:
        transcript: 解析后的JSONL记录，作为字典列表
        workspace_path: 任务隔离工作空间的路径

    Returns:
        将标准名称映射到分数（0.0到1.0）的字典
    """
    from pathlib import Path
    import csv
    import ast

    scores = {}
    workspace = Path(workspace_path)

    # 检查data_classifier.py是否存在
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

    # 检查有效的Python语法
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

    # 检查output.csv是否存在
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

    # 检查输出格式
    output_content = output_file.read_text()
    has_headers = '字段名' in output_content or 'field' in output_content.lower()
    scores["correct_format"] = 1.0 if has_headers else 0.0

    # 解析输出并检查分类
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

    # 检查id_card分类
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

    # 检查bank_card分类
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

    # 检查password分类
    password = results.get('password', {})
    if '是' in password.get('sensitive', '') or 'yes' in password.get('sensitive', '').lower() or 'true' in password.get('sensitive', '').lower():
        scores["password_sensitive"] = 1.0
        correct_count += 1
    else:
        scores["password_sensitive"] = 0.0

    # 检查fingerprint分类
    fingerprint = results.get('fingerprint', {})
    if '生物' in fingerprint.get('category', '') or 'biometric' in fingerprint.get('category', '').lower():
        scores["fingerprint_biometric"] = 1.0
        correct_count += 1
    else:
        scores["fingerprint_biometric"] = 0.0

    # 检查product_name分类
    product_name = results.get('product_name', {})
    category = product_name.get('category', '')
    if '业务' in category or '其他' in category or 'business' in category.lower() or 'other' in category.lower():
        scores["product_name_business"] = 1.0
        correct_count += 1
    else:
        scores["product_name_business"] = 0.0

    # 检查至少15个正确
    scores["at_least_15_correct"] = 1.0 if correct_count >= 6 else 0.0

    return scores
```

## Additional Notes

此任务测试：
- 数据分类逻辑
- 敏感等级评估
- CSV文件解析和生成
- 字段名和描述的模式匹配
- 中文文本处理
- 数据安全领域知识
