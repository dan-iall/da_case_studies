# Standard Data Workflow Guide

This document establishes the standard for organizing data analysis projects using the Antigravity Framework. By following this convention, you ensure your code is **portable**, **organized**, and **collaborator-friendly**.

## 1. The Philosophy

The core principle is **relative path independence**. Your notebook should never hardcode an absolute path (e.g., `/Users/username/...`). Instead, it should dynamically discover its location relative to the project root.

This allows the project to run on:

- Your local machine
- A colleague's machine
- A cloud server (like Colab or GitHub Codespaces)
...without changing a single line of code.

## 2. Directory Structure

We strictly separate **raw data**, **analysis code**, and **helper functions**.

```text
root/
├── data/
│   ├── raw/                 <-- READ-ONLY: Raw data dumps
│   └── clean/               <-- WRITE: Cleaned, processed datasets ready for analysis
│
├── notebooks/               <-- WRITE: Your analysis notebooks
│   └── analysis.ipynb
│
├── src/                     <-- SHARED: Helper functions and standard scripts
│   └── py_helper_functions.py
│
├── output/                  <-- GENERATED: Figures, tables, model artifacts
│
└── DATA_WORKFLOW_STANDARD.md
```

## 3. The Standard Header (Copy-Paste This)

Every notebook inside the `notebooks/` folder should start with this setup block. It anchors your paths dynamically to the repository root.

```python
import os
import sys

# 1. Get the current working directory of the notebook (assumes we are in /notebooks)
current_path = os.getcwd()

# 2. Find the project root by going one directory up from 'notebooks'
dirname = os.path.dirname(current_path) + "/"

# 3. Define Standard Paths
data_in  = dirname + "data/raw/"
data_out = dirname + "data/clean/"
output   = dirname + "output/"
func     = dirname + "src/"

# 4. Enable helper functions
sys.path.append(func)
import py_helper_functions as da
```

## 4. Path Definitions

| Variable | Description | Typical Use |
| :--- | :--- | :--- |
| `data_in` | Path to the *raw* data repository. | `df = pd.read_csv(data_in + "file.csv")` |
| `data_out`| Path to the *clean* processed data. | `df.to_csv(data_out + "processed.csv")` |
| `output` | Path for artifacts (plots, tables). | `plt.savefig(output + "figure1.png")` |
| `func` | Path to shared python scripts. | `sys.path.append(func)` |
