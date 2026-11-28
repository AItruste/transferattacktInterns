# PGN_MESH Student Contribution

This folder contains a verified student-contributed attack adaptation evaluated on the same subset baseline setup used in this repository.

## Contributor
- **Name:** Chidroopa Kanaparthy
- **College:** Maharaja Agrasen Institute of Technology (MAIT)
- **GitHub:** https://github.com/Chidroopakanaparthy

## Attack
- **Implementation name:** `PGN_MESH`
- **Type:** Penalizing Gradient Norm (PGN) with affine-jitter and resampling input views

## Reference paper
- **Title:** *Boosting Adversarial Transferability by Achieving Flat Local Maxima*
- **Authors:** Yao Ge, Yao Xiao, Weijie Huang, Xiaosen Wang, Yong Liu, Bo Han, Jiang Bian, Chunhua Shen
- **Venue:** NeurIPS 2023

## Important note
The implementation in this repository is a face-verification adaptation integrated into the shared transfer-attack pipeline (`core/transfer_attack_core.py`). `PGN_MESH` extends `PGN` (uniform `zeta`-ball neighbour sampling, lookahead gradient-norm penalty, and MI momentum) by applying a face-safe affine-jitter view (rotation, scale, translation) and an optional down/up resampling round trip to each neighbour, using the same view for both `g'` and `g*`.

## Verified result on the provided subset
- **Overall breach rate:** `39.38%` (`480` attempts across `16` attacker-victim combinations)
- **Mean impact:** `0.2175`
- **Dodging breach rate:** `50.83%`
- **Impersonation breach rate:** `27.92%`

## Comparison against current baseline
Compared with the current official vanilla baseline in this repo (`pgn_mesh_vs_current_baseline_summary.csv`), `PGN_MESH` (`39.38%`) outperformed all existing vanilla attacks (`SI_NI_FGSM` `29.17%`, `MI_FGSM` `26.67%`, `MI_ADMIX_DI_TI` `24.17%`, `TI_FGSM` `20.42%`, `PGD` `16.67%`) and improved over baseline `PGN` (`33.13%`). In ablation logs, the views-only variant (`VIEWS_ONLY_MI`) also achieved `39.38%` (`0.2170` mean impact).
