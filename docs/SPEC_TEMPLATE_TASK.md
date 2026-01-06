# Task Spec: [Function/Method Name]

**File:** `path/to/file.py`  
**Class:** `ClassName` (if applicable)

---

## Function Signature

```python
def function_name(param1: Type1, param2: Type2) -> ReturnType:
    """[Brief description of what this does]"""
```

---

## Behavior

**Input:**
- `param1`: [Description, valid values, constraints]
- `param2`: [Description, valid values, constraints]

**Output:**
- Returns: [What type, what it represents]
- Example: `ReturnValue(field=value)`

**Errors:**
- Raises `ErrorType` when [condition]

---

## Examples

```python
# Normal case
result = function_name("valid_input", 42)
# Returns: ExpectedValue

# Edge case
result = function_name("", 0)
# Returns: DefaultValue or raises ValueError

# Error case
function_name(None, -1)
# Raises: ValueError("param1 cannot be None")
```

---

## Test Cases

- [ ] Returns expected value for valid input
- [ ] Handles empty/zero values correctly
- [ ] Raises error for invalid input
- [ ] [Edge case 1]
- [ ] [Edge case 2]

---

## Notes

- [Implementation detail or constraint]
- [Related function or pattern to follow]
