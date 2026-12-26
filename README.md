# PHYS_Operator_FNO

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `prediction.world_dynamics` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Darcy flow problems solved in the code |
| Verdict | **pass** - converged, better than the reference |
| Metric | relative L2 error (lower is better) = **0.0111** (reference: chance / trivial baseline = 0.5548) |
| Training loss, first 10 % → last 10 % | 0.11486 → 0.00537 |
| Compute | 0.009 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Fourier Neural Operator (Li et al. 2021) from the neuraloperator package, 4 layers, 16 x 16 modes, 32 channels; 1000 / 200 problems; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/phys_train.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/phys_train.py --model fno
python - <<'EOF'
import json; print(json.load(open("runs/phys_fno/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
