# Topic 49 — Introduction to NumPy, Pandas, Matplotlib, and Seaborn

This topic introduces four popular Python libraries used to work with data and understand it. In simple terms: **NumPy works with numerical arrays, Pandas organizes table-shaped data, and Matplotlib and Seaborn turn data into charts.**

## NumPy: numerical arrays and calculations

**NumPy** (Numerical Python) provides fast, multi-dimensional arrays and functions for mathematical operations. Use it when you need to store and calculate with many numbers, such as measurements, image pixels, or model inputs.

```python
import numpy as np

temperatures = np.array([18, 21, 24])
print(temperatures + 2)  # Adds 2 to every value: [20 23 26]
```

### Why use NumPy instead of ordinary Python lists or arrays?

Python lists are flexible containers: one list can hold values of different types, and they are handy for general-purpose collections. NumPy arrays are designed for numerical work. Their elements usually share one data type, so NumPy can store them compactly and apply optimized operations to whole arrays at once. These **vectorized** operations avoid running a separate Python-level loop for each value, which can make large numerical calculations faster and use less memory.

The speed advantage is most useful when performing repeated calculations on large arrays. For tiny collections or operations on individual items, creating and using a NumPy array may not be faster than a list. Python also has a built-in `array` module; NumPy is often chosen for scientific work because it adds multi-dimensional arrays and a broad set of numerical operations.

## Pandas: structured, table-shaped data

**Pandas** helps load, organize, clean, explore, and transform structured data. Its main structure, a **DataFrame**, is a table with labeled rows and columns, much like a worksheet in Excel. A table might have columns such as `name`, `age`, and `score`; each column can hold a different kind of value.

Pandas can read data from formats such as CSV and Excel, select or filter rows, handle missing values, calculate summaries, and prepare data for analysis or machine learning.

```python
import pandas as pd

students = pd.DataFrame({
    "name": ["Amina", "Bilal"],
    "score": [88, 92],
})
print(students)
```

## Matplotlib: flexible plotting

**Matplotlib** is a general-purpose plotting library. It can create charts such as line graphs, bar charts, scatter plots, and histograms. It gives you detailed control over a figure, axes, labels, colors, and layout, so it is useful when you need to customize a plot precisely.

## Seaborn: statistical charts with less setup

**Seaborn** is a higher-level library for statistical visualization. It works especially naturally with Pandas DataFrames and provides convenient functions and attractive default styles for charts such as category comparisons, distributions, and relationships between variables.

## Matplotlib and Seaborn: what is the difference?

| | Matplotlib | Seaborn |
| --- | --- | --- |
| Main role | General plotting and detailed figure control | Convenient statistical visualizations |
| Typical use | Customize chart elements, layouts, and annotations | Quickly explore patterns and compare groups in data |
| Data interface | Often work directly with axes and plotting commands | Often pass a DataFrame plus column names such as `x`, `y`, or `hue` |
| Relationship | Provides the underlying plotting foundation | Built on Matplotlib; Seaborn charts can be further customized with Matplotlib |

They are complementary rather than competing choices. A common workflow is to make a statistical chart with Seaborn, then use Matplotlib to adjust its title, labels, or layout.

## Quick guide

- Use **NumPy** for numerical arrays and calculations.
- Use **Pandas** for labeled tables and data preparation.
- Use **Matplotlib** when you need broad plotting control.
- Use **Seaborn** when you want a quick, clear statistical chart, especially from a DataFrame.

## Official websites, documentation, and packages

| Library | Homepage | Documentation | Python package (PyPI) |
| --- | --- | --- | --- |
| NumPy | [numpy.org](https://numpy.org/) | [NumPy documentation](https://numpy.org/doc/stable/) | [`numpy`](https://pypi.org/project/numpy/) |
| Pandas | [pandas.pydata.org](https://pandas.pydata.org/) | [Getting started](https://pandas.pydata.org/docs/getting_started/index.html) | [`pandas`](https://pypi.org/project/pandas/) |
| Matplotlib | [matplotlib.org](https://matplotlib.org/) | [Matplotlib documentation](https://matplotlib.org/stable/) | [`matplotlib`](https://pypi.org/project/matplotlib/) |
| Seaborn | [seaborn.pydata.org](https://seaborn.pydata.org/) | [Seaborn documentation](https://seaborn.pydata.org/) | [`seaborn`](https://pypi.org/project/seaborn/) |

## Key idea

Together, these tools help you go from raw data to understanding: use Pandas to organize a table, NumPy for numerical calculations, and Seaborn or Matplotlib to visualize what the data shows.
