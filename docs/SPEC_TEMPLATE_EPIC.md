# Spec: [Component Name] - [Feature/Method Name]

**Status:** Draft | In Progress | Ready for Implementation | Complete  
**Owner:** [Your Name]  
**Created:** [Date]  
**Last Updated:** [Date]

---

## Context

[Brief description of where this fits in the overall architecture. Reference CONTEXT.md sections if applicable.]

**Related Components:**
- [Component A]: [How they interact]
- [Component B]: [Dependencies]

**Background/Motivation:**
[Why are we building this? What problem does it solve?]

---

## Scope

### In Scope
- [ ] [Specific feature/function 1]
- [ ] [Specific feature/function 2]
- [ ] [Specific feature/function 3]

### Out of Scope (Future Work)
- ❌ [Feature X - separate task]
- ❌ [Feature Y - not needed for MVP]
- ❌ [Feature Z - different component's responsibility]

---

## Requirements

### Functional Requirements
1. [Must do X when Y happens]
2. [Must validate Z before processing]
3. [Must handle edge case A]

### Non-Functional Requirements
- **Performance:** [e.g., Must complete in <500ms]
- **Reliability:** [e.g., Must handle network failures gracefully]
- **Security:** [e.g., Must validate input, no SQL injection]
- **Maintainability:** [e.g., Must follow existing code conventions]

---

## Interface Specification

### Function/Method Signature(s)

```python
def method_name(param1: Type1, param2: Type2) -> ReturnType:
    """
    [Brief description of what this does]
    
    Args:
        param1: [Description, valid values, constraints]
        param2: [Description, valid values, constraints]
        
    Returns:
        [Description of return value, structure]
        
    Raises:
        ErrorType1: [When this is raised]
        ErrorType2: [When this is raised]
        
    Example:
        >>> result = method_name("example", 42)
        >>> print(result)
        ExpectedOutput(...)
    """
```

### Input Specifications

**Parameter 1: `param1`**
- **Type:** `Type1`
- **Valid Values:** [e.g., Non-empty string, max 100 chars]
- **Example:** `"example-value"`
- **Invalid Cases:** [What should be rejected]

**Parameter 2: `param2`**
- **Type:** `Type2`
- **Valid Values:** [Range, enum values, etc.]
- **Example:** `42`
- **Default:** [If applicable]

### Output Specifications

**Return Type:** `ReturnType`

**Structure:**
```python
ReturnType(
    field1=value1,  # Type: str, Description: ...
    field2=value2,  # Type: int, Description: ...
    field3=value3   # Type: Optional[bool], Description: ...
)
```

**Example Success Response:**
```python
SuccessResult(
    status="success",
    data={"key": "value"},
    timestamp=datetime(2026, 1, 5, 12, 0, 0)
)
```

**Example Error Response:**
```python
# Raises CustomError with message
CustomError("Detailed error message explaining what went wrong")
```

### Edge Cases & Error Handling

| Scenario | Expected Behavior | Error/Return Value |
|----------|-------------------|-------------------|
| Input is None | [Validate and reject] | `ValueError("param cannot be None")` |
| Resource not found | [Return default or raise] | `NotFoundError(...)` or `None` |
| Network timeout | [Retry or fail] | `TimeoutError(...)` after 3 retries |
| Invalid state | [Log and skip] | `None` + log warning |

---

## Test Specifications

### Unit Tests (Fast, No Infrastructure)

```python
def test_[behavior]_when_[condition]():
    """Test that [expected outcome] when [specific condition]"""
    # Arrange
    [Setup test data]
    
    # Act
    result = method_name([inputs])
    
    # Assert
    assert result.[field] == expected_value
```

**Required Test Cases:**
- [ ] `test_returns_expected_value_for_valid_input()`
- [ ] `test_raises_error_for_invalid_input()`
- [ ] `test_handles_none_input_gracefully()`
- [ ] `test_processes_edge_case_correctly()`
- [ ] `test_[specific_business_logic]()`

### Integration Tests (With Infrastructure)

```python
@pytest.mark.integration
def test_[integration_scenario]():
    """Test actual interaction with [external system]"""
    # Setup test container/mock service
    # Exercise real code path
    # Verify side effects
```

**Required Integration Tests:**
- [ ] `test_[component]_integration_with_[external_system]()`
- [ ] `test_handles_[external_system]_failure()`

### Edge Case Tests

**Specific scenarios to test:**
1. [Edge case 1 description]
2. [Edge case 2 description]
3. [Edge case 3 description]

---

## Implementation Guidance

### Technology/Library Constraints
- **Must use:** [Specific library/framework]
- **Must NOT use:** [Forbidden approaches]
- **Version requirements:** [e.g., Python 3.11+, Docker 24+]

### Design Decisions

**Decision 1: [Choice Made]**
- **Rationale:** [Why we chose this]
- **Alternatives considered:** [What we didn't choose and why]
- **Trade-offs:** [What we're accepting]

**Decision 2: [Choice Made]**
- **Rationale:** [Why]
- **Alternatives considered:** [What else]
- **Trade-offs:** [Costs]

### Code Location
- **Primary file:** `path/to/implementation.py`
- **Tests:** `tests/unit/test_implementation.py`, `tests/integration/test_implementation_integration.py`
- **Related files:** [Other files that need updates]

### Conventions to Follow
- **Naming:** [snake_case for functions, PascalCase for classes]
- **Error handling:** [Follow patterns in `common/errors.py`]
- **Logging:** [Use structured logging, see `common/logger.py`]
- **Documentation:** [Docstrings required, examples preferred]

### Integration Points

**Calls/Depends On:**
- `ComponentA.method()` - [What it does, what we expect]
- `ExternalLibrary.api()` - [Version, docs link]

**Called By:**
- `ComponentB.workflow()` - [When and why]
- `ComponentC.process()` - [Context]

**Configuration:**
- Reads: `config.SETTING_NAME` - [What it controls]
- Writes: [If applicable]

---

## Data Structures

### Input Data Structures

```python
@dataclass
class InputModel:
    """[Description of this input structure]"""
    field1: str  # [Description, constraints]
    field2: int  # [Description, valid range]
    field3: Optional[List[str]] = None  # [Description, default]
```

### Output Data Structures

```python
@dataclass
class OutputModel:
    """[Description of this output structure]"""
    result: str  # [Description]
    metadata: Dict[str, Any]  # [What's included]
    timestamp: datetime  # [When this was generated]
```

---

## Examples

### Happy Path Example

```python
# Scenario: [Normal use case description]
input_data = InputModel(
    field1="example",
    field2=42
)

result = component.method_name(input_data)

assert result.status == "success"
assert result.data["key"] == "expected_value"
```

### Error Case Example

```python
# Scenario: [Error condition description]
invalid_input = InputModel(
    field1="",  # Invalid: empty string
    field2=-1   # Invalid: negative value
)

with pytest.raises(ValidationError) as exc:
    component.method_name(invalid_input)

assert "field1 cannot be empty" in str(exc.value)
```

### Complex Scenario Example

```python
# Scenario: [Multi-step or complex interaction]
# Step 1: [Setup]
# Step 2: [Action]
# Step 3: [Verification]
```

---

## Dependencies

### External Dependencies
- **Library X** (version Y): [Why needed, what features used]
- **Service Z**: [When accessed, authentication requirements]

### Internal Dependencies
- **Component A**: [What we use from it]
- **Module B**: [How we interact]

### Configuration Requirements
```yaml
# Required environment variables or config
SETTING_NAME: "value"  # Description: [What this controls]
ANOTHER_SETTING: 123    # Description: [Valid range, default]
```

---

## Constraints & Limitations

### Technical Constraints
- [e.g., Must work with Docker socket on host]
- [e.g., Cannot make external network calls in this context]
- [e.g., Limited to 256MB memory]

### Performance Constraints
- [e.g., Must complete within 500ms]
- [e.g., Must handle 100 concurrent requests]
- [e.g., Database queries must use indexes]

### Security Constraints
- [e.g., Must sanitize all user input]
- [e.g., Must use encrypted connections]
- [e.g., Must validate JWT tokens]

### Known Limitations
- [e.g., Does not support feature X in this version]
- [e.g., Race condition possible if Y and Z happen simultaneously]
- [e.g., Assumes single-threaded execution]

---

## Success Criteria

### Definition of Done
- [ ] All required test cases pass
- [ ] Integration tests pass with real infrastructure
- [ ] Code review approved by [reviewer]
- [ ] Documentation updated (README, API docs)
- [ ] Type hints validated with mypy/pylance
- [ ] No linter warnings (pylint, ruff)
- [ ] Manual testing completed for [scenarios]
- [ ] Performance benchmarks met
- [ ] Security review completed (if applicable)

### Acceptance Criteria
- [ ] [Specific user-facing behavior works]
- [ ] [Error messages are clear and actionable]
- [ ] [Logging provides useful debug information]
- [ ] [Graceful degradation when [dependency] unavailable]

---

## References

### Architecture Documents
- [CONTEXT.md](../CONTEXT.md) - [Relevant section]
- [Component README](../path/to/README.md)

### Related Specs
- [Spec: Related Feature](./related-spec.md)
- [Spec: Dependency Component](./dependency-spec.md)

### External Documentation
- [Library X Documentation](https://example.com/docs)
- [API Reference](https://example.com/api)
- [Design Pattern Used](https://refactoring.guru/pattern)

### Similar/Example Code
- `path/to/similar_implementation.py` - [What pattern to follow]
- `path/to/reference.py` - [Good example of X]

---

## Implementation Notes

### Gotchas & Pitfalls
- ⚠️ [Watch out for X when doing Y]
- ⚠️ [Common mistake: Z, instead do W]
- ⚠️ [Edge case that's easy to miss: ...]

### Helpful Patterns
- ✅ [Use pattern A for scenario B]
- ✅ [Follow example in file C]
- ✅ [Refer to utility function D for E]

### Future Enhancements
- 🔮 [Nice to have: Feature X]
- 🔮 [Possible optimization: Y]
- 🔮 [Consider refactoring to Z if...]

---

## Open Questions

- [ ] [Question 1 about ambiguity or uncertainty]
- [ ] [Question 2 needing stakeholder input]
- [ ] [Question 3 technical decision pending]

---

## Change Log

### [Date] - [Version/Status Change]
- [What changed and why]
- [Decisions made]
- [Feedback incorporated]
