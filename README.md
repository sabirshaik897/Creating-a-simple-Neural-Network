# Creating-a-simple-Neural-Network
# Simple PyTorch Neural Network

This repository contains a minimal example of a neural network built using **PyTorch**. The model is defined using `torch.nn.Sequential` and is intended for learning, experimentation, or as a starter template for small projects.

## 📄 Project Overview

The project defines a basic **feedforward neural network** with:

* An input layer of size 4
* One hidden layer of size 4 with ReLU activation
* An output layer of size 1

This type of architecture is commonly used for simple regression tasks or as a building block for more complex models.

## 🧠 Model Architecture

```text
Input (4 features)
   ↓
Linear(4 → 4)
   ↓
ReLU
   ↓
Linear(4 → 1)
   ↓
Output
```

## 📦 Requirements

Make sure you have Python 3.7+ installed. Install the required dependency using:

```bash
pip install torch
```

## 🚀 Usage

You can import and use the model in your own training or inference script:

```python
import torch
from untitled6 import model

# Example input
tensor = torch.randn(1, 4)
output = model(tensor)
print(output)
```

> Note: This repository only defines the model. Training logic, loss functions, and optimizers are not included.

## 📁 File Structure

```text
.
├── untitled6.py   # PyTorch model definition
└── README.md      # Project documentation
```

## 📝 Notes

* The file was originally created in Google Colab and exported as a Python script.
* You can extend this project by adding:

  * A training loop
  * Dataset loading
  * Model saving/loading

## 📜 License

This project is provided for educational purposes. Feel free to use and modify it as needed.
