# Homework 5: Sequential Pattern Mining
**Student ID:** i232548  
**Course:** Data Mining  
**Deadline:** Sunday 5th April 2026

---

## Overview

This project implements **Sequential Pattern Mining** to analyze how customer purchase behavior evolves over time at a campus store. Unlike standard frequent itemset mining, sequence mining respects the **order** of purchases.

**Example pattern discovered:**
```
Notebook → Pen → Highlighter
```
This means customers who bought a Notebook later bought a Pen, and then a Highlighter — in that order.

---

## Dataset

**File:** `campus_store_sequences.csv`

| Column | Description |
|--------|-------------|
| `SessionID` | Unique identifier for each shopping session |
| `TimeOfDay` | Time segment: Morning / Afternoon / Evening / Night |
| `Sequence` | Ordered purchase sequence separated by `>` |

**Sample data:**
```
SessionID | TimeOfDay | Sequence
1         | Morning   | Notebook>Pen>Highlighter
2         | Morning   | Notebook>Pen
7         | Evening   | Chips>Soda>Chips
10        | Night     | Coffee>Biscuit>Coffee
```

---

## Project Structure

```
DataMining_hw_5/
│
├── i232548_HW5.ipynb              # Main Jupyter Notebook (submission)
├── campus_store_sequences.csv     # Dataset
└── README.md                      # This file
```

---

## Tasks Implemented

### Task 1 — Sequence Construction
- Loaded dataset using `pandas`
- Parsed the `Sequence` column into ordered Python lists using `>` as delimiter

### Task 2 — Segment-Based Sequences
- Split transactions by `TimeOfDay` into:
  - `morning_sequences`
  - `afternoon_sequences`
  - `evening_sequences`
  - `night_sequences`

### Task 3 — Minimum Support
```python
min_support = 0.3
# Support = number of sequences containing pattern / total sequences
```

### Task 4 — Sequential Pattern Mining (PrefixSpan-style)
Implemented fully from scratch — **no external mining libraries used**.

**Algorithm steps:**
1. **Find frequent 1-sequences** — count each item, keep those ≥ min_support
2. **Project the database** — for each frequent prefix, extract suffixes after it
3. **Recursive mining** — grow prefixes until no more frequent extensions exist

**Output format:**
```python
frequent_sequences = {
    ("Notebook",): 0.67,
    ("Pen",): 1.00,
    ("Notebook", "Pen"): 0.67,
    ("Pen", "Highlighter"): 0.67,
    ...
}
```

### Task 5 — Pattern Analysis by Time Segment

| Segment | Total Frequent Sequences | Max Length | Top Pattern |
|---------|--------------------------|------------|-------------|
| Morning | 7 | 3 | Pen (1.00) |
| Afternoon | 9 | 3 | Notebook (1.00) |
| Evening | 6 | 3 | Chips, Soda (1.00) |
| Night | 6 | 3 | Biscuit, Coffee (1.00) |

### Task 6 — Sequential Rule Mining
Generated rules of the form **A → B** with metrics:

```
confidence(A → B) = support(A → B) / support(A)
lift             = confidence / support(B)
```

**Thresholds:** `min_confidence = 0.6`, `min_lift = 1.0`

**Rules discovered:**

```
MORNING:
  Notebook → Pen        support=0.67  confidence=1.00  lift=1.00
  Pen → Highlighter     support=0.67  confidence=0.67  lift=1.00

AFTERNOON:
  Notebook → Pen → Book support=0.33  confidence=1.00  lift=1.50

EVENING:  No rules at these thresholds.
NIGHT:    No rules at these thresholds.
```

---

## Algorithm Details

### Why no global rules?
Items from different time segments (Notebook, Chips, Coffee) never appear together in the same sessions. So globally, patterns like `Notebook → Pen` drop below the support threshold when measured across all 12 sessions combined. The meaningful patterns emerge **within each time segment**.

### Key functions implemented

| Function | Purpose |
|----------|---------|
| `is_subsequence(pattern, sequence)` | Two-pointer check — verifies items appear in order |
| `compute_support(pattern, database)` | Fraction of sequences containing the pattern |
| `project_database(prefix, database)` | Extracts suffixes after each matched prefix |
| `prefixspan_mine(...)` | Recursive pattern growth |
| `run_prefixspan(database, min_support)` | Full mining run on a database |
| `generate_sequential_rules(...)` | Generates A→B rules with confidence and lift |

---

## How to Run

### Option 1 — Using virtual environment (recommended)
```bash
# Clone the repo
git clone <your-repo-url>
cd DataMining_hw_5

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate       # Linux/Mac
# venv\Scripts\activate        # Windows

# Install dependencies
pip install pandas jupyter

# Launch notebook
jupyter notebook i232548_HW5.ipynb
```

### Option 2 — Direct pip install
```bash
pip install pandas --break-system-packages
jupyter notebook i232548_HW5.ipynb
```

---

## Requirements

- Python 3.12+
- pandas
- jupyter

> ❌ No external sequence mining libraries (e.g. PrefixSpan, SPMF) were used.  
> ✅ All mining logic is implemented from scratch.

---

## Results Summary

The most interesting finding is the **time-of-day behavioral segmentation**:

- **Morning shoppers** follow a clear stationery trail: `Notebook → Pen → Highlighter`
- **Afternoon shoppers** show study-focused behavior: `Notebook → Pen → Book`
- **Evening shoppers** cycle between snacks: `Chips ↔ Soda`
- **Night shoppers** stick to comfort items: `Coffee ↔ Biscuit`
