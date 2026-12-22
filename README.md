# ANOM_Reconstruction_DRAEM

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36: Fashion classes normal, letters anomalous |
| Verdict | **fail** - AUROC below 0.6 |
| Metric | AUROC = **0.3669** (reference: chance / trivial baseline = 0.5) |
| Training loss, first 10 % → last 10 % | 0.22802 → 0.05772 |
| Compute | 0.039 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |

![training loss](results/curve.png)

## Status: FAILED the first-pass (S) check

This repository is published on purpose as a **negative result**, so that the attempt, the code and the numbers are
visible. Under the fixed S budget (no tuning) the model did not pass:

- Reason: AUROC below 0.6.
- AUROC = **0.3669**, reference (chance / trivial baseline) = 0.5.
- The training loss decreased (0.22802 -> 0.05772), so the run converged in the loss sense; the check failed on the evaluation metric.
- Seed repeats 778-781: 0/4 pass.
- **3x budget re-check** (same method and data, three times the steps; reported separately, the S verdict stays): **fail**, AUROC = 0.442 (reference 0.5).

This is **not** a claim that the method does not work. Likely causes are the short budget, the very small benchmark,
or a simplification in our implementation (see the docstring of the script in `code/`).

## Feedback wanted

**If you have made this model work, please tell us.** Open an Issue or a Pull Request with what you did:
settings (steps, learning rate, batch size, augmentation, prompt), library versions, the metric you reached, and a
link to your code or log. Fixes to our implementation are very welcome.

이 모델을 성공적으로 학습·실행하신 분은 Issue나 Pull Request로 설정, 버전, 결과를 알려 주세요. 구현 수정 제안도 환영합니다.

## Notes

DRAEM (Zavrtanik et al. 2021) simplified: rectangle masks with pasted patches instead of Perlin noise, L2 reconstruction (no SSIM) + BCE segmentation; normal train 7433, test 6699 (4848 anomalies); steps 3000

## Method and Workshop deviations

See the docstring at the top of `code/anom.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/anom.py --model draem
python - <<'EOF'
import json; print(json.load(open("runs/anom_draem/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
