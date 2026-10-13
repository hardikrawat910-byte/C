# C Programming Practice

Short C programs I wrote while learning the language in my first year of B.Tech (EXTC). Each file is a single program you can compile and run on its own.

## Programs

| Folder | Program | What it does |
| --- | --- | --- |
| `Basic/` | `hello.c` | My first program on Linux: prints a greeting |
|  | `even_odd.c` | Says whether a number is even or odd, and positive, negative or zero |
|  | `largestnum.c` | Finds the largest of three numbers |
|  | `reversenum.c` | Reverses the digits of a number |
|  | `swappingnum.c`, `swappingnumber.c` | Swap two numbers, with and without a third variable |
|  | `compound_interest.c` | Calculates compound interest (uses `math.h`) |
| `Numbers/` | `primenum.c` | Checks whether a number is prime |
|  | `armstrong.c` | Checks for an Armstrong number |
|  | `palindrome.c` | Checks whether a number is a palindrome |
|  | `factorial.c` | Calculates a factorial |
|  | `fibonacci.c` | Prints the Fibonacci series |
|  | `leapyear.c` | Checks for a leap year |
|  | `second_largest.c` | Finds the second-largest element of an array |
|  | `calculator.c` | A four-operation calculator using `switch` |
| `array/` | `arraysum.c` | Adds up the elements of an array |

## How to run

You need GCC (Linux, macOS, WSL, or MinGW on Windows).

```bash
gcc Numbers/factorial.c -o factorial
./factorial
```

Programs that use `math.h` need `-lm` on Linux:

```bash
gcc Basic/compound_interest.c -o compound_interest -lm
```

All programs compile with `gcc -Wall` with no errors. Older Turbo C calls such as `clrscr()`, `getch()` and `conio.h` were removed so the code builds with standard compilers.

## Author

**Hardik Rawat**, B.Tech Electronics & Telecommunication, SIES Graduate School of Technology · [GitHub](https://github.com/hardikrawat910-byte)
