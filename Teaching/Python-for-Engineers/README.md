# Python for Engineers — Teaching Portfolio

**Instructor:** Muhammad Ilyas  
**Format:** One-to-one Python tutoring for a mechanical engineering learner  
**Status:** Ongoing course; materials prepared through Lecture 06

This teaching series introduces programming from first principles, using practical examples from engineering, manufacturing, stock management and everyday problem solving. The emphasis is on understanding code, dry-running it, debugging mistakes and completing independent exercises rather than memorizing solutions.

## Lecture roadmap

| Lecture | Topic | Learning objectives |
|---|---|---|
| 01 | Python fundamentals | Variables, data types, operators, input, conversion and a calculator |
| 02 | Conditional statements | if, elif, else, nested conditions, logical operators and validation |
| 03 | For loops | range, counters, accumulators, repeated input and averages |
| 04 | While loops | Condition-controlled repetition, input validation, sentinel values and menus |
| 05 | Nested for loops | Execution order, patterns, departments and machines, nested accumulators |
| 06 | Smart Parking Management System | Integrate previous concepts into a menu-driven practical project |

Lecture 06 is the prepared capstone for the fundamentals covered so far; publication does not imply that the learner has completed it.

## Lecture 01 — Python fundamentals

Start with output, comments, variables and numerical calculations. Explore integer, floating-point, string and Boolean values before converting user input.

**Example: material cost**
```python
quantity = int(input("Quantity: "))
unit_price = float(input("Unit price: "))
print("Total cost:", quantity * unit_price)
```

**Independent practice:** Build a calculator that reads two numbers and displays their sum, difference, product and quotient. Test with a non-zero divisor.

## Lecture 02 — Conditional statements

Use comparison operators and Boolean conditions to make decisions. Compare independent if statements with an if/elif/else chain; practice indentation and correct threshold ordering.

**Example: production target**
```python
actual = int(input("Units produced: "))
target = int(input("Production target: "))
if actual >= target:
    print("Target achieved")
else:
    print("Target not achieved")
```

**Independent practice:** Build a machine performance report using valid input ranges and clearly defined output categories.

## Lecture 03 — For loops

Use range with start, stop and step values. Trace repeated execution and learn to initialize accumulators before a loop.

**Example: total output**
```python
total = 0
for day in range(1, 6):
    units = int(input("Units produced: "))
    total += units
print("Total:", total)
print("Average:", total / 5)
```

**Independent practice:** Create a weekly expense report that accepts daily amounts, calculates the total and average, and counts days exceeding a chosen budget.

## Lecture 04 — While loops

Use a condition to control repetition. Practice counters, menu choices, validation and sentinel-controlled input.

**Example: equipment quantity validation**
```python
quantity = int(input("Enter a positive quantity: "))
while quantity <= 0:
    quantity = int(input("Try again: "))
print("Accepted:", quantity)
```

**Independent practice:** Create a material purchase tracker that stops when the user enters a sentinel value and reports the accumulated cost.

## Lecture 05 — Nested for loops

Trace the outer and inner loop separately. Use nested loops to represent factory departments and machines, then apply the same concept to patterns.

**Example: factory equipment registration**
```python
for department in range(1, 4):
    for machine in range(1, 3):
        print("Department", department, "Machine", machine)
```

**Independent practice:** Print a growing triangle of stars and a department-by-department production report. Trace the number of inner-loop executions before running your code.

## Lecture 06 — Smart Parking Management System

A practical capstone integrating variables, arithmetic, conditions, for loops, while loops and nested loops.

**Project requirements:** Track capacity and occupied spaces, accept vehicle entry and exit, calculate parking charges and daily revenue, track peak occupancy, display a report, and provide a menu option to end the program.

**Independent practice:** Plan the menu and state variables, then implement the project in small steps. Test empty and full parking conditions, invalid input, repeated entries and exits, and revenue calculation. Explain the purpose of each variable and loop.

## Teaching approach

- Explain concepts using real-world examples.
- Predict output and dry-run code before executing.
- Demonstrate common mistakes and their correction.
- Assign practice tasks with hints before providing solutions.
- Use mini-projects to connect concepts.

## Materials and future updates

This page provides public lesson outlines, short examples and practice prompts adapted from the prepared student lecture packages. The original notebooks, slides, PDFs and worksheets are not yet uploaded here. Private instructor notes, answer keys and learner-specific information are not included.

Further lessons will be added as the course progresses.

[Back to Muhammad Ilyas's profile](https://github.com/miksi0078)
