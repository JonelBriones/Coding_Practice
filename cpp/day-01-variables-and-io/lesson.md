# C++ Day 1: Variables, Types, and Input/Output

## Lesson

Every C++ program starts in `main`. The computer runs the lines inside it from top to bottom.

```cpp
#include <iostream>   // lets us use std::cin and std::cout
#include <string>     // lets us use std::string

int main() {
    std::cout << "Hello!" << std::endl;
    return 0;         // 0 means "finished with no errors"
}
```

### Variables
A variable is a named box that holds one value. In C++ you must say what *type* of value it holds.

| Type | Holds | Example |
|---|---|---|
| `int` | whole numbers | `int age = 20;` |
| `double` | decimal numbers | `double price = 4.99;` |
| `char` | one character | `char grade = 'A';` |
| `bool` | true or false | `bool done = false;` |
| `std::string` | text | `std::string name = "Jonel";` |

### Output and input
- `std::cout << x;` prints `x`. You can chain: `std::cout << "Age: " << age << "\n";`
- `std::cin >> x;` reads a value typed by the user into `x`.

```cpp
int age;
std::cout << "How old are you? ";
std::cin >> age;
std::cout << "Next year you will be " << age + 1 << "\n";
```

### Arithmetic gotcha: integer division
`7 / 2` is `3`, not `3.5`, because both sides are `int`. Use a `double` to keep the decimal: `7.0 / 2` is `3.5`.
`%` gives the remainder: `7 % 2` is `1`.

### Compile and run
```
g++ -std=c++17 main.cpp -o main
./main
```

## Problem 1 (warm-up): Temperature Converter
Ask the user for a temperature in Fahrenheit (it may have decimals) and print it in Celsius.

Formula: `C = (F - 32) * 5 / 9`

```
Enter temperature in F: 98.6
98.6 F is 37 C
```
Think about: what goes wrong if you store the temperature as an `int`?

## Problem 2: Receipt Splitter
Ask for:
1. The bill total (a decimal)
2. The tip percentage (a whole number, like 18)
3. The number of people (a whole number)

Print the tip amount, the total with tip, and how much each person pays.

```
Bill total: 84.50
Tip percent: 18
People: 3
Tip: 15.21
Total: 99.71
Each pays: 33.24
```
Hint: search for `std::fixed` and `std::setprecision(2)` from `<iomanip>` to show exactly 2 decimal places.

**Stretch:** also print how many whole dollars each person pays and the leftover cents, using `int` and `%`.
