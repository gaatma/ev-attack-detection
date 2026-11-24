# Cross-Layer ML for Detecting Coordinated Cyberattacks in EV Charging Infrastructure

COEN 6314 Applied Machine Learning (Concordia University, Fall 2026) · Individual project · Gifty Acquah (40358162)

## Status: Milestone 2 (data collection and preprocessing)
| Done | File |
|---|---|
| Data inventory, quality audit, class balance, layer-compatibility check | `notebooks/01_data_collection_preprocessing_cicevse2024.ipynb` |
| Session-grouped train/validation/test split with leakage checks | same notebook; manifest in `data/processed/` (not committed) |
| Single-column leakage audit | same notebook; `reports/tables/leakage_single_feature_audit.csv` |
| Preprocessing pipeline fitted on training data only | same notebook |
| Testbed data: audit, label corrections, run/time-grouped split, 10-s window features, preprocessing fitted on development only | `notebooks/02_data_collection_preprocessing_testbed.ipynb`; `reports/tables/testbed_*.csv` |
| Model training | Milestone 3 (Nov 22) |

## Data access
**CICEVSE2024** (Canadian Institute for Cybersecurity, UNB): https://www.unb.ca/cic/datasets/evse-dataset-2024.html
Register through the download form, then download:
- `Network Traffic/EVSE-A/csv/*` (28 files) and `Network Traffic/EVSE-B/csv/*` (31 files). The pcaps are not needed.
- `Power Consumption/EVSE-B-PowerCombined.csv`

Place them as:
```
data/raw/EVSE-A/*.csv
data/raw/EVSE-B/*.csv
data/raw/Power-consumption/EVSE-B-PowerCombined.csv
```
The notebook searches `data/raw/` recursively, so extra folder levels from unzipping are fine.
Raw data are **not** redistributed in this repository. Please cite the dataset as requested on its webpage.

**Testbed data** (CitrineOS + EVerest, OCPP 2.1) come from the author's research lab. Permission to share them is pending from the supervisor, so they are **not** in this repository; only aggregate tables are. With access, place the files under `data/raw/testbed/` (`labeled_frames.csv`, `metervalues.csv`, `scenario_log.txt`, `testbed_capture_filtered.pcap`). Notebook 02 needs these files; notebook 01 runs without them.

## Reproduce
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
Open `notebooks/01_data_collection_preprocessing_cicevse2024.ipynb`, then `notebooks/02_data_collection_preprocessing_testbed.ipynb`, in VS Code (Jupyter extension), select the `.venv` kernel and click **Run All** in each. Both are organised by the milestone questions Q1–Q8, with a map at the top.
Figures go to `reports/figures/` and tables to `reports/tables/`. Random seed: 6314.

## Key design decisions
- Grouping unit = capture session (one CSV file). EVSE-A idle sessions form the development set and charging sessions the held-out test set; the last 20% of each idle session (by time) is used for validation.
- Identifiers (IP, MAC, OUI, ports, flow ids) and timestamps are removed after a leakage audit showed they predict the label on their own.
- Imputation, the log transform and scaling are fitted on the training partition only.
