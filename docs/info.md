<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project puts a 5-row generalized pipeline cellular array (GPCA) on a Tiny Tapeout tile. The array is built from
35 arithmetic cells and 5 control cells (Mavi's generic `PipelineArray.v` with N = 5) and computes multiplication,
squaring, square root and division depending on the mode input X and how the operands are placed.

The raw array needs 30 input bits (X, P[1:5], B[1:7], C[1:7], A[1:10]) and gives 16 output bits (F[1:5], S[1:11]).
A tile only has 8 inputs and 8 outputs, so the array sits behind the same serial wrapper used for the author's
Assignment 12/13 MOSIS chips:

- **Load:** while `shift` (ui[0]) = 1, every rising clock shifts three bits {sin0, sin1, sin2} = ui[1..3] into a 30-bit
  input register, MSB first. The input word is {X, P, B, C, A}, so loading takes 10 clocks.
- **Read:** when `shift` drops to 0, the first clock captures {F, S} into a 16-bit output register. sout0..sout3 on
  uo[0..3] show the top nibble, and each later clock moves the next nibble out (4 nibbles in total).

`rst_n` (active low) clears both registers.

## How to test

For each operation, hold `shift` high and clock in the 30-bit word three bits at a time, then drop `shift` and read
four nibbles. The cocotb testbench in `test/test.py` does this for the four operations below and checks the results.

| Operation | X | P     | B       | C       | A          | Result                         |
|-----------|---|-------|---------|---------|------------|--------------------------------|
| 7 × 5     | 0 | 00101 | 1110000 | 1110000 | 0000000000 | S = 01000110000 → 100011 = 35  |
| 5²        | 0 | 10100 | 0011100 | 0100000 | 0000000000 | S = 00110010000 → 11001 = 25   |
| √25       | 1 | 00000 | 0011100 | 0100000 | 0110010000 | F = 10100 → 101 = 5            |
| 25 ÷ 5    | 1 | 00000 | 1010000 | 1010000 | 1100100000 | F = 01010 → 0101 = 5           |

## External hardware

None. Four switches (shift, sin0..sin2), a push-button clock and four LEDs (sout0..sout3) are enough.
