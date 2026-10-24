# C Projects

Two small interactive C programs for practicing console input, branching, and numeric calculations.

## Included programs

| Program | What it demonstrates |
| --- | --- |
| `Calculator.c` | A two-value calculator with arithmetic operators and exponentiation. |
| `Unit Converter.c` | A menu-driven converter for temperature, currency, and mass units. |

Each program handles one calculation and exits. Run it again to try another input.

## Build and run

Build the programs separately because each source file defines its own `main`. The following commands use GCC in a Unix shell. Keep `-lm` after the calculator source so the linker can resolve `pow` and `sqrt`.

```bash
gcc Calculator.c -lm -o calculator
./calculator
```

The converter has a space in its filename; quote it when compiling from a shell:

```bash
gcc "Unit Converter.c" -o unit-converter
./unit-converter
```

For a quick check, run `printf '3 ^ 4\n' | ./calculator`. The result should be 81. The [console checks](docs/console-checks.md) cover fractional inputs, unsupported operators and unit conversions.

## Using the programs

`Calculator.c` expects a value, an operator, and a second value on one line. For example, entering `3 ^ 4` exercises the exponentiation path; the other documented arithmetic operators are `+`, `-`, `*`, and `/`.

`Unit Converter.c` first accepts one uppercase category letter:

- `T` for Fahrenheit/Celsius conversions;
- `C` for USD-to-Euro, JPY, or RMB examples; and
- `M` for ounces-to-pounds or grams-to-pounds examples.

After choosing a category, follow the numbered prompt shown by the program and enter an integer value.

## Notes and limitations

- Currency rates in `Unit Converter.c` are fixed constants in the source. They are useful for practicing control flow, not for current exchange-rate calculations.
- The converter takes whole numbers. It drops the fractional part of temperature results and prints mass and currency to two decimal places.
- These examples keep validation deliberately minimal. In particular, users should avoid division by zero in the calculator and follow the prompts' expected input format.
