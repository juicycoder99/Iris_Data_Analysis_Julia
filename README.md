# Programming Languages for Data Analysis (CS504) — HW4

Coursework for **Programming Languages for Data Analysis (CS504)**, Department of Computer Science,
Bishop's University.

## Data analysis with Julia — the Iris dataset

Exploring and modelling the Iris dataset in **Julia**, using DataFrames, Plots, CSV, StatsBase and
GLM.

The solution is in [`HW4_Julia.ipynb`](HW4_Julia.ipynb) (Jupyter, Julia kernel).

## What the notebook does

1. Load the libraries.
2. Load `iris2.csv` and show the first 5 rows.
3. Count the instances of each class and the total.
4. Describe the dataset and report the standard deviation of each feature.
5. Bar graph of the class frequency.
6. A function `averageBySpecies` that returns, as a `Dict`, the median of a feature per species.
7. Call `averageBySpecies`.
8. Bar charts of each feature's distribution across the classes.
9. Coloured scatter of Sepal length vs Sepal width.
10. Heatmap of the correlation between features.
11. Load the feature values into a matrix `X`.
12-13. Extract the first and second columns as `x` and `y`.
14. Build a DataFrame from `x` and `y`.
15. Fit a linear regression `y ~ x` with GLM.

## Running it

```julia
using Pkg
Pkg.add(["DataFrames", "Plots", "CSV", "PlutoUI", "StatsBase", "GLM", "IJulia"])
```

Open `HW4_Julia.ipynb` with a Jupyter Julia kernel (IJulia).

## Files

| File | Description |
|------|-------------|
| `HW4_Julia.ipynb` | Full solution |
| `HW4.pdf` | Assignment description |
| `iris2.csv` | Iris dataset |
