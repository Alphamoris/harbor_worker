# JSON Sales Aggregation Task

A Harbor task that reads sales data from a JSON file, aggregates revenue by category, and outputs sorted results.

## Task Description

This task requires an agent to:

1. Read sales records from `/app/input.json`
2. Group records by product category
3. Calculate total revenue per category (quantity × price)
4. Sort results alphabetically by category
5. Write formatted JSON output to `/app/output.json`

**Difficulty:** Easy  
**Category:** Data Processing  
**Estimated Time:** 10-30 minutes

## Task Structure

```
json-sales-aggregation/
├── task.toml              # Task metadata and configuration
├── instruction.md         # Detailed task instructions for agents
├── environment/
│   ├── Dockerfile         # Python 3.13-slim container
│   └── input.json         # Sample sales data (12 records)
├── solution/
│   └── solve.sh           # Reference solution script
├── tests/
│   ├── test.sh            # Test runner using pytest
│   └── test_outputs.py    # 6 test cases validating output
└── README.md              # This file
```

## Input Data

The input file contains sales records with fields:

- `product` (string): Product name
- `category` (string): Product category
- `quantity` (integer): Units sold
- `price` (float): Price per unit

Sample categories: Electronics, Groceries, Clothing, Books, Stationery

## Expected Output Format

```json
[
  {
    "category": "Books",
    "total_revenue": 537.88
  },
  {
    "category": "Clothing",
    "total_revenue": 384.92
  }
]
```

## Validation Results

### Oracle Test (Reference Solution)

The Oracle test runs the reference solution to verify the task is solvable.

**Result:** ✅ **PASSED** - Mean: 1.000

#### Test Execution

![Oracle Test Running](../image.png)
_Oracle test execution in progress_

![Oracle Test Result](../image%20copy.png)
_Oracle test completed successfully with Mean: 1.000_

### NOP Test (No-Operation)

The NOP test verifies the task doesn't auto-pass without agent intervention.

**Result:** ✅ **PASSED** - Mean: 0.000

Run command:

```bash
uv run harbor run --agent nop --path harbor_tasks/json-sales-aggregation --job-name test-nop
```

## Running the Tests

### Prerequisites

- Docker Desktop (running)
- WSL 2 (for Windows)
- `uv` package manager

### Oracle Test

```bash
uv run harbor run --agent oracle --path harbor_tasks/json-sales-aggregation --job-name test-oracle
```

### NOP Test

```bash
uv run harbor run --agent nop --path harbor_tasks/json-sales-aggregation --job-name test-nop
```

### Linting

```bash
uvx ruff check harbor_tasks/json-sales-aggregation
```

## Test Cases

The task includes 6 comprehensive test cases:

1. `test_output_file_exists` - Verifies output file creation
2. `test_output_is_valid_json` - Validates JSON syntax
3. `test_output_is_list` - Checks array structure
4. `test_output_has_correct_length` - Verifies category count
5. `test_output_categories_sorted` - Ensures alphabetical sorting
6. `test_output_matches_expected` - Validates revenue calculations

## Success Criteria

- ✅ Oracle test returns 1.0 (solution works)
- ✅ NOP test returns 0.0 (task doesn't auto-pass)
- ✅ All ruff linting checks pass
- ✅ Uses absolute paths (/app/...)
- ✅ Solution computes answer (no hardcoding)
- ✅ All test cases have docstrings
- ✅ Canary GUID present in all files

## Author

**Alphamoris**
Dhanush Kumar S
Created: February 2026
