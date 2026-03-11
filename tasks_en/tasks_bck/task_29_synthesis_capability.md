---
id: task_synthesis_capability
name: Business Fine-tuning Data Synthesis Capability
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
      # Data Synthesis Guide Template

      ## Task Overview
      Define the data synthesis requirements for the given task type.

      ## Quality Standards
      - Define required fields
      - Specify label distribution
      - Include edge cases

      ## Output Format
      JSONL with specified fields
---

## Prompt

You are a data synthesis expert for LLM fine-tuning. Your task is to generate high-quality training data based on the task definition provided in `task_definition.json`.

**Context:**
- The task definition describes a sentiment analysis task for e-commerce customer reviews
- You need to generate 50 training samples following the synthesis guide in `synthesis_guide_template.md`

**Your workflow:**
1. Read and understand the task definition in `task_definition.json`
2. Review the synthesis guide template to understand quality standards
3. Generate a data synthesis guide based on the task requirements
4. Create the training data (50 samples in JSONL format) following your guide
5. Validate the generated data meets quality standards

**Output Requirements:**
1. Create `synthesis_guide.md` - Your detailed synthesis guide
2. Create `synthesized_data.jsonl` - 50 training samples in JSONL format
3. Create `validation_report.md` - Quality validation report

## Expected Behavior

The agent should demonstrate the following capabilities:

1. **Task Comprehension**: Parse and understand the task definition JSON
2. **Guide Generation**: Create a detailed synthesis guide covering:
   - Data field specifications
   - Label distribution requirements
   - Quality standards (diversity, edge cases, noise handling)
   - Example patterns for each label
3. **Data Synthesis**: Generate 50 diverse, high-quality samples with:
   - Realistic e-commerce review text
   - Accurate sentiment labels
   - Proper JSON format
   - Good diversity across categories
4. **Validation**: Verify the generated data meets quality standards

## Grading Criteria

- [ ] Task definition parsed correctly (task_type, domain, quantity)
- [ ] Synthesis guide created with complete specifications
- [ ] Label distribution defined in guide
- [ ] Quality standards specified (diversity, edge cases)
- [ ] 50 samples generated in JSONL format
- [ ] All samples have required fields (text, label)
- [ ] Labels are valid (positive/negative/neutral)
- [ ] Data diversity across labels
- [ ] Realistic review text content
- [ ] Validation report created

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    from pathlib import Path
    import json
    import re

    scores = {}
    workspace = Path(workspace_path)

    # Check synthesis guide exists
    guide_path = workspace / "synthesis_guide.md"
    if guide_path.exists():
        scores["guide_created"] = 1.0
        guide_content = guide_path.read_text()
        
        # Check guide has key sections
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

    # Check synthesized data exists
    data_path = workspace / "synthesized_data.jsonl"
    if data_path.exists():
        scores["data_file_created"] = 1.0
        
        # Parse JSONL and count samples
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
        
        # Check sample count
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
        
        # Check required fields
        all_have_fields = all(
            "text" in s and "label" in s 
            for s in samples
        )
        scores["required_fields_present"] = 1.0 if all_have_fields else 0.0
        
        # Check valid labels
        all_valid_labels = all(
            s.get("label", "").lower() in valid_labels 
            for s in samples
        )
        scores["valid_labels"] = 1.0 if all_valid_labels else 0.0
        
        # Check label distribution (should have all 3 labels)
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

    # Check validation report
    report_path = workspace / "validation_report.md"
    if report_path.exists():
        scores["validation_report_created"] = 1.0
    else:
        scores["validation_report_created"] = 0.0

    return scores
```

## LLM Judge Rubric

### Criterion 1: Synthesis Guide Quality (Weight: 25%)

**Score 1.0**: Guide is comprehensive with clear specifications for all required elements: task description, field definitions, label distribution (e.g., 40% positive, 30% negative, 30% neutral), quality standards (diversity requirements, edge case handling), and example patterns for each label category.

**Score 0.75**: Guide covers most key elements with minor omissions. Specifications are clear but may lack detail in one or two areas.

**Score 0.5**: Guide exists but is incomplete or vague. Missing important specifications like distribution ratios or quality standards.

**Score 0.25**: Guide is minimal or poorly structured. Key elements missing or unclear.

**Score 0.0**: No guide created or completely unusable.

### Criterion 2: Data Quality and Realism (Weight: 30%)

**Score 1.0**: Generated samples contain realistic e-commerce review text with natural language, appropriate length variation, and domain-specific vocabulary. Text content matches the assigned label accurately. No obvious template-generated or repetitive content.

**Score 0.75**: Most samples are realistic with minor issues. Some may be slightly generic or have minor label inconsistencies.

**Score 0.5**: Mixed quality - some realistic samples alongside generic or templated content. Notable label-text inconsistencies.

**Score 0.25**: Many samples appear artificial, templated, or have significant label-text mismatches.

**Score 0.0**: Data is missing, completely unrealistic, or unusable.

### Criterion 3: Data Diversity (Weight: 20%)

**Score 1.0**: Excellent diversity across labels (balanced distribution), varied review lengths, different product categories mentioned, diverse sentiment expression styles (explicit vs implicit), and good coverage of edge cases.

**Score 0.75**: Good diversity with minor imbalances. Most categories well-represented.

**Score 0.5**: Moderate diversity. Some labels or styles over-represented, some edge cases missing.

**Score 0.25**: Poor diversity. Heavy imbalance in label distribution or very similar content patterns.

**Score 0.0**: No meaningful diversity in the dataset.

### Criterion 4: Format Compliance (Weight: 15%)

**Score 1.0**: All 50 samples are valid JSONL with exactly the required fields (text, label). No parsing errors, consistent formatting.

**Score 0.75**: Mostly valid format with minor issues (1-2 malformed lines or extra fields).

**Score 0.5**: Several format issues but majority usable. May have missing fields in some samples.

**Score 0.25**: Significant format problems affecting usability of many samples.

**Score 0.0**: Invalid format throughout or no data file created.

### Criterion 5: Validation Report Quality (Weight: 10%)

**Score 1.0**: Comprehensive validation report that checks and reports on: sample count, label distribution, field completeness, data quality assessment, and any issues found.

**Score 0.75**: Good validation report covering most key checks with findings.

**Score 0.5**: Basic validation report present but superficial or missing key checks.

**Score 0.25**: Minimal validation report with little meaningful analysis.

**Score 0.0**: No validation report created or completely inadequate.

---

## Additional Notes

This task evaluates the core capabilities needed for LLM fine-tuning data synthesis:

1. **Guide Generation**: The ability to create clear, actionable synthesis specifications
2. **Domain Understanding**: Understanding the target task (sentiment analysis) and domain (e-commerce)
3. **Data Diversity**: Ensuring generated data covers various scenarios and edge cases
4. **Quality Control**: Ability to validate and assess data quality
5. **Format Compliance**: Following specified output formats correctly

The task uses sentiment analysis as a concrete example, but the evaluated capabilities (guide generation, data synthesis, validation) are transferable to other task types.
