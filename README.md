🧠 Visualizing CNN Filters using VGG16 (ImageNet)
📌 Overview

This project focuses on visualizing convolutional filters and feature maps of a deep CNN to understand how neural networks interpret images internally.
We use the VGG16 architecture pretrained on the ImageNet dataset and resize input images to 96 × 96 × 3 to efficiently analyze learned representations while reducing computational cost.

🏗️ Model Details

Architecture: VGG16

Pretrained on: ImageNet

Framework: TensorFlow / Keras

Weights: imagenet

Input Shape: 96 × 96 × 3 (resized from original images)

Note: VGG16 is originally trained on 224 × 224 images. Resizing inputs preserves learned features while improving performance for visualization tasks.

🔍 What This Project Does

Loads pretrained VGG16 without the classification head

Accepts input images of size 96 × 96 × 3

Extracts outputs from intermediate convolutional layers

Visualizes learned feature maps (filters)

Demonstrates hierarchical feature learning in CNNs

🧠 Understanding CNN Filters
Layer Depth	Learned Features
Shallow layers	Edges, color gradients
Mid layers	Textures, patterns
Deep layers	Object parts, semantic concepts
🖼️ Visualization Pipeline

Resize input image to 96 × 96 × 3

Normalize pixel values

Load VGG16 with pretrained ImageNet weights

Select convolutional layers for inspection

Perform forward pass

Extract and normalize feature maps

Visualize filter activations using Matplotlib

🛠️ Tech Stack

Python

TensorFlow / Keras

NumPy

Matplotlib

📂 Project Structure
📁 Visualizing-CNN-Filters-VGG16
│── 📄 README.md
│── 📄 visualize_filters.py / notebook.ipynb
│── 📁 images
│── 📁 outputs

🚀 How to Run

Clone the repository

git clone https://github.com/your-username/Visualizing-CNN-Filters-VGG16.git


Install dependencies

pip install tensorflow numpy matplotlib


Run the project

python visualize_filters.py

📈 Key Learnings

CNNs learn visual features hierarchically

Early layers are task-agnostic

Deeper layers encode semantic information

Feature visualization improves interpretability

Pretrained models transfer well to smaller input sizes

📌 Applications

CNN interpretability

Computer vision education

Transfer learning analysis

Model debugging and analysis

📜 Conclusion

This project provides a clear visualization of how VGG16 pretrained on ImageNet processes 96 × 96 images, helping demystify CNN behavior and strengthening understanding of deep learning pipelines.

🙌 Acknowledgements

ImageNet Dataset

VGG16 Architecture

TensorFlow & Keras

⭐ If you find this project useful, consider starring the repository!
