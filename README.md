# Week 1 — Intro Challenges

Foundational Python exercises covering basic algorithms and data structures.

## Structure

```
week1/
├── src/
│   ├── __init__.py
│   └── challenges.py      # implement functions here
├── tests/
│   ├── __init__.py
│   └── test_challenges.py # do not modify
├── pyproject.toml
└── README.md
```

## Challenges

| Function | Description | Complexity |
|---|---|---|
| `add(a, b)` | Sum two integers | O(1) |
| `is_even(n)` | Check if integer is even | O(1) |
| `linear_search(nums, target)` | First index of target, or `None` | O(n) |
| `count_occurrences(items, target)` | Count appearances of target | O(n) |
| `last_index(nums, target)` ⭐ | Last index of target, or `None` | O(n) |

⭐ = stretch challenge

## Setup

```bash
# From the repo root, install pytest if you haven't already
pip install pytest

# Run all tests
pytest -q

# Run with verbose output
pytest -v

# Run a specific test
pytest tests/test_challenges.py::test_linear_search_duplicates_returns_first
```

## Rules

- Only edit `src/challenges.py` — do not change function names or signatures.
- Stdlib only (no third-party packages).
- Keep solutions readable; clever one-liners are fine only if they stay clear.

## Tips

- **`linear_search`**: `enumerate()` gives you index and value in one loop.
- **`count_occurrences`**: accepts any `Iterable` — don't assume `len()` exists.
- **`last_index`**: iterate backwards with `range(len(nums) - 1, -1, -1)`.
- Python's `%` operator handles negative numbers correctly for `is_even`:
  `-4 % 2 == 0` → `True` ✓

## Expected output

```
$ pytest -q
..................       # all dots = all passing
20 passed in 0.05s
```