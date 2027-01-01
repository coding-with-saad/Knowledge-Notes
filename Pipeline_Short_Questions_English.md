# Pipeline Branch / Control Hazards — Short Questions
**Lecture 3, slides 55–70 | English answers | 3–4 lines each**

## Q1. Define control hazard.
A control hazard occurs when a branch or jump changes the normal flow of instructions. The processor may not know the correct next instruction immediately. This can cause stalls or wrong-path instructions to be removed.

## Q2. What two things are required to resolve a branch?
A branch needs the **branch result** and the **branch target address**. The result tells whether the branch is taken or not taken. The target gives the address to fetch when it is taken.

## Q3. What is the next PC if a branch is not taken?
If a branch is not taken, execution continues with the next sequential instruction. Therefore, the next program counter is `PC + 4` in the MIPS example.

## Q4. Write the branch target address formula.
The branch target address is `PC + 4 + 4 × immediate`. The immediate is multiplied by four because MIPS instructions are word-aligned.

## Q5. What is branch penalty?
Branch penalty is the extra number of clock cycles lost because the processor waits for a branch decision or corrects a wrong prediction. A larger penalty increases CPI.

## Q6. What is branch frequency?
Branch frequency is the fraction or percentage of instructions that are branch instructions. It is used with branch penalty to calculate extra CPI.

## Q7. What is a branch stall?
A branch stall is a waiting cycle inserted because the processor does not yet know the correct next instruction after a branch. Stalls reduce pipeline performance.

## Q8. What does squash mean in a pipeline?
Squash means removing instructions fetched from the wrong path. These instructions must not update processor state or produce an incorrect result.

## Q9. What is predict-not-taken?
The processor assumes that a branch will not be taken and fetches the next sequential instruction. If the branch is actually taken, wrong-path instructions are squashed and fetching is redirected.

## Q10. What is predict-taken?
The processor assumes that a branch will be taken and fetches from the branch target. In the MIPS example, the target is not available early enough, so a one-cycle penalty remains.

## Q11. What is delayed branching?
Delayed branching makes a branch take effect after the next instruction. The following instruction occupies the branch delay slot and should perform useful work if it is safe.

## Q12. What is a branch delay slot?
A branch delay slot is the instruction position immediately after a delayed branch. The compiler tries to place a useful instruction there to avoid wasting a cycle.

## Q13. What is static branch prediction?
Static prediction uses a fixed rule to guess branch outcomes. The lecture's example predicts backward branches as taken and forward branches as not taken.

## Q14. What is dynamic branch prediction?
Dynamic prediction uses hardware to record recent actual branch behaviour. It uses this history to predict future outcomes and updates the history after a wrong prediction.

## Q15. What is a 1-bit predictor?
A 1-bit predictor stores the previous branch outcome as taken or not taken. It uses that bit as the next prediction and updates it after the branch is resolved.

## Q16. What is a 2-bit predictor?
A 2-bit predictor stores a prediction state using two bits. It is more stable than a 1-bit predictor because, in the lecture's description, two misses are needed to change the prediction.

## Q17. Why are backward branches often predicted taken?
Backward branches commonly occur in loops, where the branch is often taken to repeat the loop. Therefore, static prediction may predict backward branches as taken.

## Q18. What is the ideal CPI in these pipeline examples?
The lecture assumes an ideal CPI of 1 when there are no branch stalls. Branch penalties add extra cycles and increase the effective CPI.

## Q19. How does MIPS reduce branch delay?
MIPS moves the branch test to the ID stage and calculates the branch target there with an adder. This reduces branch delay from three cycles to one cycle in the lecture's example.

## Q20. What is the disadvantage of delayed branching?
Deeper pipelines may require more than one delay slot. Finding enough safe and useful instructions becomes difficult, so delayed branching has lost popularity compared with dynamic approaches.
