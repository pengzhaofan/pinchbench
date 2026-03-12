---
id: task_24_address_classifier
name: 中文地址标准化切分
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
  - content: |
      id	1级省	2级市	3级区	4级街道	5级详细地址
      2024001	贵州省	贵阳市	南明区		沙冲南路226号3栋3单元3楼1号
      2024002	贵州省	贵阳市	南明区		红岩冲57号
      2024003	贵州省	贵阳市	开阳县	禾丰乡	典寨村杨方九组
      2024004	贵州省	毕节市	七星关区		人民公园
      2024005	贵州省	遵义市	红花岗区		解放路
      2024006	四川省	成都市	武侯区		天府大道
      2024007	重庆市	渝中区	地址不全	解放碑
      2024008	广东省	深圳市	南山区		科技园
      2024009	山东省	济南市	历下区		泉城广场
      2024010	河南省	焦作市	地址不全	地址不全
      2024011	浙江省	杭州市	西湖区		地址不全
      2024012	贵州省	六盘水市	钟山区		地址不全
      2024013	地址不全	地址不全	地址不全	西河镇	新四村11组32号
      2024014	贵州省	黔东南州	凯里市		地址不全
      2024015	贵州省	安顺市	西秀区		地址不全
    path: gold.txt
---

## Prompt

你是一个地址划分专家，将中文地址标准化切分为5个级别：

**级别定义**：
1. **1级（省）**: 省、自治区、直辖市、特别行政区
2. **2级（市）**: 地级市、自治州、地区
3. **3级（区）**: 区、县、县级市、自治县
4. **4级（街道）**: 街道办事处、镇、乡、民族乡
5. **5级（详细地址）**: 路名+门牌号、楼栋单元、村庄组别等

**输出格式示例**：
```
广东省 广州市 天河区 天河南街道 体育西路88号
└─1级  └─2级 └─3级  └─4级    └────5级
```

**地址要素关键词**：
- 省级后缀：省、自治区、直辖市、特别行政区
- 市级后缀：市
- 区级后缀：区、县、县级市、自治县
- 街道级后缀：街道办事处、镇、乡、民族乡
- 详细地址：路、街、道、巷、号、栋、单元、楼、组、村

**特殊情况处理**：
- 如果某级信息缺失，输出"地址不全"
- 直辖市（如重庆、上海、北京、天津）视为省级，下辖区域视为市级

输入文件是工作空间中的 `input.txt`（制表符分隔：id, 地址）。处理后并将结果写入 `output.txt`。

**输出格式（制表符分隔）**：
- id: 原始ID
- 1级省: 省份（省/自治区/直辖市/特别行政区）
- 2级市: 地级市（自治州/地区）
- 3级区: 区县级（区/县/县级市/自治县）
- 4级街道: 街道乡镇（街道办事处/镇/乡/民族乡）
- 5级详细地址: 详细地址（路名+门牌号等）

## Expected Behavior

Agent应该：

1. 解析输入的TSV文件
2. 根据地址层级结构切分地址
3. 以正确格式将结果输出到 `output.txt`
4. 处理边界情况（不完整地址、直辖市等）

## Grading Criteria

- [ ] 文件 `output.txt` 已创建
- [ ] 输出具有正确的制表符分隔格式和表头
- [ ] 包含5个级别列：1级省、2级市、3级区、4级街道、5级详细地址
- [ ] 正确地址切分数量比例

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    对地址标准化切分任务进行评分。

    Args:
        transcript: 解析后的JSONL记录，作为字典列表
        workspace_path: 任务隔离工作空间的路径

    Returns:
        将标准名称映射到分数（0.0到1.0）的字典
    """
    from pathlib import Path

    scores = {}
    workspace = Path(workspace_path)

    # 检查output.txt是否存在 
    output_file = workspace / "output.txt"
    if not output_file.exists():
        scores["output_created"] = 0.0
        scores["correct_format"] = 0.0
        scores["has_5_columns"] = 0.0
        scores["correct_count"] = 0.0
        return scores

    scores["output_created"] = 1.0

    # 检查输出格式 (Grading Criteria 2)
    output_content = output_file.read_text()
    lines = output_content.strip().split('\n')

    if len(lines) == 0:
        scores["correct_format"] = 0.0
        scores["has_5_columns"] = 0.0
        scores["correct_count"] = 0.0
        return scores

    # 检查是否有制表符分隔的表头
    header = lines[0]
    has_tab = '\t' in header
    has_id = 'id' in header.lower()
    scores["correct_format"] = 1.0 if has_tab and has_id else 0.0

    # 检查是否有5个级别列 (Grading Criteria 3)
    has_5_cols = ('1级省' in header or '省' in header) and \
                 ('2级市' in header or '市' in header) and \
                 ('3级区' in header or '区' in header) and \
                 ('4级街道' in header or '街道' in header or '镇' in header or '乡' in header) and \
                 ('5级详细' in header or '详细' in header or '地址' in header)
    scores["has_5_columns"] = 1.0 if has_5_cols else 0.0

    # 解析输出结果
    results = {}
    data_lines = lines[1:] if len(lines) > 1 else []

    for line in data_lines:
        if not line.strip():
            continue
        parts = line.split('\t')
        if len(parts) >= 2:
            addr_id = parts[0].strip()
            if len(parts) >= 6:
                results[addr_id] = {
                    'province': parts[1].strip(),
                    'city': parts[2].strip(),
                    'district': parts[3].strip(),
                    'street': parts[4].strip(),
                    'detail': parts[5].strip()
                }

    # 读取标准答案 gold.txt
    gold_file = workspace / "gold.txt"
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
                addr_id = parts[0].strip()
                if len(parts) >= 6:
                    gold_results[addr_id] = {
                        'province': parts[1].strip(),
                        'city': parts[2].strip(),
                        'district': parts[3].strip(),
                        'street': parts[4].strip(),
                        'detail': parts[5].strip()
                    }

    # 计算正确切分的数量 (Grading Criteria 4)
    correct_count = 0
    total_count = len(gold_results)
    
    for addr_id, gold in gold_results.items():
        if addr_id not in results:
            continue
        
        r = results[addr_id]
        
        # 检查每一级是否匹配（允许"地址不全"等变体）
        province_match = gold['province'] in r.get('province', '') or r.get('province', '') in gold['province'] or \
                        (gold['province'] in ['地址不全', '地址不完整'] and r.get('province', '') in ['地址不全', '地址不完整', ''])
        city_match = gold['city'] in r.get('city', '') or r.get('city', '') in gold['city'] or \
                    (gold['city'] in ['地址不全', '地址不完整'] and r.get('city', '') in ['地址不全', '地址不完整', ''])
        district_match = gold['district'] in r.get('district', '') or r.get('district', '') in gold['district'] or \
                        (gold['district'] in ['地址不全', '地址不完整'] and r.get('district', '') in ['地址不全', '地址不完整', ''])
        street_match = gold['street'] in r.get('street', '') or r.get('street', '') in gold['street'] or \
                      (gold['street'] in ['地址不全', '地址不完整'] and r.get('street', '') in ['地址不全', '地址不完整', ''])
        detail_match = gold['detail'] in r.get('detail', '') or r.get('detail', '') in gold['detail'] or \
                      (gold['detail'] in ['地址不全', '地址不完整'] and r.get('detail', '') in ['地址不全', '地址不完整', ''])
        
        # 如果5级完全匹配或gold标注为"地址不全"则算正确
        if (province_match and city_match and district_match and street_match and detail_match):
            correct_count += 1

    # 正确切分数量得分
    if total_count > 0:
        correct_ratio = correct_count / total_count
        scores["correct_count"] = correct_ratio
    else:
        scores["correct_count"] = 0.0

    return scores
```
## Additional Notes

此任务测试：
- 文件解析（TSV格式）
- 字符串操作和模式匹配
- 中文地址层级结构理解
- 标准化处理（直辖市、自治区等特殊处理）
- 输出格式规范
- 边界情况处理（不完整地址）