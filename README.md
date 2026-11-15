# PCA-Based Behavioral Analysis of Agent Planning Trajectories

This project uses **real agent trajectories** from the MATM dataset on Hugging Face. It turns each selected ALFWorld evaluation episode into a small numeric feature row, applies classical Principal Component Analysis (PCA), and demonstrates a small quantum circuit that encodes and samples a distribution derived from the classical PCA result.

> **Quantum scope:** the notebook does not implement full Quantum PCA. Classical NumPy PCA calculates the covariance matrix, eigenvalues, and principal components. The Qiskit section prepares a two-qubit state from the first four classical explained-variance values and measures it in the Aer simulator. It does not demonstrate quantum speedup or use quantum hardware.

## Start here

The complete, commented analysis is in [`PCA_Agent_Trajectory_Analysis.ipynb`](PCA_Agent_Trajectory_Analysis.ipynb).

### Run in Google Colab

1. Download this repository as a ZIP, or download the notebook file by itself.
2. In [Google Colab](https://colab.research.google.com/), choose **File → Upload notebook** and select the `.ipynb` file.
3. Choose **Runtime → Run all** and allow the notebook to install missing packages.
4. Wait for the Hugging Face dataset stream and all analysis cells to finish.
5. Read the generated conclusion near the end of the notebook. Download output CSVs from Colab if you need to keep them.

The notebook streams the public dataset; it does not require downloading or committing the raw dataset into this repository. The first data-loading cell pins the Arrow feature types to handle optional columns that may be null in some dataset shards.

### Run locally

Use Python 3.10 or newer, create and activate a virtual environment, then install the listed packages:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

macOS/Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open the notebook in Jupyter and run its cells from top to bottom. A network connection is needed to stream the dataset and install packages. Qiskit Aer runs on the local CPU; a quantum computer is not required.

## Dataset

- **Source:** [`toeunkim/matm-trajectories`](https://huggingface.co/datasets/toeunkim/matm-trajectories)
- **Selected records:** `environment == "alfworld"` and `source_type == "eval"`
- **Unit of analysis:** one evaluation trajectory per row
- **Raw trace:** parsed in memory to compute summaries; the compact features file omits full trace text
- **License:** the dataset card states Apache-2.0; review the card and its terms before reusing the data

This repository does not mirror the source dataset. See [`data/README.md`](data/README.md) for details about runtime-generated files.

## Analysis workflow

1. Stream the MATM dataset and keep the ALFWorld evaluation records.
2. Parse each trajectory and derive numeric summaries.
3. Remove constant features, then standardize the remaining measurements.
4. Compute PCA directly with NumPy: covariance matrix, eigendecomposition, descending component order, explained variance, scores, and three-component reconstruction.
5. Compare the manual PCA values with scikit-learn. Eigenvector signs are aligned because PCA directions may be represented with either sign.
6. Plot correlations, explained variance, trajectory projections, and reconstruction.
7. Use the first four classical explained-variance shares to prepare a two-qubit `StatePreparation` circuit. Sample it with Qiskit Aer for 8,192 shots and compare measured probabilities with the encoded distribution using total variation distance.
8. Print a conclusion from the current run. Values are calculated at runtime; do not report results from a stale notebook run.

## Features

The notebook starts from ten numeric inputs:

| Feature | Meaning |
|---|---|
| `num_steps` | Number of steps in the episode |
| `max_steps` | Episode step limit |
| `rank_retrieve` | Retrieval rank metadata, with missing/unset values represented as zero |
| `final_score` | Recorded benchmark score |
| `success_numeric` | Success flag represented as 0 or 1 |
| `action_chars_per_step` | Mean character count of non-empty action text |
| `unique_action_ratio` | Unique action strings divided by non-empty action count |
| `repeated_action_count` | Number of action strings repeated beyond their first occurrence |
| `observation_chars_per_step` | Mean observation text length across steps |
| `reasoning_chars_per_step` | Mean logged reasoning text length across steps |

Constant columns are removed before PCA. Consequently, the final number of PCA input features can be lower than ten for this benchmark slice. Scores and success are included, so the analysis describes behavior and recorded outcomes together. The text-length and repeated-action measures are simple proxies; they are not validated measures of reasoning quality, retries, or agent intent.

## Outputs

After a successful run, the notebook writes these CSV files in its current working directory:

- `matm_alfworld_eval_features.csv` — compact derived feature rows (no raw trace text)
- `pca_scores.csv` — first three component scores and trajectory outcome columns
- `pca_variance.csv` — eigenvalues, explained variance, and cumulative variance
- `classical_quantum_comparison.csv` — classical encoded probabilities and simulator measurements
- `quantum_measurements.csv` — basis-state counts and probabilities

Figures and key tables also appear inline in the notebook. The dataset stream and all computed outputs depend on the dataset revision, package versions, and runtime, so record the run date and environment when preparing a formal report.

## Supporting materials

- [`docs/PCA_Project_Speech_and_Strict_Viva_Guide.docx`](docs/PCA_Project_Speech_and_Strict_Viva_Guide.docx) — slide-by-slide speech and a detailed viva question bank.
- [`presentation/PCA_Behavioral_Analysis_Viva.pptx`](presentation/PCA_Behavioral_Analysis_Viva.pptx) — project explanation slides.

## Important limitations

- This is a descriptive analysis of one benchmark subset, not a claim about every AI agent.
- PCA summarizes variance; it does not establish cause, correctness, or quality.
- Including `final_score` and `success_numeric` means the components can reflect outcomes as well as behavior. A behavior-only rerun should omit these columns if that is the research question.
- Missing retrieval ranks are assigned zero by the notebook, so zero must be interpreted as missing/unset where applicable, not necessarily a literal rank.
- A finite shot count causes sampling differences between encoded and measured probabilities.
- Aer is a classical simulator. The circuit encodes values produced by classical PCA and does not establish full QPCA or quantum advantage.

## References

- MATM dataset: [Hugging Face dataset card](https://huggingface.co/datasets/toeunkim/matm-trajectories)
- PCA reference implementation: [scikit-learn PCA documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- Quantum state preparation: [Qiskit `StatePreparation` documentation](https://quantum.cloud.ibm.com/docs/api/qiskit/1.1/qiskit.circuit.library.StatePreparation)
- Simulator and measurement shots: [IBM Quantum Learning](https://quantum.cloud.ibm.com/learning/en/courses/use-a-qc-today/build-and-run-your-first-quantum-program)
