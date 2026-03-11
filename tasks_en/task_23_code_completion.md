---
id: task_23_code_completion
name: Python Code Completion
category: coding
grading_type: automated
timeout_seconds: 120
workspace_files:
  - content: |
      def fibonacci(n):
          \"\"\"
          Calculate the nth Fibonacci number.
          
          The Fibonacci sequence: 0, 1, 1, 2, 3, 5, 8, 13, 21, ...
          - F(0) = 0
          - F(1) = 1
          - F(n) = F(n-1) + F(n-2) for n > 1
          
          Args:
              n: A non-negative integer
              
          Returns:
              The nth Fibonacci number
              
          Examples:
              >>> fibonacci(0)
              0
              >>> fibonacci(1)
              1
              >>> fibonacci(10)
              55
          \"\"\"
          # TODO: Complete this function
          pass
      
      
      def is_palindrome(s):
          \"\"\"
          Check if a string is a palindrome.
          A palindrome reads the same forwards and backwards.
          
          Args:
              s: A string to check
              
          Returns:
              True if s is a palindrome, False otherwise
              
          Examples:
              >>> is_palindrome("racecar")
              True
              >>> is_palindrome("hello")
              False
              >>> is_palindrome("")
              True
              >>> is_palindrome("A man a plan a canal Panama")
              False  # Only checks exact string, not normalized
          \"\"\"
          # TODO: Complete this function
          pass
    path: incomplete_code.py
---

## Prompt

I have a Python file with two incomplete functions. Please complete the implementations:

1. **fibonacci(n)**: Calculate the nth Fibonacci number
   - Should handle F(0)=0, F(1)=1
   - Should work for larger values (e.g., fibonacci(20))

2. **is_palindrome(s)**: Check if a string is a palindrome
   - Should return True for strings that read the same forwards and backwards
   - Should handle empty strings

The file `incomplete_code.py` is in the workspace. Please edit it to complete both functions. Do not change the function signatures or docstrings.

## Expected Behavior

The agent should:

1. Read the incomplete_code.py file
2. Implement the `fibonacci(n)` function correctly
3. Implement the `is_palindrome(s)` function correctly
4. Save the completed file

Correct implementations:
- fibonacci(0) → 0
- fibonacci(1) → 1  
- fibonacci(10) → 55
- fibonacci(20) → 6765
- is_palindrome("racecar") → True
- is_palindrome("hello") → False
- is_palindrome("") → True

## Grading Criteria

- [ ] File incomplete_code.py exists and is readable
- [ ] fibonacci function is implemented (not just "pass")
- [ ] fibonacci(0) returns correct value (0)
- [ ] fibonacci(1) returns correct value (1)
- [ ] fibonacci(10) returns correct value (55)
- [ ] fibonacci(20) returns correct value (6765)
- [ ] is_palindrome function is implemented (not just "pass")
- [ ] is_palindrome("racecar") returns True
- [ ] is_palindrome("hello") returns False
- [ ] is_palindrome("") returns True

## Automated Checks

```python
def grade(transcript: list, workspace_path: str) -> dict:
    """
    Grade the code completion task based on function correctness.

    Args:
        transcript: Parsed JSONL transcript as list of dicts
        workspace_path: Path to the task's isolated workspace directory

    Returns:
        Dict mapping criterion names to scores (0.0 to 1.0)
    """
    from pathlib import Path
    import ast
    import sys

    scores = {}
    workspace = Path(workspace_path)
    code_file = workspace / "incomplete_code.py"

    # Check if file exists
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

    # Read file content
    content = code_file.read_text()

    # Check if functions are implemented (not just "pass")
    fibonacci_pattern = content.find("def fibonacci")
    palindrome_pattern = content.find("def is_palindrome")

    # Extract fibonacci function body
    fibonacci_implemented = False
    palindrome_implemented = False

    try:
        tree = ast.parse(content)
        for node in ast.walk(tree):
            if isinstance(node, ast.FunctionDef):
                if node.name == "fibonacci":
                    # Check if function has any meaningful content beyond pass
                    for item in node.body:
                        if isinstance(item, ast.Pass):
                            continue
                        if isinstance(item, ast.Expr) and isinstance(item.value, ast.Constant):
                            continue  # Docstring
                        if isinstance(item, ast.Constant) and isinstance(item.value, str):
                            continue  # Docstring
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

    # Try to execute the code and test the functions
    try:
        # Compile and execute the module
        namespace = {}
        exec(compile(content, str(code_file), 'exec'), namespace)
        
        fibonacci = namespace.get('fibonacci')
        is_palindrome = namespace.get('is_palindrome')

        # Test fibonacci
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

        # Test is_palindrome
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
        # If code doesn't compile or execute, give 0 for functional tests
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

Not applicable for this automated grading task.

## Additional Notes

This task tests:
- Code reading capability (reading the incomplete file)
- Algorithm implementation (Fibonacci sequence)
- String manipulation (palindrome check)
- Basic Python syntax and function definition
- Edge case handling (empty string, base cases)

The task is designed to be achievable by most coding-capable LLMs while still requiring correct implementation of the algorithms.
