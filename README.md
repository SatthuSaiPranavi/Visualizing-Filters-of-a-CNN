# 🧠 Visualizing CNN Filters using VGG16 (ImageNet)

## 📌 Overview
This project focuses on **visualizing convolutional filters and feature maps** of a deep Convolutional Neural Network (CNN) to understand how neural networks interpret images internally.

We use the **VGG16 architecture pretrained on the ImageNet dataset** and resize input images to **96 × 96 × 3** to efficiently analyze learned representations while reducing computational cost.

Randomly generated images are used as inputs purely for visualization and interpretability purposes—no external image dataset is required.

---

## 🏗️ Model Details
- **Architecture:** VGG16  
- **Pretrained on:** ImageNet  
- **Framework:** TensorFlow / Keras  
- **Weights:** `imagenet`  
- **Input Shape:** 96 × 96 × 3  

> **Note:** VGG16 is originally trained on 224 × 224 images. Resizing inputs preserves learned features while improving efficiency for visualization tasks.

---

## 🔍 What This Project Does
- Loads pretrained **VGG16** without the classification head  
- Accepts input tensors of size **96 × 96 × 3**  
- Extracts outputs from **intermediate convolutional layers**  
- Visualizes learned **feature maps (filters)**  
- Demonstrates **hierarchical feature learning** in CNNs  

---

## 🧠 Understanding CNN Filters

| Layer Depth | Learned Features |
|------------|------------------|
| Shallow layers | Edges, color gradients |
| Mid layers | Textures and patterns |
| Deep layers | Object parts, semantic concepts |

---

## 🖼️ Visualization Pipeline
1. Generate a random input image (96 × 96 × 3)  
2. Normalize pixel values  
3. Load VGG16 with pretrained ImageNet weights  
4. Select convolutional layers for inspection  
5. Perform a forward pass  
6. Extract and normalize feature maps  
7. Visualize filter activations using Matplotlib  

---

## 🛠️ Tech Stack
- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  

---

## 📂 Project Structure
📁 Visualizing-CNN-Filters-VGG16
│── 📄 README.md
│── 📄 visualize_filters.py / notebook.ipynb

---

## 🚀 How to Run

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/Visualizing-CNN-Filters-VGG16.git

#2️⃣ Install dependencies
pip install tensorflow numpy matplotlib
3️⃣ Run the project
python visualize_filters.py

