# Chapter 11 — Question 3: Modified Internal Rate of Return (MIRR)

## Original question
Project L requires an initial outlay at t = 0 of $60,000; its expected cash inflows are $9,000 per year for 9 years, and its WACC is 9%. What is the project's MIRR? Do not round intermediate calculations. Round your answer to two decimal places.

## Solution
Terminal value = 9000 × [(1.09^9 - 1)/0.09] = 117189.32794423109.
MIRR = (terminal value / 60000)^(1/9) - 1 = 7.72%.

## HP 10bII+ method
Set P/YR = 1 and END mode. Enter N=9, I/YR=9, PV=0, PMT=-9000, solve FV. Keep the full FV in the register. Enter PV=-60000, PMT=0, keep N=9, solve I/YR. MIRR reinvests inflows at WACC. Compare MIRR to WACC after calculation.
