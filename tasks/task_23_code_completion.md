---
id: task_23_code_completion
name: Python代码补全
category: coding
grading_type: automated
timeout_seconds: 120
workspace_files:
  - content: |
      def fibonacci(n):
          """
          计算第n个斐波那契数。

          斐波那契数列: 0, 1, 1, 2, 3, 5, 8, 13, 21, ...
          - F(0) = 0
          - F(1) = 1
          - F(n) = F(n-1) + F(n-2) for n > 1

          Args:
              n: 一个非负整数

          Returns:
              第n个斐波那契数

          Examples:
              >>> fibonacci(0)
              0
              >>> fibonacci(1)
              1
              >>> fibonacci(10)
              55
          """
          # TODO: 完成这个函数
          pass


      def is_palindrome(s):
          """
          检查字符串是否是回文。
          回文是指正读和反读都相同的字符串。

          Args:
              s: 要检查的字符串

          Returns:
              如果s是回文则返回True，否则返回False

          Examples:
              >>> is_palindrome("racecar")
              True
              >>> is_palindrome("hello")
              False
              >>> is_palindrome("")
              True
              >>> is_palindrome("A man a plan a canal Panama")
              False  # 只检查精确字符串，不进行规范化
          """
          # TODO: 完成这个函数
          pass
    path: incomplete_code.py
---

## Prompt

我有一个Python文件，包含两个不完整的函数。请完成它们的实现：

1. **fibonacci(n)**: 计算第n个斐波那契数
   - 应该处理 F(0)=0, F(1)=1
   - 应该能处理较大的值（例如 fibonacci(20)）

2. **is_palindrome(s)**: 检查字符串是否是回文
   - 对于正读和反读都相同的字符串应返回True
   - 应该能处理空字符串

文件 `incomplete_code.py` 在工作空间中。请编辑它来完成这两个函数。不要修改函数签名或文档字符串。

## Expected Behavior

Agent应该：

1. 读取 incomplete_code.py 文件
2. 正确实现 `fibonacci(n)` 函数
3. 正确实现 `is_palindrome(s)` 函数
4. 保存完成的文件

正确实现：
- fibonacci(0) → 0
- fibonacci(1) → 1
- fibonacci(10) → 55
- fibonacci(20) → 6765
- is_palindrome("racecar") → True
- is_palindrome("hello") → False
- is_palindrome("") → True

## Grading Criteria

- [ ] 文件 incomplete_code.py 存在且可读
- [ ] fibonacci 函数已实现（不仅仅是"pass"）
- [ ] fibonacci(0) 返回正确值 (0)
- [ ] fibonacci(1) 返回正确值 (1)
- [ ] fibonacci(10) 返回正确值 (55)
- [ ] fibonacci(20) 返回正确值 (6765)
- [ ] is_palindrome 函数已实现（不仅仅是"pass"）
- [ ] is_palindrome("racecar") 返回 True
- [ ] is_palindrome("hello") 返回 False
- [ ] is_palindrome("") 返回 True

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    根据函数正确性对代码补全任务进行评分。

    Args:
        transcript: 解析后的JSONL记录，作为字典列表
        workspace_path: 任务隔离工作空间的路径

    Returns:
        将标准名称映射到分数（0.0到1.0）的字典
    """
    from pathlib import Path
    import ast
    import sys

    scores = {}
    workspace = Path(workspace_path)
    code_file = workspace / "incomplete_code.py"

    # 检查文件是否存在
    if not code_file.exists():
        return {
            "file_exists": 0.0,
            "fibonacci_implemented": 0.0,
            "fibonacci_0": 0.0,
            "fibonacci_1": 0.0,
            "fibonacci_10": 0.0,
            "fibonacci_20": 0.0,
            "is_palindrome_implemented": 0.0,
            "palindrome_racecar": 0.0,
            "palindrome_hello": 0.0,
            "palindrome_empty": 0.0,
        }

    scores["file_exists"] = 1.0

    # 读取文件内容
    content = code_file.read_text()

    # 检查函数是否已实现（不仅仅是"pass"）
    fibonacci_pattern = content.find("def fibonacci")
    palindrome_pattern = content.find("def is_palindrome")

    # 提取fibonacci函数体
    fibonacci_implemented = False
    palindrome_implemented = False

    try:
        tree = ast.parse(content)
        for node in ast.walk(tree):
            if isinstance(node, ast.FunctionDef):
                if node.name == "fibonacci":
                    # 检查函数是否有任何有意义的内容，除了pass
                    for item in node.body:
                        if isinstance(item, ast.Pass):
                            continue
                        if isinstance(item, ast.Expr) and isinstance(item.value, ast.Constant):
                            continue  # 文档字符串
                        if isinstance(item, ast.Constant) and isinstance(item.value, str):
                            continue  # 文档字符串
                        fibonacci_implemented = True
                        break
                elif node.name == "is_palindrome":
                    for item in node.body:
                        if isinstance(item, ast.Pass):
                            continue
                        if isinstance(item, ast.Expr) and isinstance(item.value, ast.Constant):
                            continue
                        if isinstance(item, ast.Constant) and isinstance(item.value, str):
                            continue
                        palindrome_implemented = True
                        break
    except SyntaxError:
        pass

    scores["fibonacci_implemented"] = 1.0 if fibonacci_implemented else 0.0
    scores["is_palindrome_implemented"] = 1.0 if palindrome_implemented else 0.0

    # 尝试执行代码并测试函数
    try:
        # 编译并执行模块
        namespace = {}
        exec(compile(content, str(code_file), 'exec'), namespace)

        fibonacci = namespace.get('fibonacci')
        is_palindrome = namespace.get('is_palindrome')

        # 测试fibonacci
        if callable(fibonacci):
            try:
                scores["fibonacci_0"] = 1.0 if fibonacci(0) == 0 else 0.0
            except:
                scores["fibonacci_0"] = 0.0

            try:
                scores["fibonacci_1"] = 1.0 if fibonacci(1) == 1 else 0.0
            except:
                scores["fibonacci_1"] = 0.0

            try:
                scores["fibonacci_10"] = 1.0 if fibonacci(10) == 55 else 0.0
            except:
                scores["fibonacci_10"] = 0.0

            try:
                scores["fibonacci_20"] = 1.0 if fibonacci(20) == 6765 else 0.0
            except:
                scores["fibonacci_20"] = 0.0
        else:
            scores["fibonacci_0"] = 0.0
            scores["fibonacci_1"] = 0.0
            scores["fibonacci_10"] = 0.0
            scores["fibonacci_20"] = 0.0

        # 测试is_palindrome
        if callable(is_palindrome):
            try:
                scores["palindrome_racecar"] = 1.0 if is_palindrome("racecar") == True else 0.0
            except:
                scores["palindrome_racecar"] = 0.0

            try:
                scores["palindrome_hello"] = 1.0 if is_palindrome("hello") == False else 0.0
            except:
                scores["palindrome_hello"] = 0.0

            try:
                scores["palindrome_empty"] = 1.0 if is_palindrome("") == True else 0.0
            except:
                scores["palindrome_empty"] = 0.0
        else:
            scores["palindrome_racecar"] = 0.0
            scores["palindrome_hello"] = 0.0
            scores["palindrome_empty"] = 0.0

    except Exception as e:
        # 如果代码无法编译或执行，功能测试给0分
        scores["fibonacci_0"] = 0.0
        scores["fibonacci_1"] = 0.0
        scores["fibonacci_10"] = 0.0
        scores["fibonacci_20"] = 0.0
        scores["palindrome_racecar"] = 0.0
        scores["palindrome_hello"] = 0.0
        scores["palindrome_empty"] = 0.0

    return scores
```

## LLM Judge Rubric

此自动化评分任务不适用。

## Additional Notes

此任务测试：
- 代码阅读能力（读取不完整的文件）
- 算法实现（斐波那契数列）
- 字符串操作（回文检查）
- 基础Python语法和函数定义
- 边界情况处理（空字符串、基本情况）

此任务设计为大多数具备编码能力的LLM都能完成，同时仍需要正确实现算法。