# Test Spec: [Component/Function Being Tested]

**Test File:** `tests/[unit|integration]/test_[name].py`  
**Target:** `path/to/implementation.py`

---

## Test Cases Required

### Unit Tests

**Happy Path:**
- [ ] Test [normal behavior with valid input]
- [ ] Test [expected return value matches]

**Edge Cases:**
- [ ] Test [empty input handling]
- [ ] Test [boundary value]
- [ ] Test [null/None handling]

**Error Cases:**
- [ ] Test raises [ErrorType] when [condition]
- [ ] Test error message is [specific message]

**State/Side Effects:**
- [ ] Test [state change happens correctly]
- [ ] Test [no unintended side effects]

### Integration Tests (if applicable)

- [ ] Test integration with [external system/component]
- [ ] Test handles [external failure gracefully]

---

## Example Test Structure

```python
def test_[behavior]_when_[condition]():
    """Test that [expected] when [scenario]"""
    # Arrange
    setup_value = ...
    
    # Act
    result = function_under_test(setup_value)
    
    # Assert
    assert result == expected_value
    assert other_condition_is_true
```

---

## Edge Cases to Cover

1. [Edge case description and expected behavior]
2. [Edge case description and expected behavior]
3. [Edge case description and expected behavior]

---

## Test Data

**Valid inputs:**
- `input1 = [example]`
- `input2 = [example]`

**Invalid inputs:**
- `bad_input1 = [example]` → Expect [ErrorType]
- `bad_input2 = [example]` → Expect [ErrorType]
