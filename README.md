# Same-Scene and Object Change Detection Pipeline for Image Pairs

Given two photos, this pipeline decides whether they show the same scene and, if they do, finds and outlines what changed. It is built to ignore the things plain image subtraction mistakes for change: a slightly moved camera, a different exposure or white balance, and sensor noise.

**[Read the report (PDF)](report/report.pdf)**  ·  Python, OpenCV, NumPy  ·  DJ Leamen and Kevin Khuu

![Changes found on two handheld photo pairs](figures/readme_results.png)

*Two handheld phone photo pairs, drawn on the reference photo. Red is flagged as changed; green boxes are the changes we marked by hand. (a) The pencils and highlighter are found at both their old and new spots; the flags on the chairs come from parallax. (b) The people who moved are found, along with a hanging mobile that turned and a glass railing that shifts against the background as the camera moves.*

## How it works

The pipeline runs in eight stages. Stages 1 to 5 each remove one source of false change before the images are compared.

| Stage | What it does | Method |
|---|---|---|
| 1. Align | Decides same scene or not, then warps B onto A | SIFT, Lowe's ratio test, RANSAC homography; parallax check with the fundamental matrix |
| 2. Normalize | Matches B's exposure and white balance to A | Robust per-channel polynomial fit in linear light |
| 3. Smooth | Damps noise and 1 px misalignment | Gaussian blur as a normalized convolution |
| 4. Difference | Compares the images | Intensity, gradient magnitude and gradient orientation differences on log-luminance |
| 5. Multi-scale | Keeps only changes that show up at two scales | Gaussian pyramid gate |
| 6. Mask | Turns differences into a change mask | Otsu's threshold with a noise floor, median filter, minimum area |
| 7. Outline | Snaps each region's outline to real edges | Livewire (intelligent scissors), our own Dijkstra implementation |
| 8. Present | Highlights the changes on both photos | Alpha compositing in linear light |

## Results

- **Same scene or not:** on the Oxford affine benchmark, it correctly rejects all 28 different-scene pairs and accepts 37 of 40 same-scene pairs. The three misses are the most extreme viewpoint changes. On our own photos, all 18 same-scene pairs are accepted and all 3 different scenes are rejected.
- **No false alarms where plain subtraction fails:** on unchanged handheld shots of 3 of our 5 scenes, and on an exposure change, it flags nothing, while plain subtraction flags 5 to 57% of the image.
- **Real changes:** it flags part of 13 of the 14 changes we marked by hand.
- **Livewire:** our implementation matches OpenCV's `IntelligentScissorsMB` on the same costs (mask IoU 0.99).
- **Limits:** objects off the scene's main plane (parallax) and lighting that changes only part of the scene still cause false alarms. The [report](report/report.pdf) covers these in detail.

## Running it

Requires Python 3.10 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Each stage in `main.ipynb` is followed by a check that tests it in isolation. The Oxford images download automatically on the first run (about 55 MB). The Spot-the-Diff images have to be downloaded by hand (see below).

## Data

- **Handheld photos** (`data/handheld/kevin/`): 8 photo pairs of two scenes (a classroom desk and a university atrium), taken on a phone. Each scene has a reference photo and shots with no change, moved objects, a new camera angle, and a different scene. `boxes/` holds copies with the changes marked. The report also uses 13 pairs of three more scenes; those photos are not included here. To test your own, add a folder `data/handheld/<name>/` with a reference `N.jpg` and shots `N_2.jpg`, `N_3.jpg`, and so on.
- **Spot-the-Diff** ([harsh19/spot-the-diff](https://github.com/harsh19/spot-the-diff)): 101 pairs from fixed surveillance cameras, with reference change masks. These images come from the VIRAT Video Dataset and fall under the [VIRAT Video Dataset Usage Agreement](https://github.com/harsh19/spot-the-diff/blob/master/DATA_LICENSE.txt), so they are not included here. Download them and put them directly in `data/` as `N.png`, `N_2.png` and `N_diff.jpg` (for example `data/0.png`, `data/0_2.png`, `data/0_diff.jpg`).
- **Oxford affine benchmark** ([Oxford Visual Geometry Group](https://www.robots.ox.ac.uk/~vgg/research/affine/)): 8 scenes of 6 photos each, used for the same-scene test. Downloaded into `data/oxford/` by the notebook.

> H. Jhamtani and T. Berg-Kirkpatrick, "Learning to Describe Differences Between Pairs of Similar Images," in *Proc. EMNLP*, 2018, pp. 4024–4034.

> K. Mikolajczyk *et al.*, "A Comparison of Affine Region Detectors," *International Journal of Computer Vision*, vol. 65, no. 1–2, pp. 43–72, 2005.

> S. Oh *et al.*, "A Large-Scale Benchmark Dataset for Event Recognition in Surveillance Video," in *Proc. IEEE CVPR*, 2011, pp. 3153–3160.

## About

Final project for CSCI 3240U Computer Vision at Ontario Tech University, Fall 2026, by DJ Leamen and Kevin Khuu.
