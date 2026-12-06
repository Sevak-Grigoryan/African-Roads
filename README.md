# SAM-Road: road extraction from satellite imagery

Road segmentation and centreline extraction using a SAM ViT-B backbone (`samroad_vitb`), with tuned post-processing to turn the predicted mask into a clean road graph.

## Results (validation, 724 tiles)

| Metric | Value |
|---|---|
| Centreline F1 (1 m buffer) | 0.5255 |
| Centreline precision / recall | 0.5470 / 0.5056 |
| Local APLS | 0.6519 |
| Local score `(0.5·F1 + 0.3·APLS) / 0.8` | 0.5729 |
| Pixel-level road F1 | 0.5498 |
| Tile-level "contains road" accuracy | 0.8909 |

Training ran for 22 epochs (about 5.6 hours); the best checkpoint is epoch 19 (val F1 0.5170 without TTA).

## Repository layout

```
notebookd26351df69.ipynb   training, validation and inference notebook
blend.json                 blend-weight search results
post_best.json             best post-processing parameters
submission.csv             final predictions
models/samroad_vitb/       training history (history.csv / history.json, done.json)
reports/                   metrics, classification report, error analysis and plots
```

## Post-processing (best settings)

Threshold 0.65, blend 1.0, hole area 40, min area 30, spur length 8, min length 10, bridge radius 10 / angle 45°, border snap 8, simplify 0.75, junction threshold 0.3. See `post_best.json`.

## Model weights

The checkpoints (`final_model.pt`, `models/samroad_vitb/best.pt`, about 342 MB each) are not stored in this repository because they exceed GitHub's 100 MB file limit. They can be shared through a GitHub Release, Hugging Face, or Google Drive.
