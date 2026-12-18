# Image Composite Inconsistency Analyzer

*Digital Image Processing Research — Day-to-Night Image Compositing Analysis*

This project measures **how well a composited (synthetic) image matches a real photograph**.
When an object from one photo is pasted into another, the pasted region often "looks wrong" —
wrong lighting, colour temperature, or sharpness. Rather than judging by eye, this pipeline
quantifies that inconsistency with reproducible image statistics (colour, illumination, and edge
behaviour) and tests whether composites are *statistically distinguishable* from real photos.

The experiments use the **`Hday2night`** subset of the **iHarmony4** benchmark
(day scenes relit to night, paired with the *real* night photograph of the same scene),
analysed with Python + OpenCV.

---

## How the Project Works

### The research idea

For every sample we have a triple:

| Symbol | File | Meaning |
|--------|------|---------|
| `I_r`  | `real_images/*.jpg`      | The **real** night photograph (ground truth) |
| `I_c`  | `composite_images/*.jpg` | The **composite** — a day photo relit/synthesised to night |
| `M`    | `masks/*.png`            | Binary **mask** isolating the pasted foreground |

The same mask is applied to both `I_r` and `I_c`, splitting each image into a
**foreground (F)** and **background (B)** region. In a *real* photo, F and B were captured
by the same camera under the same light, so their colour/edge statistics are consistent.
In a *composite*, the foreground was synthesised separately, so the statistics drift.
We measure that drift.

### Pipeline stages

```
 (I_r, I_c, M)  ──▶  1. Preprocessing  ──▶  2. Region Partitioning  ──▶  3+4. Feature Metrics  ──▶  5. Batch Extraction  ──▶  6. Statistics & Plots
                     • longest edge 512      • F  = erode(M)               • CIELAB ΔE, |ΔL|, |ΔC|        • all 444 triples         • Wilcoxon signed-rank
                     • re-binarise mask      • B  = ¬dilate(M)             • RGB distance                 • results CSV             • rank-biserial effect size
                     • min mask area 400 px  • E  = dilate(M) − erode(M)   • HSV circular distance                                  • ROC-AUC
                                             (boundary band, 5×5 kernel)   • Sobel density ratios ρ                                 • boxplots / comparisons
                                                                           • Canny density differences δ
```

1. **Preprocessing** — all three images are resized so the longest side is **512 px**
   (aspect ratio preserved, `INTER_AREA`), the mask is re-binarised at threshold 127 to
   remove interpolation artefacts, and samples whose mask has fewer than **400 px** of
   foreground are discarded.

2. **Region partitioning** — morphological split of the mask into disjoint regions:
   - **F** — eroded foreground (`erode(M, 5×5)`) — the pasted object interior
   - **B** — background proper (`¬dilate(M, 5×5)`) — untouched background
   - **E** — boundary band (`dilate(M) − erode(M)`) — the seam between them

3. **Colour & illumination metrics** — mean colour of F and B in three colour spaces;
   the *gap* `Δ = |μ_FG − μ_BG|` quantifies how much the foreground "stands out":
   - **CIELAB** (perceptually uniform): `ΔE₇₆` (Euclidean F–B distance), signed `ΔL`
     (luminance), `ΔC` (chroma `√(a²+b²)`)
   - **RGB**: normalised Euclidean F–B distance
   - **HSV**: circular-mean hue distance combined with saturation/value differences

4. **Edge metrics** — 3×3 Sobel gradient magnitude and Canny (100/200) on grayscale:
   - `ρ` — normalised Sobel density **ratios** (boundary band / interior vs. background)
   - `δ` — Canny edge-density **differences** (boundary band or interior vs. background)

5. **Batch extraction** — every metric is computed for the composite *and* its real
   counterpart across all **444** dataset triples; each metric also yields a paired
   **difference** (`comp − real`). Results → `outputs/hday2night_results.csv`.

6. **Statistical evaluation** — for each metric, paired **Wilcoxon signed-rank** tests ask
   *"is the composite's inconsistency systematically higher than the real photo's?"*,
   with **rank-biserial r** effect sizes and **ROC-AUC** for how well each metric separates
   composites from reals.

### Metric interpretation guide

| Metric | What it reveals | Expected for a bad composite |
|--------|-----------------|------------------------------|
| CIELAB ΔE / \|ΔL\| / \|ΔC\| gap | Perceptual colour / luminance / chroma mismatch between FG & BG | Larger than in the real photo |
| RGB / HSV gap | Raw colour-temperature and hue mismatch | Larger than in the real photo |
| Sobel `ρ_E` (boundary) | Gradient strength at the seam | Higher → sharper, unnatural transition |
| Canny `δ_E` (boundary) | Edge prevalence at the seam | Higher → more visible seam |
| Sobel/Canny interior | Texture consistency inside the object | Deviates when noise/grain doesn't match |

---

## Repository Structure

```
Image-Composite-OpenCV/
├── analyze_composite.ipynb   # Main notebook — full pipeline walkthrough (run this)
├── README.md                 # This file
├── real.jpg                  # Demo input: original target background photo
├── composite.jpg             # Demo input: image to blend into the background
├── mask.png                  # Demo input: mask defining the blend area
├── prototype_result.png      # Demo output from the prototype run
├── Hday2night/               # Dataset (iHarmony4 / Hday2night subset) — downloaded separately, not committed
│   ├── composite_images/     #   444 composite images  ({scene}_1_{k}.jpg)
│   ├── real_images/          #   106 real night photos ({scene}.jpg)
│   ├── masks/                #   106 binary masks      ({scene}_1.png)
│   ├── Hday2night_train.txt  #   311 train split (sample IDs)
│   └── Hday2night_test.txt   #   133 test  split (sample IDs)
└── outputs/                  # Generated results
    ├── hday2night_results.csv     # Per-sample metrics (444 rows)
    ├── statistical_summary.csv    # Medians, Wilcoxon p, effect size, ROC-AUC
    ├── metric_distributions.pdf   # Publication boxplots (+ .png version)
    └── sample_comparisons.pdf     # Visual comparisons of samples (+ .png version)
```

> One mask may cover several composite variants of the same scene
> (`..._1_1`, `..._1_2`, …), hence 444 composites from 106 scenes. With the current
> preprocessing **all 444 pass** the 400 px minimum-mask-area filter; any sample that
> fails it (or whose files can't be read) is skipped and reported by the batch cell.

---

## Installation

**Requirements:** Python 3.10+ (tested on Python 3.14) and pip.

```bash
# 1. (optional) create and activate a virtual environment
python -m venv .venv
#    Windows:
.venv\Scripts\activate
#    Linux/macOS:
source .venv/bin/activate

# 2. install dependencies
pip install numpy opencv-python pandas scipy scikit-learn matplotlib jupyter
```

Versions the project was verified with: `numpy 2.4`, `opencv-python 5.0`,
`pandas 3.0`, `scipy 1.17`, `scikit-learn 1.8`, `matplotlib 3.10`.

---

## How to Run

### Option A — Jupyter Notebook (primary)

```bash
jupyter notebook analyze_composite.ipynb
```

Then run the cells **in order** (Cell → Run All). The notebook:

1. Loads the demo triple (`real.jpg`, `composite.jpg`, `mask.png`) — if these are absent,
   it generates a deterministic **synthetic fallback triple** so the pipeline can be
   verified without the dataset;
2. walks through every pipeline stage with visual checks (region masks, colour stats,
   Sobel/Canny maps, a 3×3 publication figure);
3. prints a formatted **metric comparison table** (Real vs. Composite);
4. runs the **batch extraction** (§5) over every dataset triple and the **statistical
   evaluation** (§6) — Wilcoxon tests, effect sizes, ROC-AUC, boxplots and sample
   comparisons. If `Hday2night/` is absent it automatically falls back to a small
   synthetic batch so *every* cell still executes (see *Dataset Access*).

### Option B — quick headless run

```bash
jupyter nbconvert --to notebook --execute analyze_composite.ipynb --output executed_composite.ipynb
```

### Using your own data

Place any `real.jpg`, `composite.jpg`, and `mask.png` (white = foreground) next to the
notebook and re-run all cells for the single-image walkthrough. To analyse the full
dataset, download `Hday2night/` (see *Dataset Access* below) — the batch stage
discovers it automatically.

---

## Dataset Access

**`Hday2night/` is not included in this repository** — it is `.gitignore`d due to
dataset size and licensing. The notebook is fully runnable without it, but batch
results then come from the synthetic fallback instead of real data.

To run the batch stage on the real benchmark:

1. Download **iHarmony4** from the official repository:
   **https://github.com/baidut/OpenCE** (follow its README for download mirrors).
2. Extract the `Hday2night` subset next to the notebook so the layout matches
   *Repository Structure* above (`composite_images/`, `real_images/`, `masks/`).
   If your copy lives elsewhere, change `DATASET_DIR` in the notebook's first code cell.
3. Re-run all cells — the batch stage finds all `(composite, real, mask)` triples
   automatically.

**No dataset? The notebook still runs end-to-end.** The batch stage falls back to a
deterministic **synthetic dataset** (12 scenes × 2 composites, generated under
`outputs/synthetic_dataset/`). All synthetic outputs are written with a `synthetic_`
prefix (`synthetic_results.csv`, `synthetic_summary.csv`, …) and never overwrite
real-dataset results.

*Provenance:* `Hday2night` is the day-to-night subset of **iHarmony4**
(Cong et al., CVPR 2020), originating from Xue et al., *"Understanding and Improving
the Realism of Image Composites"* (ACM TOG 2012).

---

## Results (Current Findings)

From the batch evaluation over **444 samples** (`outputs/statistical_summary.csv`),
fully reproducible by running the notebook end-to-end:

| Metric | Comp Median (IQR) | Real Median (IQR) | Wilcoxon p | Rank-Biserial r | ROC-AUC |
|--------|------------------:|------------------:|-----------:|----------------:|--------:|
| CIELAB ΔE | 22.94 (14.15) | 21.24 (15.32) | 2.7e-05 | 0.230 | 0.535 |
| CIELAB \|ΔL\| luminance | 18.50 (19.07) | 15.02 (15.96) | 6.1e-07 | 0.273 | 0.553 |
| CIELAB \|ΔC\| contrast | 4.31 (6.67) | 4.43 (6.69) | 3.6e-01 | 0.050 | 0.507 |
| RGB distance | 0.344 (0.286) | 0.291 (0.263) | 7.9e-06 | 0.245 | 0.540 |
| HSV circular distance | 0.368 (0.189) | 0.357 (0.147) | 9.6e-09 | 0.314 | 0.566 |
| Sobel boundary `ρ_E` | 2.50 (1.48) | 2.13 (1.52) | 1.8e-11 | 0.368 | 0.572 |
| Sobel interior `ρ_F` | 1.057 (0.967) | 1.112 (0.944) | 2.4e-06 | −0.258 | 0.462 |
| Canny boundary `δ_E` | 0.157 (0.086) | 0.130 (0.091) | 7.5e-08 | 0.295 | 0.583 |
| Canny interior `δ_F` | −0.015 (0.103) | −0.008 (0.122) | 7.9e-07 | −0.270 | 0.429 |

**Takeaways**

- Composites are *statistically* more inconsistent than real photos on every
  boundary and colour metric (Wilcoxon p < 0.001): luminance gap, RGB/HSV colour gap,
  and seam edge density are all systematically higher.
- **Interior edge density moves the other way** (`ρ_F`, Canny `δ_F`: r ≈ −0.26/−0.27):
  harmonisation visibly smooths texture *inside* the pasted object — the composite's
  foreground is "too clean" compared to the real photo's sensor noise/grain.
- The per-pixel **chroma gap (`|ΔC|`) shows no significant difference** (p = 0.36):
  luminance and hue drift dominate; chroma magnitude alone does not betray the seam.
- The strongest single separations come from **boundary-band** features
  (Canny `δ_E` AUC 0.58, Sobel `ρ_E` effect size r = 0.37) — the seam is where
  composites betray themselves.
- Discriminative power is nonetheless **weak overall** (AUC 0.43–0.58): simple region
  statistics alone cannot reliably tell composite from real, motivating richer
  harmonisation/detection methods.

---

## References

1. W. Cong, J. Tang, M. Jian, W. Liu, L. Ma, J. Zhang, W. Nie.
   *DoveNet: Deep Image Harmonization via Domain Verification.* CVPR 2020.
   (introduces the iHarmony4 benchmark incl. the `Hday2night` subset)
2. S. Xue, A. Agarwala, J. Dorsey, H. Rushmeier.
   *Understanding and Improving the Realism of Image Composites.* ACM TOG 31(4), 2012.
   (source of the day-to-night image pairs)
3. iHarmony4 official repository: https://github.com/baidut/OpenCE
