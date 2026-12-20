# Python, AI & Machine Learning

A hands-on learning repository for building Python fundamentals through lesson notes, Jupyter notebooks, reference PDFs, and practice assignments. Start with the lessons in order, run the notebooks as you go, and use the assignments to check your understanding.

## What you'll learn

- Set up Python and Jupyter Notebook.
- Work with built-in functions, modules, errors, and identifiers.
- Understand data types, numbers, booleans, and strings.
- Use string indexing, concatenation, and slicing.
- Convert values between types and use arithmetic operators.

This repository currently focuses on introductory Python. The repository name reflects the broader learning subject; the material here is not yet a complete AI or machine-learning curriculum.

## Getting started

1. Install Python 3 and Jupyter Notebook. Anaconda is also an option and includes Jupyter.
2. Clone or download this repository.
3. From the repository directory, start Jupyter:

   ```bash
   python -m pip install notebook
   jupyter notebook
   ```

4. Open a notebook from the lesson you are studying and run its cells from top to bottom. In Jupyter, use **Kernel → Restart & Run All** to reproduce a notebook from a clean state.

No shared project environment or extra Python packages are currently required by the notebooks. Install packages only if a particular notebook asks for them.

## Learning path

| Order | Lesson | Materials |
|---|---|---|
| 01 | [Introduction to Python](Python/001-introduction-to-python/README.md) | Whiteboard notes |
| 02 | [Installing Python & Setting Up Jupyter](Python/002-installing-python/README.md) | Code notebook, whiteboard notes |
| 03 | [Built-in Functions, `print()`, Modules, Errors & Identifiers](Python/01-print-input-modules/README.md) | Theory and code notebooks |
| 04 | [Data Types](Python/02-Datatype/README.md) | Theory and datatype notebooks |
| 05 | [Numeric Types](Python/03-Numaric%20datatype/README.md) | Theory and code notebooks |
| 06 | [Boolean Data Type](Python/04-Boolean/README.md) | Theory and code notebooks |
| 07 | [Strings Basics](Python/05-String/README.md) | Theory and code notebooks |
| 08 | [String Indexing](Python/06-Indexing/README.md) | Theory and indexing notebooks |
| 09 | [String Concatenation & Slicing](Python/07-Concatinaton%20and%20Slicing/README.md) | Code and slicing notebooks, whiteboard notes |
| 10 | [Type Conversion & Type Casting](Python/08-Type_Casting/README.md) | Theory notebook |
| 11 | [Operators & Arithmetic](Python/09-Arithmetic%20operator/README.md) | Theory notebook |

## Practice assignments

Assignments are split into prompts and the solutions currently available in the repository:

- [Questions](Assisnments/Questions/README.md) — attempt each notebook before consulting a solution.
- [Solutions](Assisnments/Solutions/README.md) — worked notebooks are currently provided for assignments A1 and A2.

The directory is named `Assisnments` in the repository; its existing spelling is retained so current links remain valid.

## Repository structure

```text
.
├── Assisnments/
│   ├── Questions/       # Assignment prompts A1–A6
│   └── Solutions/       # Available worked solutions (currently A1–A2)
└── Python/
    ├── 001-introduction-to-python/
    ├── 002-installing-python/
    ├── 01-print-input-modules/
    ├── 02-Datatype/
    ├── 03-Numaric datatype/
    ├── 04-Boolean/
    ├── 05-String/
    ├── 06-Indexing/
    ├── 07-Concatinaton and Slicing/
    ├── 08-Type_Casting/
    └── 09-Arithmetic operator/
```

Each folder includes a README describing its materials and how it fits into the learning path. Existing folder names are kept as-is.

## Working with notebooks

- Keep the original notebooks intact when experimenting; make a copy if you want to preserve your own answers.
- Run cells in order and read both the code and its output.
- If a notebook behaves unexpectedly, restart its kernel and run all cells again.
- Some lessons also include PDFs; these are supplementary notes and do not replace the notebooks.

## Contributing

Improvements to explanations, notebook clarity, and additional beginner-friendly exercises are welcome. Keep changes focused, preserve the lesson sequence, and verify that edited notebooks open and run in Jupyter before submitting them.
