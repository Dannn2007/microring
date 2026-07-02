# Changes from upstream `anson1001/microring`

This document lists all modifications made to the cloned project.

---

## 1. New file: `microring/analysis/tmm_fit_fixed_t.py`

Copied from `microring/analysis/tmm_fit.py` and extended with **optional fixed-t fitting**.

### Changes vs original `tmm_fit.py`

| # | Change | Detail |
|---|--------|--------|
| 1.1 | `FitParams.t_fixed` | New field `t_fixed: float \| None = None`. When set, `t` is held constant (4-parameter fit: `a, λ₀, B₀, B₁`). When `None`, behaves identically to the original 5-parameter fit. |
| 1.2 | `fit_resonance()` branching | `if params.t_fixed is not None:` → fixed-t branch with 4-param bounds; `else:` → original free-t branch. |
| 1.3 | Result dict: `t_power` | New column `t_power = t²` always written to results, so simulation power values can be directly compared. |
| 1.4 | Result dict: `t_fixed` | New boolean column indicating whether `t` came from a fixed user value or free fit. |
| 1.5 | Result dict: `notes` | When fixed-t, carries `"t fixed at X (from simulation)"`. |
| 1.6 | `summarize_fit_results()` | `t_power` added to `numeric_cols` for summary statistics (`t_power_mean`, `t_power_median`, `t_power_std`). |
| 1.7 | Module docstring | Clarifies that `t_fixed` is **field amplitude**, not power. |

---

## 2. Modified: `app.py`

### 2.1 Imports changed

```python
# Added
import numpy as np
from datetime import datetime
from microring.data_store import ..., project_path, ...

# Changed
from microring.analysis.tmm_fit_fixed_t import FitParams, fit_spectrum, save_fit_outputs
```

### 2.2 Fixed-t UI (Through-Port TMM Fitting)

- Added checkbox **"Use fixed t from simulation"**
- When checked, a number input accepts **power t² (|S21|²)** — the value directly from simulation
- The app automatically converts to field amplitude via `t = sqrt(t²)` before passing to the model
- Clear caption shows both input power and converted field amplitude values

### 2.3 Two-step fitting workflow

| Step | Button | Action |
|------|--------|--------|
| 1 | **Fit kept peaks** | Runs TMM fitting on all kept peak candidates. Results displayed in editable table. |
| 2 | **Generate Result** | Saves outputs using only the peaks still marked `keep=True`. Distribution plots, CSVs, etc. are generated from the filtered set. |

Users can uncheck individual fit results in the review table to exclude bad fits before final output.

### 2.4 Data editor improvements

- `keep` column **pinned** (frozen) in both Peak Detection and Fit Results tables — stays visible on horizontal scroll
- Fit Results table has `column_order` placing key columns (`keep`, `lambda0_nm`, `a`, `t`, `t_power`, `Qi`, `Ql`, `loss_db_cm`, `RSS`) first

### 2.5 Default parameter change

- `fit_half_window` default: 500 → **2000**

### 2.6 Output folder naming

Changed from `fit_2026-07-02T12-17-27` to:

```
{device}-{prefix}{port}-{YY-MM-DD}-{HH-MM}
```

- `{prefix}`: auto-detected — `v` for vernier devices, `s` for single-ring devices
- `{YY-MM-DD}-{HH-MM}`: taken from the **through-port CSV file creation date** (macOS `st_birthtime`), not current time
- Example: `V10-sthrough-26-06-17-15-36`

### 2.7 Error resilience

- `through_tmm_fitting()` and `spectrum_preview()` now catch `FileNotFoundError` when raw CSV files are missing, showing a descriptive error instead of crashing

### 2.8 Audit improvements

- Audit dict now records both `t_fixed_power` (original user input) and `t_fixed_field` (converted amplitude)

---

## 3. Modified: `data/records.csv`

- All records set `active=True` (originally mixed state; inactive records won't appear in the app)

---

## 4. New directory: `experiments/16_6_2026/raw/`

- Symlinks to the user's Tektronix CSV data files on the desktop (64 files: TEK00000–TEK00063)

---

## Summary of new features

| Feature | Where |
|---------|-------|
| Fixed-t (4-param) TMM fitting | `tmm_fit_fixed_t.py` + `app.py` |
| Power → field auto-conversion | `app.py` UI |
| Post-fit peak exclusion before saving | `app.py` two-step workflow |
| Pinned `keep` column in editors | `app.py` |
| Smarter output folder naming | `app.py` |
| Missing-file error handling | `app.py` |
| `t_power` in results/summary CSV | `tmm_fit_fixed_t.py` |
