# Edge Detection on a Dark, Noisy Image

A classical image-processing pipeline that finds the edges of a motorcycle in a **very dark and noisy** photo, tuned with an **ablation study**. It reaches **F1 84.2** against a baseline of 63.8, without any machine learning.

> University course lab (Image Processing and Pattern Recognition), November 2026.

![Input, clean original and reference edges](docs/figures/input-and-reference.png)

## The pipeline

```
colour image ─► grey ─► Gaussian blur 5×5 ─► histogram equalization ─► Sobel ─► keep the strongest 25 %
```

| Step | Problem it solves |
|---|---|
| Convert to grey | Averages three noisy colour channels, which reduces the noise |
| Gaussian blur 5 × 5 | Removes the remaining grain before the edge step |
| Histogram equalization | Spreads the dark values, so real edges become stronger |
| Sobel and 75th percentile | Finds the edges and keeps the strongest quarter of the pixels |

## Result

![Detected edges and diagnosis](docs/figures/result-and-diagnosis.png)

*Dark: correct edge. Red: edge in the wrong place. Amber: missed edge.*

| | F1 | Precision | Recall |
|---|---|---|---|
| Baseline (Sobel only) | 63.8 | 65.1 | 62.7 |
| **This pipeline** | **84.2** | **80.6** | **88.2** |

## What the ablation study showed

32 scored runs, changing one thing at a time.

| Change | F1 | Difference |
|---|---|---|
| Without smoothing | 72.6 | **-11.6** |
| Without contrast adjustment | 80.1 | -4.1 |
| Prewitt instead of Sobel | 84.3 | +0.1 |
| Median instead of Gaussian blur | 78.8 | -5.4 |
| Threshold at the 90th percentile | 72.1 | **-12.1** |

- **Smoothing** is the most useful cleaning step. Without it, noise is detected as edges.
- **The threshold** is the most sensitive setting. A high value gives cleaner edges but misses many real ones.

![Threshold sweep](docs/figures/sweep-threshold.png)

## Repository structure

| Path | Contents |
|---|---|
| [`edge_detection_ablation.ipynb`](edge_detection_ablation.ipynb) | The notebook, with all outputs |
| [`docs/report.md`](docs/report.md) | Full report with all tables and answers |
| [`results/experiment_log.csv`](results/experiment_log.csv) | All 32 scored runs |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook edge_detection_ablation.ipynb
```

The images are stored inside the notebook, so nothing else is needed. It also runs in Google Colab.

## Credits

The notebook framework, the test images and the scoring function were provided by the course. The pipeline, the ablation study and the report are the work submitted for the lab, done with the help of Claude (Anthropic).

## Author

**Asser Abdelsamad**, Computer Engineering student, Arab Academy for Science, Technology & Maritime Transport (AAST), Alexandria.
