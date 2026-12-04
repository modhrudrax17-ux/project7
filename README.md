# Multi-Utility Toolkit

A modular Python console application that provides useful tools for date and time operations, mathematics, random data generation, UUID creation, file handling, and module exploration.

## Project Overview

This project demonstrates how to organize a Python program using functions, modules, and a main menu. It uses several built-in Python modules, including `datetime`, `time`, `math`, `random`, `string`, `uuid`, and `os`.

## Features

- Display the current date and time
- Calculate the difference between two dates
- Format the current date
- Run a countdown timer
- Calculate factorial, compound interest, areas, trigonometry, and square roots
- Generate random numbers, lists, passwords, OTPs, and samples
- Play a simple dice game
- Generate a unique UUID
- Create, write, read, append, and check files
- Explore module attributes using `dir()`
- Exit the program

## Requirements

- Python 3.x

No external libraries or packages are required.

## How to Run

1. Save the Python code in a file, for example:

   ```bash
   multi_utility_toolkit.py
   ```

2. Open a terminal or command prompt.

3. Run the program using:

   ```bash
   python multi_utility_toolkit.py
   ```

   On some systems, you may need to use:

   ```bash
   python3 multi_utility_toolkit.py
   ```

## Main Menu

| Option | Description |
|---|---|
| `1` | Date and time operations |
| `2` | Mathematical operations |
| `3` | Random data generation |
| `4` | Generate a unique UUID |
| `5` | File operations |
| `6` | Explore modules using `dir()` |
| `7` | Exit the program |
| Any other value | Shows an invalid-choice message |

## Modules Used

| Module | Purpose |
|---|---|
| `datetime` | Works with dates and times |
| `time` | Adds delays using `sleep()` |
| `math` | Performs mathematical calculations |
| `random` | Generates random numbers and selections |
| `string` | Provides letters and digits for password generation |
| `uuid` | Generates unique identifiers |
| `os` | Checks whether a file exists |

These are part of Python’s standard library. [53][54]

## 1. Date and Time Operations

This section provides:

- Current date and time
- Difference between two dates
- Formatted current date
- Countdown timer

### Date Difference Example

```text
Enter first date (YYYY-MM-DD): 2026-01-01
Enter second date (YYYY-MM-DD): 2026-12-31
Difference: 364 days
```

### Countdown Example

```text
Enter countdown seconds: 3
Time left: 3
Time left: 2
Time left: 1
Countdown Finished!
```

The program uses `datetime.datetime.now()`, `strptime()` to convert date text into a date object, and `strftime()` to format the current date. The `time.sleep()` function creates a one-second delay during the countdown. [53][54]

## 2. Mathematical Operations

This section provides:

- Factorial
- Compound interest
- Circle area
- Rectangle area
- Trigonometry values
- Square root

### Compound Interest Formula

\[
A = P \left(1 + \frac{R}{100}\right)^T
\]

Where:

- \(A\) = final amount
- \(P\) = principal amount
- \(R\) = annual interest rate
- \(T\) = time in years

### Circle Area Formula

\[
A = \pi r^2
\]

The program uses `math.factorial()`, `math.pi`, `math.radians()`, `math.sin()`, `math.cos()`, `math.tan()`, and `math.sqrt()`. [53]

## 3. Random Data Generation

This section provides:

- A random number between 1 and 100
- A list of five random numbers
- A random password
- A six-digit random OTP
- A random sample of three fruits
- A simple dice game

### Password Generation

The password can include:

- Uppercase and lowercase letters
- Digits
- Special characters: `!@#$`

### OTP Example

```text
Generated OTP: 482913
```

The program uses `random.randint()`, `random.choice()`, and `random.sample()` to generate random values. [54]

## 4. UUID Generator

The program generates a unique identifier using:

```python
uuid.uuid4()
```

Example:

```text
Generated UUID:
3f8b7c9e-1a2b-4c3d-9e8f-123456789abc
```

A UUID is a unique identifier generated according to RFC 9522. [53]

## 5. File Operations

This section provides:

| Option | File Mode | Description |
|---|---|---|
| Create File | `"w"` | Creates a new empty file |
| Write to File | `"w"` | Writes data and replaces existing content |
| Read File | `"r"` | Displays the file contents |
| Append to File | `"a"` | Adds new data without removing old data |
| Check File Exists | None | Uses `os.path.exists()` to check the file |

The `os.path.exists()` function checks whether a file exists before trying to read it. [53][54]

## 6. Module Explorer

The program uses `dir()` to display the available attributes of a selected module.

Available modules:

- `math`
- `random`
- `datetime`
- `uuid`
- `time`

Example:

```text
Choose module: 1

Attributes of math module:
['acos', 'acosh', 'asin', ..., 'sqrt', 'tan', 'tanh']
```

## `__name__` and `__main__`

The program uses:

```python
if __name__ == "__main__":
    main()
```

This means the `main()` function runs only when the file is executed directly. If the file is imported into another Python program, `main()` will not run automatically. [56][60]

## Important Notes

- The program expects numeric input for calculations, countdown seconds, password length, and dice numbers.
- If the user enters invalid text where a number is required, the program may show an error because functions such as `int()` and `float()` cannot convert non-numeric text.
- Writing to an existing file in `"w"` mode deletes its previous contents.
- The dice game does not currently validate whether the user enters a number between 1 and 6.
- The countdown timer waits one second for every countdown value.

## Future Improvements

- Add error handling using `try` and `except`
- Validate all user inputs
- Add password-strength options
- Save generated passwords or UUIDs to a file
- Add more mathematical operations
- Split the project into separate module files and package them

## License

This project is for educational purposes.
