# Checking the console programs

Run these examples in a shell after [building both executables](../README.md#build-and-run). Each command starts a fresh process. Quotes keep the shell from expanding the multiplication sign into a list of files.

## Calculator

```sh
printf '%s\n' '3 ^ 4' | ./calculator
printf '%s\n' '2.5 * 4' | ./calculator
printf '%s\n' '7 % 2' | ./calculator
```

Look for `81`, `10` and `Fail.`, in that order. The last input checks how the switch handles an unsupported operator. The program returns zero even on that path, so a test needs to inspect the output.

There is a square-root branch in the [source](../Calculator.c), but typing a space cannot select it. The space before `%c` in the input format consumes whitespace before reading the operator.

## Unit converter

Each line of input answers one prompt. The examples send the category, menu selection and quantity together.

| Command | Expected last line |
| --- | --- |
| `printf 'T\n1\n33\n' \| ./unit-converter` | `Celcius: 0` |
| `printf 'T\n2\n100\n' \| ./unit-converter` | `Fahrenheit: 212` |
| `printf 'M\n1\n24\n' \| ./unit-converter` | `Pounds: 1.50` |
| `printf 'M\n2\n1000\n' \| ./unit-converter` | `Pounds: 2.20` |

The first row preserves the spelling printed by the program. It also checks truncation. At 33 °F the result is about 0.56 °C, which becomes zero in the integer variable.
