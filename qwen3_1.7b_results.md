# Qwen3-1.7B Preliminary Comparison: RLoop vs DAPO Baseline

We ran a controlled preliminary comparison on Qwen3-1.7B (same task setting, evaluated on AIME 2024 validation set) to test whether RLoop improves *training stability* relative to vanilla DAPO.

For transparency, we provide the raw checkpoint-level results below.

## DAPO baseline (Qwen3-1.7B, DAPO-17k)

| step | acc@32              | entropy             |
| ---- | ------------------- | ------------------- |
| 20   | 0.3697916666666667  | 0.30692043900489807 |
| 40   | 0.3802083333333333  | 0.3498833179473877  |
| 60   | 0.3958333333333333  | 0.4156273305416107  |
| 80   | 0.3729166666666667  | 0.4694676101207733  |
| 100  | 0.35833333333333334 | 0.5499626398086548  |
| 120  | 0.34270833333333334 | 0.6155085563659668  |
| 140  | 0.32708333333333334 | 0.6473968625068665  |
| 160  | 0.3104166666666667  | 0.7128324508666992  |
| 180  | 0.30416666666666664 | 0.7171280384063721  |
| 200  | 0.30625             | 0.7750735878944397  |
| 220  | 0.31145833333333334 | 0.7820107340812683  |
| 240  | 0.27708333333333335 | 0.7987915873527527  |
| 260  | 0.27708333333333335 | 0.8353490233421326  |
| 280  | 0.296875            | 0.821168065071106   |
| 300  | 0.27395833333333336 | 0.8617227673530579  |
| 320  | 0.2604166666666667  | 0.8823750615119934  |
| 340  | 0.265625            | 0.9176796078681946  |
| 360  | 0.26875             | 0.9235664010047913  |
| 380  | 0.215625            | 0.9867187142372131  |
| 400  | 0.20729166666666668 | 1.0451107025146484  |
| 420  | 0.23854166666666668 | 1.0497496128082275  |
| 440  | 0.196875            | 1.0054025650024414  |
| 460  | 0.18229166666666666 | 1.0397933721542358  |
| 480  | 0.15625             | 1.0999674797058105  |
| 500  | 0.17395833333333333 | 1.1323976516723633  |

## RLoop (round 1, Qwen3-1.7B, DAPO-17k)

| step | acc@32              | entropy            |
| ---- | ------------------- | ------------------ |
| 20   | 0.3489583333333333  | 0.6218180060386658 |
| 40   | 0.3489583333333333  | 0.7365626692771912 |
| 60   | 0.3927083333333333  | 0.7368864417076111 |
| 80   | 0.3697916666666667  | 0.7688796520233154 |
| 100  | 0.3625              | 0.722344696521759  |
| 120  | 0.38229166666666664 | 0.7805007696151733 |
| 140  | 0.3958333333333333  | 0.7593876123428345 |

## Experimental Setup

For this preliminary comparison, we used trajectories from the baseline's first 200 steps, sorted problems by success rate (lowest to highest), and selected 10k samples for RFT. To expedite the rebuttal experiments, we used a smaller batch size of 128 while keeping all other hyperparameters consistent with the original Qwen-2.5-Math-7B setup.

## Trend Analysis (from raw checkpoints)

- **Matched window (steps 20–140) on acc@32**: baseline drops from 0.3698 to 0.3271 after an early peak at step 60, while RLoop rises from 0.3490 to 0.3958 and reaches its peak at step 140.
- **Entropy dynamics**: baseline entropy increases faster in the matched window (0.3069 → 0.6474) and keeps rising to 1.1324 by step 500, while RLoop grows more moderately over steps 20–140 (0.6218 → 0.7594) without the same long-horizon divergence signal.

Overall, these checkpoint-level trends indicate that RLoop provides more stable optimization behavior than vanilla DAPO in the currently available runs. We are continuing longer runs and additional model/algorithm settings and will report complete results in the revision/camera-ready.

## Source

This data is part of the rebuttal for the paper "RLoop: A Self-Improving Framework for Reinforcement Learning in Reasoning". The full rebuttal document is available in this repository.