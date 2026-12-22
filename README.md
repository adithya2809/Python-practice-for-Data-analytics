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
