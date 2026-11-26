# Plant Disease Classification with VGG16

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/Deep%20Learning-TensorFlow-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Image%20Classification-5B6DCD)]()

An image-classification project using **VGG16 transfer learning** to classify plant-leaf images. The notebook covers dataset preparation, model training, validation, and visual diagnostics. The public repository includes the cleaned notebook and selected result figures; the image dataset and trained weights are not included.

## Results snapshot

| Measure | Recorded run |
|---|---:|
| Training images | 13,043 across 15 classes |
| Validation images | 568 |
| Best validation accuracy | **87.15%** at epoch 13 |
| Final training accuracy | 88.58% |

**Evaluation caveat:** the recorded validation split contained images for only **3 classes**, and the notebook reported no images in its separate test directory. The 87.15% figure is therefore a result from this validation run, not a comprehensive 15-class benchmark or an independent test score. It should not be presented as proof of production performance.

## Visual results

### Training history

![VGG16 training and validation curves](figures/training_curves.png)

### Validation classification results

![Classification report and confusion matrix for the populated validation classes](figures/validation_confusion_matrix.png)

The confusion matrix and classification report cover the three classes with validation examples in this run.

## Method

1. Resize leaf images to **224 × 224** and prepare directory-based image generators.
2. Use pretrained VGG16 as a transfer-learning feature extractor.
3. Train the classification head and select a checkpoint using validation accuracy.
4. Review learning curves and per-class validation metrics.

The notebook also includes image-preprocessing experiments. Those experiments are exploratory and are not separate VGG16 performance results.

## Repository structure

```text
.
├── figures/
│   ├── training_curves.png
│   └── validation_confusion_matrix.png
├── notebooks/
│   └── plant_disease_vgg16_clean.ipynb
└── README.md
```

## Reproduce

1. Open `notebooks/plant_disease_vgg16_clean.ipynb` in Jupyter or Google Colab.
2. Obtain the dataset separately and review its license/usage terms. It is not stored in this repository.
3. Arrange the data into class-specific `train/` and `val/` directories and update the notebook's path configuration for your environment.
4. Install TensorFlow, NumPy, Matplotlib, OpenCV, and scikit-learn as required by the notebook, then run the cells in order.

The notebook's saved outputs and runtime metadata have been cleared for the public version. No dataset images or model weights are included.

## Scope

This is an academic portfolio project for learning computer vision and transfer learning. Its validation result is limited by the incomplete class coverage noted above and should not be used as a real-world agricultural diagnosis without broader testing.
