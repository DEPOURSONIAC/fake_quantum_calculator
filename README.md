# Fake Quantum Calculator

A personal Python project developed to practice and deepen my understanding of Object-Oriented Programming (OOP).

The project evolved progressively from a command-line calculator into a graphical application capable of parsing mathematical expressions, respecting operator precedence, and maintaining a calculation history.

The main goal is learning: understanding design decisions, improving code quality, and gradually becoming more independent as a developer.

## Objectives

This project provides an opportunity to work on several programming concepts:

- Object-Oriented Programming (OOP)
- Inheritance and polymorphism
- Factory Pattern
- Separation of concerns
- Custom exceptions
- Mathematical expression analysis and parsing
- Operator precedence
- Graphical user interface with CustomTkinter
- Calculation history management
- Error handling and expression validation

## Versions

### V1 — Command-Line Calculator

The first version focused on business logic and the fundamentals of Object-Oriented Programming.

Features:

- Addition
- Subtraction
- Multiplication
- Division
- Calculation error handling
- Custom exceptions
- Operation creation using the Factory Pattern
- Execution of multiple consecutive calculations
- Command-line interface

Examples:

```text
Calculation: 5 + 7
Result: 12

Calculation: 10 / 2
Result: 5

Calculation: 25 * 4
Result: 100
```

### V2 — Graphical Interface

Development of a graphical interface using CustomTkinter, allowing users to operate the calculator without directly interacting with the terminal.

Features:

- Custom graphical interface
- Numeric and operator buttons
- Display of the entered expression
- Result display
- Clear all and delete last character functionality
- Error handling within the interface
- History of successful calculations
- Ability to continue a calculation using the previous result

> **Note:** Python's `eval()` function was initially used to evaluate expressions. A complete syntax analysis system (parser) is planned for the next version.

### V3 — Mathematical Expression Parsing

Introduction of an expression parser allowing users to enter more complex mathematical expressions, without limiting each calculation to two numbers and one operator.

Examples:

```text
5 + 7 * 2
(5 + 7) * 2
10 / 2 + 3
```

The parser analyzes each expression and respects operator precedence, including:

- Parentheses
- Multiplication and division before addition and subtraction
- Correct evaluation order of operations

This component uses a dedicated `ExpressionParser`, which relies on the project's services and operation classes.

**Note:** The parser was developed with the assistance of AI. I understand its overall functionality, but some implementation details still need further exploration as part of my learning process.

## Architecture

The project separates the graphical interface, expression parsing, mathematical operations, and business logic.

```text
calculator/
│
├── main.py
│
├── img/
│   └── example
│
├── src/
│   ├── operations/
│   │   ├── operation.py
│   │   ├── addition.py
│   │   ├── soustraction.py
│   │   ├── multiplication.py
│   │   └── division.py
│   │
│   ├── exceptions/
│   │   ├── calculator_exception.py
│   │   ├── division_by_zero.py
│   │   └── invalid_operation.py
│   │
│   ├── services/
│   │   ├── calculator.py
│   │   ├── expression_parser.py
│   │   └── operation_factory.py
│   │
│   └── ui/
│       └── calculator_window.py
│
└── tests/
    ├── test_operations.py
    ├── test_calculator.py
    └── test_history.py
```

*This directory structure represents the intended architecture. The listed files should match the actual files present in the repository.*

### Main Components

- **`main.py`**: Application entry point.
- **`CalculatorWindow`**: Handles the graphical interface and user interactions.
- **`ExpressionParser`**: Analyzes expressions, identifies operators, and organizes their evaluation according to operator precedence.
- **`OperationFactory`**: Creates the operation corresponding to a given operator.
- **`Calculator`**: Executes mathematical operations.
- **`Operation`**: Defines the common interface for different mathematical operations.
- **`CalculatorException`**: Provides a base class for custom exceptions.

## General Workflow

```text
User
  |
  v
main.py
  |
  v
CalculatorWindow
  |
  v
ExpressionParser
  |
  v
OperationFactory
  |
  v
Concrete Operation
  |
  v
Calculator
  |
  v
Result
  |
  v
Display and History
```

The graphical interface sends the expression to the parser. The parser analyzes its components and determines the execution order. The Factory creates the required objects, then the calculator executes the operations and returns the result to the interface.

## Object-Oriented Programming Concepts

The different operations inherit from a common base class:

```text
             Operation
                 |
       +---------+---------+
       |         |         |
   Addition  Multiplication Division
```

This design makes polymorphism possible: the calculator can work with different operations through a common interface, without needing to know their specific implementations.

Custom exceptions also make it possible to distinguish application-specific errors from general Python exceptions.

## Technical Decisions

### Why Use a Parser?

The `eval()` function was initially considered to evaluate expressions directly. However, this approach did not naturally allow the reuse of the project's operation classes and Factory.

From a security perspective, using `eval()` is also not recommended when handling user input.

A dedicated parser provides better control over expression analysis while preserving the project's object-oriented architecture.

It also provides an opportunity to explore important programming concepts such as tokenization, grammar, recursion, and operator precedence.

### Why Not Use Threads?

The use of threads and synchronization mechanisms was considered during the project design but ultimately set aside.

I had an upcoming exam covering OOP and threads, so I decided to focus primarily on Object-Oriented Programming rather than introducing unnecessary complexity.

The project therefore prioritizes a simple architecture adapted to its actual requirements.

## Installation and Execution

From the project root directory, activate the virtual environment:

```bash
source .venv/bin/activate
```

Install the required dependencies if they are not already installed:

```bash
pip install customtkinter
```

Launch the graphical application:

```bash
python main.py
```

## Building an Executable

The calculator can be packaged into a Windows executable (`.exe`) using [PyInstaller](https://pyinstaller.org/).

### Installation

```bash
pip install pyinstaller
```

### Building the Executable

From the project root directory, run:

```bash
pyinstaller --noconfirm --clean --windowed --onefile --name "FakeQuantumCalculator" --icon "img/FakeQuantumCalculator.ico" main.py
```

On Linux, to launch the generated executable:

```bash
chmod +x dist/FakeQuantumCalculator
./dist/FakeQuantumCalculator
```

- `--onefile`: Generates a single executable file.
- `--windowed`: Prevents an additional console window from opening.
- `--name`: Defines the executable name.
- `--icon`: Sets the application icon.

The generated executable will be available in the `dist/` directory.

**Note:** Building a Windows executable must be performed on Windows. The `.ico` file must exist at the specified path. It is also recommended to test the executable on a machine without Python installed.

## Application Preview

Here is a preview of the calculator's graphical interface, developed with Python and CustomTkinter.

![Calculator interface](img/calculator_screen_exemple.png)

The screenshot shows the calculation interface, numeric and operator buttons, as well as the calculation history.

## Tests

Tests are used to verify the behavior of mathematical operations, the calculator, and the calculation history.

Parser tests can cover the following cases:

- Simple expressions
- Operator precedence
- Parentheses
- Malformed expressions
- Division by zero
- Unsupported operators

## Development Approach

This project is primarily a personal learning project.

Most of the code was written by me, particularly the mathematical operations, custom exceptions, business logic services, and application entry point.

The graphical interface was also developed mostly independently.

The expression parser, however, was implemented with significant AI assistance. I understand its overall functionality, but its internal logic remains an area for improvement. My goal is to progressively become able to explain, test, and extend it independently.

AI assistance is part of the development process, but it does not replace the main objective: understanding the code and improving my programming skills.

This is not a vibe-coding project. The development required approximately 25 hours of work, and around 80% of the code was written by me.

## Completed Features and Future Improvements

- [x] Implement mathematical operations
- [x] Set up Object-Oriented Programming
- [x] Implement the Factory Pattern
- [x] Create custom exceptions
- [x] Develop the command-line version
- [x] Build a graphical interface with CustomTkinter
- [x] Add calculation history
- [x] Integrate an expression parser
- [x] Implement operator precedence
- [ ] Gain a deeper understanding of the parser's internal implementation
- [ ] Expand parser unit tests
- [x] Improve expression validation and edge-case handling
- [x] Ensure consistency between application layers

---

Personal Python project developed as part of a continuous learning journey.