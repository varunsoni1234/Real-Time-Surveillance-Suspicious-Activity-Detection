# Real-Time Intelligent Surveillance System for Suspicious Activity Detection

## Week 01 — Dataset Curation, Privacy Audit & Camera Splits
* **Permitted Video Dataset (Google Drive):** [View 12 Raw Surveillance Clips]([https://drive.google.com/drive/folders/1JGEFoBo2Uf64zlXLxytxpmCWKaWCdTwW?usp=sharing](https://drive.google.com/drive/folders/1JGEFoBo2Uf64zlXLxytxpmCWKaWCdTwW?usp=sharing))
* **Annotation Manifest:** `metadata/annotations_manifest.csv` (12 clips across `normal`, `shoplifting`, and `vandalism`, camera IDs `CAM_01`–`CAM_12`, event start/end timestamps in seconds, and `PASS_NO_PII` audit status).
* **Privacy & Split Governance:** `docs/PRIVACY_AND_SPLITS.md` (privacy verification and camera-group isolation: `GRP_TRAIN_MAIN` vs. `GRP_TEST_HOLDOUT`).
* **Verification Notebook:** `verify_dataset.ipynb` (Pandas verification of class balance and zero camera leakage across splits).
