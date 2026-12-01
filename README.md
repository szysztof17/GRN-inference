# Sequencing budget allocation for inferring gene regulatory networks from single-cell data

Code and figure data for:

> Lukasz K., Jankowski A. *Sequencing budget allocation for inferring gene regulatory networks from single-cell data.* 


We study how a fixed sequencing budget should be split between the number of cells and the depth per cell
for GRN inference, and whether adding chromatin accessibility (scATAC-seq) helps. Experiments are built on the
[BEELINE](https://github.com/Murali-group/Beeline) framework with [STRING v12.0](https://string-db.org) as the reference network.




## Repository layout

| Folder | Content |
|---|---|
| `src/py` | pipeline scripts (STRING preparation, downsampling, metacells, CellOracle, LINGER, SCENIC+) |
| `src/R` | Cicero co-accessibility (input to CellOracle) |
| `src/jupyter` | step-by-step notebooks |
| `config/` | YAML configs |
| `env/` | one conda environment per tool |
| `data/` | gene lists and the STRING reference network (raw datasets are **not** included) |
| `figures/` | plotting scripts, data behind each plot, PDFs |
| `BEELINE/` | a clone of the forked BEELINE repository, [szysztof17/Beeline](https://github.com/szysztof17/Beeline).|

## Workflow overview

```
raw dataset ──► [Step 1] notebook: QC, normalisation, HVG selection
                          │  writes BEELINE inputs (ExpressionData.csv, refNetwork.csv)
                          ▼
              [Step 2] optional: downsampling / metacells  ──► more BEELINE input folders
                          │
                          ▼
              [Step 3] BEELINE: BLRunner.py (infer networks) ──► BLEvaluator.py (AUROC, AUPR, EPR)
                          │
                          ▼
                  figures/scripts  ──► figures/*.pdf
```



## BEELINE

This project is largely based on the BEELINE framework for benchmarking of GRN inference methods, with its fork with minor changes available at [szysztof17/Beeline](https://github.com/szysztof17/Beeline), and the original from Murali group is available at [Murali-group/BEELINE](https://github.com/Murali-group/Beeline).

## Step 0 - Reference network (STRING v12.0)

The reference network contains high-confidence (combined score > 700) STRING v12.0 pairs, mapped to gene names.

```bash
# download 9606.protein.links.v12.0.txt.gz and 9606.protein.info.v12.0.txt.gz from https://string-db.org
python src/py/string_pairs.py 
# -> data/9606_protein_links_gene_names_combined_score_700.csv
```
## Step 1 - Datasets and BEELINE inputs

| Dataset | Source / Reference |
|---|---|
| hHep (Camp et al., 2017) | [Camp et al. (2017)](https://doi.org/10.1038/nature22796) |
| Kim23 (liver organoids) | [Kim et al. (2023)](https://doi.org/10.1016/j.isci.2023.107675) |
| Buenrostro18 (hematopoiesis) | [Buenrostro et al. (2018)](https://doi.org/10.1016/j.cell.2018.03.074) |
| PBMC10k multiome | [10x Genomics – PBMC from a Healthy Donor (Granulocytes Removed Through Cell Sorting, 10k)](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-granulocytes-removed-through-cell-sorting-10-k-1-standard-2-0-0/datasets) |

**The notebooks ends when the folder below exists; this is where BEELINE takes over:**

```
BEELINE/inputs/<dataset>/<dataset>_STRING12_1000TFs/
├── ExpressionData.csv     # genes x cells, log-normalised
└── refNetwork.csv         # STRING pairs restricted to the genes above
```

`1000TFs` = the 1,000 most variable genes plus all curated TFs among the highly variable genes
(2000 for the multi-omic comparison).


## Step 2 - Preprocessing and analyses

We showcased main analyses as jupyter notebooks. They should be run in the general enviroment (`env/sc_analysis.yml`) or a specific one.

Files named step 1, 2, 3 in `src/jupyter/` are Jupyter notebooks that perform the main analyses as showcased on Buenrostro 2018 data. Each notebook contains a short description of its purpose:

-   `step_1_data_preparation.ipynb` / env: `sc_analysis`: This notebook shows RNA data preprocessing,
-   `step2_metacells.ipynb`/ env: `seacells`: This notebook demonstrates metacells generation with SEACells and KMenas,
-   `step3_downsampling.ipynb` / env: `sc_analysis`: This notebook demonstrates downsampling experiments.

We also included notebooks showcasing key steps in the analysis for the PBMC10k data and the CellOracle GRN inference method. Please refer to `src/jupyter/` and files named `pbmc_step_X.ipynb` for details:

-   `pbmc_step1_cicero.ipynb` / env: `cicero`, `R`: Running cicero on accessibility data, part of CellOracle workflow,

-   `pbmc_step1.5_process_peaks.ipynb` / env: `co_env` Process cicero output,

-   `pbmc_step2_scRNA.ipynb` / env: `sc_analysis`: RNA data preprocessing,

-   `pbmc_step3_motif_scan.ipynb` / env: `co_env` Motif scanning, part of CellOracle workflow,

-   `pbmc_step4_celloracle.ipynb` / env: `co_env` Running CellOracle.

As a result we obtain a number of datasets prepared for BEELINE analysis, and next step would be (after adjusting the config file to fit our purpose), to:

## Step 3 - Running BEELINE

BEELINE reads a YAML config describing the dataset folders and the algorithms to run.
It is generated in notebook after preprocessing.

```yaml
input_settings:
  input_dir: "inputs"
  dataset_dir: "<dataset>"
  datasets:
    - name: "<dataset>_STRING12_1000TFs"
      exprData: "ExpressionData.csv"
      trueEdges: "refNetwork.csv"
  algorithms:
    - name: "GENIE3"
      params: {should_run: [True]}
    - name: "GRNBOOST2"
      params: {should_run: [True]}
    - name: "PIDC"
      params: {should_run: [True]}
output_settings:
  output_dir: "outputs"
  output_prefix: "<dataset>"
```


```bash
cd BEELINE
python BLRunner.py    --config <path/to/config.yaml>              # writes outputs/<dataset>/<ALGORITHM>/rankedEdges.csv
python BLEvaluator.py --config <path/to/config.yaml> --auc --epr  # AUROC, AUPR, early precision
```
For detailed instruction to the tool refer to [Murali-group/BEELINE](https://github.com/Murali-group/Beeline).

## Figures

Plot scripts in `figures/scripts/` read the CSVs in `figures/data/` and write PDFs to `figures/`.
Run them from `figures/scripts/`, e.g. `python hhep_method_comparison.py`.
