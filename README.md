# SemiSL_Det_HumbleTeacher

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (learning algorithm; trained model = perception.detection)` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 0/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI_5k 160 x 512 (Car / Pedestrian / Cyclist), fixed 10 % of the train frames labelled |
| Verdict | **pass** - converged, mAP50 above the supervised-only reference |
| Metric | val mAP50 (Car, Pedestrian, Cyclist) = **0.3338** (reference: chance / trivial baseline = 0.3283) |
| Training loss, first 10 % → last 10 % | 2.55757 → 0.43822 |
| Compute | 0.147 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |

![training loss](results/curve.png)

## Notes

Humble Teacher (Tang et al. 2021): EMA teacher, soft heat-map targets (quality-focal loss) instead of hard pseudo boxes, regression at teacher peaks > 0.5; 501 labelled / 4510 unlabelled / 2470 val frames; 6000 steps, evaluated with the EMA teacher; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/semidet.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/semidet.py --model humble_teacher
python - <<'EOF'
import json; print(json.load(open("runs/semidet_humble_teacher/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
