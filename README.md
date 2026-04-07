# 07 Wearable Fall Detection Baseline

This project implements a lightweight local baseline for topic 07 using the UCI HAR inertial-sensor dataset and a small 1D CNN.

Important note:
The PPT labels topic 07 as "fall detection", but the suggested `UCI HAR Dataset` does not contain real fall events. This project therefore treats `WALKING_UPSTAIRS` and `WALKING_DOWNSTAIRS` as a positive "fall-risk proxy" class so that the full local training pipeline can run end to end. If you later switch to a real fall dataset, the model code and training flow can stay almost unchanged.

## Project Structure

```text
F:\yxsssss
|- download_data.py
|- train.py
|- evaluate.py
|- fall07_data.py
|- fall07_model.py
|- fall07_engine.py
|- README.md
|- requirements.txt
|- data/
`- artifacts/
```

## Environment

Current local environment already includes:

- Python 3.13
- numpy
- scikit-learn
- matplotlib
- torch (CPU build)

If you need to install dependencies elsewhere:

```powershell
F:\python.exe -m pip install -r requirements.txt
```

## 1. Download Dataset

```powershell
F:\python.exe download_data.py
```

By default, the dataset is stored under:

```text
F:\yxsssss\data\raw\UCI HAR Dataset
```

## 2. Train the Model

Full run:

```powershell
F:\python.exe train.py
```

Quick smoke test:

```powershell
F:\python.exe train.py --epochs 3 --max-train-samples 1200 --max-test-samples 600
```

Useful arguments:

- `--positive-labels WALKING_UPSTAIRS WALKING_DOWNSTAIRS`
- `--batch-size 64`
- `--epochs 12`
- `--lr 1e-3`

## 3. Evaluate a Saved Checkpoint

```powershell
F:\python.exe evaluate.py --checkpoint F:\yxsssss\artifacts\fall07_full_run\best_model.pt
```

## 4. Visualize Model Behavior

```powershell
F:\python.exe visualize_model.py
```

This writes a visualization pack to:

```text
F:\yxsssss\artifacts\model_viz
```

Generated files include:

- `score_distribution.png`: positive and negative prediction-score histogram
- `roc_curve.png`: ROC curve
- `positive_sample_signals.png`: one positive test sample with 9 sensor channels
- `negative_sample_signals.png`: one negative test sample with 9 sensor channels
- `positive_feature_maps.png`: first-layer feature responses for the positive sample
- `negative_feature_maps.png`: first-layer feature responses for the negative sample
- `visualization_summary.json`: selected sample indexes and probabilities

## 5. Open the Visualization Web Page

Open this file directly in your browser:

```text
F:\yxsssss\viz_dashboard.html
```

If you want the page to auto-read the latest JSON metrics after retraining, open it through a local static server. If you just double-click the file, it will still display the current built-in result snapshot.

## 6. Run the Front-end + Back-end Demo

Start the demo server:

```powershell
powershell -ExecutionPolicy Bypass -File F:\yxsssss\run_web_demo.ps1
```

Then open:

```text
http://127.0.0.1:8787
```

Demo features:

- choose curated dataset samples and run inference
- input a test-set index and fetch that sample from the backend
- paste a custom `9 x 128` JSON sample and predict it
- visualize all 9 sensor channels directly in the browser
- display training screenshots together with live inference results

## Outputs

Training writes the following files to the chosen output directory, for example `artifacts/fall07_full_run/`:

- `best_model.pt`: best checkpoint selected by validation F1
- `metrics.json`: final test metrics
- `history.json`: epoch-by-epoch logs
- `training_curve.png`: loss and F1 curves
- `confusion_matrix.png`: test confusion matrix

## Verified Local Result

Verified on 2026-04-04 with the full UCI HAR split and the default positive labels:

- Accuracy: `0.9980`
- Precision: `0.9933`
- Recall: `1.0000`
- F1: `0.9966`
- AUC: `1.0000`

Full-run artifacts are available in:

```text
F:\yxsssss\artifacts\fall07_full_run
```

Model-visualization artifacts are available in:

```text
F:\yxsssss\artifacts\model_viz
```

## What to Say in a Course Report

You can describe the work like this:

1. Use wearable inertial sensor windows as model input, each sample shaped as `9 x 128`.
2. Build a lightweight 1D CNN for binary classification.
3. Use accuracy, precision, recall, F1, and AUC for evaluation.
4. Explain clearly that this is a local reproducible proxy baseline and that replacing the dataset with a real fall dataset is the next step for a stricter "fall detection" setup.

## Next Upgrade Path

If your teacher wants a stricter fall-detection task later, the easiest upgrade is:

1. Replace UCI HAR with a real fall dataset.
2. Keep the current 1D CNN data interface if the new dataset is also inertial time-series.
3. Update only the label parsing logic in `fall07_data.py`.
