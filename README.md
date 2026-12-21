# WSL_NoisyLabel_CoTeaching

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (learning algorithm)` |
| Learning paradigm (method) | weakly_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 with weak labels derived from the ground truth (see code/wsl.py) |
| Verdict | **pass** - converged, above cross entropy on the noisy labels |
| Metric | clean test top-1 (36 classes) = **0.9072** (reference: chance / trivial baseline = 0.7943) |
| Training loss, first 10 % → last 10 % | 3.88362 → 0.37096 |
| Compute | 0.058 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Co-teaching (Han et al. 2018): two networks exchange their small-loss samples; forget rate ramps to the noise rate 0.4 over the first 10 % of steps; actual label noise 0.391; 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/wsl.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/wsl.py --model coteaching
python - <<'EOF'
import json; print(json.load(open("runs/wsl_coteaching/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
