# C++ Day 2: Conditionals (if, else, switch)

Builds on Day 1: you can already read input into variables and print results. Today your program makes **decisions** based on that input.

## Lesson

### Comparison operators
These produce a `bool` (`true` or `false`).

| Operator | Meaning |
|---|---|
| `==` | equal to (two equals signs!) |
| `!=` | not equal to |
| `<` `>` | less than, greater than |
| `<=` `>=` | less/greater than or equal to |

### if / else if / else
```cpp
int score;
std::cin >> score;

if (score >= 90) {
    std::cout << "A\n";
} else if (score >= 80) {
    std::cout << "B\n";
} else {
    std::cout << "Below B\n";
}
```
C++ checks each condition top to bottom and runs **only the first** block that is true.

### Logical operators
Combine conditions:
- `&&` and: both must be true. `age >= 13 && age <= 19`
- `||` or: at least one is true. `day == 6 || day == 7`
- `!` not: flips true/false. `!done`

### switch
When you compare one variable against several exact values, `switch` is cleaner:
```cpp
char choice;
std::cin >> choice;

switch (choice) {
    case 'a':
        std::cout << "Add\n";
        break;
    case 's':
        std::cout << "Subtract\n";
        break;
    default:
        std::cout << "Unknown\n";
}
```
Don't forget `break`. Without it, the code "falls through" into the next case.
`switch` works with `int` and `char`, but **not** with `std::string` or `double`.

### Common bugs
- `if (x = 5)` assigns 5 to `x` and is always true. You meant `if (x == 5)`.
- Comparing decimals with `==` is risky: `0.1 + 0.2 == 0.3` is `false`! Compare with a small tolerance instead.
- A stray semicolon, `if (x > 0);`, ends the `if` immediately, so the block below always runs.

## Problem 1 (warm-up): Even, Odd, and Sign
Read one integer and print two facts about it: whether it's positive, negative, or zero, and whether it's even or odd.

```
Enter a number: -7
-7 is negative and odd
```
Hint: Day 1's `%` operator tells you about even and odd. Watch out: in C++, `-7 % 2` is `-1`, not `1`.

## Problem 2: Simple Calculator
Read two decimal numbers and an operator character (`+`, `-`, `*`, `/`). Print the result using a `switch` on the operator.

```
Enter expression: 12.5 * 4
12.5 * 4 = 50
```
- If the operator isn't one of the four, print `Unknown operator`.
- If the user divides by zero, print `Cannot divide by zero` instead of a result.

Hint: `std::cin >> a >> op >> b;` reads `12.5 * 4` in one line.

**Stretch:** add `%` for remainder, which only works on whole numbers. If either number has a decimal part, print an error. (Hint: compare a `double` to itself cast as an `int`.)
