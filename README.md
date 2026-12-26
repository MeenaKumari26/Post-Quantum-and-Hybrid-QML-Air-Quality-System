# Post-Quantum & Hybrid QML Air Quality System

A prototype **Post-Quantum Cryptography (PQC)** and **Hybrid Quantum Machine Learning (QML)** pipeline built on a real-world **24,850-row Indian City Air Quality (`city_day.csv`)** dataset. This project demonstrates two foundational quantum-era software workflows using a single unified preprocessing pipeline:

1. **Zero-Code-Change Post-Quantum Security Wrapper (`ML-KEM-768` + `AES-256-GCM`):** Protects an untouched `XGBRegressor` AQI prediction service (`R² = 0.9346`) against Shor's and Grover's quantum attacks with **1.03 ms** average latency overhead—without modifying a single line of the legacy model's source code.
2. **Hybrid Quantum-Classical Classifier (`PCA` + 4-Qubit `Qiskit VQC`):** Compresses 10 cleaned air-pollutant features into 4 principal components (`PCA`) and benchmarks a 4-qubit Variational Quantum Classifier (**86.0% test accuracy**) against classical ML baselines.

---

## System Architecture

```text
[IoT City Sensor Payload (10 Pollutants: PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, Xylene)]
                                              │
                                              ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│  Zero-Code-Change Post-Quantum Cryptographic Agility Wrapper                           │
│  • Key Exchange : Module-LWE Lattice KEM (q = 3329, NIST ML-KEM standard)              │
│  • Encryption   : AES-256-GCM Authenticated Payload Encryption (Grover-safe 2^128)     │
│  • Performance  : ~1.03 ms avg overhead | Legacy Model Code Modified: 0 lines (0%)     │
└─────────────────────────────────────────────┬──────────────────────────────────────────┘
                                              │ (Decrypted inside trusted boundary)
                                              ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│  Dual Prediction & Benchmarking Engines (24,850 Cleaned City Sensor Records)            │
│  1. Classical Production Service : Untouched XGBRegressor (Test R² = 0.9346)           │
│  2. Hybrid Quantum Classifier    : PCA(10 → 4) + 4-Qubit Qiskit VQC (86.0% Accuracy)   │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Results & Benchmarks

| Pipeline Module | Model / Cryptographic Stack | Dataset & Features | Key Metric |
| :--- | :--- | :--- | :--- |
| **Classical Regression Baseline** | `XGBRegressor` (`n_estimators=200, max_depth=6`) | 24,850 cleaned rows (10 pollutants) | **Test R² = 0.9346** |
| **Zero-Code-Change PQC Wrapper** | Module-LWE Lattice KEM (`q=3329`) + `AES-256-GCM` | End-to-end encrypted JSON payloads | **1.03 ms avg overhead** (0 lines changed) |
| **Hybrid Quantum Classifier** | 4-Qubit Qiskit `VQC` (`z_feature_map` + `real_amplitudes`, `COBYLA`) | `PCA(10 → 4)` + `MinMaxScaler([0, π])` | **86.0% Test Accuracy** |

### Key Engineering Takeaways
* **Cryptographic Agility Without Legacy Rewrites:** Wrapping the prediction gateway with lattice-based key encapsulation (`Module-LWE`, NIST `ML-KEM` prime modulus `q = 3329`) and 256-bit symmetric encryption (`AES-256-GCM`) mitigates both **Shor's algorithm** (factoring/discrete-log threat) and **Grover's algorithm** (2¹²⁸ effective quantum search security) while keeping the underlying ML model untouched.
* **Domain-Aligned Dimensionality Reduction (`PCA`):** Unstandardized `PCA(n_components=4)` preserves the natural variance dominance of high-impact particulates (`PM2.5`, `PM10`) across all 10 cleaned pollutants, achieving **86.0% test accuracy** on a 4-qubit `VQC`.
* **Classical vs. Quantum Trade-Offs:** Classical gradient-boosted trees remain superior in speed and regression accuracy on structured tabular sensor records, while shallow NISQ circuits serve best when paired with classical dimensionality reduction.

---

## Data Preprocessing Pipeline
1. **Two-Stage Mean Imputation:** Imputed missing sensor readings per `City` group first, followed by global column-mean fallback for sensors absent in specific cities.
2. **Data-Leakage Prevention:** Removed categorical `AQI_Bucket` (derived directly from the target) alongside sparse columns (`Benzene`, `Toluene`, `City`).
3. **Outlier Capping:** Capped extreme faulty sensor spikes (`AQI > 499` set to `500`), resulting in **24,850 clean records** across **10 features** (`PM2.5`, `PM10`, `NO`, `NO2`, `NOx`, `NH3`, `CO`, `SO2`, `O3`, `Xylene`).

---

## Tech Stack
* **Quantum & Cryptography:** `Qiskit 2.x`, `qiskit-machine-learning`, `StatevectorSampler`, `cryptography` (`AESGCM`), `hashlib`, `secrets`
* **Machine Learning & Data:** `Python`, `XGBoost`, `Scikit-Learn` (`PCA`, `MinMaxScaler`, `train_test_split`), `Pandas`, `NumPy`, `Matplotlib`

---

## How to Run in Google Colab
1. Open `Post_Quantum_&_Hybrid_QML_Air_Quality_System.ipynb` in [Google Colab](https://google.com).
2. Upload `city_day.csv` into `/content/city_day.csv` using the left **Files** sidebar.
3. Run all cells (`Runtime → Run all`) to reproduce the preprocessing pipeline, `XGBRegressor` training, `ML-KEM-768 + AES-256-GCM` security audit, and 4-qubit `VQC` benchmark.

---
