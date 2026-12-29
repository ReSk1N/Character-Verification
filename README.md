# Character-Verification

Offline handwritten Chinese character verification in MATLAB using classical shape/intensity descriptors, stability-filtered contour keypoints, and linear LIBSVM classification.

Evaluated on 900 images across 9 characters (`丁, 建, 均, 五, 十, 伍, 拾, 務, 實`; 50 genuine + 50 forged per character, 50/50 train/test split). Adding stability-filtered contour keypoints to global descriptors raises average test accuracy from 90.00% (default keypoints) / 92.00% (all classical features) to 95.33%.

## Pipeline
1. **Preprocessing**: converts RGB scans to luminance (`Y = 0.299 R + 0.587 G + 0.114 B`) and binarizes strokes at `Y < 220`.
2. **Global Features**:
   - Projection (10-D): stroke pixel counts across 5 horizontal and 5 vertical bands.
   - Moments (9-D): centroid `(m0, n0)` and normalized 2nd/3rd-order central moments.
   - Intensity (2-D): mean and std of grayscale luminance.
   - Erosion (3-D): stroke pixel retention ratios after `k = 1, 2, 3` erosions.
3. **Contour Keypoints + Stability Filter**:
   - Traces outer/inner contours and detects curvature minima over step size `d` as endpoints (`theta <= pi/6`) and turning points (`pi/6 < theta < 5*pi/6`).
   - Matches keypoints to a standard template using normalized coordinates, rank, and local orientation from a 15x15 complex directional kernel `Phi(m, n)`.
   - Keeps only keypoints appearing in at least `threshRatio` (`0.8-1.0`) of training samples, then extracts normalized coordinates and pairwise displacements `(dm, dn)`.
4. **Classifier**: per-character binary linear C-SVC via [LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/).

## Results (9 Characters, 450 Test Images)
| Feature Configuration | 丁 | 建 | 均 | 五 | 十 | 伍 | 拾 | 務 | 實 | Avg (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Erosion only | 76 | 80 | 82 | 86 | 86 | 82 | 74 | 84 | 82 | 81.33 |
| Intensity only | 90 | 82 | 88 | 92 | 94 | 94 | 86 | 84 | 88 | 88.67 |
| Moment only | 90 | 86 | 94 | 92 | 92 | 88 | 88 | 88 | 94 | 90.22 |
| Projection only | 86 | 92 | 90 | 92 | 88 | 92 | 92 | 92 | 92 | 90.67 |
| All Classical (`Proj + Mom + Int + Ero`) | 88 | 94 | 90 | 90 | 96 | 90 | 92 | 94 | 94 | 92.00 |
| Best Classical (`Moment + Intensity`) | 90 | 92 | 92 | 96 | 96 | 92 | 96 | 92 | 94 | 93.33 |
| All Classical + Keypoints (`d=12, thr=0.8`) | 90 | 84 | 88 | 88 | 96 | 98 | 94 | 88 | 84 | 90.00 |
| All Classical + Keypoints (per-char tuned) | 90 | 90 | 98 | 96 | 96 | 98 | 96 | 94 | 94 | 94.67 |
| Best Classical + Keypoints (per-char tuned) | 94 | 94 | 98 | 96 | 96 | 100 | 96 | 92 | 92 | 95.33 |

## Usage
Requires MATLAB (Image Processing Toolbox) and LIBSVM (`svmtrain`/`svmpredict` on path). Update dataset paths, step size `d`, and `threshRatio` at the top of `Character_verify.m`, then run the script.
