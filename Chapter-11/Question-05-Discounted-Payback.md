# Chapter 11 — Question 5: Discounted Payback

## Original question
Project L requires an initial outlay at t = 0 of $50,000, its expected cash inflows are $12,000 per year for 9 years, and its WACC is 12%. What is the project's discounted payback? Do not round intermediate calculations. Round your answer to two decimal places.

## Solution
Discount each annual inflow using PV = 12000 / 1.12^t. Accumulate until the initial cost is recovered.

| Year | Discounted inflow | Cumulative PV |
|---|---|---|
| 1 | 10714.285714285714 | 10714.285714285714 |
| 2 | 9566.326530612243 | 20280.61224489796 |
| 3 | 8541.36297376093 | 28821.97521865889 |
| 4 | 7626.216940857973 | 36448.19215951686 |
| 5 | 6809.1222686231895 | 43257.31442814005 |
| 6 | 6079.573454127847 | 49336.887882267896 |
| 7 | 5428.19058404272 | 54765.07846631062 |

Discounted payback = 6 + (50000 - 49336.887882267896) / 5428.19058404272 = 6.12 years.

## HP 10bII+ method
Set P/YR=1, END mode, I/YR=12, PMT=12000, FV=0. Enter N=6 and solve PV to get cumulative discounted inflows through year 6 (absolute value). Enter N=7 and solve PV; subtract the cumulative PV through year 6 to get year 7 discounted inflow. Use full precision in the fraction. Regular payback ignores WACC; discounted payback incorporates it.
