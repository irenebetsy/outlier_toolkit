<p align="center">
  <img src="https://raw.githubusercontent.com/irenebetsy/outlier_library/main/Assets/OutlierToolkit.png" alt="Outlier Toolkit" width="560">
</p>

<p align="center">
  <b>Spot the outliers. Handle them. Zero dependencies.</b><br>
  Detect, remove, replace, winsorize and bin outliers in plain Python,<br>
  for numeric <i>and</i> categorical data.
</p>

<p align="center">
  <a href="https://pypi.org/project/outlier-toolkit/"><img alt="PyPI" src="https://img.shields.io/pypi/v/outlier-toolkit?color=blue&label=PyPI"></a>
  <a href="https://pypi.org/project/outlier-toolkit/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/outlier-toolkit?label=python"></a>
  <a href="https://pypi.org/project/outlier-toolkit/"><img alt="Downloads" src="https://img.shields.io/pypi/dm/outlier-toolkit?label=downloads"></a>
  <img alt="Dependencies" src="https://img.shields.io/badge/dependencies-0-brightgreen">
  <a href="https://github.com/irenebetsy/outlier_library/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-blue"></a>
</p>

<p align="center">
  <a href="#-install">Install</a> ·
  <a href="#-30-second-tour">Tour</a> ·
  <a href="#-detection-iqr-vs-z-score">Detection</a> ·
  <a href="#-handling-five-ways-to-deal-with-an-outlier">Handling</a> ·
  <a href="#-binning">Binning</a> ·
  <a href="#-api-reference">API</a> ·
  <a href="#-good-to-know">Good to know</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/outlier-toolkit/">
    <img alt="Explore Outlier Toolkit on PyPI"
         src="https://img.shields.io/badge/Explore%20on%20PyPI-outlier--toolkit-3775A9?style=for-the-badge&logo=pypi&logoColor=white">
  </a>
</p>

---

## ✨ Why Outlier Toolkit?

One stray value (a typo, a sensor glitch, a `500` among `12`s) can wreck an average, a chart or a model. Outlier Toolkit gives you the whole **detect → handle → transform** workflow in one tiny package.

| | |
|---|---|
| 🪶 **Zero dependencies** | Pure Python. No NumPy, no pandas, nothing to install but the package itself. |
| 🔍 **Two classic detectors** | IQR (robust) and Z-score (with an adjustable threshold). |
| 🛠️ **Five ways to handle outliers** | Remove, replace, or winsorize three different ways. |
| 🗂️ **Three binning strategies** | Equal-width, equal-frequency, and an outlier-aware split into `below` / `inliers` / `above`. |
| 🔤 **Numeric and categorical** | `replace_outliers` also handles text categories. |
| 🛡️ **Never touches your data** | Every function returns a new result. Your original list is left exactly as it was. |
| 📖 **Readable source** | Small, commented functions you can read in one sitting, which makes it good for learning how these methods work. |

---

## 📦 Install

```bash
pip install outlier-toolkit
```

Requires **Python 3.7+**. No external libraries needed.

> **Heads-up:** the package is *installed* as `outlier-toolkit` but *imported* as `outlier`.

---

## 🚀 30-second tour

```python
from outlier.i_outlier.IQR import detect_outliers_iqr
from outlier.outlierTech.remove import remove_outliers
from outlier.outlierTech.replace import replace_outliers
from outlier.outlierTech.winsorization.adaptive import winsorize_inliers
from outlier.outlierGroup.binning import custom_binning

prices = [10, 12, 11, 13, 12, 14, 11, 500]   # one of these is not like the others

# Find it: (index, value) pairs
detect_outliers_iqr(prices)    # → [(7, 500)]

# Drop it
remove_outliers(prices)        # → [10, 12, 11, 13, 12, 14, 11]

# Swap it for the median (or mean, chosen automatically from the skew)
replace_outliers(prices)       # → [10, 12, 11, 13, 12, 14, 11, 12]

# Cap it at the largest "normal" value
winsorize_inliers(prices)      # → [10, 12, 11, 13, 12, 14, 11, 14]

# Or just separate the groups
custom_binning(prices)         # → {'below': [], 'above': [500], 'inliers': [10, 12, 11, 13, 12, 14, 11]}
```

---

## 🔍 Detection: IQR vs Z-score

Both detectors return a list of `(index, value)` pairs, so you always know *where* the outlier is.

```python
from outlier.i_outlier.IQR import detect_outliers_iqr
from outlier.i_outlier.Zscore import detect_outliers_zscore

data = [1, 2, 85, 95, 65, 75, 53, 67, 87, 89, 93, 1001, 1027, 3018]

detect_outliers_zscore(data)   # → [(13, 3018)]
detect_outliers_iqr(data)      # → [(0, 1), (1, 2), (11, 1001), (12, 1027), (13, 3018)]
```

**Same data, very different answers. Why?**
Z-score measures distance from the *mean* in units of *standard deviation*, but huge outliers inflate both, so they hide each other. This is called *masking*. Here `3018` drags the mean and spread up so far that `1001` and `1027` look normal. IQR is built on quartiles, which barely move, so it catches all five.

Z-score also has a small-sample blind spot: with **10 or fewer values a z-score can never exceed 3**, so the default threshold can't fire.

```python
prices = [10, 12, 11, 13, 12, 14, 11, 500]

detect_outliers_zscore(prices)                  # → []
detect_outliers_zscore(prices, threshold=2)     # → [(7, 500)]
detect_outliers_iqr(prices)                     # → [(7, 500)]
```

| Use… | when… |
|---|---|
| **IQR** | You want a robust default, your data is skewed, or the sample is small. |
| **Z-score** | Your data is roughly bell-shaped and you have plenty of points. Tune `threshold` to taste. |

---

## 🛠️ Handling: five ways to deal with an outlier

Same data, five strategies:

```python
from outlier.outlierTech.remove import remove_outliers
from outlier.outlierTech.replace import replace_outliers
from outlier.outlierTech.winsorization.standard import winsorize_standard
from outlier.outlierTech.winsorization.adaptive import winsorize_inliers, winsorize_quartiles

data = [1, 2, 85, 95, 65, 75, 53, 67, 87, 89, 93, 1001, 1027, 3018]

remove_outliers(data)            # → [85, 95, 65, 75, 53, 67, 87, 89, 93]
replace_outliers(data)           # → [87, 87, 85, 95, 65, 75, 53, 67, 87, 89, 93, 87, 87, 87]
winsorize_standard(data)         # → [1, 2, 85, 95, 65, 75, 53, 67, 87, 89, 93, 1001, 1027, 1027]
winsorize_inliers(data)          # → [53, 53, 85, 95, 65, 75, 53, 67, 87, 89, 93, 95, 95, 95]
winsorize_quartiles(data)        # → [65, 65, 85, 95, 65, 75, 65, 67, 87, 89, 93, 95, 95, 95]
```

| Strategy | What happens to an outlier | Keeps dataset size? | Best for |
|---|---|---|---|
| `remove_outliers` | Dropped | ❌ | Clear errors you're sure about |
| `replace_outliers` | Replaced by the mean/median (numeric) or mode (categorical) | ✅ | Keeping row counts aligned |
| `winsorize_standard` | Capped at a fixed percentile (default 5% each tail) | ✅ | Gentle, predictable trimming |
| `winsorize_inliers` | Capped at the **smallest/largest inlier** (IQR fences) | ✅ | Pulling outliers back to the edge of the "normal" range |
| `winsorize_quartiles` | Everything outside **[Q1, Q3]** is clamped to Q1/Q3 | ✅ | Aggressive tail-squashing (it changes far more than just the outliers) |

Both `remove_outliers` and `replace_outliers` accept `method="IQR"` (default) or `method="Zscore"`:

```python
remove_outliers(data, method="Zscore")    # → [1, 2, 85, 95, 65, 75, 53, 67, 87, 89, 93, 1001, 1027]
replace_outliers(data, method="Zscore")   # → [1, 2, 85, 95, 65, 75, 53, 67, 87, 89, 93, 1001, 1027, 87]
```

> 🧠 **Smart replacement.** For numbers, `replace_outliers` picks the **mean** when the data is roughly symmetric and the **median** when it's skewed (using Pearson's skewness, `3·(mean − median) / std`, with a cutoff of 0.5). You don't have to choose.

### 🔤 Categorical data

`replace_outliers` works on text categories too. Every category except the most frequent one is treated as an outlier and replaced by the **mode**.

```python
from outlier.outlierTech.replace import replace_outliers

categories = ["Male", "Female", "Male", "Male", "Unknown", "Unknown", "Other"]

replace_outliers(categories)    # "Male" is the mode, so every other category becomes "Male"
```

> ⚠️ Use this deliberately: on data with several legitimate categories it will collapse them into one.

---

## 🗂️ Binning

```python
from outlier.outlierGroup.binning import eq_width_bin, eq_freq_bin, custom_binning

data = [1, 2, 85, 95, 65, 75, 53, 67, 87, 89, 93, 1001, 1027, 3018]

eq_width_bin(data)
# → {(1.0, 604.4): [1, 2, 85, 95, 65, 75, 53, 67, 87, 89, 93], (604.4, 1207.8): [1001, 1027], (2414.6, 3018.0): [3018]}

eq_freq_bin(data)
# → {'bin_1': [1, 2], 'bin_2': [53, 65], 'bin_3': [67, 75], 'bin_4': [85, 87], 'bin_5': [89, 93, 95, 1001, 1027, 3018]}

custom_binning(data)
# → {'below': [1, 2], 'above': [1001, 1027, 3018], 'inliers': [85, 95, 65, 75, 53, 67, 87, 89, 93]}
```

- **`eq_width_bin`** slices the range into equal-width intervals. Keys are `(low, high)` tuples, and empty bins are left out. It's a quick way to *see* a lone far-away value.
- **`eq_freq_bin`** puts roughly the same number of values in each bin. The last bin takes any remainder.
- **`custom_binning`** is the outlier-aware one: it splits your data into `below`, `inliers` and `above` using the IQR fences.

---

## 🧭 Which function should I use?

| I want to… | Reach for |
|---|---|
| See which values are outliers and where | `detect_outliers_iqr` / `detect_outliers_zscore` |
| Throw outliers away | `remove_outliers` |
| Fill outliers with a sensible value | `replace_outliers` |
| Tame outliers without losing rows | `winsorize_standard` or `winsorize_inliers` |
| Flatten the tails hard | `winsorize_quartiles` |
| Group values and isolate the extremes | `custom_binning` |
| Explore the distribution | `eq_width_bin` / `eq_freq_bin` |

---

## 🧪 Full demo script

Every function in one runnable file.

<details>
<summary><b>Click to expand</b></summary>

```python
from outlier.i_outlier.Zscore import detect_outliers_zscore
from outlier.i_outlier.IQR import detect_outliers_iqr
from outlier.outlierTech.remove import remove_outliers
from outlier.outlierTech.replace import replace_outliers
from outlier.outlierTech.winsorization.standard import winsorize_standard
from outlier.outlierTech.winsorization.adaptive import winsorize_quartiles, winsorize_inliers
from outlier.outlierGroup.binning import eq_width_bin, eq_freq_bin, custom_binning

# Sample test data
numeric_data = [1, 2, 85, 95, 65, 75, 53, 67, 87, 89, 93, 1001, 1027, 3018]
categorical_data = ["Male", "Female", "Male", "Male", "Unknown", "Unknown", "Other"]

# Detection
print("=== Z-score Detection ===")
print(detect_outliers_zscore(numeric_data))

print("\n=== IQR Detection ===")
print(detect_outliers_iqr(numeric_data))

# Handling
print("\n=== Remove Outliers ===")
print(remove_outliers(numeric_data, method="IQR"))

print("\n=== Replace Outliers (numeric) ===")
print(replace_outliers(numeric_data, method="IQR"))

print("\n=== Replace Outliers (categorical) ===")
print(replace_outliers(categorical_data, method="IQR"))

# Winsorization
print("\n=== Winsorization (Standard 5%) ===")
print(winsorize_standard(numeric_data[:]))

print("\n=== Winsorization (Quartiles) ===")
print(winsorize_quartiles(numeric_data[:]))

print("\n=== Winsorization (Inliers) ===")
print(winsorize_inliers(numeric_data[:]))

# Binning
print("\n=== Binning (Equal Width) ===")
print(eq_width_bin(numeric_data[:]))

print("\n=== Binning (Equal Frequency) ===")
print(eq_freq_bin(numeric_data[:]))

print("\n=== Binning (Outlier-aware) ===")
print(custom_binning(numeric_data[:]))
```

</details>

---

## 📚 API reference

### Detection

#### `detect_outliers_iqr(data)`
Flags values below `Q1 − 1.5·IQR` or above `Q3 + 1.5·IQR`.
- **Returns:** `list[(index, value)]`
- Needs at least 4 values, otherwise returns `[]`.

#### `detect_outliers_zscore(data, threshold=3)`
Flags values whose absolute z-score exceeds `threshold`.
- **Returns:** `list[(index, value)]`
- Uses the population standard deviation. Returns `[]` for empty input.

### Handling

#### `remove_outliers(data, method="IQR")`
- `method`: `"IQR"` or `"Zscore"` (Z-score cutoff is fixed at 3).
- **Returns:** a new list containing only the inliers.

#### `replace_outliers(data, method="IQR")`
- `method`: `"IQR"` or `"Zscore"` (Z-score is numeric only; cutoff fixed at 3).
- **Numeric data:** outliers are replaced by the mean or median, chosen from the skewness.
- **Categorical data:** categories that are not the most frequent are replaced by the **mode**.
- **Returns:** a new list of the same length.

#### `winsorize_standard(data, percentile=0.05)`
Caps values below the `percentile` and above the `1 − percentile` position of the sorted data.
- **Returns:** a new list of the same length. Fewer than 4 values returns a copy.

#### `winsorize_inliers(data)`
Replaces low outliers with the smallest inlier and high outliers with the largest inlier (IQR fences). This is the "map outliers to the nearest inlier" method.
- **Returns:** a new list of the same length.

#### `winsorize_quartiles(data)`
Clamps every value to the range `[Q1, Q3]`.
- **Returns:** a new list of the same length.

### Binning

#### `eq_width_bin(data, bins=5)`
- **Returns:** `{(low, high): [values]}` with empty bins omitted.

#### `eq_freq_bin(data, bins=5)`
- **Returns:** `{"bin_1": [...], ..., "bin_N": [...]}` built from the sorted data.

#### `custom_binning(data)`
- **Returns:** `{"below": [...], "above": [...], "inliers": [...]}` using IQR fences.

---

## ⚙️ Under the hood

- **Z-score** uses **Welford's algorithm**, a single pass over the data with stable running mean and variance, so there's no `statistics` or NumPy.
- **IQR** finds Q1 and Q3 with **quickselect** (average O(n)) instead of fully sorting.
- **Fences** are the textbook `Q1 − 1.5·IQR` and `Q3 + 1.5·IQR`.
- Everything works on copies, so your input is never modified.

---

## 📝 Good to know

A few behaviours worth knowing in the current release (v0.1.3):

| Topic | Behaviour |
|---|---|
| **Import name** | Install `outlier-toolkit`, import `outlier`. |
| **Input type** | Pass **lists**. Tuples and other immutable sequences are not supported yet. |
| **Quartiles** | Taken by position in the sorted data (indices `n//4` and `3n//4`), with no interpolation. Results can differ slightly from NumPy or pandas percentiles. |
| **Z-score on identical values** | If every value is the same, the standard deviation is 0 and a `ZeroDivisionError` is raised. |
| **Small samples** | With 10 or fewer values, Z-score at the default threshold can never flag anything. Use IQR or lower the threshold. |
| **Categorical replacement** | Every category except the most frequent is treated as an outlier and replaced by the mode, so use it deliberately. |
| **`method=`** | Use exactly `"IQR"` or `"Zscore"` (case-sensitive). Any other value is not validated: `remove_outliers` returns an empty list and `replace_outliers` returns the data unchanged. |

---

## 🗺️ Ideas on the horizon

- [ ] Top-level imports, e.g. `from outlier import detect_outliers_iqr`
- [ ] Modified Z-score (MAD) detector for robust Z-style detection
- [ ] Configurable IQR multiplier (the `1.5` in the fences)
- [ ] Optional NumPy / pandas input support
- [ ] Unit tests and CI

Suggestions are very welcome. See below.

---

## 🤝 Contributing

Found a bug or have an idea? [Open an issue](https://github.com/irenebetsy/outlier_library/issues) or send a pull request.

```bash
git clone https://github.com/irenebetsy/outlier_library.git
cd outlier_library
python test_outlier.py     # runs every function on sample data
```

---

## 📜 License

Released under the **Apache License 2.0**. See [LICENSE](https://github.com/irenebetsy/outlier_library/blob/main/LICENSE).

---

<p align="center">
  Made with 🧡 by <a href="https://github.com/irenebetsy"><b>Irene Betsy D</b></a><br>
  If Outlier Toolkit saved you an afternoon, a ⭐ on <a href="https://github.com/irenebetsy/outlier_library">GitHub</a> means a lot!
</p>
