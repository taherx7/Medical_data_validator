# Medical Data Validator

A Python utility that validates the structure and format of medical records stored as a list of dictionaries.

## Features

- Validates that the data is a list or tuple of dictionaries
- Checks that each record contains all required keys
- Validates data types and formats for each field
- Reports specific invalid fields with their values and position

## Requirements

- Python 3.6+
- No external libraries (uses built-in `re` module)

## Usage

```python
from Medical_data_validator import validate

records = [
    {
        'patient_id': 'P1001',
        'age': 34,
        'gender': 'Female',
        'diagnosis': 'Hypertension',
        'medications': ['Lisinopril'],
        'last_visit_id': 'V2301',
    }
]

validate(records)
```

## Validation Rules

| Field | Rule |
|-------|------|
| `patient_id` | String matching pattern `P` or `p` followed by digits |
| `age` | Integer, must be 18 or older |
| `gender` | String, must be `male` or `female` (case-insensitive) |
| `diagnosis` | String or None |
| `medications` | List of strings |
| `last_visit_id` | String matching pattern `V` or `v` followed by digits |

## Output Examples

**Valid data:**
