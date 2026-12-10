# NumPy exercises

Hands-on NumPy drills, solved in one notebook: **[`numpy_exercises.ipynb`](numpy_exercises.ipynb)** (52 cells).

The point was to stop guessing what the API does and check it: each task states the question, the cell runs it and prints the real output.

## What is covered

- **Type and value checks** — `np.isfinite`, `np.isinf`, `np.isnan`, testing whether all or any elements are zero, complex / real / scalar checks.
- **Comparisons** — element-wise equality with and without a tolerance, greater/less, `np.allclose` style checks.
- **Array creation** — zeros, ones, constants, integer ranges, even-only ranges, the 3×3 identity matrix.
- **Memory** — `nbytes` and how the same values cost different memory per dtype.
- **Random sampling** — uniform in [0, 1), standard normal, seeded draws.
- **Arithmetic** — vectorised operations and broadcasting on the arrays built above.

## Run it

```bash
pip install numpy jupyter
jupyter notebook numpy_exercises.ipynb
```

## Author

**Eslam Hassan** — [GitHub](https://github.com/eslamhassan1322) · [LinkedIn](https://www.linkedin.com/in/eslam-hassan-b36a76375)
