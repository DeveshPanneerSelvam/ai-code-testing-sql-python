# ai-code-testing-sql-python

Testing SQL and Python code written by AI models: does it run, is it correct, does it handle edge cases, and is it efficient?

## Why this project
AI coding assistants often produce code that looks right but fails on empty inputs, duplicates, NULLs or large data. This project writes test cases for common SQL and Python problems, runs AI-generated solutions against them, and records where they break.

## What gets tested
**Python** (common coding-interview problems)
- Strings, arrays, hash maps (dict / set), stacks, linked lists
- Correctness on normal cases and edge cases (empty input, one element, duplicates, negatives)
- Time and space complexity of each solution

**SQL**
- Joins, GROUP BY, HAVING, window functions, subqueries
- Handling of NULLs, duplicates and ties
- Results compared against a hand-checked expected output

## How each solution is scored
| Check | Question |
|---|---|
| Runs | Does the code run without errors? |
| Correct | Does it pass all normal test cases? |
| Edge cases | Does it pass the tricky test cases? |
| Complexity | Is the time / space complexity reasonable? |
| Readability | Is the code clear and well named? |

## Planned structure
```
python/problems/      # problem statements
python/solutions/     # AI-written solutions
python/tests/         # pytest test cases
sql/schema.sql        # sample tables and data (SQLite)
sql/queries/          # AI-written queries
sql/expected/         # expected results
results.csv           # pass/fail per check
report.md             # common bugs found
```

## Tools
Python, pytest, SQLite

## Timeline (~2 weeks)
- Week 1: Python problems, tests and AI solutions
- Week 2: SQL schema, queries, comparison and the report

## Skills shown
Python, SQL, unit testing, edge-case thinking, time and space complexity, AI code evaluation

## Status
In progress
