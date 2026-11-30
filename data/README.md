# Dataset

2015 US Current Population Survey wage teaching subsample, obtained from the d2cml-ai teaching repository. The notebook downloads the CSV directly; no primary data collection was performed.

[Source CSV](https://raw.githubusercontent.com/d2cml-ai/14.388_r/main/data/wage2015_subsample_inference.csv)

The analysis retains 5,150 never-married workers. College status combines college and advanced degrees. The target is log hourly wage; covariates include sex, experience, region, occupation and industry. The notebook filters invalid essential values and fits prediction preprocessing on training data. The sample is not representative of all workers.

A copy of the dataset is included in this folder as `wage2015_subsample_inference.csv` (5,150 rows, 20 columns; the source's row-index column is removed). The notebook downloads the CSV from the source link above, so the file here is provided for reference.
