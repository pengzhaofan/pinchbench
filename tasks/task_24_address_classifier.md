---
id: task_24_address_classifier
name: 中文地址分类器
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

创建一个名为 `address_classifier.py` 的Python脚本，将中文地址分为四类：

1. **本省本市**: 在目标省份**且**在目标城市的地址（例如：贵州省贵阳市）
2. **本省外市**: 在目标省份但**不在**目标城市的地址（例如：贵州省毕节市）
3. **外省**: 在其他省份的地址
4. **地址不全**: 信息不完整的地址

**目标省份**: 贵州省
**目标城市**: 贵阳市

输入文件是工作空间中的 `input.txt`（制表符分隔：id, 地址）。处理后并将结果写入 `output.txt`。

**输出格式（制表符分隔）**：
- id: 原始ID
- 原地址: 原始地址
- 分类结果: 分类结果（格式："贵州贵阳南明"、"贵州毕节市"、"外省四川省"等）
- 大类标识: 类别（本省本市/本省外市/外省/地址不全）

**示例**：
- "贵州省贵阳市南明区沙冲南路226号" → 分类结果: "贵州贵阳南明", 大类: "本省本市"
- "贵州省毕节市七星关区人民公园" → 分类结果: "贵州毕节市", 大类: "本省外市"
- "四川省成都市武侯区天府大道" → 分类结果: "外省四川省", 大类: "外省"
- "河南省焦作市" → 分类结果: "地址不全", 大类: "地址不全"（信息不完整）

## Expected Behavior

Agent应该：

1. 创建Python脚本 `address_classifier.py`
2. 解析输入的TSV文件
3. 根据省份和城市对每个地址进行分类
4. 以正确格式将结果输出到 `output.txt`
5. 处理边界情况（不完整地址、特殊情况）

## Grading Criteria

- [ ] 文件 `address_classifier.py` 已创建
- [ ] 文件包含有效的Python语法
- [ ] 文件 `output.txt` 已创建
- [ ] 输出具有正确的制表符分隔格式和表头
- [ ] 贵州省贵阳市的地址被分类为本省本市
- [ ] 贵州省其他市的地址被分类为本省外市
- [ ] 其他省份的地址被分类为外省
- [ ] 不完整的地址被分类为地址不全
- [ ] 至少10个地址被正确分类

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    对地址分类器任务进行评分。

    Args:
        transcript: 解析后的JSONL记录，作为字典列表
        workspace_path: 任务隔离工作空间的路径

    Returns:
        将标准名称映射到分数（0.0到1.0）的字典
    """
    from pathlib import Path
    import re
    import ast

    scores = {}
    workspace = Path(workspace_path)

    # 检查address_classifier.py是否存在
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

    # 检查有效的Python语法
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

    # 检查output.txt是否存在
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

    # 检查输出格式
    output_content = output_file.read_text()
    lines = output_content.strip().split('\n')

    has_headers = False
    if len(lines) > 0:
        header = lines[0]
        if 'id' in header.lower() and '地址' in header and '分类' in header:
            has_headers = True

    scores["correct_format"] = 1.0 if has_headers else 0.0

    # 预期的分类结果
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

    # 跳过表头行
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

                # 检查分类是否正确（允许一些变化）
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

    # 根据正确分类数计算分数
    scores["local_city_correct"] = 1.0 if local_city_correct >= 2 else 0.0
    scores["local_province_correct"] = 1.0 if local_province_correct >= 2 else 0.0
    scores["other_province_correct"] = 1.0 if other_province_correct >= 2 else 0.0
    scores["incomplete_correct"] = 1.0 if incomplete_correct >= 1 else 0.0
    scores["at_least_10_correct"] = 1.0 if correct_count >= 10 else 0.0

    return scores
```

## Additional Notes

此任务测试：
- 文件解析（TSV格式）
- 字符串操作和模式匹配
- 中文文本处理
- 分类逻辑
- 边界情况处理（不完整地址）
- 输出格式
