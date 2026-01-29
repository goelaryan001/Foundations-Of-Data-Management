# DSCI 551 – Homework 1 (Firebase ODM)

This repository contains my work for **Homework 1** of DSCI 551 (Spring 2026).  
The goal of this assignment is to implement a small Object–Document Mapper (ODM)
for Firebase Realtime Database, focusing on explicit persistence and clean
abstraction boundaries.

---

## Repository Contents

- **hw1.ipynb**  
  Final submission notebook.  
  Includes implementations for all four tasks and test cells with outputs.

- **hw1_template.ipynb**  
  Original starter template provided for the homework.

- **hw1-551-sp26.pdf**  
  Homework instructions and requirements.

- **firebase_initial_data.json** (or similar)  
  Initial Firebase JSON structure used for testing.

- **firebase_notes / commands** (if applicable)  
  Notes and example Firebase commands learned in class for reference.

---

## Overview of Implementation

The notebook implements a minimal ODM with the following components:

- `Field`  
  A Python descriptor that enforces type checking, tracks local modifications,
  and supports comparison operators for querying.

- `Expr` and `CmpExpr`  
  Expression objects used to construct Firebase queries. Expressions cannot be
  used in boolean contexts.

- `Document`  
  Base class that supports:
  - explicit persistence via `save()`
  - fetching documents via `fetch()`
  - querying documents via `query()`

- `User`  
  Example document model used for testing.

Key design principles followed:
- Local mutation is separate from database persistence
- No hidden database writes
- Only modified (dirty) fields are persisted
- Firebase RTDB querying limitations are respected

---

## Testing

The notebook includes test cells for **each task**:
1. Field comparison operators
2. Saving modified fields
3. Fetching documents
4. Querying the database

Query results may vary depending on the current Firebase database state.

---

## Notes

- Firebase Realtime Database does not support strict `<` or `>` comparisons.  
  These are implemented using inclusive bounds (`startAt`, `endAt`).
- The notebook is intended to be run top-to-bottom in a clean environment.

---

## How to Run

1. Open `hw1.ipynb` in Jupyter or VS Code.
2. Restart the kernel.
3. Run all cells from top to bottom.

---

