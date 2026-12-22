# ANN parameter study for NOx prediction (MATLAB)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25522844.svg)](https://doi.org/10.5281/zenodo.25522844)

MATLAB script for a systematic parameter study of the hidden-layer topology of a
feed-forward artificial neural network (ANN, MATLAB `fitnet`) that predicts the
NOx concentration (in ppm) of a combustion engine from 8 operating-point inputs.

This repository accompanies the data publication
**[TITLE OF THE DATA PUBLICATION]**, DOI: [DOI OF THE DATA PUBLICATION].
The databases used by the script (CSV files, e.g. `0102_database-simulation_DB_1-1.csv`)
are part of that data publication and are **not** included in this repository.

---

## Contents

| File | Description |
|---|---|
| `Matlabcode_ANN_parameterstudy.csv` | MATLAB source code of the parameter study (plain text, see [Why is the code stored as a CSV file?](#why-is-the-code-stored-as-a-csv-file)) |
| `README.md` | This file |
| `LICENSE` | License of the code |

---

## What the script does

The hidden-layer architecture is determined **layer by layer**:

- The sizes of the hidden layers found in earlier runs are fixed (`fixierteSchichten`).
- A list of candidate neuron counts is tested for the **next** hidden layer
  (`letzteSchichtKandidaten`). Each candidate is processed in turn (queue).

Each candidate architecture is evaluated with

- **k-fold cross-validation** (default k = 5): the data are shuffled once with a fixed
  seed and split into k fixed blocks; every block is used once as test set. All
  candidates are therefore compared on identical test sets.
- **several random seeds for the train/validation split** ("data seeds", default 1–5):
  the remaining blocks (pool) are split into training (80 %) and validation (20 %) data;
  the validation set is used for early stopping.
- **several random seeds for the weight initialisation** ("init seeds", default 1–5).

This gives k × n_data_seeds × n_init_seeds trained networks per candidate
(default 5 × 5 × 5 = 125). Training can run in parallel (`parfor`).

### Workflow

1. Read the database (one operating point per row: ID, 8 inputs, NOx in ppm).
2. Shuffle the data once with a fixed seed and split them into k fixed blocks.
3. For every (fold, data seed): split the pool into training and validation data and
   compute the min-max normalisation settings **from the training data only**
   (no information leakage from validation or test data).
4. For every candidate architecture:
   1. train all fold × seed combinations,
   2. compute error metrics for all / training / validation / test points,
   3. per fold: mean and median over all seed combinations,
   4. aggregate over the folds (**mean of the fold means = evaluation criterion**)
      and pooled over all single runs (run-to-run scatter = robustness against seeds),
   5. write Excel result files.

### Error metrics

| Metric | Definition | Unit |
|---|---|---|
| RMSE | sqrt(mean((y_meas − y_pred)²)) | ppm |
| MAE | mean(\|y_meas − y_pred\|) | ppm |
| MSE | mean((y_meas − y_pred)²) | ppm² |
| NRMSE | 100 · RMSE / mean(y_meas) | % |
| MAPE | 100 · mean(\|(y_meas − y_pred) / y_meas\|), points with y_meas = 0 excluded | % |
| R² | 1 − SS_res / SS_tot | – |

### Default settings

| Parameter | Value |
|---|---|
| Training algorithm | `trainlm` (Levenberg–Marquardt) with early stopping |
| Transfer function hidden / output layer | `tansig` / `tansig` |
| Normalisation (outside the network) | min-max to [−1, 1] for inputs and output |
| Max. epochs | 3000 |
| Validation limit (`max_fail`) | 25 |
| Performance goal (MSE) | 1e-5 |
| mu / mu_inc / mu_dec / mu_max | 1e-3 / 2 / 0.1 / 1e12 |

All user settings are collected in the section `PARAMETERS` at the top of the script.

---

## Why is the code stored as a CSV file?

The source code is provided as a plain-text file with the extension `.csv` instead
of the MATLAB extension `.m`. This was chosen deliberately so that the code can be
opened and read without a MATLAB installation, e.g. with any text editor or
spreadsheet program, in the same way as the CSV databases of the data publication.

The file content is unchanged MATLAB code. **To run it in MATLAB, rename the file to
`Script_ANN_parameterstudy.m`.**

---

## Requirements

- MATLAB with **Deep Learning Toolbox** (`fitnet`, `train`, `mapminmax`)
- **Parallel Computing Toolbox** (only if `nutzeParallel = true`)

Tested with MATLAB R2023a.

---

## Usage

1. Rename `Matlabcode_ANN_parameterstudy.csv` to `Script_ANN_parameterstudy.m`.
2. Download the database(s) from the data publication (DOI above) and place them in
   the same folder or on the MATLAB path.
3. Adjust the section `PARAMETERS`:
   - `datenFilename` / `datenSheet`: database file and name.
     For a CSV database, use the CSV variant of the `readtable` call
     (see comments `%Excel-Import` / `%csv-Import` in the section *Read the data base*);
     alternatively, copy the CSV content into a worksheet of an Excel file.
   - column indices of ID, inputs and output,
   - `fixierteSchichten` and `letzteSchichtKandidaten` (architecture to be tested),
   - training and seed settings.
4. Run the script.

---

## Output

For every candidate, a new study folder is created next to the script:

```
<timestamp>_<sheet>_<algorithm>_HLS-<sizes>\
  TF1 ... TFk\                 one sub-folder per test fold
    *.mat                      trained network + normalisation settings + split indices
    *_Ergebnisse.xlsx          predictions for all points + metrics of this run
    *_Seedvergleich.xlsx       comparison of all seed combinations of this fold
  *_Gesamtauswertung.xlsx      aggregation over all folds and runs
```

`HLS` = hidden layer sizes, e.g. `7-15` = two hidden layers with 7 and 15 neurons.

The `.mat` files contain everything needed to reuse a trained network: the network,
the training record, the input/output normalisation settings (`inS`, `outS`), the row
indices of the training/validation/test data and all seeds.

---

## Language note

Comments and documentation in the code are in English. Variable names, console
messages, Excel sheet names and column headers are in German. A glossary
(German → English) is included in the header of the script.

---

## Citation

If you use this code, please cite:

Bendel, Florian (ORCID: [0009-0005-6439-439X](https://orcid.org/0009-0005-6439-439X)) (2026). *ANN parameter study for NOx prediction (MATLAB R2023a)*.
Version v1.0.0. Zenodo. DOI: [10.5281/zenodo.25522845](https://doi.org/10.5281/zenodo.25522845)

To cite all versions (always resolves to the latest version), use the concept DOI
[10.5281/zenodo.25522844](https://doi.org/10.5281/zenodo.25522844).
For reproducibility, please cite the DOI of the specific version you used.

and the associated data publication (DOI above).

---

## Funding

This code was developed in part within the research project RedNOx, which was funded by the German Federal
Ministry for Economic Affairs and Climate Action (BMWK) under the programme
"Zentrales Innovationsprogramm Mittelstand (ZIM)", grant no. KK5345102MP3.

---

## License

This program is free software: you can redistribute it and/or modify it under the
terms of the GNU General Public License as published by the Free Software Foundation,
either version 3 of the License, or (at your option) any later version
(SPDX: `GPL-3.0-or-later`). See `LICENSE` for the full license text.

---

## Contact

Florian Bendel, Hochschule RheinMain, Fachgebiet Energiewandlung und thermische Antriebsmaschinen
ORCID: [0009-0005-6439-439X](https://orcid.org/0009-0005-6439-439X)
florian.bendel@hs-rm.de
