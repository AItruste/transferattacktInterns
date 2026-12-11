# FaceSM student reproduction exercise

This repository provides a fixed 20-pair sample and instructions for reproducing four FaceSM attacks on face verification. The attack implementations live in the public [FaceSM code repository](https://github.com/cssanchit/face-recognition-transfer-attacks); this repository holds the student exercise and reference results.

FaceSM was accepted for presentation at **ICISS 2026**. Students will run four attacks already implemented in the code repository: PGD, MI-FGSM, TI-FGSM, and SI-NI-FGSM.

## Start here

1. Read [`docs/trackA_assignment.md`](docs/trackA_assignment.md).
2. Use the fixed input file [`docs/facesm_student_20_pairs.csv`](docs/facesm_student_20_pairs.csv). It contains 10 impersonation pairs and 10 dodging pairs: 5 of each goal from LFW and CelebA.
3. Follow the run command in the assignment guide. Use the same 20 rows, FaceSM objective, `source_lambda=0.20`, and Facenet512 attacker.
4. Compare your result with [`docs/facesm_20_pair_reference.md`](docs/facesm_20_pair_reference.md), then submit the report listed in the guide.

## Data and scope

The CSV contains image paths only. This repository does not include or redistribute face images, datasets, or model weights. Obtain the aligned image crops from the class-provided source and set `--dataset-root` to the folder containing `lfw_pairs/` and `celeba_pairs/`.

The reference run uses Facenet512 as both attacker and evaluator. It is a same-model check on a small, fixed subset, not a cross-model transfer result or the paper benchmark. Fresh generation may vary slightly because some attacks, including PGD, use random initialization.

## Historical materials

`results_baseline/` contains vanilla baseline files prepared for an earlier version of the exercise. They are kept as historical records and are not required for this FaceSM reproduction task. Do not compare the new reference rates to those results.

## Attack code

Use the public [face-recognition-transfer-attacks repository](https://github.com/cssanchit/face-recognition-transfer-attacks) for FaceSM and attack implementations. The four selected attacks are already implemented there; this exercise asks students to run and verify them, not reimplement them.
