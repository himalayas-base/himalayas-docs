# Matrix Input

A `Matrix` wraps a numeric `pandas.DataFrame` and validates labels and values. This is the primary input for clustering and plotting.

## Signature

```python
Matrix(df: pd.DataFrame, *, axis: str = "rows")
```

## Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` | required | Numeric matrix with labeled rows. Row labels become the matrix label universe. |
| `axis` | `str` | `"rows"` | Orientation of labels. Use `"rows"` for standard usage. Reserved for column-labeled use cases. |

## Expected Input Format

For standard usage, provide a finite numeric DataFrame with labeled rows. Row labels define the matrix label universe used downstream.

| gene | GAA1 | GPI18 | RFA1 | COP1 | ... |
| --- | --- | --- | --- | --- | --- |
| GAA1 | 0.000 | 0.368 | -0.114 | 0.269 | ... |
| GPI18 | 0.368 | 0.000 | -0.151 | 0.252 | ... |
| RFA1 | -0.114 | -0.151 | 0.000 | -0.177 | ... |
| COP1 | 0.269 | 0.252 | -0.177 | 0.002 | ... |
| ... | ... | ... | ... | ... | ... |

```python
import pandas as pd

# Example square matrix with gene labels on both axes.
DF = pd.DataFrame(
    [
        [0.000, 0.368, -0.114, 0.269],
        [0.368, 0.000, -0.151, 0.252],
        [-0.114, -0.151, 0.000, -0.177],
        [0.269, 0.252, -0.177, 0.002],
    ],
    index=["GAA1", "GPI18", "RFA1", "COP1"],
    columns=["GAA1", "GPI18", "RFA1", "COP1"],
)
```

## Common Attributes

| Attribute | Type | Description |
| --- | --- | --- |
| `matrix.df` | `pd.DataFrame` | Stored matrix table (defensive copy of the input DataFrame). |
| `matrix.values` | `np.ndarray` | Numeric matrix values as a NumPy array. |
| `matrix.labels` | `np.ndarray` | Row labels used as the matrix label universe for clustering and enrichment. |
| `matrix.axis` | `str` | Label orientation metadata (`"rows"` by default). |

## Example

Load a matrix from file and create a `Matrix` object. The [example yeast matrix](https://raw.githubusercontent.com/himalayas-base/himalayas-docs/v0.0.17/notebooks/data/gi_pcc_sampled.tsv) and matching [GO BP annotations](https://raw.githubusercontent.com/himalayas-base/himalayas-docs/v0.0.17/notebooks/data/go_bp_name_to_orfs.json) are bundled in `himalayas-docs/notebooks/data`. Run this example from `himalayas-docs/notebooks`, or adjust the path to your copy of the files.

```python
import pandas as pd
from himalayas import Matrix

DF = pd.read_csv("data/gi_pcc_sampled.tsv", sep="\t", index_col=0)

matrix = Matrix(DF)
print(matrix.values.shape)
print(matrix.labels[:5])
```

## Example (Stacked / Long Matrix Table)

If your matrix is stored as three columns (`row_id`, `col_id`, `value`), pivot it first:

```python
import pandas as pd
from himalayas import Matrix

stacked_df = pd.DataFrame(
    {
        "row_id": ["GENE_A", "GENE_A", "GENE_B", "GENE_B", "GENE_C"],
        "col_id": ["GENE_A", "GENE_B", "GENE_A", "GENE_C", "GENE_C"],
        "value": [1.00, 0.42, 0.42, -0.30, 1.00],
    }
)

matrix_df = stacked_df.pivot_table(
    index="row_id",
    columns="col_id",
    values="value",
    aggfunc="mean",  # If duplicates exist for the same row/col pair, average them.
)

# Build a square matrix over the full label universe.
labels = sorted(set(matrix_df.index).union(matrix_df.columns))
DF = matrix_df.reindex(index=labels, columns=labels)

# Fill absent pairs with zero only when they represent zero in your data.
DF = DF.fillna(0.0)

matrix = Matrix(DF)
```

## Common Errors

- `Matrix must have at least one row and one column` if the DataFrame is empty.
- `Matrix labels must be unique` if the index has duplicates.
- `Matrix values must be numeric` if any entries are non-numeric.
- `Matrix values must be finite` if any entries are NaN or positive/negative infinity.

## Notes

- Handle missing or infinite values before creating `Matrix`, using a method appropriate for your data. HiMaLAYAS does not impute values automatically.
- Matrix symmetry and normalization are user-defined; HiMaLAYAS does not enforce them.
