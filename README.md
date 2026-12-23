# Math for Machine Learning

A practical collection of Jupyter notebooks for learning the mathematical concepts used in data science and machine learning. The repository currently focuses on basic mathematics, with worked examples and small datasets that demonstrate how formulas and distributions are used in real data analysis.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## What you will learn

- Why logarithmic transformations are useful for highly skewed numerical data
- How to convert values to and from a base-10 logarithmic scale
- How normal distributions can be visualized with histograms and KDE curves
- How mean and standard deviation describe the spread of data
- How to identify and remove outliers using fixed limits and Z-scores

## Repository structure

```text
math-for-machine-learning/
|-- basic_math/
|   |-- 1_logarithm/
|   |   |-- logarithm_in_data_analysis.ipynb
|   |   `-- revenue.csv
|   `-- 2_normal_distribution/
|       |-- normal_distribution.ipynb
|       `-- heights.csv
|-- .gitignore
|-- LICENSE
`-- README.md
```

## Notebooks

### 1. Logarithms in data analysis

**Notebook:** [`basic_math/1_logarithm/logarithm_in_data_analysis.ipynb`](basic_math/1_logarithm/logarithm_in_data_analysis.ipynb)

This notebook loads `revenue.csv`, compares the original and base-10 logarithmic values, and plots both representations. It also includes a small income and loan-approval example with:

- Revenue data loading and bar charts
- Base-10 logarithmic transformation with `numpy.log10`
- Transformation back to original values with powers of 10
- Income transformation and data visualization
- Plotly installation for notebook use

**Concept covered:** logarithmic scaling for values with large differences in magnitude.

### 2. Normal distribution

**Notebook:** [`basic_math/2_normal_distribution/normal_distribution.ipynb`](basic_math/2_normal_distribution/normal_distribution.ipynb)

This notebook analyzes `heights.csv` by calculating descriptive statistics, plotting a histogram with a KDE curve, and detecting unusual observations.

It demonstrates two approaches to outlier removal:

1. Use the mean plus or minus three standard deviations as fixed bounds.
2. Calculate Z-scores and keep values between `-3` and `3`.

**Concept covered:** normal distribution, standard deviation, Z-scores, and outlier detection.

## Datasets

| Dataset | Location | Columns | Purpose |
| --- | --- | --- | --- |
| Revenue | [`basic_math/1_logarithm/revenue.csv`](basic_math/1_logarithm/revenue.csv) | `company`, `revenue` | Compare original revenue with logarithmic revenue |
| Heights | [`basic_math/2_normal_distribution/heights.csv`](basic_math/2_normal_distribution/heights.csv) | `gender`, `height` | Explore distribution and detect outliers |

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/alhasanmolla/math-for-machine-learning.git
cd math-for-machine-learning
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows, activate it with:

```powershell
.venv\Scripts\activate
```

### 3. Install required packages

```bash
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy seaborn plotly
```

### 4. Start Jupyter

```bash
jupyter notebook
```

Open a notebook from the `basic_math` directory. Run the cells in order; each notebook reads CSV data from its own directory, so keeping the repository structure intact avoids file-path errors.

## Core formulas

### Base-10 logarithm

```text
log_income = log10(income)
income = 10 ** log_income
```

Logarithms make multiplicative differences easier to compare and can reduce the visual impact of extreme values.

### Z-score

```text
z = (value - mean) / standard_deviation
```

A Z-score describes how many standard deviations a value is from the mean. In the notebook, observations with Z-scores below `-3` or above `3` are treated as outliers.

## Running the notebooks efficiently

- Run notebooks with Jupyter Notebook or JupyterLab.
- Use VS Code with the Jupyter extension as an alternative.
- Restart the kernel if you change a dataset or variable names.
- Keep the CSV files in their existing folders.
- Use the same Python environment for both notebooks.

## Future study areas

Planned additions may include linear algebra, calculus, probability, statistics, optimization, vectors, matrices, eigenvalues, gradients, and other machine-learning mathematics. The repository will add new topics as separate, numbered notebooks and datasets.

## Contributing

Contributions are welcome. Good contributions include:

- A new mathematical concept with a clear explanation
- A practical notebook using a small, reproducible dataset
- Bug fixes or improvements to existing examples
- Better plots, documentation, or exercise questions

Before submitting a pull request, confirm that the notebook runs from start to finish and that every relative dataset path is valid.

## License

This project is licensed under the [MIT License](LICENSE).