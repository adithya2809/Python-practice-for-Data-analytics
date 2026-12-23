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
