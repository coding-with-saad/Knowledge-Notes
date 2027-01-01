# Pipeline Branch / Control Hazards — Long Questions
**Lecture 3, slides 55–70 | English answers | 10–12 lines each**

## Q1. What is a control hazard? Explain why branch instructions affect pipeline performance.
1. A control hazard occurs when a branch or jump changes the normal sequence of program execution.
2. The processor may not immediately know which instruction should be fetched next.
3. A branch requires two things: the branch result and the branch target address.
4. The branch result tells whether the branch is **taken** or **not taken**.
5. If it is not taken, the next address is normally `PC + 4`.
6. If it is taken, the target is `PC + 4 + 4 × immediate`.
7. In the lecture's pipeline, the branch result and target are calculated in the ALU stage.
8. Instructions may be fetched from the wrong path before the branch is resolved.
9. These instructions may need to be stalled or squashed.
10. This creates branch delay cycles and increases the average CPI.
11. Moving branch decision and target calculation to an earlier stage can reduce the penalty.

## Q2. Explain the four alternatives for handling branch hazards.
1. **Stall until branch direction is clear:** The processor pauses fetching until it knows whether the branch is taken.
2. This is simple, but waiting cycles reduce performance.
3. **Predict branch not taken:** The processor fetches the next sequential instructions.
4. If the branch is actually taken, the incorrectly fetched instructions are squashed.
5. This approach uses the already calculated `PC + 4` address.
6. **Predict branch taken:** The processor assumes the branch will be taken and fetches from the target.
7. In the MIPS pipeline described in the lecture, the target is not ready early enough.
8. Therefore, MIPS still has a one-cycle branch penalty with this approach.
9. **Delayed branch:** The branch takes effect after one following instruction.
10. The following instruction is called the branch delay-slot instruction.
11. The compiler tries to place a useful and safe instruction in the delay slot.

## Q3. What is delayed branching? Explain how branch delay slots are scheduled.
1. Delayed branching means that a branch takes effect after the instruction immediately following it.
2. That following instruction is called the **branch delay slot**.
3. In a five-stage pipeline, one delay slot gives time to determine the branch decision and target.
4. The compiler tries to fill this slot with a useful instruction instead of leaving it empty.
5. One option is to move an instruction from before the branch into the delay slot.
6. This is usually best when the instruction is independent of the branch and safe to execute.
7. A second option is to take an instruction from the branch target.
8. A third option is to take an instruction from the fall-through path.
9. Instructions from the target or fall-through path must be safe whichever way the branch goes.
10. The lecture says compilers fill about 60% of single delay slots.
11. About 80% of instructions placed there are useful, so around 48% of all slots are usefully filled.
12. Deeper pipelines may require more delay slots, making delayed branching less attractive.

## Q4. Explain how branch penalties affect CPI and pipeline speedup.
1. CPI is the average number of clock cycles required per instruction.
2. The lecture assumes an ideal CPI of 1 when there are no branch stalls.
3. Branch instructions may introduce extra stall cycles while the processor resolves a branch.
4. Average branch stall cycles per instruction equal branch frequency multiplied by branch penalty.
5. Therefore, for one branch category, effective CPI is `1 + (Branch Frequency × Branch Penalty)`.
6. For several branch categories, calculate frequency multiplied by penalty for each category.
7. Add all these products to obtain the extra CPI.
8. Add the extra CPI to the ideal CPI to get total CPI.
9. More branch instructions or a larger branch penalty increases CPI.
10. The lecture gives speedup as pipeline depth divided by `1 + (Branch Frequency × Branch Penalty)`.
11. Branch stalls therefore reduce the speedup of an ideal pipeline.
12. Reducing branch delay or predicting branches correctly improves performance.

## Q5. Compare static and dynamic branch prediction.
1. Branch prediction guesses a branch outcome before its actual result is available.
2. The processor fetches instructions according to this prediction.
3. A correction is needed when the prediction is wrong.
4. **Static branch prediction** uses a fixed rule based on typical branch behaviour.
5. The lecture's example predicts backward branches as taken.
6. Forward branches are predicted as not taken.
7. Static prediction does not learn from the recent run-time behaviour of each branch.
8. **Dynamic branch prediction** uses hardware to observe actual branch behaviour.
9. It may store recent history in a Branch Prediction Buffer or Branch History Table.
10. Prediction assumes future behaviour may continue the recent trend.
11. When a prediction is wrong, the processor corrects the fetch path and updates history.
12. Dynamic prediction adapts to branch behaviour but requires extra hardware.

## Q6. Explain 1-bit and 2-bit dynamic branch prediction.
1. Dynamic prediction uses hardware to record information about previous branch outcomes.
2. A **1-bit predictor** stores one bit indicating the recent outcome: taken or not taken.
3. This bit is used as the prediction for the next occurrence of the branch.
4. After the branch is resolved, the bit is updated to the actual outcome.
5. It is simple, but one unusual outcome can immediately change its prediction.
6. A **2-bit predictor** uses two bits to represent the prediction state.
7. It is more resistant to a single unusual branch outcome.
8. In the lecture's simplified description, two misses are needed to change the prediction.
9. This helps when a branch usually follows a stable pattern, such as a loop branch.
10. A 2-bit scheme generally avoids changing its prediction after only one incorrect result.
11. Both schemes use recent branch behaviour to guide future predictions.
12. They reduce branch stalls when their predictions are correct.

## Q7. Explain the MIPS approach to reducing branch delay.
1. In the original pipeline example, the branch result and target are calculated in the ALU stage.
2. This causes a three-cycle branch delay in the pipeline discussed in the lecture.
3. The delay can be reduced by finding the branch result earlier.
4. The target address should also be calculated earlier.
5. The MIPS solution moves the branch test to the ID, or instruction decode, stage.
6. An adder is also used in the ID stage to calculate the new program counter.
7. As a result, the branch delay is reduced from three cycles to one clock cycle.
8. A shorter branch delay means fewer instructions need to wait or be discarded.
9. This reduces the extra CPI caused by branches.
10. This improvement matters because branch instructions occur frequently in programs.
