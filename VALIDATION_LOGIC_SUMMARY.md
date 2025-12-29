# Validation Logic Summary

## Current Implementation

### 1. **validate_llm_response()** Function
- Validates that LLM response is proper JSON format
- Checks that response length is below 150 characters
- Extracts and verifies the 'label' field exists
- Returns `(is_valid, parsed_label)` tuple

**Validation Criteria:**
- Response must be a string and not empty
- Response length: **< 150 characters**
- Response must be valid JSON
- JSON must contain 'label' field with a value

### 2. **reprocess_row_with_llm()** Function
- **Max retries: 5 iterations** (increased from 3)
- Keeps calling the LLM classifier if validation fails
- Only exits early if validation passes
- If all 5 retries fail, returns a result dict with validation_passed=False

**Retry Logic:**
```python
for attempt in range(5):  # max_retries=5
    llm_response = process_single_response(response_value, prompt)
    is_valid, label = validate_llm_response(llm_response)
    
    if is_valid and label:
        # Return immediately on successful validation
        return {'validation_passed': True, ...}
    # Otherwise continue to next retry
        
# After all 5 attempts fail
return {'validation_passed': False, ...}
```

**Return Dictionary Contains:**
- `llm_response`: The last LLM response
- `label`: The extracted label (None if validation failed)
- `label_length`: Length of the label
- `retry_count`: Number of retries (0-4 for attempts 1-5)
- `validation_passed`: Boolean indicating if validation succeeded

### 3. **process_category_column()** Function
- Now checks `llm_result['validation_passed']` before updating DataFrame
- Only updates if validation passed AND label exists
- Includes retry count in verbose output
- Shows validation failures with retry count

### 4. **Test Section** Updates
- Uses `reprocess_row_with_llm()` directly with max_retries=5
- Displays which attempt validation passed on
- Shows retry count in results
- Displays last response if all retries failed
- Proper Excel row numbering (adds 2 to pandas index)

## Test Results Display

```
q1_response_category:
  Row (0-based index): 0 (Excel row: 2)
  Original category: '...'
  Response: '...'
  
  Processing with deepseek (max 5 retries)...
  ✓ Validation PASSED on attempt 2
  New label: '...'
  Length: 85 → 12 chars
  ✓ Updated in DataFrame
```

## Summary Stats

- **Total retries configured:** 5 attempts per row
- **Validation checks:** 3 criteria (JSON format, length, label field)
- **Early exit:** Yes, returns on first successful validation
- **Failure tracking:** Full retry history in return dict
- **DataFrame updates:** Only on successful validation
