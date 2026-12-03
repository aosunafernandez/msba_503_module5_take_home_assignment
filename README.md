# Comparing Computer Vision Object Detectors

MSBA 503 take-home assignment, Advanced Analytics for AI.

This project compares three pre-trained object detection models on a set of real-world images and then extracts
additional features from the same images.

## What it does

**Part A(i): detector comparison.** Runs three models on every image and records inference time, number of objects
detected, which objects, and confidence scores:

| Model | Type |
|---|---|
| YOLOv8n | CNN, single-stage (fast) |
| Faster R-CNN ResNet-50 FPN | CNN, two-stage (typically more accurate) |
| DETR ResNet-50 | Transformer-based |

All models are pre-trained on COCO (80 classes) and use the same confidence threshold (0.5) for a fair comparison.
A warm-up run is performed before timing.

**Part A(ii): extra features.**
- Dominant colors (k-means)
- Sharpness and brightness (OpenCV)
- Scene labels (CLIP zero-shot)
- CLIP image embeddings and cosine similarity heatmap, plus a check of whether similar-looking images contain similar objects

## Repository contents

```
object_detection_comparison.ipynb   main notebook (code + printed outputs)
requirements.txt                    Python dependencies
results/                            CSV tables and charts produced by the notebook
README.md
```

## Images: what to use

Images are **not** included in this repository. Add your own:

1. Create a folder named `my_images/` in the same directory as the notebook.
2. Add **at least 10 images** (10 to 15 recommended). Use `.jpg`, `.jpeg` or `.png`.
3. Collect them from online sources and choose **varied scenes** so the models have easy and hard cases:
   street scenes, indoor rooms, people, animals, vehicles, cluttered desks or kitchens, and at least one
   low-light or crowded image.
4. Each image should contain at least one common everyday object (person, car, dog, chair, cup, etc.), because the
   models only recognize the 80 COCO classes.
5. Avoid very small images (under about 300 px wide) and avoid images you do not have permission to use.

## How to run

```bash
# 1. Clone the repo
git clone <git clone https://github.com/aosunafernandez/msba_503_module5_take_home_assignment.git>
cd <cd msba_503_module5_take_home_assignmen>

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Add images to my_images/ (see above), then start Jupyter
jupyter notebook object_detection_comparison.ipynb
```

Run all cells (Kernel > Restart & Run All). Model weights download automatically on first run, so the first run
needs an internet connection and takes a few minutes.

**Hardware note:** the notebook uses a GPU automatically if one is available; otherwise it runs on CPU. Timings are
only comparable within a single run on the same machine, and the notebook prints which device was used.

## Outputs

Saved to `results/`:
- `detection_results.csv`: one row per image per model
- `summary_by_model.csv`: average time, objects and confidence per model
- `model_comparison.png`, `dominant_colors.png`, `clip_similarity_heatmap.png`, `clip_vs_objects.png`

## Notes

- Only the first-run weights are downloaded; no API keys are needed.
- Results vary with the images you choose, the confidence threshold, and your hardware.

## Author

<Alicia Osuna-Fernandez>, MSBA 503

## Acknowledgments

<If a peer reviewed your work, mention it here.>
