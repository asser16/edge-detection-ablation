# Lab 3 Edge Challenge: Report

**Student:** Asser Mohamed Abdelsamad
**Challenge 3:** Garage camera at night

## Main pipeline and score

```python
main = [
    ('smoothing', gaussian(5)),
    ('contrast',  equalize()),
    ('edges',     sobel()),
    ('threshold', percentile(75)),
]
```

(The colour image is converted to grey automatically before the first step.)

**Score: F1 84.2** (precision 80.6, recall 88.2). Baseline 63.8, Level 1 69.9, Level 2 76.9, **Level 3 82.9**, instructor reference 83.9.

## Ablation tables

### 3.1 Leave one out
| variant           |   f1 |   precision |   recall |
|:------------------|-----:|------------:|---------:|
| without smoothing | 72.6 |        59.8 |     92.2 |
| without contrast  | 80.1 |        77.5 |     82.8 |
| without edges     | 21.9 |        18.9 |     26.2 |

### 3.2 Swap the method
**Contrast**

| variant   |   f1 |   precision |   recall |
|:----------|-----:|------------:|---------:|
| none      | 80.1 |        77.5 |     82.8 |
| stretch   | 80.1 |        76.4 |     84   |
| gamma 0.5 | 83.3 |        79.5 |     87.5 |
| equalize  | 84.2 |        80.6 |     88.2 |

**Smoothing**

| variant    |   f1 |   precision |   recall |
|:-----------|-----:|------------:|---------:|
| mean 5     | 81.3 |        79.7 |     83   |
| median 5   | 78.8 |        75.1 |     82.9 |
| gaussian 5 | 84.2 |        80.6 |     88.2 |

**Edge operator**

| variant   |   f1 |   precision |   recall |
|:----------|-----:|------------:|---------:|
| Roberts   | 80.7 |        73.7 |     89.3 |
| Sobel     | 84.2 |        80.6 |     88.2 |
| Prewitt   | 84.3 |        81.1 |     87.7 |

### 3.3 Parameter sweeps
**Threshold percentile**

| variant           |   f1 |   precision |   recall |
|:------------------|-----:|------------:|---------:|
| percentile q = 60 | 79.2 |        67.5 |     95.7 |
| percentile q = 65 | 81.3 |        71.4 |     94.3 |
| percentile q = 70 | 83   |        75.7 |     91.9 |
| percentile q = 75 | 84.2 |        80.6 |     88.2 |
| percentile q = 80 | 83.9 |        85.3 |     82.5 |
| percentile q = 85 | 80.6 |        90.3 |     72.8 |
| percentile q = 88 | 76.6 |        93   |     65.1 |
| percentile q = 90 | 72.1 |        94.9 |     58.1 |
| percentile q = 94 | 59.3 |        97.8 |     42.5 |

**Gaussian kernel size**

| variant          |   f1 |   precision |   recall |
|:-----------------|-----:|------------:|---------:|
| kernel size = 3  | 81.1 |        74   |     89.7 |
| kernel size = 5  | 84.2 |        80.6 |     88.2 |
| kernel size = 7  | 83.3 |        83.6 |     83.1 |
| kernel size = 9  | 80.7 |        82.3 |     79.1 |
| kernel size = 11 | 77.4 |        79.2 |     75.7 |
| kernel size = 13 | 72.5 |        74.3 |     70.7 |

### 3.4 Step order
| variant              |   f1 |   precision |   recall |
|:---------------------|-----:|------------:|---------:|
| smoothing > contrast | 84.2 |        80.6 |     88.2 |
| contrast > smoothing | 83.9 |        81.1 |     87   |

## Answers

**1. Main pipeline.** The image has two problems: it is very dark (most values below 40) and it has strong colour grain that is different in each channel. The pipeline has four steps. (1) Converting to grey averages the three independent noisy channels, which already cuts the noise. (2) A 5x5 Gaussian blur removes the remaining grain, because Sobel would otherwise respond to every noisy pixel. (3) Histogram equalization spreads the dark values over the full range so the real edges have a large gradient. (4) Sobel finds the gradient magnitude, and a 75th-percentile threshold keeps the strongest quarter of pixels as edges, which matches the density of the target outlines (about 12.5% of the pixels are reference edges).

**2. Most and least important step.** Edge detection obviously cannot be removed (F1 falls by 62.3 to 21.9). Among the cleaning steps, smoothing contributes most: without it F1 drops by 11.6 points (84.2 to 72.6), with precision collapsing from 80.6 to 59.8 because noise is detected as edges. Contrast contributes least: removing it costs 4.1 points (84.2 to 80.1). Equalization was the best contrast method; a simple gamma of 0.5 reached 83.3 (-0.9) and linear stretching gave no gain (80.1), because the noise is stretched together with the signal.

**3. Most sensitive setting.** The threshold percentile is the most sensitive: F1 falls from 84.2 at q = 75 to 72.1 at q = 90 (-12.1) and 59.3 at q = 94 (-24.9). A high percentile keeps only the strongest pixels, so precision rises (80.6 to 97.8) but recall falls (88.2 to 42.5) because weak real edges in the dark areas are discarded. A low percentile does the reverse: at q = 60 recall is 95.7 but precision falls to 67.5 because noise responses are kept. F1 peaks where the two curves cross, around q = 75 to 80. The kernel size shows the same trade-off more mildly: larger kernels remove noise (precision up to 83.6 at 7x7) but blur and lose thin edges (recall down), so 5x5 was best.

**4. What the methods cannot fix, and what to try next.** The diagnosis picture shows red false edges in the noisy floor and shelf areas, and amber missed edges along thin or low-contrast parts of the motorcycle. Equalization amplifies noise as well as signal, and a single global threshold cannot suit both the bright shelves and the very dark lower half. Morphology did not help: opening with a 3x3 element removed thin true edges (F1 48.0) and closing gave 80.8. The step order made almost no difference (-0.3). Next I would try denoising each colour channel before combining them, a local (adaptive) threshold, and thinning the edges to one pixel; the last two go beyond the lecture methods.

## Experiment log
See [`results/experiment_log.csv`](../results/experiment_log.csv) (all 32 scored runs).
