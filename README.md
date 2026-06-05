# ConformIDS

**Adaptive Conformal Prediction for Uncertainty-Aware Intrusion Detection in Internet of Medical Things Networks**

> Zainab Mohanad Ansaf    Rasha Hani Salman 	Mustafa Azeez al-Mayyahi         Saif H. Alwaeli*	Mohd Shafry Mohd Rahim	Selvakumar Manickam 
> College of Computer Science and Information Technology, Wasit University, Iraq  
> School of Computing, Universiti Teknologi Malaysia
> Cybersecurity Research Centre, Universiti Sains Malaysia

---

## Overview

ConformIDS is a post-hoc calibration framework that wraps any trained IoMT IDS backbone and provides empirically validated marginal coverage under temporal autocorrelation. It does not modify the backbone and requires no retraining.

**Four-stage pipeline:**

| Stage | Module | Description |
|-------|--------|-------------|
| 1 | `conformids/acf_analysis.py` | Compute ρ₁ and L* from calibration traffic |
| 2 | `conformids/wstar.py` | Derive W* = L* · (1+ρ₁)/(1−ρ₁)  (Eq. 7) |
| 3 | `conformids/raps.py` | RAPS calibration → initialise q̂₀ |
| 4 | `conformids/aci_inference.py` | Online ACI update per flow (Eq. 4) |

---

## Repository Structure

```
ConformIDS/
├── README.md
├── requirements.txt
├── configs/                    # All hyperparameters (Table 2)
│   ├── conformids_config.yaml
│   ├── bilstm_config.yaml
│   └── cnn_config.yaml
├── preprocessing/
│   ├── normalize.py            # Z-score normalisation (training set only)
│   └── split.py                # Chronological split + index saving
├── models/
│   ├── bilstm.py               # BiLSTM: 2-layer, 128 hidden, bidirectional
│   ├── cnn1d.py                # CNN-1D: 3 blocks, max-pooling
│   └── mlp.py                  # MLP: 4-layer, dropout p=0.3
├── conformids/                 # Core algorithm (the paper's contribution)
│   ├── acf_analysis.py         # Stage 1
│   ├── wstar.py                # Stage 2
│   ├── raps.py                 # Stage 3
│   ├── aci_inference.py        # Stage 4 (all 6 deployment scenarios)
│   └── pipeline.py             # End-to-end wrapper
├── baselines/                  # Class A calibration baselines
│   ├── raps_baseline.py        # Static RAPS
│   ├── mc_dropout.py           # MC Dropout (20 passes)
│   ├── temperature_scaling.py  # Temperature Scaling (LBFGS)
│   └── fl_iids_note.py         # Class B baseline provenance note
├── experiments/
│   ├── train_backbone.py       # Backbone training script
│   └── run_conformids.py       # Full evaluation pipeline
├── tables/
│   ├── metrics.py              # All metric definitions (Section 5.4)
│   └── generate_tables.py      # Regenerate Tables 3–6
└── tests/
    ├── test_wstar.py           # W* derivation unit tests
    ├── test_raps.py            # RAPS scoring unit tests
    └── test_aci.py             # ACI update rule unit tests
```

---

## Installation

```bash
git clone https://github.com/[your-repo]/ConformIDS.git
cd ConformIDS
pip install -r requirements.txt
```

**Python**: 3.10+  **PyTorch**: 2.0+  **CUDA**: optional but recommended for training.

---

## Datasets

### CICIoT2023
Download from the official source:
```
https://www.unb.ca/cic/datasets/iotdataset-2023.html
```
Place CSV files in `data/CICIoT2023/`. The dataset contains ~4.6M flows across 33 attack scenarios.

### MedBIoT
```
https://cs.adelaide.edu.au/~d.prb/medbiot/
```
Place in `data/MedBIoT/`.

---

## Held-Out Attack Families (CICIoT2023)

The following five families are entirely excluded from training, validation,
and calibration, and evaluated exclusively in the test split:

```
MQTT-Based DoS
CoAP Flooding
ICMP Fragmentation
DNS Amplification
SYN Hping
```

Defined in `preprocessing/split.py → HELD_OUT_FAMILIES_CICIOT`  
and `data/splits/held_out_families.txt` (saved by the split script).

---

## Reproducing Results

### Step 1 — Train backbone (all seeds)

```bash
for SEED in 0 1 2 3 4; do
  python -m experiments.train_backbone \
    --dataset ciciot2023 \
    --model bilstm \
    --seed $SEED \
    --data_dir data/CICIoT2023 \
    --out_dir outputs/models
done
```

Repeat for `--model cnn1d` and `--model mlp`.

### Step 2 — Run ConformIDS

```bash
for SEED in 0 1 2 3 4; do
  python -m experiments.run_conformids \
    --dataset ciciot2023 \
    --model bilstm \
    --seed $SEED \
    --model_path outputs/models/bilstm_seed${SEED}_best.pt \
    --data_dir data/CICIoT2023 \
    --out_dir outputs/results
done
```

### Step 3 — Regenerate tables

```bash
python -m tables.generate_tables \
  --results_dir outputs/results \
  --out_dir outputs/tables
```

Produces `table3_marginal_coverage.csv` and `table5_full_performance_bilstm_ciciot.csv`.

### Step 4 — Run unit tests

```bash
pytest tests/ -v
```

---

## Minimal Usage Example

```python
import torch
import numpy as np
from models import BiLSTM
from conformids import ConformIDSPipeline, LabelMode

# Load pretrained backbone
backbone = BiLSTM(input_size=68, num_classes=7)
backbone.load_state_dict(torch.load("outputs/models/bilstm_seed0_best.pt"))

# Wrap with ConformIDS
pipeline = ConformIDSPipeline(backbone, alpha=0.10)

# Calibrate (Stages 1–3)
pipeline.calibrate(X_cal, y_cal)  # X_cal: (n_cal, 68), y_cal: (n_cal,)
# W* Derivation Report:
#   rho_1  = 0.5823
#   L*     = 89
#   W*     = 451
#   n_cal  = 4510

# Inference (Stage 4) — one flow at a time
for x_t, y_t in zip(X_test, y_test):
    result = pipeline.predict(x_t, y_t)
    print(f"Set: {result.prediction_set}  |  Size: {result.set_size}  |  q_hat: {result.q_hat:.4f}")

print(f"Marginal coverage: {pipeline.marginal_coverage:.3f}")   # ≥ 0.90
print(f"APSS:              {pipeline.average_set_size:.2f}")    # ~1.4
```

---

## Baseline Reproduction

### Class A baselines (re-run under ConformIDS protocol)

All Class A baselines (Uncalibrated, RAPS, MC Dropout, Temperature Scaling)
use the identical pretrained backbone and calibration split as ConformIDS.
They are implemented in `baselines/` and evaluated by `experiments/run_conformids.py`
with `--method [raps|mc_dropout|temp_scaling|uncalibrated]`.

### Class B baselines (F1 sourced from original publications)

| Method | Source | Dataset | F1% |
|--------|--------|---------|-----|
| FL-IIDS | Zaman et al. (2024), JNCA Vol.216 | CICIoT2023 | 97.2 |
| Adap-IDS | Grover & Singh (2024), JAIHC Vol.13 | CICIoT2023 | 96.8 |
| TF-IDS | Akuthota & Bhargava (2025), IEEE IoT J. | CICIoT2023 | 98.1 |
| GNN-IDS | Nagamani & Kumar (2024), Heliyon | CICIoT2023 | 97.4 |
| SE-IDS | Alalwany et al. (2025), Sensors | CICIoT2023 | 99.3 |
| FFNN-XGB | Alashjaee & Alqahtani (2025), Sci. Rep. | CICIoT2023 | 97.8 |

Class B F1 values are from original publications under each paper's own
protocol. Direct F1 comparison with ConformIDS is indicative, not controlled.
Coverage% and CFNR% return N/A for all Class B methods by construction
(they do not produce prediction sets).

---

## Random Seeds

All experiments use seeds `[0, 1, 2, 3, 4]`.  
Results in the paper are mean ± SD across these five seeds.  
The success criterion is **mean coverage ≥ 90%** (Section 5.4).

---

## Key Hyperparameters (Table 2)

| Parameter | Value |
|-----------|-------|
| Learning rate | 0.001 |
| Batch size | 256 |
| Epochs | 100 |
| Optimiser | Adam |
| RAPS λ | 0.01 |
| RAPS k_reg | 1 |
| ACI γ | α(1−α)/√T |
| Target coverage | 90% (α = 0.10) |
| MC Dropout passes | 20 |

---

## Citation

```bibtex
@article{abbood2025conformids,
  title   = {ConformIDS: Adaptive Conformal Prediction for Uncertainty-Aware
             Intrusion Detection in Internet of Medical Things Networks},
  author  = {Abbood, Saif Hameed and Majeed, Huda Lafta and
             Neamah, Ali Fahem and Hamed, Haza Nuzly Abdull},
  journal = {International Journal of Intelligent Engineering and Systems},
  year    = {2025}
}
```

---

## License

MIT License. See `LICENSE` for details.

---

## Contact

Corresponding author: **Saif Hameed Abbood**  
Email: saifha11@uowasit.edu.iq  
College of Computer Science and Information Technology, Wasit University, Iraq
