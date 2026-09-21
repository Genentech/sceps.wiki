# Overview

scEPS assumes that the input single-cell data is already batch harmonized and that the k-NN graph for the cells is available in the single-cell data. Here, we provide an example script to perform QC and batch correction.

# Input required

- A single-cell RNA-seq raw count data in h5ad format

## Example script to preprocess scRNA-seq data

We provide an example script to preprocess scRNA-seq data in `misc/preprocess_scdata.py` (also see below).

This script uses [harmonypy](https://github.com/slowkow/harmonypy) for batch integration, which is not installed as part of the base scEPS dependencies. It is available as an optional extra:

```shell
pip install "sceps[preprocess]"
```

Note that this script is provided as a starting point rather than as part of the scEPS command-line workflow; it is expected that the user will adapt the QC thresholds and integration settings to their own data.

```python
import scanpy as sc
import scanpy.external as sce
import numpy as np

# Load single-cell data in h5ad format
in_fnm = '<input single-cell data file name>'
adata = sc.read_h5ad(in_fnm)

# Remove batches with few cells
batch_nm = '<batch variable name>'
batch_cell_count = adata.obs[batch_nm].value_counts()
keep_batch = batch_cell_count[batch_cell_count>=3].index.values.tolist()
adata = adata[adata.obs[batch_nm].isin(keep_batch)]

# Perform QC and log-normalization
sc.pp.filter_genes(adata, min_cells=3)
sc.pp.filter_cells(adata, min_genes=200)
adata.var['mt'] = adata.var_names.str.startswith('MT-')
sc.pp.calculate_qc_metrics(adata, qc_vars=['mt'], percent_top=None, log1p=False, inplace=True)
adata = adata[adata.obs.pct_counts_mt < 5, :]
sc.pp.normalize_total(adata, target_sum=1e4)
sc.pp.log1p(adata)

# Calculate PCA
sc.pp.highly_variable_genes(adata, n_top_genes=2000, inplace=True)
sc.pp.pca(adata, use_highly_variable=True) 

# Integrate cells in the PCA space
sce.pp.harmony_integrate(adata, batch_nm, basis='X_pca', max_iter_harmony=50)
sc.pp.neighbors(adata, use_rep='X_pca_harmony')
sc.tl.umap(adata)

# Save single-cell data
out_fnm = '<output single-cell data file name>'        
adata.write_h5ad(out_fnm)

# Regress out batch
sc.pp.regress_out(adata, keys=[batch_nm])
adata.X = adata.X.astype(np.float32)

# Save regressed out single-cell data
out_fnm_regressout = '<output regressed out single-cell data file name>'        
adata.write_h5ad(out_fnm_regressout)

# Save single-cell data without X
del adata.X
out_fnm_noX = '<output single-cell data (without adata.X) file name>'        
adata.write_h5ad(out_fnm_noX)
```

Briefly, the python script above performs the following steps:

- QC and log-normalization, removing batches with very few cells, cells expressing few genes, genes expressed by few cells, and cells with high percentage of mitochondrial reads

- Batch harmonization and k-NN graph construction for the cells based on the harmonized PCA

- Regressing out batch effect in the gene expression space

The example script above also creates 3 single-cell data files:

- A single-cell data with batch harmonized k-NN graph and log-normalized gene expression matrix

- A single-cell data with batch harmonized k-NN graph and gene expression matrix with batch regressed out (Note: This can be a large file.)

- A single-cell data with only batch harmonized k-NN graph and no gene expression matrix (Note: This is usually the smallest file among the threee.)

The user may choose a specific single-cell data to use, depending on the particular step of the analysis and memory requirement.

# Notes

The user may need to tailor the example script to the specific single-cell data they are working with. By default, we only regress out batch effects from the gene expression. However, the user may choose to regress out other covariates, depending on the biological hypotheses they are interested in.