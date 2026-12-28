# SemiSL_Det3D_HSSDA (S validation failed - help wanted)

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.detection` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **fail**, seed repeats 0/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Status: S validation failed.** In our short first-pass check this model did not converge, or did not beat
> the trivial reference below. The code and the result are published so that the attempt is visible; this is
> not yet a working reference implementation.

## What failed

- Verdict: **fail** - not above the 10 % supervised reference
- val mAP (3 classes, centre distance < 1 m): **0.5861** (reference: 0.6303)
- Training loss, first 10 % -> last 10 % of steps: 2.46367 -> 0.61665
- Our setup is a small, simplified benchmark with a fixed budget and no tuning (see the docstring of the
  script in `code/`), so the cause may be our simplification rather than the method.

## Help wanted: making it converge

Have you trained this model successfully, or can you see what our setup is missing? We would be glad to hear
from you. Please open an **issue** or a **pull request** with:

- the settings (learning rate, schedule, batch size, number of steps) or code changes that made it converge,
- the data you used and the result you obtained,
- any known pitfalls of the method.

Contributions that reach a pass will be credited in this README.

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object LiDAR scans, 10 % labelled |
| Verdict | **fail** - not above the 10 % supervised reference |
| Metric | val mAP (3 classes, centre distance < 1 m) = **0.5861** (reference: chance / trivial baseline = 0.6303) |
| Training loss, first 10 % → last 10 % | 2.46367 → 0.61665 |
| Compute | 0.162 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |

![training loss](results/curve.png)

## Notes

HSSDA (Liu et al. 2023): two dynamic thresholds; high boxes supervise, ambiguous boxes supervise with their score as weight, their surroundings are not used as background; strong view = shuffled ground patches; class AP [0.86, 0.512, 0.387], reference [0.848, 0.58, 0.462]; 300 labelled / 2700 unlabelled scans, 12000 steps, 417769 pseudo boxes; peak VRAM 2.3 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/semidet3d.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/semidet3d.py --model hssda
python - <<'EOF'
import json; print(json.load(open("runs/semi3d_hssda/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
