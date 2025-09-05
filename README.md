# gan-tutorial

## GANs with TensorFlow on MNIST

---

### Overview

This repository is a hands-on implementation of a **Deep Convolutional GAN (DCGAN)** using **TensorFlow**, trained on the **MNIST dataset** of handwritten digits.  
It is designed for learning purposes, showing how a **Generator** and **Discriminator** can be trained adversarially to produce realistic-looking digit images.

---

### Training Results from basic_gan.ipynb

Sample outputs from training over 5 epochs:

| Epoch | Discriminator Loss | Generator Loss | Sample Output                                 |
| ----- | ------------------ | -------------- | --------------------------------------------- |
| 1     | **0.6533**         | **1.3067**     | <img src="outputs/epoch_001.png" width="120"> |
| 2     | **1.1693**         | **1.0325**     | <img src="outputs/epoch_002.png" width="120"> |
| 3     | **1.1358**         | **1.1644**     | <img src="outputs/epoch_003.png" width="120"> |
| 4     | **0.9302**         | **1.0952**     | <img src="outputs/epoch_004.png" width="120"> |
| 5     | **0.9230**         | **1.3392**     | <img src="outputs/epoch_005.png" width="120"> |

---
