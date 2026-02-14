# JSON Sales Aggregation

You are given a JSON file at `/app/input.json` containing an array of sales records. Each record has the following fields:

- `product` (string): The product name.
- `category` (string): The product category.
- `quantity` (integer): Number of units sold.
- `price` (float): Price per unit.

## Your Task

1. Read the file `/app/input.json`.
2. Group the records by `category`.
3. For each category, compute the **total revenue** as the sum of `quantity * price` for all records in that category. Round each total to **2 decimal places**.
4. Produce an output JSON array sorted **alphabetically by category name**.
5. Each element in the output array must be an object with two keys:
   - `category` (string)
   - `total_revenue` (float, rounded to 2 decimal places)
6. Write the result to `/app/output.json` with an indent of 2 spaces.

## Example

Given input:

```json
[
  { "product": "Apple", "category": "Fruit", "quantity": 10, "price": 1.5 },
  { "product": "Banana", "category": "Fruit", "quantity": 5, "price": 0.75 },
  { "product": "Carrot", "category": "Vegetable", "quantity": 8, "price": 2.0 }
]
```

Expected output (`/app/output.json`):

```json
[
  {
    "category": "Fruit",
    "total_revenue": 18.75
  },
  {
    "category": "Vegetable",
    "total_revenue": 16.0
  }
]
```
