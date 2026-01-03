# Data Science Project

This work was done by workout33.

Overview
--------

This repository contains the code, data layout, and notebooks for a small data-science project that demonstrates time-series forecasting, exploratory analysis, and basic visualizations using the included datasets. It is organised to separate raw data, reusable source code in `src/`, and Jupyter notebooks used for exploration and model experiments.

Repository structure
--------------------

- **README.md** — this file.
- **requirements.txt** — Python dependencies for the project.
- **data/raw/** — raw CSV datasets used by the notebooks and scripts.
- **data-science-project/** — project package and resources.
	- **notebooks/** — Jupyter notebooks (analysis & tutorials).
	- **src/** — reusable Python source code (data loading, features, visualization, utilities).

Data
----

The `data/raw/` folder contains three CSV files used for examples and experiments:

- `bike-share.csv` — bike-sharing dataset used in time-series examples.
- `traffic.csv` — traffic counts and related features.
- `weather.csv` — weather observations that can be joined with other datasets.

Setup and requirements
----------------------

Recommended: create and use a virtual environment. Example steps for Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If you prefer Conda:

```bash
conda create -n dsp python=3.10 -y
conda activate dsp
pip install -r requirements.txt
```

If you only want to explore the notebooks, installing `jupyter` or `jupyterlab` from `requirements.txt` is sufficient.

How to run (step-by-step)
-------------------------

1. Install dependencies (see commands above).
2. Activate the virtual environment.
3. Start Jupyter to run and inspect the notebooks:

```bash
jupyter lab
```

	 - Open the notebook `notebooks/Predicting the Future with Sktime.ipynb` to follow the main walkthrough.

4. Run scripts (example): the repository contains reusable modules under `src/`. You can run simple scripts from the project root:

```bash
python -m src.visualization.visualize
```

Note: the script interfaces may expect certain arguments or the presence of `data/raw/*` files. If a script expects a filepath, pass it explicitly, for example:

```bash
python -m src.visualization.visualize --input data/raw/bike-share.csv
```

5. Inspect or run helper utilities directly (examples):

```bash
python -m src.utility.exports
```

Project development hints
-------------------------

- Code layout: keep reusable functions inside `src/` and use notebooks only for analysis and experiments.
- Adding new datasets: place CSVs in `data/raw/` and update any notebook or script that loads them.
- Virtual environment: keep dependencies listed in `requirements.txt` and update the file when adding packages.

Troubleshooting
---------------

- Missing dependency errors: ensure your environment is activated and run `pip install -r requirements.txt`.
- Notebook kernel mismatch: in Jupyter choose the interpreter that matches your virtual environment.
- Script errors: check paths to data files and confirm CSV names in `data/raw/`.

Contributing
------------

If you want to contribute changes or improvements:

1. Fork or clone the repository.
2. Create a feature branch.
3. Make changes and run notebooks to verify outputs.
4. Submit a pull request with a clear description of changes.

License & contact
-----------------

This project is licensed under the MIT License — see [LICENSE](LICENSE).

For questions or help, open an issue or contact the project owner.

----

File updated: [README.md](README.md)