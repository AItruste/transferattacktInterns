# Assignment 3: Reproduce four FaceSM attacks

## Goal

Run four attacks that are already implemented in the public [FaceSM repository](https://github.com/cssanchit/face-recognition-transfer-attacks) on the same fixed 20 face pairs. Check whether your output matches the reference results in this repository.

FaceSM combines mirror-fused face embeddings with a source-separation term. The paper, **“FaceSM: Improving Transferable Adversarial Attacks via Source-Separated and Mirror-Fused Objectives for Face Verification,”** was accepted for presentation at **ICISS 2026**. Read the overview in the public repository before running the experiment.

## What to run

Run these four attacks with the FaceSM objective:

- PGD
- MI-FGSM
- TI-FGSM
- SI-NI-FGSM

Use **Facenet512** as the attacker for all four. Set `source_lambda` to **0.20**. Keep the public runner defaults for all other attack settings.

## Input pairs

Use [`facesm_student_20_pairs.csv`](facesm_student_20_pairs.csv) without changing its rows or order. It contains:

- 10 impersonation pairs and 10 dodging pairs;
- 5 pairs for each goal from LFW and 5 pairs for each goal from CelebA;
- original row IDs from the class subset.

The CSV contains relative image paths, not image files. Get the matching aligned crops from the class-provided data source. Set `--dataset-root` to the directory that contains the `lfw_pairs/` and `celeba_pairs/` folders. Do not rename the crops or edit the sample CSV.

## Run the attacks

Clone the public attack repository and install its requirements:

```bash
git clone https://github.com/cssanchit/face-recognition-transfer-attacks.git
cd face-recognition-transfer-attacks
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then run the command below. Replace the two example paths with the actual locations of this assignment repository and the class-provided image folder.

```bash
python experiments/generate_adversarial_examples.py \
  --input-csv /path/to/transferattacktInterns/docs/facesm_student_20_pairs.csv \
  --dataset-root /path/to/dataset_extractedfaces \
  --output-root outputs/facesm_student_20 \
  --attacker-model Facenet512 \
  --attacks PGD,MI_FGSM,TI_FGSM,SI_NI_FGSM \
  --objective facesm \
  --source-lambda 0.20
```

The runner writes a paths CSV and the generated images under `outputs/facesm_student_20/`. Keep these outputs so your run can be checked. Record the FaceSM repository commit, Python version, TensorFlow version, and exact command you used.

## Calculate similarities and breach rates

From the root of the cloned FaceSM repository, run its evaluator on your generated paths CSV. Replace the dataset path with your actual image folder. This evaluates only the Facenet512 victim and includes same-model evaluation:

```bash
python paper/core/evaluate_attack_performance.py \
  --input-csv outputs/facesm_student_20/Facenet512_facesm_adv_paths.csv \
  --output-csv outputs/facesm_student_20/performance.csv \
  --similarity-csv outputs/facesm_student_20/similarity_scores.csv \
  --base-path /path/to/dataset_extractedfaces \
  --adv-base-path outputs/facesm_student_20 \
  --thresholds-json paper/core/verification_thresholds.json \
  --attacks PGD_SM,MI_FGSM_SM,TI_FGSM_SM,SI_NI_FGSM_SM \
  --victim-models Facenet512 \
  --include-same-family-perf \
  --disable-ir152 \
  --disable-faceapi \
  --workers 1 \
  --print-summary
```

The evaluator creates `similarity_scores.csv` with clean and adversarial cosine similarities and `performance.csv` with threshold-based results. Use those files to calculate the breach rates and mean impact defined below. If the evaluator reports that a file is missing, first check the `--base-path` and `--adv-base-path` values and confirm the dataset images are in the expected folders.

## Evaluate and compare

Use the matching Facenet512 thresholds from [`core/verification_thresholds.json`](../core/verification_thresholds.json):

| Dataset | Threshold |
|---|---:|
| LFW (`lfw_pairs`) | 0.306555 |
| CelebA (`celeba_pairs`) | 0.293804 |

For each pair and attack, compare the adversarial similarity to that pair's dataset threshold:

- **Impersonation breach:** adversarial similarity is greater than or equal to the threshold.
- **Dodging breach:** adversarial similarity is less than the threshold.

Compute each attack's breach rate as `number of breaches / 20 × 100`. Compare your four rates with [`facesm_20_pair_reference.md`](facesm_20_pair_reference.md). Also report how many images were generated successfully and any failures.

For impact, use `adversarial similarity - clean similarity` for impersonation and `clean similarity - adversarial similarity` for dodging, then average across the 20 pairs. Positive impact means the similarity moved in the intended direction.

The reference evaluation uses Facenet512 for both attack generation and verification. This is a **same-model** check. It does not measure transfer to a different victim model, and it is not the paper's full benchmark. Fresh runs may differ slightly because generation can be nondeterministic.

## Submit

Submit one **2–3 page PDF** containing:

1. Your breach rate for each of the four attacks, beside its reference rate.
2. Generated and failed image counts for each attack.
3. One example image per attack, with its row ID and pair goal.
4. A short explanation of FaceSM and what this same-model evaluation can and cannot show.
5. The attack repository commit, Python and TensorFlow versions, and exact command.
6. A link to your generated images and paths CSV, or attach the output archive if links are unavailable.
7. A brief explanation of any mismatch or failure.

Do not claim these results show cross-model transfer. After submitting, complete Quiz 2 in Google Classroom.
