# 🖼️ CIFAR-10 Image Classification: MLP vs CNN

## 📌 Project Overview

This project explores the fundamental differences in deep learning architectures for Computer Vision tasks. Acting as a **Machine Learning Engineer**, the objective is to build, train, and evaluate two distinct neural network models—a traditional **Multilayer Perceptron (MLP)** and a **Convolutional Neural Network (CNN)**—using the CIFAR-10 image dataset.

This repository highlights the end-to-end workflow of an image classification pipeline, emphasizing why preserving spatial hierarchies in image data is critical for achieving high predictive performance.

**Program:** Google Developer Groups on Campus (GDGoC) Universitas Brawijaya 2026 - Machine Learning Study Jam (Chapter 4 Challenge).
**Achievement:** 100/100 (Best Participant).

## 🗂️ Dataset Description

The project utilizes the **CIFAR-10** dataset, a standard benchmark in computer vision.

* **Data Dimension:** 32x32 pixel color images (3 RGB channels).
* **Classes:** 10 balanced categories (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck).
* **Subset Configuration:** For rapid experimentation and debugging, a subset of 20,000 training images and 4,000 testing images was utilized.

## 🛠️ Tech Stack & Tools

* **Programming Language:** Python
* **Deep Learning Framework:** TensorFlow 2.x, Keras
* **Data Manipulation & Visualization:** NumPy, Pandas, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / Google Colab (GPU accelerated)

## 🧠 Model Architectures & Preprocessing

### Data Preprocessing

* **Normalization:** All pixel values were scaled to a range of 0.0 to 1.0 (divided by 255.0) to stabilize gradient descent.
* **Reshaping:**
* **For MLP:** Images were flattened into a 1D array of 3072 features (32 * 32 * 3).
* **For CNN:** Images retained their original 3D spatial structure (32x32x3).



### 1. Baseline Model: Multilayer Perceptron (MLP)

A standard feedforward neural network serving as the performance baseline.

* **Architecture:** Flatten layer $\rightarrow$ Dense (512 units, ReLU) $\rightarrow$ Dropout (0.2) $\rightarrow$ Dense (256 units, ReLU) $\rightarrow$ Dense (10 units, Softmax).
* **Total Parameters:** 1,707,274

### 2. Advanced Model: Convolutional Neural Network (CNN)

A model designed specifically to extract local spatial features (edges, textures, shapes).

* **Architecture:** Conv2D (32 filters) $\rightarrow$ MaxPooling2D $\rightarrow$ Conv2D (64 filters) $\rightarrow$ MaxPooling2D $\rightarrow$ Conv2D (64 filters) $\rightarrow$ Flatten $\rightarrow$ Dense (64 units, ReLU) $\rightarrow$ Dense (10 units, Softmax).
* **Total Parameters:** 319,178

## 📊 Comparative Performance & Insights

Both models were trained using the Adam optimizer and Sparse Categorical Crossentropy loss.

| Metric | MLP Baseline | CNN Model |
| --- | --- | --- |
| **Test Accuracy** | ~41.93% | **~61.80%** |
| **Test Loss** | ~1.6248 | **~1.3166** |
| **Parameter Efficiency** | 1.7 Million (Heavy) | 319k (Lightweight & Efficient) |

**Key Insights:**

1. **The Power of Spatial Representation:** The CNN significantly outperformed the MLP (61.80% vs 41.93%). MLPs require 1D flattened inputs, effectively destroying the 2D spatial relationships between neighboring pixels. CNNs, through convolutional filters, preserve and learn from these local patterns, making them vastly superior for image data.
2. **Parameter Efficiency:** Despite having roughly **80% fewer parameters** than the MLP, the CNN achieved a **~20% higher accuracy**. This proves that parameter count does not equate to performance if the architecture is not optimized for the specific data type.
3. **Model Inference:** When tested on unseen data, the CNN confidently and accurately mapped predictions to their true class labels (e.g., distinguishing ships from airplanes), demonstrating robust generalization.

## 🚀 How to Run

1. Clone this repository:
```bash


git clone https://github.com/nadhif-royal/cifar10-image-classification-mlp-vs-cnn.git

```
2. Navigate to the project directory:
```bash
cd cifar10-image-classification-mlp-vs-cnn

```

3. Install the required dependencies:
```bash



pip install tensorflow numpy pandas matplotlib seaborn scikit-learn

```
4. Open the Jupyter Notebook to explore the architectures and run the training pipeline:
```bash
jupyter notebook "Challenge4_Study_jam_ML_Nadhif_Rif'at_Rasendriya.ipynb"

```

*(Note: Ensure GPU acceleration is enabled in your environment for faster training).*

## 👨‍💻 Author

**Nadhif Rif'at Rasendriya**

*Data Science & Product Management Enthusiast*

Connect with me on [LinkedIn](https://www.linkedin.com/in/royalnadhif50/)
