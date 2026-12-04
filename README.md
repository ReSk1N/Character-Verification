# Offline Handwritten Character Verification (SVM & Stability-Filtered Contour Keypoints)

Offline handwritten Chinese character verification pipeline in MATLAB designed to distinguish genuine handwriting from skilled forgeries. Evaluated on a balanced **900-image dataset** across **9 characters** (`丁, 建, 均, 五, 十, 伍, 拾, 務, 實`; 50 genuine + 50 forged per character, 50/50 train/test split), combining classical shape descriptors with **stability-filtered contour keypoint features** and linear **LIBSVM** classification raises average verification accuracy from **90.00%** (un-tuned keypoints) / **92.00%** (all classical features) up to **95.33%**.

## Method Overview

1. **Preprocessing**
   - Converts RGB scans to luminance (`Y = 0.299 R + 0.587 G + 0.114 B`) and binarizes strokes with threshold `Y < 220`.
2. **Classical Shape & Intensity Descriptors**
   - **Projection (10-D):** Stroke pixel counts across 5 horizontal + 5 vertical grid segments.
   - **Moments (9-D):** Centroid `(m0, n0)` and normalized 2nd/3rd-order central moments (`a + b ∈ {2, 3}`).
   - **Intensity (2-D):** Mean and standard deviation of grayscale pixel luminance.
   - **Erosion (3-D):** Stroke pixel retention ratios after `k = 1, 2, 3` morphological erosions.
3. **Moore-Like Contour Tracing & Stability-Filtered Keypoints**
   - Traces outer and inner stroke contours and detects local curvature minima over step size `d` as **endpoints** (`θ ≤ π/6`) and **turning points** (`π/6 < θ < 5π/6`).
   - Matches keypoints to a per-character standard template using normalized coordinates `(m̂, n̂)`, coordinate rank `(m_r, n_r)`, and local orientation `θ(m, n)` from a `15×15` complex directional kernel `Φ(m, n)`.
   - Applies a **stability threshold ratio** (`0.8–1.0`) across the 50 training samples to keep only consistently repeating keypoints, then extracts their normalized coordinates and pairwise directional displacements `(Δm, Δn)`.
4. **Classification**
   - Normalizes concatenated features and trains a per-character binary **C-SVC (linear kernel)** classifier using [LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/).

## Ablation Results (9 Characters, 450 Test Images)

| Feature Configuration | 丁 | 建 | 均 | 五 | 十 | 伍 | 拾 | 務 | 實 | **Avg (%)** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Erosion only | 76 | 80 | 82 | 86 | 86 | 82 | 74 | 84 | 82 | 81.33 |
| Intensity only | 90 | 82 | 88 | 92 | 94 | 94 | 86 | 84 | 88 | 88.67 |
| Moment only | 90 | 86 | 94 | 92 | 92 | 88 | 88 | 88 | 94 | 90.22 |
| Projection only | 86 | 92 | 90 | 92 | 88 | 92 | 92 | 92 | 92 | 90.67 |
| All Classical (`Proj + Mom + Int + Ero`) | 88 | 94 | 90 | 90 | 96 | 90 | 92 | 94 | 94 | 92.00 |
| Best Classical (`Moment + Intensity`) | 90 | 92 | 92 | 96 | 96 | 92 | 96 | 92 | 94 | 93.33 |
| All Classical + Keypoints (default `d=12, thr=0.8`) | 90 | 84 | 88 | 88 | 96 | 98 | 94 | 88 | 84 | 90.00 |
| All Classical + Keypoints (per-char tuned) | 90 | 90 | 98 | 96 | 96 | 98 | 96 | 94 | 94 | 94.67 |
| **Best Classical + Keypoints (per-char tuned)** | **94** | **94** | **98** | **96** | **96** | **100** | **96** | **92** | **92** | **95.33** |

*Per-character tuning of contour step size `d ∈ [10, 15]` and stability threshold ratio `∈ [0.8, 1.0]` eliminates noisy matches on complex characters (such as `建` and `實`) while preserving discriminative fine stroke geometry.*

## Requirements & Usage

- **MATLAB** (Image Processing Toolbox)
- **[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/)** compiled for MATLAB (`svmtrain` / `svmpredict` on your MATLAB path)

1. Organize each character's images under `<data_root>/<char_id>/database/` (genuine `.bmp`) and `<data_root>/<char_id>/testcase/` (forged `.bmp`).
2. Update the dataset paths, contour step size `d`, and `threshRatio` at the top of `Character_verify.m`.
3. Run `Character_verify.m` in MATLAB to extract features, filter stable keypoints, train LIBSVM, and report test accuracy.

## Repository Structure

```text
├── Character_verify.m   # End-to-end preprocessing, feature/keypoint extraction, stability filtering & LIBSVM evaluation
├── Accuracy.xlsx        # Complete ablation and hyperparameter sweep spreadsheet across all 9 characters
├── .gitignore
└── README.md
```
