# AI for Sustainable Urban Systems – SRIP 2026

## 📌 Overview
This project implements a full geospatial AI pipeline to audit land-use patterns in the Delhi NCR region using Sentinel-2 satellite imagery and ESA WorldCover 2021 labels.

The pipeline includes:
- Spatial gridding (60x60 km)
- Image filtering using coordinate geometry
- Land-cover label extraction
- CNN-based land-use classification
- Accuracy and F1-score evaluation
- Confusion matrix analysis

---

## 🛰 Dataset Used
- Delhi NCR boundary (GeoJSON)
- Sentinel-2 RGB patches (128x128, 10m resolution)
- ESA WorldCover 2021 raster (10m resolution)

---

## 🧠 Methodology

1. Convert shapefile CRS to EPSG:32644 for metric gridding
2. Overlay 60km grid
3. Filter satellite patches within region
4. Extract corresponding 128x128 raster patch
5. Assign dominant land-cover class
6. Train ResNet18 classifier
7. Evaluate using accuracy & F1-score

---

## 📊 Results

| Metric | Value |
|--------|--------|
| Accuracy | 93.07548346849657% |
| F1-score | 0.9296121062534382 |

Confusion Matrix:

![Confusion Matrix](results/confusion_matrix.png)

---

## 🚀 How to Run

```bash
pip install -r requirements.txt