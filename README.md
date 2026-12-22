# SDN traffic classification

An academic machine learning project that classifies recorded software-defined networking traffic as **benign (0)** or **malicious (1)**. The analysis uses a saved dataset and can be reviewed offline.

[Read the report](./Report.pdf) · [Open the notebook](./ddos-attack-detection-classification%281%29.ipynb) · [View the dataset](./dataset_sdn.csv.xls)

## Review the experiment

1. Start with the report for the research question and results.
2. In the notebook, inspect the input columns, label distribution and train/test split before comparing model outputs.
3. Check false positives and missed malicious samples separately. Overall accuracy can obscure errors on a smaller class.

## Open locally

From the repository root, create an isolated notebook environment.

~~~bash
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas scikit-learn matplotlib seaborn xlrd
jupyter lab
~~~

Select the notebook in the file browser. Before running cells, check the import list and replace any machine-specific input path with the local dataset path. The dataset has a double extension, so verify its actual format before choosing a CSV or spreadsheet reader.

The notebook is an offline experiment. Performance on recorded traffic does not establish performance on a live network.
