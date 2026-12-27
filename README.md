# Pandas practice

These two notebooks explore the difference between a labeled Series and a table of related columns. Each folder contains the local data used by its notebook.

## Pick a notebook

- **[Series](Pandas%20Series/pandas_series.ipynb)** starts with a list of marks and custom labels, then uses subscriber counts, cricket scores and movie records to practice indexing.
- **[DataFrames](Pandas%20DataFrames/Pandas_dataFrames.ipynb)** starts with coffee sales and works up to filtering Olympic records, deriving columns and exporting a CSV.

## Run locally

```bash
python -m pip install jupyterlab pandas numpy openpyxl
python -m jupyterlab
```

Open a notebook in its own folder and run the cells in order. The DataFrames notebook loads one results table from GitHub and reads the local Excel workbook with `openpyxl`. Its export cell writes `olymp_new.csv` in the same folder.

**Try it.** Change the country and height filters in the DataFrames notebook. Compare the number of matching rows before and after the change.
