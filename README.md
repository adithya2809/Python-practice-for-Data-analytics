# Python Foundations for Data Science & Data Analytics (Skillit_DSDA_notes.ipynb)

This repository documents my hands-on Python practice notebook (`Skillit_DSDA_notes.ipynb`). Through structured examples and progressive coding exercises, this notebook builds the core programming and data-manipulation skills required for Data Science and Data Analytics.

## 🎯 What This Practice Helps Me Gain

### 1. Core Data Types, Type Casting & Console I/O

- **Variable Assignment & Inspection:** Assigning single and multiple variables simultaneously and inspecting types (`str`, `int`, `float`, `bool`) using `type()`.
- **String Formatting:** Constructing readable dynamic outputs using Python f-strings (`f"..."`).
- **Type Conversion & Error Awareness:** Converting between `str`, `int`, and `float`, while recognizing runtime constraints such as `ValueError` when attempting invalid conversions (e.g., casting non-numeric text to `int`).
- **Interactive Input & Arithmetic:** Capturing user input via `input()`, normalizing strings (`.strip().lower()`), and performing basic arithmetic (`+`, `-`, `*`, `/`) to build practical mini-programs like calculators and student mark average trackers.

### 2. Operators, Conditional Logic & Truth Tables

- **Logical Operators (`and`, `or`, `not`):** Writing decision-making workflows using if/else blocks (such as checking driving eligibility, discount criteria, and user login states).
- **Identity vs. Equality (`is`, `is not` vs. `==`):** Distinguishing between value equality (`==`) and memory reference identity (`is`) when working with Python objects.
- **Membership Testing (`in`, `not in`):** Checking whether specific values exist within collections.
- **Automated Truth Table Generation:** Using nested `for` loops and string alignment formatting (`:<8`, `:<12`) to programmatically generate boolean truth tables.

### 3. String Manipulation

- **Indexing & Slicing:** Extracting characters and substrings using positive/negative indexing, step intervals, and sequence reversal (`[::-1]`), alongside measuring length with `len()`.
- **Built-in String Methods:** Transforming and parsing text using `.replace()`, `.split()`, and `.join()`.

### 4. Lists, Aggregations & Nested Data Structures

- **List Modification & Maintenance:** Adding, inserting, updating, and removing elements with `.append()`, `.extend()`, `.insert()`, `.pop()`, and `.remove()`.
- **Sorting & Summary Metrics:** Ordering data in-place (`.sort()`, `reverse=True`) vs. creating sorted copies (`sorted()`), and computing basic descriptive statistics (`min()`, `max()`, `sum()`, `len()`, `.count()`, `.index()`).
- **Deduplication:** Converting lists to a `set()` to identify unique elements.
- **2D / Nested Lists:** Storing, indexing, updating, and iterating over tabular-style records (e.g., student rosters containing names, ages, cities, and scores).

### 5. Tuples, Unpacking & Functions

- **Immutability & Type Workarounds:** Working with fixed sequences (`tuple`) and converting `tuple` -> `list` -> `tuple` when modifications are required.
- **Unpacking & Variable Swapping:** Destructuring tuples into individual variables, swapping variable values cleanly (`a, b = b, a`), and using extended unpacking (`first, *middle, last`).
- **Structured Records & Functions:** Combining lists and tuples to process structured geospatial coordinates (cities, latitudes, longitudes) and writing custom functions (`def analyse(marks)`) that compute and return multiple summary statistics as a tuple.

### 6. Sets & Set Operations

- **Mathematical Set Logic:** Applying Venn-diagram logic in Python using Union (`|` or `.union()`), Intersection (`&` or `.intersection()`), and Difference (`-` or `.difference()`).
- **Modifying Sets:** Performing dynamic additions using `.add()`, updating with sequences via `.update()`, safely removing entries using `.remove()`, and using `.difference_update()` to filter out collections in place.
- **Set Comprehension:** Dynamically generating conditional sets based on boolean rules.

### 7. Dictionaries & Structural Mappings

- **Key-Value Storage:** Building and reading maps for structured entity states (e.g., student files, library catalogues).
- **Dynamic Dictionary Operations:** Adding new keys, updating existing records, and executing safe deletions with `del` and `.pop()`, along with exploring `.keys()`, `.values()`, `.items()`, and safe lookups using `.get(key, default)`.

### 8. Conditional Control Flow & Decision Systems

- **Nested If-Else & Multi-Level Branching:** Designing multi-tier pathways to handle diverse state classifications (e.g., sorting numeric thresholds into letter grades or classifying calendar days as weekend vs. regular working days).
- **Complex Real-World Applications:** Designed, tested, and executed several complete logical programs:
  - *Bank Loan Eligibility Checker:* Evaluates age, employment status, credit rating, monthly income, and dynamic loan cap ratios.
  - *Tax Bracket Calculator:* Maps progressive income levels to appropriate tax liability bands.
  - *Transport Fare Calculator:* Applies complex distance calculations and layered demographic discounts (child/senior discounts).
  - *Weather Activity Recommender:* Cross-references temperature ranges and environmental conditions to output outdoor or safety guidelines.
  - *Flight Booking Selector:* Implements airline tier qualification logic based on budgets and frequent flyer statuses.
  - *University Admission System:* Processes student registration criteria across distinct majors (Engineering, Medicine, Commerce, Arts) using custom grade,   entrance scores, and extracurricular benchmarks.

## Skillit_dsda_notes_2.ipynb
## Topics Covered in this Notebook

### 1. Loops
- **While Loops:** Initialization, condition check, and loop variable updates. Handling control variables and implementing interactive menu systems with loop validation.
- **For Loops:** Iterating over iterables (lists, strings), utilizing the `range()` function with custom start, stop, and step parameters.
- **Built-in Iteration Helpers:** Practical implementations of `enumerate()` to track indexes and `zip()` to iterate over multiple collections in parallel.
- **Nested Loops:** Constructing multi-dimensional arrays, tabular patterns, and generating a student report card complete with class-wide averages and statistics.

### 2. Loop Control Statements
- Utilizing `break` to exit loops prematurely when a condition is met.
- Utilizing `continue` to skip the remainder of the current iteration and jump to the next.

### 3. Functions
- **Basic Definition and Arguments:** Setting up reusable blocks of code, positional arguments, and default argument parameters.
- **Keyword Arguments:** Passing arguments explicitly using parameter names to bypass positioning.
- **Return Statement:** Returning single or multiple unpacked values from custom functions.
- **Variable Scope:** Differentiating between local scope (accessible only inside functions) and global scope variables.

### 4. Advanced Functional Concepts
- **Lambda Functions:** Creating anonymous, single-line mathematical and conditional helper functions.
- **Map & Filter Functions:** Transforming lists using `map()` and selecting elements with `filter()` using custom rules and lambdas.

# SkillIT_DSDA_notes_3.ipynb 
## Comprehensions & Exception Handling

This notebook contains a series of exercises designed to practice and master core Python concepts, specifically focusing on **Dictionary Comprehensions** and robust **Exception Handling** techniques.

---

## Table of Contents
1. [Concepts Covered](#concepts-covered)
2. [Exercises Breakdown](#exercises-breakdown)
    - [Exercise 1: Dictionary Comprehension Basics](#exercise-1-dictionary-comprehension-basics)
    - [Exercise 2: Dictionary Comprehension with zip()](#exercise-2-dictionary-comprehension-with-zip)
    - [Exercise 3: try-except Calculator](#exercise-3-try-except-calculator)
    - [Exercise 4: Safe Dictionary Lookup System](#exercise-4-safe-dictionary-lookup-system)
    - [Exercise 5: Combined Data Validator](#exercise-5-combined-data-validator)

---

## Concepts Covered

### 1. Dictionary Comprehensions
An elegant and concise way to create new dictionaries from iterables. It supports conditional logic to filter or transform key-value pairs.
* **Syntax:** `{key_expression: value_expression for item in iterable if condition}`
* **With zip():** Easily pair two lists together into key-value pairs.

### 2. Exception Handling (`try-except` blocks)
Ensures that programs can handle errors gracefully without crashing. 
* **`try`**: Code block that might throw an exception.
* **`except`**: Captures and handles specific errors (e.g., `ValueError`, `ZeroDivisionError`, `KeyError`).
* **`else`**: Runs code if no errors occur.
* **`finally`**: Runs clean-up code unconditionally.

---

## Exercises Breakdown

### Exercise 1: Dictionary Comprehension Basics
- Creating cubed values from a list.
- Mapping numbers to 'Even' or 'Odd'.
- Filtering numbers divisible by 3 and squaring them.

### Exercise 2: Dictionary Comprehension with zip()
- Pairing a list of product names and prices using `zip()` into a base dictionary.
- Constructing a second dictionary to apply a 12% GST markup to all values.

### Exercise 3: try-except Calculator
- A interactive loop-based calculator implementing comprehensive safety guards for division by zero and non-numeric inputs.

### Exercise 4: Safe Dictionary Lookup System
- A safe dictionary retrieval system that wraps key checks in a `try-except` block to return helpful user error feedback instead of a standard `KeyError` traceback.

### Exercise 5: Combined Data Validator
- An advanced utility combining custom exception raising, type casting, range validation, conditional dictionary filtering, and overall statistic calculations (including exception-safe average calculations when zero records are valid).


## Topics Covered in this Section: Object-Oriented Programming (OOP)

This section introduces Object-Oriented Programming (OOP) paradigms in Python. It covers the creation of classes, objects, attributes, and methods, progressing into advanced concepts like inheritance, method overriding, and runtime class inspection.

### 1. Classes, Objects, and Attributes
- **Blueprint vs. Instance:** Understanding classes as blueprints and objects as concrete instances of those blueprints.
- **Dynamic Attribute Assignment:** Dynamically attaching custom properties to objects at runtime.
- **Constructors (`__init__`):** Defining initializer methods to establish instance state at creation, including implementing default parameters (e.g., setting default prices or availability statuses).

### 2. Methods and Behaviors
- **Instance Methods:** Creating functions within a class that accept `self` to interact with and modify instance attributes (e.g., student grading logic, rectangle calculators, and book checkout systems).

### 3. Inheritance and Code Reuse
- **Parent vs. Child Classes:** Reusing fields and methods from base classes in specialized subclasses.
- **The `super()` Function:** Calling parent class constructor methods to initialize base properties before establishing unique subclass variables.

### 4. Method Overriding and Polymorphism
- **Overriding:** Customizing inherited parent methods in child classes to implement specialized behavior (e.g., custom string representations, unique starting actions, or specialized payroll formulas).
- **Extending Overridden Methods:** Using `super().method_name()` to build upon parent behaviors rather than completely replacing them.

### 5. Runtime Class Inspection
- **`isinstance()`:** Determining if an object is an instance of a specific class or subclass.
- **`issubclass()`:** Checking class hierarchy relationships programmatically.

---

## OOP Exercises Breakdown

### Exercise 1: Student Report Card
- Implemented a `Student` class that dynamically calculates grades, averages, and prints structured report cards.

### Exercise 2: Rectangle Calculator
- Implemented a geometric `Rectangle` class with calculations for area, perimeter, and checking if the dimensions form a square.

### Exercise 3: Library Book Tracker
- Tracked available book copies with inventory checks using sequential `checkout` and `return_book` methods.

### Exercise 4: Temperature Converter
- Developed a utility that converts temperatures seamlessly across Fahrenheit, Celsius, and Kelvin depending on the initialized unit type.

### Exercise 5: Mini Contact Book
- Built an isolated lookup dictionary system containing contacts for separate owners, proving that instances maintain independent state namespaces.

### Exercise 6: Vehicle Hierarchy
- Built a multi-tier hierarchy (`Vehicle` -> `Car` -> `ElectricCar`) demonstrating how to override initialization, extend status strings, and modify vehicle startup behavior.

### Exercise 7: Shape Hierarchy
- Modeled `Circle` and `Rectangle` geometries extending a common `Shape` superclass, overriding mathematical formula placeholders with correct calculations.

### Exercise 8: Bank Account Hierarchy
- Designed `SavingsAccount` (with interest accrual) and `CurrentAccount` (with overdraft protection limit logic) subclasses extending a common `BankAccount` structure.

### Exercise 9: Employee Payroll
- Modeled `Manager` and `Intern` pay rates overriding base `calculate_pay()` configurations to compute custom bonuses and stipend structures.

---

## Capstone Project: Library Management System

Designed and implemented a modular, command-driven **Library Management System** incorporating item categorization and inventory tracking.

- **Hierarchical Design:** Implemented a base `Item` class, a derived `Book` class, and a specialized `Ebook` class.
- **Overriding Standard Operations:** Overrode the double-underscore `__str__` method across subclasses to format data cleanly.
- **Subclass-Specific Features:** Added unique attributes and methods (e.g., `download` only accessible by `Ebook` items).
- **Category Grouping via `isinstance()`:** Built a `show_catalogue` method inside the central `Library` manager class to automatically group and format items on display by their specific class types.
- **Inventory & Transaction State Validation:** Built exception-free lookup functions to facilitate borrowing, checking out, and returning physical books and digital items safely.

