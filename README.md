# Python Foundations for Data Science & Data Analytics (`Skillit_DSDA_notes.ipynb`)

This repository documents my hands-on Python practice notebook (`Skillit_DSDA_notes.ipynb`). Through structured examples and progressive coding exercises, this notebook builds the core programming and data-manipulation skills required for Data Science and Data Analytics.

---

## 🎯 What This Practice Helps Me Gain

### 1. Core Data Types, Type Casting & Console I/O
- **Variable Assignment & Inspection:** Assigning single and multiple variables simultaneously and inspecting types (`str`, `int`, `float`, `bool`) using `type()`.
- **String Formatting:** Constructing readable dynamic outputs using Python f-strings (`f"..."`).
- **Type Conversion & Error Awareness:** Converting between `str`, `int`, and `float`, while recognizing runtime constraints such as `ValueError` when attempting invalid conversions (e.g., casting non-numeric text to `int`).
- **Interactive Input & Arithmetic:** Capturing user input via `input()`, normalizing strings (`.strip().lower()`), and performing basic arithmetic (`+`, `-`, `*`, `/`) to build practical mini-programs like calculators and student mark average trackers.

### 2. Operators, Conditional Logic & Truth Tables
- **Logical Operators (`and`, `or`, `not`):** Writing decision-making workflows using `if/else` blocks (such as checking driving eligibility, discount criteria, and user login states).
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
- **Immutability & Type Workarounds:** Working with fixed sequences (`tuple`) and converting `tuple -> list -> tuple` when modifications are required.
- **Unpacking & Variable Swapping:** Destructuring tuples into individual variables, swapping variable values cleanly (`a, b = b, a`), and using extended unpacking (`first, *middle, last`).
- **Structured Records & Functions:** Combining lists and tuples to process structured geospatial coordinates (cities, latitudes, longitudes) and writing custom functions (`def analyse(marks)`) that compute and return multiple summary statistics as a tuple.

---

## 📂 Repository Structure

```text
├── Skillit_DSDA_notes.ipynb   # Complete practice notebook covering Python fundamentals & exercises
└── README.md                  # Overview of skills and concepts gained
