# Week 01 Deliverable: Privacy Audit & Camera Group Splits

## 1. Permitted Data Sources & Privacy Audit
* **Data Source:** All 12 surveillance video clips were collected from the publicly available **UCF-Crime** research dataset on Kaggle (`UCF_Crime_Public_Kaggle`) strictly for educational machine learning training.
* **Restricted Zone Exclusion:** No private residential cameras, unauthorized streams, or restricted zones (restrooms, medical areas, keypad closeups) are included.
* **PII Verification (`PASS_NO_PII`):** All selected clips use wide-angle CCTV viewpoints where individual faces and vehicle license plates are non-identifiable. Every clip passed manual inspection and is logged with `privacy_audit = PASS_NO_PII` in `metadata/annotations_manifest.csv`.

## 2. Observable Event Labels & Annotation Intervals
Three visually observable event classes (4 clips each, 12 clips total) are defined with explicit `start_sec` and `end_sec` intervals:
* **`normal`** (4 clips): Routine walking or everyday activity without property damage or theft.
* **`shoplifting`** (4 clips): Observable concealment or unauthorized removal of merchandise inside a store.
* **`vandalism`** (4 clips): Observable physical damage or defacement of property (e.g., spray-painting windows/walls).

## 3. Camera Identifiers & Leakage-Free Splits
To prevent spatial background memorization (data leakage), **entire camera groups** are reserved exclusively for either `train` or `test` — no `camera_id` appears in both splits:

| Camera Group | Reserved Camera IDs | Assigned Split | Clip Count (Class Balance) |
| :--- | :--- | :--- | :--- |
| **`GRP_TRAIN_MAIN`** | `CAM_01` – `CAM_08`, `CAM_12` | **`train`** (75%) | **9 clips** (3 `normal`, 3 `shoplifting`, 3 `vandalism`) |
| **`GRP_TEST_HOLDOUT`** | `CAM_09` (`vandalism`), `CAM_10` (`normal`), `CAM_11` (`shoplifting`) | **`test`** (25%) | **3 clips** (1 `normal`, 1 `shoplifting`, 1 `vandalism`) |