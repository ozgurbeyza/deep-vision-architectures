# Deep Vision Architectures: Custom CNN vs. Transfer Learning

## 🎯 Objective
This project explores the architectural trade-offs between designing a Convolutional Neural Network (CNN) from scratch and leveraging Transfer Learning using state-of-the-art models (ResNet-18, MobileNetV2) for multi-class image classification tasks.

## 🚀 Key Features
* [cite_start]**Custom CNN Implementation:** Designed a 5-layer Convolutional Neural Network using PyTorch primitives (Conv2d, MaxPool2d, ReLU) without relying on pre-built model classes[cite: 23, 26].
* [cite_start]**Transfer Learning & Fine-Tuning:** Implemented transfer learning pipelines for ResNet-18 and MobileNetV2, experimenting with different freezing strategies (freezing all but FC layer vs. unfreezing specific blocks) [cite: 94-96, 111].
* [cite_start]**Pipeline Optimization:** Developed a robust training loop including validation monitoring, loss visualization, and dynamic hyperparameter tuning (learning rate, batch size)[cite: 65, 67].
* [cite_start]**Dataset:** Processed the "Vegetable Image Dataset" (15 classes, 256x256 resolution) with normalization and augmentation techniques[cite: 44, 50].

## 📊 Results & Kaggle Performance
Comparative analysis was conducted to evaluate accuracy and training efficiency.

| Model Architecture | Accuracy | Kaggle Score | Key Observation |
|--------------------|----------|--------------|-----------------|
| **Custom CNN** | %92.80      | **0.924** | Baseline performance with lower resource usage. |
| **ResNet-18** | %100.00      | **0.997** | Best accuracy achieved with full fine-tuning. |
| **MobileNetV2** | %99.00      | **0.980** | Optimal balance between speed and accuracy. |

## 🛠 Tech Stack
* **Language:** Python
* **Framework:** PyTorch, Torchvision
* **Tools:** Pandas, Matplotlib, NumPy

---
*Note: This project was developed as part of the Machine Learning Lab curriculum (BBM409).*
