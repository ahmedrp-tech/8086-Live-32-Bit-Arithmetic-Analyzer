# 8086 32-bit arithmetic analyzer

A single EMU8086 assembly program that does the arithmetic the 8086 cannot do in one instruction: 32-bit add and subtract, 32 x 32 to 64-bit multiply, and 32 / 16 division, all in 16-bit real mode, with the carry and borrow flags reported afterwards.

Written for a microprocessors course as a five-person team project; the section headers in the source keep the original member split (input handling, add, sub, multiply and divide, analyzer and formatting).

## What it does

- Reads two 32-bit numbers as four 4-digit hexadecimal words (`NUM1 HIGH`, `NUM1 LOW`, `NUM2 HIGH`, `NUM2 LOW`) through DOS interrupt 21h.
- Menu: enter the two numbers, then add, subtract, multiply, divide, or analyze the last result.
- `add32` and `sub32` work on the two 16-bit halves with `ADC`/`SBB`, so carry or borrow crosses the word boundary, then report the flag.
- `mul32` builds the full 32 x 32 to 64-bit product from four 16-bit partial products and prints it as `res3:res2:res1:res0`.
- `div32` divides a 32-bit dividend by the low 16 bits of the second operand, with a divide-by-zero check before the `DIV`.
- `ANALYZE` prints both operands, the result in 32-bit or 64-bit form depending on the last operation, the last operation performed, and the carry and borrow state.
- Hex input and output are converted by hand (`read_hex4`, `print_hex16`), since real mode has no formatted print.

## Run it

1. Install EMU8086, which ships its own assembler and emulator.
2. Open `Project 8086 Live 32_bit Arithmetic Analyzer.asm`.
3. Assemble, then emulate or build the EXE.

The program targets the 8086 real-mode 16-bit model and DOS interrupts (`INT 21h`); it will not assemble unchanged with a 32-bit assembler.

Example session:

```text
NUM1 HIGH = 1234   NUM1 LOW = 5678      -> 0x12345678
NUM2 HIGH = 0000   NUM2 LOW = 8000      -> 0x00008000
ADD  -> 32-bit result, carry flag reported
MUL  -> 64-bit result printed as res3:res2:res1:res0
```

## Limits

- Division is 32 / 16 only, because `DIV` takes a 32-bit dividend in `DX:AX` and a 16-bit divisor.
- Input is fixed-format hexadecimal. Invalid input is reported and the program returns to the menu rather than recovering mid-entry.
- One file, DOS-style text menu, no build system: the course required a single program.

## Files

| File | Contents |
| --- | --- |
| `Project 8086 Live 32_bit Arithmetic Analyzer.asm` | The whole program: data messages, utilities, arithmetic procedures, analyzer, menu loop |
