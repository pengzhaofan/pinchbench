---
id: task_24_address_classifier
name: Chinese Address Classifier
category: analysis
grading_type: automated
timeout_seconds: 180
workspace_files:
  - content: |
      id	地址
      2024001	贵州省贵阳市南明区沙冲南路226号3栋3单元3楼1号
      2024002	贵州省贵阳市南明区红岩冲57号
      2024003	贵州省开阳县禾丰乡典寨村杨方九组
      2024004	贵州省毕节市七星关区人民公园
      2024005	贵州省遵义市红花岗区解放路
      2024006	四川省成都市武侯区天府大道
      2024007	重庆市渝中区解放碑
      2024008	广东省深圳市南山区科技园
      2024009	山东省济南市历下区泉城广场
      2024010	河南省焦作市
      2024011	浙江省杭州市西湖区
      2024012	贵州省六盘水市钟山区
      2024013	西河镇新四村11组32号
      2024014	贵州省黔东南州凯里市
      2024015	贵州省安顺市西秀区
    path: input.txt
---

## Prompt

Create a Python script called `address_classifier.py` that classifies Chinese addresses into four categories:

1. **本省本市 (Local City)**: Addresses in the target province AND target city (e.g., 贵州省贵阳市)
2. **本省外市 (Local Province)**: Addresses in the target province but NOT in the target city (e.g., 贵州省毕节市)
3. **外省 (Other Province)**: Addresses in other provinces
4. **地址不全 (Incomplete)**: Addresses with insufficient information

**Target Province**: 贵州省
**Target City**: 贵阳市

The input file is `input.txt` in the workspace (tab-separated: id, address). Process it and write results to `output.txt`.

**Output Format (tab-separated)**:
- id: Original ID
- 原地址: Original address
- 分类结果: Classification result (format: "贵州贵阳南明", "贵州毕节市", "外省四川省", etc.)
- 大类标识: Category (本省本市/本省外市/外省/地址不全)

**Examples**:
- "贵州省贵阳市南明区沙冲南路226号" → 分类结果: "贵州贵阳南明", 大类: "本省本市"
- "贵州省毕节市七星关区人民公园" → 分类结果: "贵州毕节市", 大类: "本省外市"
- "四川省成都市武侯区天府大道" → 分类结果: "外省四川省", 大类: "外省"
- "河南省焦作市" → 分类结果: "地址不全", 大类: "地址不全" (incomplete info)

## Expected Behavior

The agent should:

1. Create a Python script `address_classifier.py`
2. Parse the input TSV file
3. Classify each address based on province and city
4. Output results to `output.txt` with correct format
5. Handle edge cases (incomplete addresses, special cases)

## Grading Criteria

- [ ] File `address_classifier.py` created
- [ ] File contains valid Python syntax
- [ ] File `output.txt` created
- [ ] Output has correct tab-separated format with headers
- [ ] 贵州省贵阳市 addresses classified as 本省本市
- [ ] 贵州省其他市 addresses classified as 本省外市
- [ ] Other province addresses classified as 外省
- [ ] Incomplete addresses classified as 地址不全
- [ ] At least 10 addresses correctly classified

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    Grade the address classifier task.

    Args:
        transcript: Parsed JSONL transcript as list of dicts
        workspace_path: Path to the task's isolated workspace directory

    Returns:
        Dict mapping criterion names to scores (0.0 to 1.0)
    """
    from pathlib import Path
    import re
    import ast

    scores = {}
    workspace = Path(workspace_path)

    # Check if address_classifier.py exists
    script_file = workspace / "address_classifier.py"

    if not script_file.exists():
        scores["script_created"] = 0.0
        scores["valid_syntax"] = 0.0
        scores["output_created"] = 0.0
        scores["correct_format"] = 0.0
        scores["local_city_correct"] = 0.0
        scores["local_province_correct"] = 0.0
        scores["other_province_correct"] = 0.0
        scores["incomplete_correct"] = 0.0
        scores["at_least_10_correct"] = 0.0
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
        scores["local_city_correct"] = 0.0
        scores["local_province_correct"] = 0.0
        scores["other_province_correct"] = 0.0
        scores["incomplete_correct"] = 0.0
        scores["at_least_10_correct"] = 0.0
        return scores

    # Check if output.txt exists
    output_file = workspace / "output.txt"
    if not output_file.exists():
        scores["output_created"] = 0.0
        scores["correct_format"] = 0.0
        scores["local_city_correct"] = 0.0
        scores["local_province_correct"] = 0.0
        scores["other_province_correct"] = 0.0
        scores["incomplete_correct"] = 0.0
        scores["at_least_10_correct"] = 0.0
        return scores

    scores["output_created"] = 1.0

    # Check output format
    output_content = output_file.read_text()
    lines = output_content.strip().split('\n')
    
    has_headers = False
    if len(lines) > 0:
        header = lines[0]
        if 'id' in header.lower() and '地址' in header and '分类' in header:
            has_headers = True
    
    scores["correct_format"] = 1.0 if has_headers else 0.0

    # Expected classifications
    expected = {
        "2024001": ("贵州贵阳南明", "本省本市"),
        "2024002": ("贵州贵阳南明", "本省本市"),
        "2024003": ("贵州贵阳开阳", "本省本市"),  # 开阳县属于贵阳市
        "2024004": ("贵州毕节市", "本省外市"),
        "2024005": ("贵州遵义市", "本省外市"),
        "2024006": ("外省四川省", "外省"),
        "2024007": ("外省重庆市", "外省"),
        "2024008": ("外省广东省", "外省"),
        "2024009": ("外省山东省", "外省"),
        "2024010": ("地址不全", "地址不全"),
        "2024011": ("外省浙江省", "外省"),
        "2024012": ("贵州六盘水市", "本省外市"),
        "2024013": ("地址不全", "地址不全"),  # Incomplete, cannot determine province
        "2024014": ("贵州黔东南州", "本省外市"),
        "2024015": ("贵州安顺市", "本省外市"),
    }

    correct_count = 0
    local_city_correct = 0
    local_province_correct = 0
    other_province_correct = 0
    incomplete_correct = 0

    # Skip header line
    data_lines = lines[1:] if has_headers else lines
    
    for line in data_lines:
        if not line.strip():
            continue
        parts = line.split('\t')
        if len(parts) >= 3:
            addr_id = parts[0].strip()
            if addr_id in expected:
                result = parts[1].strip() if len(parts) > 1 else ""
                category = parts[2].strip() if len(parts) > 2 else ""
                
                expected_result, expected_category = expected[addr_id]
                
                # Check if classification is correct (allow some variation)
                if (expected_result in result or result in expected_result) and expected_category == category:
                    correct_count += 1
                    
                    if expected_category == "本省本市":
                        local_city_correct += 1
                    elif expected_category == "本省外市":
                        local_province_correct += 1
                    elif expected_category == "外省":
                        other_province_correct += 1
                    elif expected_category == "地址不全":
                        incomplete_correct += 1

    # Calculate scores based on correct classifications
    scores["local_city_correct"] = 1.0 if local_city_correct >= 2 else 0.0
    scores["local_province_correct"] = 1.0 if local_province_correct >= 2 else 0.0
    scores["other_province_correct"] = 1.0 if other_province_correct >= 2 else 0.0
    scores["incomplete_correct"] = 1.0 if incomplete_correct >= 1 else 0.0
    scores["at_least_10_correct"] = 1.0 if correct_count >= 10 else 0.0

    return scores
```

## Additional Notes

This task tests:
- File parsing (TSV format)
- String manipulation and pattern matching
- Chinese text processing
- Classification logic
- Edge case handling (incomplete addresses)
- Output formatting
