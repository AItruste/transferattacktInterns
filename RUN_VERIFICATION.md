# Assignment 3 run notes

The current student workflow is the FaceSM reproduction in [`docs/trackA_assignment.md`](docs/trackA_assignment.md). Students use the fixed 20-pair input in `docs/facesm_student_20_pairs.csv`, run four FaceSM attacks from the public FaceSM repository, and evaluate with Facenet512.

The local scripts `experiments/run_vanilla_subset_generation.py` and `scripts/build_subset_baselines.py` support the archived vanilla-baseline workflow in `results_baseline/`. They are not used for the current student task. The generator defaults to the five established vanilla attacks. The summary builder preserves existing input `row_id` values and assigns row IDs only when the input has none.

The current FaceSM command and evaluation procedure are in [`docs/trackA_assignment.md`](docs/trackA_assignment.md). Reference results and environment details are in [`docs/facesm_20_pair_reference.md`](docs/facesm_20_pair_reference.md).
