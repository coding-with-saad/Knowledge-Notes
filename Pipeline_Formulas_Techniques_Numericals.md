# Branch / Control Hazard — Formulas, Techniques and Solved Numericals
**Lecture 3, slides 56–70**

## 1. Important formulas

| Purpose | Formula |
|---|---|
| Next PC when branch is not taken | `PC + 4` |
| Branch target when taken | `PC + 4 + 4 × immediate` |
| Extra CPI for one branch type | `Branch Frequency × Branch Penalty` |
| Total CPI (ideal CPI = 1) | `1 + Extra CPI` |
| Extra CPI for multiple branch types | `Σ (Frequencyᵢ × Penaltyᵢ)` |
| Pipeline speedup with branch penalty | `Pipeline Depth / [1 + (Branch Frequency × Branch Penalty)]` |

**Terms**
- **Branch frequency:** Convert percentage into decimal, e.g. 30% = 0.30.
- **Branch penalty:** Extra stall cycles per branch of that type.
- **Pipeline depth:** Number of pipeline stages.
- **Extra CPI:** Additional average cycles per instruction caused by branches.

## 2. How to solve formula questions

### A. CPI when branch frequency and penalty are given
1. Convert branch percentage into decimal.
2. Multiply branch frequency by branch penalty.
3. Add the result to ideal CPI (normally 1 in these lecture examples).
4. The answer is the effective CPI.

### B. When different branch types are given
1. Write the frequency and penalty for each branch category.
2. Multiply each frequency by its corresponding penalty.
3. Add all products to get extra CPI.
4. Add 1 to get total CPI.

### C. Pipeline speedup
1. Identify the pipeline depth.
2. Convert branch frequency to decimal.
3. Multiply branch frequency by branch penalty and add 1.
4. Divide pipeline depth by this value.

### D. Branch target address
1. Take the branch instruction's PC.
2. Add 4 to get the next sequential PC.
3. Multiply the immediate by 4.
4. Add both values: `PC + 4 + 4 × immediate`.

## 3. Solved numerical 1 — Calculate CPI

**Question:** A pipeline has an ideal CPI of 1. Branch instructions make up 30% of all instructions. Each branch causes a 3-cycle penalty. Find the effective CPI.

**Solution:**

Given:
- Ideal CPI = 1
- Branch frequency = 30% = 0.30
- Branch penalty = 3 cycles

Extra CPI = Branch Frequency × Branch Penalty

Extra CPI = `0.30 × 3 = 0.90`

Total CPI = `1 + 0.90`

**Answer: Total CPI = 1.90**

## 4. Solved numerical 2 — Multiple branch categories

**Question:** Branch frequencies are: unconditional = 4%, conditional not taken = 6%, and conditional taken = 10%. Under **predict-not-taken**, penalties are 2, 0, and 3 cycles respectively. Find extra CPI and total CPI.

**Solution:**

Convert frequencies:
- Unconditional = 0.04
- Conditional not taken = 0.06
- Conditional taken = 0.10

Extra CPI = `(0.04 × 2) + (0.06 × 0) + (0.10 × 3)`

Extra CPI = `0.08 + 0 + 0.30 = 0.38`

Total CPI = `1 + 0.38`

**Answer: Extra CPI = 0.38; Total CPI = 1.38**

## 5. Solved numerical 3 — Pipeline speedup

**Question:** A pipeline has 5 stages. Branch frequency is 20%, and branch penalty is 1 cycle. Find effective pipeline speedup using the lecture formula.

**Solution:**

Given:
- Pipeline depth = 5
- Branch frequency = 20% = 0.20
- Branch penalty = 1

`Pipeline Speedup = Pipeline Depth / [1 + (Branch Frequency × Branch Penalty)]`

`= 5 / [1 + (0.20 × 1)]`

`= 5 / 1.20`

`= 4.1667`

**Answer: Effective pipeline speedup ≈ 4.17 times**

## 6. Slide 64–65 table question — all three schemes

Given frequencies:
- Unconditional = 4% = 0.04
- Conditional not taken = 6% = 0.06
- Conditional taken = 10% = 0.10

| Scheme | Penalties (Unconditional, Untaken, Taken) | Extra CPI calculation | Extra CPI |
|---|---:|---|---:|
| Flush pipeline | 2, 3, 3 | `(0.04×2)+(0.06×3)+(0.10×3)` | **0.56** |
| Predict taken | 2, 3, 2 | `(0.04×2)+(0.06×3)+(0.10×2)` | **0.46** |
| Predict not taken | 2, 0, 3 | `(0.04×2)+(0.06×0)+(0.10×3)` | **0.38** |

If ideal CPI = 1:
- Flush pipeline total CPI = **1.56**
- Predict taken total CPI = **1.46**
- Predict not taken total CPI = **1.38**

According to these values, **predict not taken** has the lowest extra CPI.

## 7. Branch handling techniques — quick comparison

| Technique | Main idea | Important point |
|---|---|---|
| Stall | Wait for branch result | Simple, but loses cycles |
| Predict not taken | Fetch sequential instruction | Squash if branch is taken |
| Predict taken | Fetch branch target | MIPS example still has 1-cycle penalty |
| Delayed branch | Execute next instruction before branch takes effect | Compiler fills delay slot |
| Static prediction | Fixed prediction rule | Backward taken, forward not taken |
| Dynamic prediction | Use recent hardware history | 1-bit and 2-bit schemes |

## 8. Exam-focused reminders
- Convert percentages into decimals before multiplication.
- For multiple branch types, multiply each frequency by its own penalty.
- For speedup, use pipeline depth in the numerator.
- `PC + 4` is for the not-taken sequential path; `PC + 4 + 4 × immediate` is the taken branch target.
- The lecture's table gives predict-not-taken the lowest extra CPI: **0.38**.
