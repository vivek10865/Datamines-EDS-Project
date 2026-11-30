# Education and Earnings — Datamines

Essentials of Data Science | Final Group Project

## Overview
We investigate the association between college education and hourly earnings and test whether engineered features improve Ridge Regression predictions. The observational data do not establish causation.

## Methodology
The executed notebook covers data acquisition, cleaning, exploratory analysis, Welch testing, three OLS specifications with HC3 robust standard errors, an 80/20 prediction split, mean baseline, OLS, Random Forest and Ridge, experience subgroups, feature ablation and paired five-fold validation of enhanced Ridge. The enhancement adds squared experience and a college–experience interaction; both models select alpha 10.

## Results
| Model | Test RMSE | Test MAE | R² |
|---|---:|---:|---:|
| Mean baseline | 0.5726 | 0.4465 | -0.0000 |
| OLS | 0.4932 | 0.3665 | 0.2579 |
| Random Forest | 0.5029 | 0.3784 | 0.2287 |
| Ridge | 0.4791 | 0.3548 | 0.2999 |

College-degree holders earned $28.51 per hour on average versus $19.16 for others. Adjusted college coefficients remain positive. Adding occupation and industry reduces Ridge test RMSE from 0.5262 to 0.4791. Enhanced Ridge reduces mean validation RMSE from 0.474008 to 0.473111 (0.19%), improving all five folds. The previously examined test split is exploratory. This is a modest feature-engineering improvement, not a new algorithm.

![Ridge comparison](results/figures/ridge_improvement_cv.png)

See [all tables](results/tables), [figures](results/figures), and [final report](report/Final_Report.pdf).

## Execution
1. Download `EDS_GroupAssignment.ipynb` and upload it to [Google Colab](https://colab.research.google.com/).
2. Connect to a CPU runtime and select Runtime > Run all. Internet access is required to retrieve the dataset.
3. The notebook saves its tables and figures in `project_outputs/`.

For local Jupyter, run `python -m pip install -r requirements.txt` and `jupyter notebook`, then open the notebook and run all cells. Outputs are saved in `project_outputs/`. Dependencies are listed in `requirements.txt`; exact original package versions were not fully recorded.

## Dataset
The dataset is included at [data/wage2015_subsample_inference.csv](data/wage2015_subsample_inference.csv). See [dataset documentation](data/README.md) for the source and collection details.

## Demonstration video
Watch the project demonstration (problem statement, dataset, methodology, implementation, results and key findings):

[![Project demo](https://img.youtube.com/vi/5aKxToFJaPs/hqdefault.jpg)](https://youtu.be/5aKxToFJaPs)

Direct link: https://youtu.be/5aKxToFJaPs

Video file: [video/Datamines_Demo.mp4](video/Datamines_Demo.mp4)

## Team
| Member | Roll number | Assigned review and explanation area |
|---|---|---|
| James Lucas Vithuvattickal | SE24UMCS061 | Statistical analysis, regression, model evaluation and causal limitations |
| Palla Havish Srinivas Akhil | SE24UMCS087 | Dataset, cleaning and EDA |
| Guda SriThanvi | SE24UMCS052 | Research motivation and literature |
| Chalasani Vivek | SE24UMCS002 | ML algorithms and workflow |
| Kommineni Bhanutej | SE24UMCS036 | Subgroups, visualizations and conclusions |

AI was used for syntax only. Claude was used only for uploading the project to GitHub.

## References
- [Applied Causal Inference Powered by ML and AI](https://causalml-book.org/)
- [Wage prediction teaching notebook](https://d2cml-ai.github.io/14.388_py/Python_notebooks/08_ML_for_wage_prediction.html)
- [Mincer (1974)](https://www.nber.org/books-and-chapters/schooling-experience-and-earnings)
- [Angrist and Krueger (1991)](https://doi.org/10.2307/2937954)
