# AI & Neural Networks Final Report

This repository contains coursework materials for the AI & Neural Networks final report. The project uses the `energydata_complete.csv` dataset and several Jupyter notebooks to explore, preprocess, model, and evaluate appliance energy consumption data with machine learning and neural network methods.

## Project Structure

```text
.
|-- data/
|   |-- energydata_complete.csv
|   `-- processed_data.csv
|-- notebooks/
|   |-- Assignment_1.ipynb
|   |-- ainn_task_2_4_6.ipynb
|   |-- Assignment 3.ipynb
|   `-- Assignment_5.ipynb
|-- reports/
|   |-- Assignment No.1.docx
|   |-- Assignment No.2.docx
|   |-- Assignment No.3.docx
|   |-- Assignment No.4.docx
|   |-- Assignment No.5.docx
|   `-- Assignment No.6.docx
|-- Final report.docx
|-- Final presentation.pptx
|-- requirements.txt
`-- README.md
```

## Dataset

The main dataset is `data/energydata_complete.csv`. It contains appliance energy consumption, indoor temperature and humidity measurements, outdoor weather data, and additional random variables.

`data/processed_data.csv` contains the prepared version of the dataset with extra time-based and rolling-window features, such as:

- `hour`
- `day_of_week`
- `is_weekend`
- lag features
- rolling mean features
- `time_of_day`

## Notebooks

- `Assignment_1.ipynb` - initial data analysis and visualization.
- `ainn_task_2_4_6.ipynb` - combined work for several tasks, including preprocessing, modeling, and evaluation.
- `Assignment 3.ipynb` - neural network/time-series modeling with TensorFlow/Keras.
- `Assignment_5.ipynb` - anomaly or classification-oriented modeling with TensorFlow and scikit-learn metrics.

## Installation

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

If Jupyter is not installed in your environment, install it separately:

```bash
python -m pip install notebook
```

## Usage

Open the notebooks in VS Code, Jupyter Notebook, or JupyterLab and run the cells in order.

Some notebook paths may originally point to Google Colab or Google Drive. When running locally, update those paths to use the local `data/` directory.

## Dependencies

The main Python dependencies are listed in `requirements.txt`:

- NumPy
- pandas
- Matplotlib
- Seaborn
- scikit-learn
- TensorFlow

## Final Materials

The final report and presentation are available in the repository root:

- `Final report.docx`
- `Final presentation.pptx`
