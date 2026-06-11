# Overview

We provide a tool, `sceps_aggregate.py`, for calculating the average scEPS statistics and standard errors acorss a group (e.g., a cell type) of cell neighborhoods. The tool uses statistical block bootstrap approach for calculating the standard errors. Below, we will go over:

- [Input required for aggregating scEPS statistics](#input-required-for-aggregating-sceps-statistics)

- [Example script to run the tool for aggregating scEPS statistics](#example-script-to-run-the-tool-for-aggregating-sceps-statistics)

- [Explanation of the output](#explanation-of-the-output)

- [Explanation of all the options in the tool for aggregating scEPS statistics](#explanation-of-all-the-options-in-the-tool-for-aggregating-sceps-statistics)

# Input required for aggregating scEPS statistics

The tool, `sceps_aggregate.py`, for aggregating scEPS statistics requires the following input:

- Outputs from [1. Estimate scEPS statistics at each individual cell neighborhood](https://code.roche.com/shih43/sceps_tool/-/wikis/Step-1.-Estimate-scEPS-statistics-at-each-individual-cell-neighborhood).

- A data frame in text file format, containing the mapping of each cell neighborhood (indexed by individual cells) to their approximately independent cell neighborhood blocks. (This is the output from [2. Cluster cell neighborhoods into approximately independent blocks](https://code.roche.com/shih43/sceps_tool/-/wikis/Step-2.-Cluster-cell-neighborhoods-into-approximately-independent-blocks).)

- The same single-cell RNA-seq data analyzed by scEPS in [1. Estimate scEPS statistics at each individual cell neighborhood](https://code.roche.com/shih43/sceps_tool/-/wikis/Step-1.-Estimate-scEPS-statistics-at-each-individual-cell-neighborhood). The user may reduce memory usage by removing `adata.X`, which is not used here.

# Example script to run the tool for aggregating scEPS statistics

We provide an example shell script to run `sceps_aggregate.py` below.

```python
python <path to the scEPS package>/sceps_aggregate.py \
    --prefix <a regular expression for the output in step 1> \
    --adata <path to single-cell data> \
    --cell-id-col <column in adata.obs representing cell ID> \
    --neighborhood-clusters <a text file mapping cell neighborhoods to blocks> \
    --cell-type-col <a list of cell type columns in adata.obs, separated by commas> \
    --out <output file name>
```

The example script above aggregates scEPS statistics for each cell type that can be found in the cell-type columns of the `adata.obs` object, specified by the `--cell-type-col` flag. The user may also aggregate scEPS statistics across all cell neighborhoods by leaving `--cell-type-col` empty (see below).

```python
python <path to the scEPS package>/sceps_aggregate.py \
    --prefix <a regular expression for the output in step 1> \
    --adata <path to single-cell data> \
    --cell-id-col <column in adata.obs representing cell ID> \
    --neighborhood-clusters <a text file mapping cell neighborhoods to blocks> \
    --out <output file name>
```

We provide detailed description of each option below.

| Option| Usage | Description |
| ----------- | ----------- | ----------- |
| `--prefix` | string, required | This is used to specify the prefix or a regular expression for the file names of the output for individual cell neighborhoods from step 1. For example, a typical example for this flag could be `/output/directory/DISEASE_NAME.` or `"/output/directory/DISEASE_NAME.*.sceps.omega.txt.gz"`. More complex expression (e.g., `"/output/directory/*/DISEASE_NAME.*.sceps.omega.txt.gz"`) can also be used, if the results are saved across multiple directories. Please note that the quotes are needed if the user provides a regular expression. |
| `--adata` | string, requitred | This is used to specify the same single-cell data used for obtaining scEPS statistics at individual cell neighborhood level, with cell ID column specified by the `--cell-id-col` flag. |
| `--neighborhood-clusters` | string, optional, empty string by default | This is used to specify the text file from step 2, representing a pre-computed mapping of cell neighborhoods to approximately independent blocks of cell neighborhoods. If left empty, the tool will use regular bootstrap instead.|
| `--cell-type-col` | string, optional, empty string by default | This is used to specify a list of column names (e.g., at different resolutions) in `adata.obs` representing cell types. The list of column names need to be separated by commas. The tool will calculate the average scEPS statistics for each cell type under each cell type column, in separate files. If this flag is not specified, scEPS will aggregate results across all cell neighborhoods.|
| `--out` | string, required | This is used to specify the output name.|

# Explanation of the output

The output of this step includes:

- A text file with suffix `.sceps.omega.txt.gz` combining scEPS estimates for individual cell neighborhooods, across files matching the regular expression specified by `--prefix`

- A text file with suffix `.sceps.omega.celltype.txt` containing the aggregated scEPS statistics If the user specifies multiple cell type columns to aggregate scEPS statistics, multiple `.sceps.omega.celltype.txt` files will be created.

Each row of the `.sceps.omega.celltype.txt` file represents aggregated statistics for a group (e.g., a cell type) of cell neighborhoods. Below, we provide interpretations for each column of the output. Although there are many columns in the output, the most important ones include `CELL_TYPE`, which represents the cell type, and `MEAN_OMEGA_DIFF`, `SE_MEAN_OMEGA_DIFF`, `Z_MEAN_OMEGA_DIFF`, and `P_Z_MEAN_OMEGA_DIFF`, which represent the estimated aggregated scEPS $d$ statistic, its standard error, and test statistics, respectively.

| Column name| Description |
| ----------- | ----------- |
|`CELL_TYPE` | Name of the cell type.|
|`MEAN_NEIGHBORHOOD_SIZE` | Average size of the neighborhoods from the cell type.|
|`MEAN_NUM_DONOR` | is the average number of donors represented in the neighborhoods from the cell type.|
|`MEAN_MEAN_MEAN_EXPR_GWAS` | Mean expression (prior to centering) of GWAS genes across donors, averaged across all GWAS genes, averaged across cell neighborhoods from the cell type.|
|`MEAN_MEAN_MEAN_EXPR_CONTROL` | Mean expression (prior to centering) of control genes across donors, averaged across all control genes, averaged across cell neighborhoods  from the cell type.|
|`MEAN_MEAN_MEAN_EXPR_REST` | Mean expression (prior to centering) of the remaining (non-GWAS/control) genes across donors, averaged across all remaining genes, averaged across cell neighborhoods from the cell type.|
|`MEAN_MEAN_MEAN_EXPR_ALL` | Mean expression (prior to centering) of the all (GWAS, control, and rest) genes across donors, averaged across all genes, averaged across cell neighborhoods from the cell type.|
|`MEAN_MEAN_VAR_EXPR_GWAS` | Variance of the expression of GWAS genes across donors, averaged across all GWAS genes, averaged across cell neighborhoods from the cell type.|
|`MEAN_MEAN_VAR_EXPR_CONTROL` | Variance of the expression of control genes across donors, averaged across all control genes, averaged across cell neighborhoods from the cell type.|
|`MEAN_MEAN_VAR_EXPR_REST` | Variance of the expression of remaining (non-GWAS/control) genes across donors, averaged across all remaining genes, averaged across cell neighborhoods from the cell type.|
| `MEAN_MEAN_VAR_EXPR_ALL` | Variance of the expression of all (GWAS, control, and rest) genes across donors, averaged across all genes, averaged across cell neighborhoods from the cell type.|
|`MEAN_VAR_OUTCOME` | Variance of the phenotype of the donors represented in each neighborhood, averaged across cell neighborhoods from the cell type.|
|`MEAN_NUM_GENE_GWAS` | Number of GWAS genes analyzed in each neighborhood, averaged across cell neighborhoods from the cell type. Please note that the number of GWAS genes may vary slightly across neighborhoods, due to neighborhood-specific QC processes.|
|`MEAN_NUM_GENE_CONTROL` | Number of control genes analyzed in each neighborhood, averaged across cell neighborhoods from the cell type. Please note that the number of control genes may vary slightly across neighborhoods, due to neighborhood-specific QC processes.|
| `MEAN_NUM_GENE_REST` | Number of remaining (non-GWAS/control) genes analyzed in each neighborhood, averaged across cell neighborhoods from the cell type. Please note that the number of remaining genes may vary slightly across neighborhoods, due to neighborhood-specific QC processes.|
| `NUM_SIGNIF_FDR5_OMEGA_GWAS` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{gwas}$ statistics at FDR < 0.05.|
| `NUM_SIGNIF_FDR10_OMEGA_GWAS` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{gwas}$ statistics at FDR < 0.10.|
|`NUM_SIGNIF_FDR20_OMEGA_GWAS` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{gwas}$ statistics at FDR < 0.20.|
|`MEAN_OMEGA_GWAS` | Average estimated $\omega^2_{gwas}$ statistics across cell neighborhoods from the cell type.|
|`SE_MEAN_OMEGA_GWAS` | Standard error of the average estimated $\omega^2_{gwas}$ statistics across cell neighborhoods from the cell type.|
| `Z_MEAN_OMEGA_GWAS` | Z-score for the average estimated $\omega^2_{gwas}$ statistics across cell neighborhoods from the cell type.|
|`P_Z_MEAN_OMEGA_GWAS` | p-value for the average estimated $\omega^2_{gwas}$ statistics across cell neighborhoods from the cell type.|
|`NUM_SIGNIF_FDR5_OMEGA_CONTROL` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{control}$ statistics at FDR < 0.05.|
|`NUM_SIGNIF_FDR10_OMEGA_CONTROL` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{control}$ statistics at FDR < 0.10.|
|`NUM_SIGNIF_FDR20_OMEGA_CONTROL` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{control}$ statistics at FDR < 0.20.|
|`MEAN_OMEGA_CONTROL` | Average estimated $\omega^2_{ctrl}$ statistics across cell neighborhoods from the cell type.|
|`SE_MEAN_OMEGA_CONTROL` | Standard error of the average estimated $\omega^2_{ctrl}$ statistics across cell neighborhoods from the cell type.|
|`Z_MEAN_OMEGA_CONTROL` | Z-score for the average estimated $\omega^2_{ctrl}$ statistics across cell neighborhoods from the cell type.|
|`P_Z_MEAN_OMEGA_CONTROL` | p-value for the average estimated $\omega^2_{ctrl}$ statistics across cell neighborhoods from the cell type.|
| `NUM_SIGNIF_FDR5_OMEGA_REST` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{rest}$ statistics at FDR < 0.05.|
|`NUM_SIGNIF_FDR10_OMEGA_REST` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{rest}$ statistics at FDR < 0.10.|
| `NUM_SIGNIF_FDR20_OMEGA_REST` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{rest}$ statistics at FDR < 0.20.|
| `MEAN_OMEGA_REST` | Average estimated $\omega^2_{rest}$ statistics across cell neighborhoods from the cell type.|
| `SE_MEAN_OMEGA_REST` | Standard error of the average estimated $\omega^2_{rest}$ statistics across cell neighborhoods from the cell type.|
|`Z_MEAN_OMEGA_REST` | Z-score for the average estimated $\omega^2_{rest}$ statistics across cell neighborhoods from the cell type.|
|`P_Z_MEAN_OMEGA_REST` | p-value for the average estimated $\omega^2_{rest}$ statistics across cell neighborhoods from the cell type.|
|`NUM_SIGNIF_FDR5_OMEGA_OVERALL` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{overall}$ statistics at FDR < 0.05.|
|`NUM_SIGNIF_FDR10_OMEGA_OVERALL` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{overall}$ statistics at FDR < 0.10.|
| `NUM_SIGNIF_FDR20_OMEGA_OVERALL` | Number of cell neighborhoods from the cell type with significant estimated $\omega^2_{overall}$ statistics at FDR < 0.20.|
| `MEAN_OMEGA_OVERALL` | Average estimated $\omega^2_{overall}$ statistics across cell neighborhoods from the cell type.|
| `SE_MEAN_OMEGA_OVERALL` | Standard error of the average estimated $\omega^2_{overall}$ statistics across cell neighborhoods from the cell type.|
|`Z_MEAN_OMEGA_OVERALL` | Z-score for the average estimated $\omega^2_{overall}$ statistics across cell neighborhoods from the cell type.|
|`P_Z_MEAN_OMEGA_OVERALL` | p-value for the average estimated $\omega^2_{overall}$ statistics across cell neighborhoods from the cell type.|
|`NUM_SIGNIF_FDR5_OMEGA_DIFF` | Number of cell neighborhoods from the cell type with significant estimated `$d$` statistics at FDR < 0.05.|
|`NUM_SIGNIF_FDR10_OMEGA_DIFF` | Number of cell neighborhoods from the cell type with significant estimated `$d$` statistics at FDR < 0.10.|
| `NUM_SIGNIF_FDR20_OMEGA_DIFF` | Number of cell neighborhoods from the cell type with significant estimated `$d$` statistics at FDR < 0.20.|
| `MEAN_OMEGA_DIFF` | Average estimated $d$ statistics across cell neighborhoods from the cell type.|
| `SE_MEAN_OMEGA_DIFF` | Standard error of the average estimated $d$ statistics across cell neighborhoods from the cell type.|
|`Z_MEAN_OMEGA_DIFF` | Z-score for the average estimated $d$ statistics across cell neighborhoods from the cell type.|
|`P_Z_MEAN_OMEGA_DIFF` | p-value for the average estimated $d$ statistics across cell neighborhoods from the cell type.|
|`NUM_CELL` | Total number of cells from the cell type.|

# Explanation of all the options in the tool for aggregating scEPS statistics

The following options are used to specify the input for calculating aggregated scEPS statistics.

| Option| Usage | Description |
| ----------- | ----------- | ----------- |
| `--prefix` | string, required | This is used to specify a regular expression for the file names of the output for individual cell neighborhoods from step 1. For example, a typical example for this flag would be `/output/directory/DISEASE_NAME.*.sceps.omega.txt.gz`. More complex expression (e.g., `/output/directory/*/DISEASE_NAME.*.sceps.omega.txt.gz`) can also be used, if the results are saved across multiple directories. |
| `--adata` | string, required | This is used to specify the same single-cell data used for obtaining scEPS statistics at individual cell neighborhood level, with cell ID column specified by the `--cell-id-col` flag.|
|`--cell-id-col` | string, optional, empty string by default | This is used to specify the name of the column that represents cell IDs in the adata.obs data frame of the single-cell data. If left empty, scEPS will use what's in adata.obs.index as cell IDs.|
| `--exclude-files-with-str` | string, optional, `None` by default | This is used to filter out files with specific strings in their file names. This is primarily used for debugging purposes.|
| `--neighborhood-clusters` | string, optional, empty string by default | This is used to specify the text file from step 2, representing a pre-computed mapping of cell neighborhoods to approximately independent blocks of cell neighborhoods. If left empty, the tool will use ordinary bootstrap |

The following options are used for specifying how to perform the aggregation step.

| Option| Usage | Description |
| ----------- | ----------- | ----------- |
|`--cell-type-col` | string, optional, empty string by default | This is used to specify a list of column names (e.g., at different resolutions) in `adata.obs` representing cell types. The list of column names need to be separated by commas. The tool will calculate the average scEPS statistics for each cell type under each cell type column, in separate files. If lefty empty, the tool will aggregate scEPS estimates across all cells. |
| `--use-neighborhoods` | string, optional, empty string by default | This is used to specify a text file containing a list of cell IDs representing cell neighborhoods. By default, this is an empty string, and the tool aggregates results from all cell neighborhoods. If this is non-empty, scEPS will calculate aggregated statistics using only the cell neighborhoods listed in the text file.|
| `--use-inverse-variance-weights` | bool, optional, `False` by default | If specified, the tool will use inverse variance weighted average as the aggregated statistics for each cell type.|
| `--use-sigma` | bool, optional, `False` by default | If specified, the tool will aggregate the scEPS `SIGMA` statistics instead of the `OMEGA` statistics. If this flag is specified, the `--prefix` flag should specify file names with `.sceps.sigma.txt.gz` as suffix.|
| `--block-bootstrap` | string, optional, empty string by default | This is used to specify the column that represents approximately independent cell neighborhood blocks (`sceps.neighborhood_cluster` by default). If left empty, the tool will fall back to regular bootstrap across individual (instead of blocks of) cell neighborhoods.|
| `--num-bootstrap` | integer, optional, 1,000 by default | This is used to specify the number of bootstrap samples (1,000 by default).|
| `--seed` | integer, optional, 0 by default| This is used to specify the seed for the random number generator (0 by default).
| `--out` | string, required | This is used to specify the prefix of the output file name.|

We also provide an option to append a user provided column to the ouput data frame.

| Option| Usage | Description |
| ----------- | ----------- | ----------- |
| `--add-column` | string tuple, optional, `None` by default | This is used to specify the column name and a value of an additional column to add to the output. For example, if the user is aggregating scEPS statistics for a cell subtype and sets `--add-column PARENT_CELL_TYPE name_of_parent_cell_type`, then an additional column, named `PARENT_CELL_TYPE` with all rows having value `name_of_parent_cell_type`, will be added to the output data frame.|