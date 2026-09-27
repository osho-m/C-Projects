# C Projects

Two small interactive C programs for practicing console input, branching, and numeric calculations.

## Included programs

| Program | What it demonstrates |
| --- | --- |
| `Calculator.c` | A two-value calculator with arithmetic operators and exponentiation. |
| `Unit Converter.c` | A menu-driven converter for temperature, currency, and mass units. |

Both programs read values from standard input and print their result to the terminal. They are intentionally compact learning examples rather than production-ready utilities.

## Build and run

Use any C compiler. The calculator calls `pow` from the math library, so link it with `-lm` on toolchains that require it:

```bash
gcc Calculator.c -lm -o calculator
./calculator
```

The converter has a space in its filename; quote it when compiling from a shell:

```bash
gcc "Unit Converter.c" -o unit-converter
./unit-converter
```
