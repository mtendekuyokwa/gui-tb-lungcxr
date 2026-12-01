# LungCXR: Explainable TB Screening from Chest X-rays

LungCXR is a web system in which a model gives a **first reading** of a chest X-ray for pulmonary tuberculosis (TB) and a **clinician checks it**. The model segments the lungs, classifies the lungs-only image as TB or Normal, and shows a Grad-CAM heatmap of where it looked. The clinician marks findings, gives a verdict, can say the model was wrong, and can ask for further tests.

This repository holds the Flutter web app (`lib/`), the Flask backend and model worker (`server/app/`), and a snapshot of the training pipeline from the HPC cluster (`server/pipline/`).

> Final-year project, BSc Information Technology, Malawi University of Business and Applied Sciences (MUBAS), 2025–2026.
> *Development of an Explainable AI Model for TB Detection from X-ray Images*, by Mtende Kuyokwa, supervised by Dr. Amelia Taylor.

![Clinician workspace with the Grad-CAM heatmap switched on](docs/images/app/doctor-xai.png)

---

## Contents

1. [Background](#1-background)
2. [Problem, aim and research questions](#2-problem-aim-and-research-questions)
3. [Related work](#3-related-work)
4. [Methodology](#4-methodology)
5. [Data](#5-data)
6. [Results: segmentation](#6-results-segmentation)
7. [Results: classification](#7-results-classification)
8. [Results: explanation (Grad-CAM)](#8-results-explanation-grad-cam)
9. [The served model](#9-the-served-model)
10. [The LungCXR application](#10-the-lungcxr-application)
11. [Testing and evaluation](#11-testing-and-evaluation)
12. [Discussion and limitations](#12-discussion-and-limitations)
13. [Future work](#13-future-work)
14. [Running the project](#14-running-the-project)
15. [Repository layout](#15-repository-layout)

---

## 1. Background

Lower respiratory infections, mainly TB and pneumonia, are the second leading cause of death in Malawi. Pulmonary TB is usually confirmed with a GeneXpert sputum test, which is slow and uses a lot of resources, so chest X-rays are used more and more for screening and triage. Since 2021 the WHO has recommended that computer-aided detection (CAD) software may replace human readers for TB screening in people aged 15 and older.

Malawi has very few health workers: about 1.49 per 1,000 people in 2017, against a WHO standard of 4.45. Chest X-rays are therefore often read by clinical officers rather than radiologists. Their readings vary: in a Zambian study, frontline clinicians' sensitivity for any abnormality ranged from 50% to 70%.

No model is right every time. A model that **shows why** it gave its answer lets a reader catch a wrong answer before it becomes a misdiagnosis.

## 2. Problem, aim and research questions

**Problem.** The deep learning models now used in hospitals look at the *whole* X-ray, not just the lungs. Anything outside the lungs (labels, tubes, the shoulders, the edge of the film) can affect the result. The literature suggests segmenting the lungs first and adding an explanation method such as Grad-CAM, so that errors can be caught even by people without technical training.

**Aim.** Develop a model that detects pulmonary TB abnormality on chest X-rays, with explainable visualisations.

**Objectives.**

1. Develop a lung segmentation model for frontal chest X-rays from available datasets.
2. Develop a TB detection model with an explanation engine.
3. Develop a web application through which clinicians use the models and the explanations.

**Main research question.** To what extent does lung segmentation affect the classification of TB on chest X-rays?

**Specific questions.**

1. How does the quality of the predicted lung mask affect the accuracy of the TB classifier?
2. Where on the image is the classifier looking, according to Grad-CAM?
3. How can the classifier's reading be given to clinicians so that they can confirm or correct it?

## 3. Related work

| Solution | What it does | Limitation for this setting |
|---|---|---|
| **TB-Net** (NIAID) | Self-attention CNN for TB screening, explained with GSInquire | No lung segmentation before classification; built for research, with no way for a clinician to review or correct a reading |
| **Lunit INSIGHT CXR** | Commercial; detects 11 findings plus TB, with heatmaps or outlines and an abnormality score | Closed, so its workings cannot be checked; based on lesion detection, not lung segmentation |
| **Rahman et al. (2020)** | Segmentation → classification → visualisation for TB | Research model only, no clinician workflow |

LungCXR uses the same three-step order (segment, classify, explain) and adds a review workflow in which the clinician has the final say and can record disagreement. The literature also warns about **automation bias** (people tend to accept an automated suggestion) and about **dataset bias**: few labelled chest X-ray datasets come from Malawi.

## 4. Methodology

The project ran in two parts, one after the other.

**Models (quantitative).** A segmentation model was trained and evaluated on annotated images. It was then run on the TB-positive and Normal images, and each predicted mask was **graded excellent, good or bad**. The images were masked to the lungs, a classifier was trained on the result, and the classifier's results were split by mask grade. All training ran on an HPC cluster (Slurm) using PyTorch, MONAI and SimpleITK.

![Experimental pipeline](docs/images/diagrams/pipeline.png)

**Software (iterative).** The web system was built in small working increments, each going through planning (next features from `FEATURES.md`), development, testing and review (automated tests and the whole suite), and a retrospective (known issues recorded in `ISSUES.md`).

**Segmentation measures.** Each predicted mask was compared with its reference mask using:

- **Dice similarity coefficient**, DSC = 2|P ∩ R| / (|P| + |R|), and the **Jaccard index** (overlap)
- **Hausdorff distance** (worst boundary error) and **mean surface distance** (average boundary error), in pixels
- **Volume similarity** (is the mask about the right size?)
- **False negative / false positive rates** (lung marked as background / background marked as lung)

**User evaluation.** 13 MBBS students (trained to read chest X-rays but not yet practising) were interviewed about the Grad-CAM explanations.

## 5. Data

All image data is secondary and was anonymised by its publishers. The interviews were the only primary data.

| Sample | Source | Used for | Images |
|---|---|---|---|
| Segmentation images | COVID-19 image dataset (Cohen et al.) and Kermany et al. paediatric CXRs, with V7 Labs lung annotations | Training, validating and testing the segmentation model | 6,380 |
| TB-positive images | NIH TB Portals (DICOM) | Segmentation inference and mask grading | 6,623 |
| Normal images | Darwin subset of the Danilov et al. lung segmentation dataset (PNG) | Segmentation inference and mask grading | 6,106 |
| Classification sample | Drawn from the two above | Classifier: 3,000 TB + 3,000 Normal | 6,000 |

**Mask preparation.** The V7 and Darwin JSON annotations were rasterised into binary NIfTI masks. TB Portals has no lung masks, so manual annotation and model annotation were compared on 10 images. The NIH team's segmentation model gave the better masks (confirmed by an expert informant), so the TB reference masks are model-generated.

**Who is in the TB sample.** The clinical metadata shows the sample does not look like Malawian patients:

- 84% of the TB images come from four countries: Ukraine (33.9%), Georgia (19.9%), Kazakhstan (16.7%) and Belarus (13.8%). Africa contributes under 2% (South Africa 0.85%, Nigeria 0.66%, Senegal 0.03%).
- Only 28.5% of cases are drug-sensitive. MDR, XDR and pre-XDR cases, which usually leave more damage on the lungs, make up most of the sample.
- 6,623 images come from 5,480 patients (mean 1.21 images per patient, max 16).

<p>
  <img src="docs/images/results/country-distribution.png" width="49%" alt="Country distribution of the TB-positive sample">
  <img src="docs/images/results/resistance-distribution.png" width="49%" alt="Resistance type distribution">
</p>

## 6. Results: segmentation

A ResNet-UNet was trained for 100 epochs (batch size 4, learning rate 0.001) on a 4,786 / 797 / 797 split. The best validation loss (0.1323) was at epoch 86.

| Test set (797 images) | Mean | Std | Median | Max |
|---|---|---|---|---|
| Dice | **0.949** | 0.030 | 0.958 | 0.985 |
| Jaccard | 0.905 | 0.050 | 0.919 | 0.971 |
| Hausdorff distance (px) | 71.99 | 58.37 | 57.58 | 678.49 |
| Mean surface distance (px) | 10.33 | 7.66 | 8.44 | 95.54 |
| Volume similarity | −0.007 | 0.069 | −0.011 | 0.509 |
| False negative rate | 0.053 | 0.037 | 0.045 | 0.364 |
| False positive rate | 0.026 | 0.036 | 0.016 | 0.458 |

Overlap is high and masks are about the right size. The model misses lung about twice as often as it marks background as lung. Distance measures are weaker: some masks that overlap well still have part of the boundary far off.

On the wider samples the mean Dice was **0.945 on Normal** images and **0.926 on TB** images. The TB images had much worse boundaries (mean Hausdorff 239.6 px vs 39.2 px), as diseased lungs are harder to outline.

## 7. Results: classification

A ResNet18 was trained on the lungs-only images (every pixel outside the mask set to zero), with 3,000 images per class split into training, validation and test sets.

| Set | Class | Excellent | Good | Bad | Total |
|---|---|---|---|---|---|
| Training | Normal | 1,482 | 574 | 43 | 2,099 |
| | TB | 381 | 774 | 944 | 2,099 |
| Validation | Normal | 317 | 123 | 9 | 449 |
| | TB | 81 | 165 | 202 | 448 |
| Test | Normal | 319 | 123 | 10 | 452 |
| | TB | 83 | 167 | 203 | 453 |

The best checkpoint was saved at **epoch 2** (validation accuracy 0.9989). On the 905 held-out test images:

| | Predicted Normal | Predicted TB |
|---|---|---|
| **Actual Normal** | 452 | 0 |
| **Actual TB** | 9 | 444 |

| Accuracy | Precision | Recall (sensitivity) | F1 | AUC |
|---|---|---|---|---|
| **99.01%** | 100.00% | 98.01% | 99.00% | 1.00 |

No false alarms; all nine errors were TB cases read as Normal, which is the more serious error in screening.

**Split by mask grade**, which is the main research question:

| Mask grade | Images | Correct | Wrong | Accuracy | Recall |
|---|---|---|---|---|---|
| Excellent | 402 | 394 | **8** | 98.01% | 90.36% |
| Good | 290 | 290 | 0 | 100.00% | 100.00% |
| Bad | 213 | 212 | 1 | 99.53% | 99.51% |

![Classifier results by mask grade](docs/images/results/results-by-quality.png)

**Eight of the nine errors were on images with excellent masks.** A model that reads the lungs should do best on these images, not worst.

## 8. Results: explanation (Grad-CAM)

Grad-CAM was computed on the last ResNet block (`layer4[-1]`) for the test images. One TB and one Normal example for each mask grade:

| | Excellent mask | Good mask | Bad mask |
|---|---|---|---|
| **TB** | ![](docs/images/results/gradcam-excellent-tb.png) | ![](docs/images/results/gradcam-good-tb.png) | ![](docs/images/results/gradcam-bad-tb.png) |
| **Normal** | ![](docs/images/results/gradcam-excellent-normal.png) | ![](docs/images/results/gradcam-good-normal.png) | ![](docs/images/results/gradcam-bad-normal.png) |

The heatmap was strongest on the left of the image in nearly every case, and its spread did not depend on the class. It sits **on the edges of the mask** rather than over the lung fields. Where the mask is bad, the activation follows the fragments of the mask itself.

## 9. The served model

On X-rays from outside TB Portals, the cluster classifier read almost every image as Normal. The classifier the system serves was therefore **fine-tuned** on the external TB Chest Radiography Database (1,120 / 140 / 140 split, 256×256 px). Because it is cautious near 0.5, it labels an image TB above a **screening threshold of 0.20**:

| Threshold | Accuracy | Sensitivity | Specificity |
|---|---|---|---|
| 0.50 | 0.871 | 0.743 | 1.00 |
| **0.20 (served)** | **0.96** | **0.91** | **1.00** |

Served version: `tb-resnet18-seg512-cls256-ft-th02-v3`. The segmenter is the NIH team's published 512-px lung model (`cxr_lung_segment_including_heart_512.pt`), re-implemented with PyTorch and SciPy because MONAI and SimpleITK are not on the serving machine. A reading takes about **7 seconds on four CPU cores**.

## 10. The LungCXR application

### Architecture

The software follows Model-View-Controller:

- **View**: Flutter web app (Forui UI kit, `provider` state).
- **Controller**: Flask API with `auth`, `cases`, `admin` and `docs` blueprints under `/api/v1`, plus a model worker (`flask worker`).
- **Model**: Flask-SQLAlchemy on SQLite, 12 tables (users, patients, hospitals, cases, predictions, reviews, marks, mask_edits, disease_tags, model_feedback, test_requests, audit_log).

![System architecture](docs/images/diagrams/architecture.png)

The model runs inside the request for an upload or a re-evaluation. Anything left queued is read by the worker. Results (reading, probability, lung mask, heatmap) are stored per prediction, so earlier readings are kept as history.

### Case lifecycle

`unassigned → assigned → in_review → submitted → accepted`, with `submitted → returned → in_review` when the admin sends a review back. Every transition is written to the audit log.

![Case lifecycle](docs/images/diagrams/lifecycle.png)

### Screens

The patients shown are demonstration records created for testing.

**Login.** The role returned at sign-in opens the clinician or admin workspace. The session survives a page reload.

<img src="docs/images/app/login.png" width="60%" alt="Login page">

**Clinician workspace.** Tools and image adjustments (brightness, contrast, hue, saturation) on the left. The X-ray canvas (zoom and pan) in the middle, with the model reading and the *Activate XAI* switch below it. The assigned cases and the review form on the right.

![Clinician workspace](docs/images/app/doctor-workspace.png)

**Marking and labelling.** With the Mark tool the clinician draws on the image and labels each stroke with a category and a lesion type. Mark colours follow the category.

![Lesion labelling panel](docs/images/app/doctor-label.png)

**Draft review.** Labelled marks carry a tag on the image. The verdict, notes, "Was the model wrong?" flags and further-test requests save automatically as a draft.

![Labelled marks and a saved draft](docs/images/app/doctor-review-draft.png)

**Heatmap overlay.** *Activate XAI* draws the stored Grad-CAM heatmap over the X-ray (see the image at the top of this page). With the Segment tool the clinician can also correct the lung mask and ask for a new reading with the corrected mask.

**Submitted review.** After submission the review is read only.

![Submitted review](docs/images/app/doctor-submitted.png)

**Admin workspace.** The admin uploads X-rays, filters cases by status, clinician or flag, ticks cases and assigns them to a clinician. Sidebar pages: Dashboard, Team (users and hospitals) and Export (CSV without patient names or hospital numbers).

![Admin assigning cases](docs/images/app/admin-assign-before.png)

**Reading and accepting a review.** The admin sees the clinician's verdict, marks, model-error flag and test requests, then accepts the review or returns it with a note.

<p>
  <img src="docs/images/app/admin-review.png" width="49%" alt="Admin reading a submitted review">
  <img src="docs/images/app/admin-accepted.png" width="49%" alt="Accepted review">
</p>

Under 700 px wide, both workspaces switch to bottom tabs.

## 11. Testing and evaluation

### Automated tests

| Suite | Covers | Passed | Skipped |
|---|---|---|---|
| Backend (pytest) | Login, roles, deactivation; upload validation; hospitals and patient lookup; assignment; hiding; mask edits and re-evaluation; draft/submit validation; derived model feedback; return/accept; filters, exports, stats; token expiry; worker queue, failures and requeue; deployment commands | 45 | 1 |
| Web app (flutter test) | Colour matrix; image editor state; mark layer; case, review and session state against an in-memory fake backend; CSV saving; login, clinician and admin screens including the narrow layout | 80 | 1 |
| **Total** | | **125** | **2** |

The two skipped tests need resources supplied by hand: one runs the real models on a given X-ray, the other drives a running backend from Flutter.

### End-to-end (evidence-based) tests

Run on a fresh database with the real models, on a four-core machine with no GPU.

| ID | Test | Result |
|---|---|---|
| T1 | Login and role gate | Pass |
| T2 | Upload → model reading (3 images in ~12 s including model load) | Pass |
| T3 | Assign two cases to a clinician | Pass |
| T4 | Heatmap overlay | Pass |
| T5 | Marking and draft saving | Pass |
| T6 | Review submission (verdict, marks, model-wrong flag, GeneXpert request stored) | Pass |
| T7 | Admin accepts; audit log reads created → assigned → opened → submitted → accepted | Pass |
| T8 | Access control (other clinician's case → 404, admin route → 403) | Pass |
| T9 | CSV exports contain no patient name or hospital number | Pass |
| T10 | Upload something that is not an X-ray | **Fail** |

**T10 failed:** a photograph of a painting was read as *"TB suspected · 96%"*. The pipeline only rejects an image when the segmenter finds almost no lung-shaped region (< 2% of the image). It has no check that the upload is a frontal chest X-ray.

![A painting read as TB](docs/images/app/nonxray-reading.png)

### User evaluation of the explanations

13 MBBS students were shown a clear TB-positive X-ray, first alone and then with the Grad-CAM heatmap.

| Question | Result |
|---|---|
| Had worked with chest X-rays | 13 / 13 |
| Spotted signs of TB without the heatmap | 8 / 13 (61.5%) |
| ...identified lesions or nodules / cavities / spread of opacity | 8 / 4 / 4 |
| Heatmap's highlighted areas matched their findings | 8 / 13 (61.5%) |
| Heatmap helped them understand the reading | Yes 8, No 3, Not sure 2 |

A majority found the heatmap useful, but five of the 13 did not or could not say. That fits the Grad-CAM finding that the heatmap follows the mask edges. These are students, not practising clinicians, so the results show early acceptance and not clinical usefulness.

## 12. Discussion and limitations

**Answer to the research question.** Segmentation did affect the classifier, but not in the way expected. Mask quality changed *what the classifier paid attention to*: for both classes the heatmaps sat on the mask edges, and eight of the nine errors were on the best masks. **The reported 99% accuracy is an upper bound for these datasets and does not show how the model would do in a hospital.**

Reasons for caution:

- **Two image sources.** TB images are DICOM from TB Portals and Normal images are PNG from another collection. A model can tell them apart by image style alone, as others have found with mixed public datasets. An AUC of 1.0 and a best checkpoint at epoch 2 suggest this may have happened.
- **Mask quality gives away the class.** In training, 944 of the 987 bad masks are TB and 1,482 of the 1,863 excellent masks are Normal. A rule that ignores the lungs entirely ("excellent mask → Normal, otherwise TB") is right on 689 of 905 test images (76%). The classifier may be reading the *shape of the mask*.
- **No unmasked baseline.** The classifier was trained only on masked images, so the effect of masking on accuracy was not measured directly.
- **Unrepresentative sample.** 84% of TB images from four countries in Eastern Europe and Central Asia, under 2% from Africa, over 70% drug-resistant. Not tested on images from Malawi. The split was by image, not patient, so one patient's images may be in both training and test sets.
- **Unvalidated serving.** The worker's readings have not been compared numerically with the cluster's predictions, the segmenter is a re-implementation, and the served fine-tuned classifier was tested only on 140 external images. The system gives a reading for images that are not chest X-rays.
- **Requirements not validated by clinicians.** The verdict, disease and test lists were proposed by the developer. TB reference masks are model-generated.
- **Prototype hardening.** SQLite on a single volume; PNG/JPEG only (no DICOM); no schema migrations, login rate limiting or self-service password change.

For these reasons the app calls its output a **"model reading", not a "diagnosis"**, the clinician makes the final decision, and every disagreement with the model is stored as feedback.

## 13. Future work

1. **A sound model comparison**: train masked and unmasked classifiers on the same split from a single source and format, split by patient, with mask quality balanced across classes.
2. **Local evaluation** on X-rays from Malawian hospitals, using the clinicians' "model was wrong" flags as the first real test, plus a check that an upload is a frontal chest X-ray.
3. **Serving validation**: compare the worker's readings with the cluster's saved predictions before any reading is shown to a clinician.
4. **Production hardening**: DICOM upload with removal of patient tags, migrations, rate limiting, password change, PostgreSQL.
5. **Clinical decisions**: one or several readers per case, and whether to show the model's reading before the clinician's verdict (faster, but risks automation bias).

## 14. Running the project

Requires the Flutter **main channel** (Dart SDK `^3.14.0-dev`; the code uses primary-constructor and dot-shorthand syntax) and Python 3.

**Backend**

```bash
cd server
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt     # CPU-only PyTorch
.venv/bin/flask --app wsgi seed               # tables + dev admin and 2 doctors; prints passwords
.venv/bin/flask --app wsgi run --debug        # http://127.0.0.1:5000/api/v1
.venv/bin/flask --app wsgi worker             # model worker (--once to drain the queue and exit)
```

The worker needs `server/models/cxr_lung_segment_including_heart_512.pt` and `server/models/tb_classifier.pth` (not in git). Until a case has been read, the app shows "Awaiting model".

**Web app**

```bash
flutter pub get
flutter run -d chrome
flutter run -d chrome --dart-define=API_BASE_URL=http://host:5000/api/v1   # other backend
flutter build web
```

**Tests**

```bash
flutter test
cd server && .venv/bin/python -m pytest -q
```

**Deployment.** See [`server/DEPLOY.md`](server/DEPLOY.md). Railway builds `server/Dockerfile`; hosts that run `gunicorn main:app` from the repo root use the root `main.py`, `gunicorn.conf.py` and `requirements.txt`.

## 15. Repository layout

```
lib/                     Flutter web app
  feature_auth/          login, session
  feature_home/          clinician workspace (canvas, marks, review)
  feature_admin/         admin workspace (cases, team, export)
  api/  constants/  theme/  widgets/
server/
  app/                   Flask API, model worker, app/ml (segmenter, classifier, Grad-CAM)
  pipline/               snapshot of the HPC training/evaluation pipeline (Slurm scripts)
  tests/                 pytest suite
test/                    Flutter tests (with an in-memory fake backend)
docs/images/             screenshots, result figures and diagrams used in this README
DOCUMENTATION.md         full system design
FEATURES.md              frontend build list (server/FEATURES.md for the backend)
```

More detail on the design (data dictionary, DFDs, use cases, security) is in `DOCUMENTATION.md` and in the dissertation.
