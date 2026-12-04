# Detecting Coral Bleaching in Underwater Images Using a CNN

This project tests whether a small convolutional neural network (CNN) can
distinguish healthy hard coral (CORAL) from visibly bleached hard coral
(CORAL_BL) in cropped underwater survey images. The goal is to explore
whether the model could help reef researchers flag patches for closer review.

## Dataset

[NOAA PIFSC Ecosystem Sciences Division Coral Bleaching Dataset](https://huggingface.co/datasets/NMFS-OSI/NOAA-PIFSC-ESD-CORAL-Bleaching-Dataset)

I kept NOAA's original splits, randomly sampled 600 training patches with
a fixed seed, and used all 1,562 validation patches and 1,565 test patches.
I resized the patches to 64 × 64 RGB and scaled pixel values to 0–1.

## How to run

Open 'P1_Coral_Bleaching_CNN.ipynb' in Google Colab, select a CPU runtime,
and choose 'Runtime → Run all'. The notebook downloads the required images
from Hugging Face and saves the selected model as 'coral_bleaching_cnn.keras'.

## Results

| Model | Validation accuracy | Validation loss |
|---|---:|---:|
| Always predict healthy coral | 62.29% | — |
| Initial CNN | 82.84% | 0.4119 |
| CNN with 25% dropout | 82.39% | 0.4178 |

I selected the initial CNN because it had higher validation accuracy.
On the held-out test set, it achieved 83.19% accuracy,
80.60% precision for the bleached class, and 73.10% recall
for the bleached class. It correctly flagged 432 of 591 bleached patches
and missed 159.

## Limitations

The model was evaluated on pre-cropped images from one dataset. Several
healthy patches it flagged as bleached had pale areas, suggesting that
brightness may influence its predictions. A next step would be to evaluate
it on images from a separate reef survey under different lighting conditions.
