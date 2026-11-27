# RetainWise

### Customer churn prediction and retention targeting

In this project, I use customer usage, billing, account and device information to predict churn. I compare several models, rank customers for a retention campaign, and explore the business value of different targeting methods.

## What the notebook covers

- Data checks and feature engineering
- Training, validation, calibration and test splits
- A constant baseline, Logistic Regression and histogram gradient boosting
- Probability calibration and model evaluation
- Customer ranking by churn risk and risk multiplied by revenue
- Feature importance and saved-model checks
- Four targeting methods, including a revenue-only benchmark
- Campaign cost and return scenarios

## Project files

| File | Purpose |
|---|---|
| `RetainWise_Complete.ipynb` | Complete analysis |
| `requirements.txt` | Python packages for the local environment |
| `data/README.md` | Input file instructions |
| `VSCODE_GUIDE.md` | Setup and GitHub publishing steps |
| `.gitignore` | Excludes data, generated outputs and the Python environment |
| `.vscode/` | Python and Jupyter workspace settings |

## Run in VS Code

Use Python 3.11 for the pinned local dependencies. Open this project folder in VS Code and install the Microsoft Python and Jupyter extensions.

In a Windows PowerShell terminal, run:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

On macOS or Linux, use:

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Place `Client.csv` and `Report.csv` (or `Record.csv`) in `data/`. Open the notebook, choose the `.venv` Python kernel, and select **Run All**.

## Run in Google Colab

Upload the notebook to Colab. Keep the two input files in `My Drive/GCI World/Final Assignment`, or its `telecom` folder, and run the cells in order. The notebook mounts Drive and uses the assignment folder for inputs and outputs. The local requirements file is intended for a fresh Python 3.11 environment; Colab uses its own runtime packages, so results can differ.

## Output files

The local output folder is `model_outputs/`. In Colab it is `My Drive/GCI World/Final Assignment/model_outputs/`.

| Output | Contents |
|---|---|
| `test_metrics.csv` | Model evaluation |
| `targeting_comparison.csv` | Three initial targeting methods |
| `customer_priority_test.csv` | Customer-level test rankings |
| `permutation_importance.csv` | Feature importance |
| `retainwise_model.joblib` | Saved model and calibration bundle |
| `results_summary.json` | Results, settings and package versions |
| `figures/` | Model and targeting charts |
| `business_case/four_strategy_comparison.csv` | Four targeting methods |
| `business_case/scenario_results.csv` | Hypothetical campaign returns |
| `business_case/revenue_capture_comparison.png` | Revenue capture chart |

The notebook also exports data quality and split summaries. Generated outputs and the raw dataset are excluded from Git by default. Only load model files from a trusted source and use the package versions recorded with them.

## Interpreting the results

The model predicts churn during days 31-60 after the observation date. The dataset is split into 60% training, 15% validation, 10% calibration and 15% testing. This is an internal random split, not an external or time-based validation.

Revenue capture is the historical revenue of selected customers who churned. It is not recovered revenue. Campaign returns depend on assumed costs, margins and prevention rates. These assumptions need to be tested in a randomized pilot.

The repository contains no generated results. Run the notebook on the supplied data before reporting metrics. Syntax and path checks passed, and the business section was checked with synthetic data. Full model training and installation of this pinned environment have not been run for this package.

## References and assistance

- Company A dataset overview, assignment README and tutorial supplied with the course
- [scikit-learn: data leakage](https://scikit-learn.org/1.3/common_pitfalls.html)
- [scikit-learn: histogram gradient boosting](https://scikit-learn.org/1.3/modules/generated/sklearn.ensemble.HistGradientBoostingClassifier.html)
- [scikit-learn: probability calibration](https://scikit-learn.org/1.3/modules/calibration.html)
- [scikit-learn: permutation importance](https://scikit-learn.org/1.3/modules/permutation_importance.html)

AI assistance was used for notebook preparation and editing. Add the actual conversation URL required by the assignment before submission.
