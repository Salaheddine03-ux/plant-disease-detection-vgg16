# Plant Disease Classification with VGG16

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/Deep%20Learning-TensorFlow-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Image%20Classification-5B6DCD)]()

An image-classification project using **VGG16 transfer learning** to classify plant-leaf images. The notebook covers dataset preparation, model training, validation, interpretability, and exploratory image-preprocessing experiments. The repository contains the cleaned notebook and selected figures; the image dataset and trained weights are not included.

## Main VGG16 training run

| Measure | Recorded run |
|---|---:|
| Training images | 13,043 across 15 classes |
| Validation images | 568 |
| Best validation accuracy | **87.15%** at epoch 13 |
| Final training accuracy | 88.58% |

**Evaluation caveat:** the recorded validation split contained images for only **3 classes**, and the notebook reported no images in its separate test directory. The 87.15% figure is from this validation run, not a comprehensive 15-class benchmark or an independent test score.

## Grad-CAM examples

![Grad-CAM examples on three tomato leaf images](figures/gradcam_examples.png)

These are selected qualitative examples: the first image is misclassified, while the next two are classified correctly. The heatmaps illustrate where the network responds; they do not establish that the model relies on disease-specific evidence. In the first example, attention also falls on parts of the background, which is a useful warning about spurious visual cues.

## Image-preprocessing experiments

The following comparisons are exploratory computer-vision experiments. They are separate from the main training run above, so their reported values should not be combined with the **87.15%** validation result.

### Reported accuracy comparison

![Reported accuracy before and after gamma preprocessing](figures/cv_preprocessing_accuracy_impact.png)

In this experiment's figure, the reported aggregate accuracy changes from **88.73%** for the baseline to **89.44%** with gamma correction at (g=0.8), a difference of **+0.71 percentage points**.

![Comparison of preprocessing methods](figures/cv_preprocessing_methods.png)

The comparison figure also reports lower aggregate accuracy for CLAHE and especially CLAHE plus segmentation. The confidence labels above the example images refer to that single image; the bars below report the aggregate figure values.

### Transformation examples

![Original image, CLAHE, and isolated leaf](figures/clahe_segmentation_pipeline.png)

![CLAHE before and after](figures/clahe_before_after.png)

![Gamma correction example](figures/gamma_correction_example.png)

These figures show how contrast enhancement and segmentation change the leaf image. CLAHE can amplify visible texture and noise; segmentation can remove the background but may also discard useful image context. The plots are exploratory and do not show that a preprocessing method generalizes across classes or datasets.

## Method

1. Resize leaf images to **224 × 224** and prepare directory-based image generators.
2. Use pretrained VGG16 as a transfer-learning feature extractor.
3. Train the classification head and select a checkpoint using validation accuracy.
4. Review learning curves, per-class validation metrics, and Grad-CAM visualizations.
5. Compare gamma correction, CLAHE, and segmentation in separate exploratory experiments.

## Repository structure

```text
.
├── figures/
│   ├── training_curves.png
│   ├── validation_confusion_matrix.png
│   ├── gradcam_examples.png
│   ├── clahe_segmentation_pipeline.png
│   ├── clahe_before_after.png
│   ├── gamma_correction_example.png
│   ├── cv_preprocessing_methods.png
│   └── cv_preprocessing_accuracy_impact.png
├── notebooks/
│   └── plant_disease_vgg16_clean.ipynb
└── README.md
```

## Reproduce

1. Open `notebooks/plant_disease_vgg16_clean.ipynb` in Jupyter or Google Colab.
2. Obtain the dataset separately and review its license and usage terms. It is not stored in this repository.
3. Arrange the data into class-specific `train/` and `val/` directories and update the notebook's path configuration for your environment.
4. Install TensorFlow, NumPy, Matplotlib, OpenCV, and scikit-learn as required by the notebook, then run the cells in order.

The notebook's saved outputs and runtime metadata have been cleared for the public version. No dataset images or model weights are included.

## Scope

This is an academic portfolio project for learning computer vision and transfer learning. Its scores are limited to the reported experiments and incomplete class coverage described above; they should not be treated as evidence of real-world agricultural diagnostic performance.
