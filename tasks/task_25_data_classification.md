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
    
  - content: |
      id	字段名	分类类别
      F001	user_name	个人信息
      F002	id_card	个人信息
      F003	phone	个人信息
      F004	email	个人信息
      F005	bank_card	金融信息
      F006	password	个人信息
      F007	address	个人信息
      F008	company_name	企业信息
      F009	product_name	业务信息
      F010	salary	个人信息
      F011	health_record	个人信息
      F012	ip_address	设备信息
      F013	credit_score	个人信息
      F014	license_number	企业信息
      F015	car_plate	个人信息
      F016	age	个人信息
      F017	gender	个人信息
      F018	education	个人信息
      F019	marital_status	个人信息
      F020	fingerprint	生物特征
    path: gold.csv
---

## Prompt

你是一个数据理解专家，主要是对数据库字段进行进行分类。

**分类类别**:
1. **个人信息**: 姓名、身份证、手机、邮箱、地址等
2. **金融信息**: 银行卡、薪资、信用评分等
3. **企业信息**: 公司名称、营业执照号等
4. **业务信息**: 产品名称、库存数据等
5. **设备信息**: IP地址、设备ID等
6. **生物特征**: 指纹、人脸数据等
7. **其他信息**: 非敏感业务数据


输入文件是工作空间中的 `input.csv`（CSV格式，列：id, 字段名, 字段描述, 示例数据, 表名）。处理后并将结果写入 `output.csv`。

**输出格式（CSV）**：
- id: 原始ID
- 字段名: 字段名称
- 分类类别: 分类类别（个人信息/金融信息/企业信息/业务信息/设备信息/生物特征/其他信息）

**示例**：
- "id_card" → 分类: 个人信息
- "product_name" → 分类: 业务信息
- "bank_card" → 分类: 金融信息

## Expected Behavior

Agent应该：

1. 解析输入的CSV文件
2. 根据字段名、描述和示例数据对每个数据字段进行分类
3. 以正确格式将结果输出到 `output.csv`
4. 处理边界情况并提供合理的分类

## Grading Criteria

- [ ] 文件 `output.csv` 已创建
- [ ] 输出具有正确的CSV格式和表头
- [ ] 正确分类数据比例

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

    scores["script_created"] = 1.0

    # 检查output.csv是否存在
    output_file = workspace / "output.csv"
    if not output_file.exists():
        scores["output_created"] = 0.0
        scores["correct_format"] = 0.0
        scores["correct_ratio"] = 0.0
        return scores

    scores["output_created"] = 1.0
    
    # 检查输出格式
    output_content = output_file.read_text()
    has_headers = '字段名' in output_content or 'field' in output_content.lower()
    scores["correct_format"] = 1.0 if has_headers else 0.0
    
    gold_file = workspace / "gold.csv"
    gold_content = gold_file.read_text()
    
    # 解析输出并检查分类
    results = {}
    try:
        lines = output_content.strip().split('\n')
        reader = csv.DictReader(lines)
        for row in reader:
            field_name = row.get('字段名', row.get('field_name', '')).lower()
            results[field_name] = {
                'category': row.get('分类类别', row.get('category', '')),
            }
    except Exception:
        pass

    gold_results = {}
    try:
        lines = gold_content.strip().split('\n')
        # 自动检测分隔符 (gold.csv是tab分隔)
        delimiter = '\t' if '\t' in lines[0] else ','
        reader = csv.DictReader(lines, delimiter=delimiter)
        for row in reader:
            field_name = row.get('字段名', row.get('field_name', '')).lower()
            gold_results[field_name] = {
                'category': row.get('分类类别', row.get('category', '')),
            }
    except Exception:
        pass
    
    correct_count = 0
    all_count = 0
    for field_name, category_dict in gold_results.items():
        all_count += 1
        try:
            if field_name in results and gold_results[field_name] == results[field_name]:
                correct_count += 1
        except Exception:
            pass

    # 正确个数
    scores["correct_ratio"] = correct_count/all_count

    return scores
```

## Additional Notes

此任务测试：
- 数据分类逻辑
- CSV文件解析和生成
- 字段名和描述的模式匹配
- 中文文本处理
- 数据安全领域知识
