# Plant Seedling Classification

## Project Overview

A deep learning image classification project that identifies 12 types of plant seedlings using transfer learning and a ResNet34 convolutional neural network.

## Business Objective

Explore how computer vision can support automated plant identification, agricultural monitoring and weed detection.

## Technologies

- Python
- PyTorch
- Fastai
- ResNet34
- NumPy
- Matplotlib
- Google Colab

## Methodology

- Image exploration and class identification
- Image resizing to 224 × 224 pixels
- Data augmentation
- 80/20 training and validation split
- Transfer learning using ResNet34
- Learning rate optimization
- Model fine-tuning
- Confusion matrix analysis

## Model Performance

| Metric | Result |
|---|---:|
| Number of classes | 12 |
| Initial validation accuracy | 72.63% |
| Final validation accuracy | 93.37% |
| Fine-tuning epochs | 5 |

## Execution Instructions

1. Open `notebooks/plant_seedling_classification.ipynb` in Google Colab.
2. Enable GPU acceleration.
3. Obtain the Plant Seedlings Classification dataset.
4. Mount Google Drive and update the dataset paths.
5. Execute the notebook cells in sequence.

## Limitations

- The reported accuracy is based on the validation dataset rather than an independent test dataset.
- Visually similar plant species remain challenging to distinguish.
- The portfolio notebook retains its original execution outputs and has not been independently rerun.
- Performance under real-world agricultural conditions has not been evaluated.

## Academic Background

Originally developed for DATA 475 at the Southern Alberta Institute of Technology (SAIT).

## Author

Anas Zafar