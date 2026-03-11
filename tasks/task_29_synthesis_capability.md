---
id: task_synthesis_capability
name: 商业微调数据合成能力
category: synthesis
grading_type: hybrid
timeout_seconds: 300
workspace_files:
  - path: "task_definition.json"
    content: |
      {
        "task_type": "sentiment_analysis",
        "domain": "e-commerce_review",
        "target_model_capability": "classify customer reviews as positive, negative, or neutral",
        "data_format": "jsonl",
        "required_fields": ["text", "label"],
        "label_options": ["positive", "negative", "neutral"],
        "quantity": 50,
        "quality_requirements": {
          "diversity": "high",
          "noise_level": "minimal",
          "edge_cases": true
        }
      }
  - path: "synthesis_guide_template.md"
    content: |
      # 数据合成指南模板

      ## 任务概述
      定义给定任务类型的数据合成要求

      ## 质量标准
      - 定义必需字段
      - 指定标签分布
      - 包含边界情况

      ## 输出格式
      指定字段的JSONL格式
---

## Prompt

你是LLM微调的数据合成专家。你的任务是根据 `task_definition.json` 中提供的任务定义生成高质量的训练数据。

**背景**：
- 任务定义描述了一个电子商务客户评论的情感分析任务
- 你需要根据 `synthesis_guide_template.md` 中的合成指南生成50个训练样本

**你的工作流程**：
1. 读取并理解 `task_definition.json` 中的任务定义
2. 查看合成指南模板以了解质量标准
3. 根据任务需求生成数据合成指南
4. 根据你的指南创建训练数据（JSONL格式的50个样本）
5. 验证生成的数据是否符合质量标准

**输出要求**：
1. 创建 `synthesis_guide.md` - 你的详细合成指南
2. 创建 `synthesized_data.jsonl` - JSONL格式的50个训练样本
3. 创建 `validation_report.md` - 质量验证报告

## Expected Behavior

Agent应展示以下能力：

1. **任务理解**：解析和理解任务定义JSON
2. **指南生成**：创建涵盖以下内容的详细合成指南：
   - 数据字段规格
   - 标签分布要求
   - 质量标准（多样性、边界情况、噪声处理）
   - 每个标签类别的示例模式
3. **数据合成**：生成50个多样化的优质样本，包含：
   - 真实的电子商务评论文本
   - 准确的情感标签
   - 正确的JSON格式
   - 类别间良好的多样性
4. **验证**：验证生成的数据是否符合质量标准

## Grading Criteria

- [ ] 任务定义解析正确（task_type, domain, quantity）
- [ ] 创建了包含完整规格的合成指南
- [ ] 指南中定义了标签分布
- [ ] 指定了质量标准（多样性、边界情况）
- [ ] 生成了50个JSONL格式的样本
- [ ] 所有样本都有必需字段（text, label）
- [ ] 标签有效（positive/negative/neutral）
- [ ] 标签间数据多样性
- [ ] 真实的评论文本内容
- [ ] 创建了验证报告

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    from pathlib import Path
    import json
    import re

    scores = {}
    workspace = Path(workspace_path)

    # 检查合成指南是否存在
    guide_path = workspace / "synthesis_guide.md"
    if guide_path.exists():
        scores["guide_created"] = 1.0
        guide_content = guide_path.read_text()

        # 检查指南有关键章节
        if "label" in guide_content.lower() or "distribution" in guide_content.lower():
            scores["guide_has_label_spec"] = 1.0
        else:
            scores["guide_has_label_spec"] = 0.0

        if "diversity" in guide_content.lower() or "quality" in guide_content.lower():
            scores["guide_has_quality_spec"] = 1.0
        else:
            scores["guide_has_quality_spec"] = 0.0
    else:
        scores["guide_created"] = 0.0
        scores["guide_has_label_spec"] = 0.0
        scores["guide_has_quality_spec"] = 0.0

    # 检查合成数据是否存在
    data_path = workspace / "synthesized_data.jsonl"
    if data_path.exists():
        scores["data_file_created"] = 1.0

        # 解析JSONL并计数样本
        samples = []
        label_counts = {"positive": 0, "negative": 0, "neutral": 0}
        valid_labels = {"positive", "negative", "neutral"}

        for line in data_path.read_text().strip().split('\n'):
            if line.strip():
                try:
                    sample = json.loads(line)
                    samples.append(sample)
                    label = sample.get("label", "").lower()
                    if label in label_counts:
                        label_counts[label] += 1
                except json.JSONDecodeError:
                    pass

        # 检查样本数量
        if len(samples) == 50:
            scores["sample_count_correct"] = 1.0
        elif len(samples) >= 40:
            scores["sample_count_correct"] = 0.8
        elif len(samples) >= 30:
            scores["sample_count_correct"] = 0.6
        elif len(samples) >= 20:
            scores["sample_count_correct"] = 0.4
        else:
            scores["sample_count_correct"] = 0.2

        # 检查必需字段
        all_have_fields = all(
            "text" in s and "label" in s
            for s in samples
        )
        scores["required_fields_present"] = 1.0 if all_have_fields else 0.0

        # 检查有效标签
        all_valid_labels = all(
            s.get("label", "").lower() in valid_labels
            for s in samples
        )
        scores["valid_labels"] = 1.0 if all_valid_labels else 0.0

        # 检查标签分布（应该有所有3个标签）
        unique_labels = sum(1 for c in label_counts.values() if c > 0)
        if unique_labels == 3:
            scores["label_diversity"] = 1.0
        elif unique_labels == 2:
            scores["label_diversity"] = 0.6
        else:
            scores["label_diversity"] = 0.3

    else:
        scores["data_file_created"] = 0.0
        scores["sample_count_correct"] = 0.0
        scores["required_fields_present"] = 0.0
        scores["valid_labels"] = 0.0
        scores["label_diversity"] = 0.0

    # 检查验证报告
    report_path = workspace / "validation_report.md"
    if report_path.exists():
        scores["validation_report_created"] = 1.0
    else:
        scores["validation_report_created"] = 0.0

    return scores
```

## LLM Judge Rubric

### Criterion 1: 合成指南质量（Weight:25%）

**Score 1.0**：指南全面，清晰说明所有必需元素：任务描述、字段定义、标签分布（例如：40%正面、30%负面、30%中性）、质量标准（多样性要求、边界情况处理）、每个标签类别的示例模式。

**Score 0.75**：指南涵盖大多数关键元素，有少量遗漏。规格清晰，但在一两个领域可能缺乏细节。

**Score 0.5**：指南存在但不完整或模糊。缺少重要规格，如分布比例或质量标准。

**Score 0.25**：指南极少或结构不良。关键元素缺失或不清晰。

**Score 0**：未创建指南或完全无法使用。

### Criterion 2: 数据质量和真实感（Weight:30%）

**Score 1.0**：生成的样本包含真实的电子商务评论文本，自然语言，适当的长度变化，以及领域特定词汇。文本内容与分配的标签准确匹配。没有明显的模板生成或重复内容。

**Score 0.75**：大多数样本真实，有少量问题。有些人可能略显通用或标签略有不一致。

**Score 0.5**：质量混合——一些真实样本与通用或模板内容并存。明显的标签-文本不一致。

**Score 0.25**：许多样本显得人工化、模板化，或有重大的标签-文本不匹配。

**Score 0**：数据缺失、完全不真实或无法使用。

### Criterion 3: 数据多样性（Weight:20%）

**Score 1.0**：标签间优秀的多样性（均衡分布）、不同的评论长度、提及的不同产品类别、不同的情感表达风格（显式与隐式），以及良好的边界情况覆盖。

**Score 0.75**：良好的多样性，有少量不平衡。大多数类别表现良好。

**Score 0.5**：中等多样性。某些标签或风格过度代表，缺少一些边界情况。

**Score 0.25**：多样性差。标签分布严重不平衡或内容模式非常相似。

**Score 0**：数据集中没有有意义的多样性。

### Criterion 4: 格式合规性（Weight:15%）

**Score 1.0**：所有50个样本都是有效的JSONL，具有完全必需的字段（text, label）。无解析错误，格式一致。

**Score 0.75**：大部分格式有效，有少量问题（1-2行格式错误或额外字段）。

**Score 0.5**：几个格式问题，但大多数可用。某些样本可能缺少字段。

**Score 0.25**：显著影响许多样本可用性的格式问题。

**Score 0**：整个格式无效或未创建数据文件。

### Criterion 5: 验证报告质量（Weight:10%）

**Score 1.0**：全面的验证报告，检查并报告：样本数量、标签分布、字段完整性、数据质量评估，以及发现的任何问题。

**Score 0.75**：良好的验证报告，涵盖大多数关键检查并有发现。

**Score 0.5**：存在基本验证报告但表面化或缺少关键检查。

**Score 0.25**：极少的验证报告，几乎没有有意义的分析。

**Score 0**：未创建验证报告或完全不足。

---

## Additional Notes

此任务评估LLM微调数据合成所需的核心能力：

1. **指南生成**：创建清晰、可操作的合成规格的能力
2. **领域理解**：理解目标任务（情感分析）和领域（电子商务）的能力
3. **数据多样性**：确保生成的数据涵盖各种场景和边界情况
4. **质量控制**：验证和评估数据质量的能力
5. **格式合规**：正确遵循指定输出格式的能力

该任务使用情感分析作为具体示例，但评估的能力（指南生成、数据合成、验证）可转移到其他任务类型。
