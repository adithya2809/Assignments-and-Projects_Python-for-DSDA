# Assignments-and-Projects_Python-for-DSDA
# DSDA Assignments & Projects

This repository is dedicated to showcasing assignments, and projects developed during my coursework in DSDA. It serves as an active portfolio of my progress in programming, data manipulation, database management, and machine learning.

---

## Assignment 1: Python Basics, Data Structures & Logic

This assignment covers foundational Python concepts, built-in data structures (lists, tuples, sets, dictionaries), string methods, loops, and conditional control flow blocks.

### Table of Contents
- [Section A](#section-a)
  - Q1: Operators and Truth Tables
  - Q2: String Methods, Slicing & f-strings
  - Q3: List Methods, Slicing & Nested Lists
  - Q4: Tuples and Unpacking
- [Section B](#section-b)
  - Q5: Set Operations and Membership Validation
  - Q6: Contact Book Using a Dictionary
  - Q7: Grade Calculator & Loan Eligibility Checker
  - Q8: Digits of a Number (using `while` loop, `%` and `//` arithmetic)
- [Section C](#section-c)
  - Q9: Text Analyzer with Word Frequency Counter
  - Q10: Multi-Player Number Guessing Game Simulator

---

### Section A

#### Q1. Operators and Truth Tables
- Demonstrates logical operators (`and`, `or`, `not`).
- Explores the difference between equivalence `==` (value comparison) and identity `is` (memory reference allocation comparison).
- Programmatically prints formatted logical truth tables.

#### Q2. String Methods, Slicing, and f-strings
- Practices string manipulation functions (`upper()`, `lower()`, `replace()`, `split()`, `join()`).
- Uses Python slicing rules to extract substrings and reverse words.
- Implements an iterative checking system to identify palindrome patterns using string reversals.
- Integrates formatted f-strings for parameterized templates.

#### Q3. List Methods, Slicing, and Nested Lists
- Mutates lists step-by-step using `.append()`, `.insert()`, `.extend()`, `.remove()`, `.pop()`, and `.sort()`.
- Explores multi-dimensional slicing and indexing to access a 2D matrix structure.
- Loops over nested matrix sequences using dual nested loops.

#### Q4. Tuples and Unpacking
- Implements tuple unpacking to distribute data coordinates (e.g., city latitude and longitude).
- Demonstrates single-line variable swapping (`a, b = b, a`) without helper temporary variables.

---

### Section B

#### Q5. Set Operations and Membership Validation
- Implements native set operators including Union (`|`), Intersection (`&`), Difference (`-`), and Symmetric Difference (`^`).
- Verifies user records using membership validation patterns (`in` / `not in`).

#### Q6. Contact Book Using a Dictionary
- Tracks structured key-value entries representing names and phone numbers.
- Implements dynamic additions, deletions, updates, search validations, and formatted sequential listing of elements.

#### Q7. Grade Calculator & Loan Eligibility Checker
- **Grade Calculator**: Maps score metrics to specific alphanumeric tiers (A+, A, B, C, D, Fail).
- **Loan Eligibility Checker**: Parses complex rule-chains checking age limitations, minimum incomes, credit score bands, and active lending thresholds.

#### Q8. Digits of a Number (Pure Arithmetic)
- Loops and extracts digits of integers mathematically using only modulo (`%`) and floor division (`//`) operators to calculate sum, length, and reversal without string type conversion.

---

### Section C

#### Q9. Text Analyzer with Word Frequency Counter
- Cleans strings by removing punctuation and converting case format.
- Stores frequency distributions inside a dictionary mapping.
- Evaluates parameters such as unique word set-length, single occurrences, string lengths, and uncovers the maximum repeating word.

#### Q10. Multi-Player Number Guessing Game Simulator
- Simulates a 3-player turns-based guessing game with a hidden number (`47`) and maximum allowed attempts limits.
- Utilizes optimized conditional `while` structures and tracks scoring lists.
- Determines the overall game winner using Python's highly optimized built-in `min(scores, key=scores.get)` comparison paradigm.
