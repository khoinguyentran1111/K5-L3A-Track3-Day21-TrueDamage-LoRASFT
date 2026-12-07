# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.10 | 0.07 | 1.00 | 946 | 17344 | live |
| base-tool-few | tool | few | 0.28 | 0.25 | 1.00 | 1918 | 14253 | live |
| base-sql-few | sql | few | 0.31 | 0.15 | 0.72 | 471 | 1651 | live |
| adapted-tool-zero | tool | zero | 0.96 | 0.95 | 1.00 | 1052 | 3456 | live |
| adapted-sql-few | sql | few | 0.44 | 0.38 | 0.99 | 471 | 1164 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.25,
  "adapted": 0.95
 },
 "tokens_per_solved": {
  "base_best": 14253,
  "adapted": 3456
 },
 "regression": {
  "contract": "sql",
  "base": 0.15,
  "adapted": 0.3833,
  "delta": 0.2333
 }
}
```
