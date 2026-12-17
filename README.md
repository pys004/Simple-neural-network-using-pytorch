# Neural Network using PyTorch – XOR Gate

## 📌 Project Overview

This project demonstrates how to build, train, and test a simple **feedforward neural network using PyTorch** to learn the XOR (Exclusive OR) logic gate.

The model takes two binary inputs and predicts the corresponding XOR output. It uses a simple neural network architecture with one hidden layer, ReLU activation, Mean Squared Error (MSE) loss, and Stochastic Gradient Descent (SGD) optimization.

This project is designed to understand the fundamentals of deep learning and the basic training workflow in PyTorch.

## 🧠 Neural Network Architecture

The model consists of three layers:

| Layer | Configuration |
|---|---|
| Input Layer | 2 neurons |
| Hidden Layer | 4 neurons with ReLU activation |
| Output Layer | 1 neuron |

**Architecture:**

`Input (2) → Hidden Layer (4) → ReLU → Output (1)`

## 📊 Dataset – XOR Logic Gate

The model is trained using four possible combinations of binary inputs.

| Input 1 | Input 2 | Expected Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The XOR problem is a classic example used to demonstrate why a neural network needs a hidden layer and a nonlinear activation function to learn certain patterns.

## ⚙️ Technologies Used

- Python
- PyTorch
- PyTorch Neural Network (`torch.nn`)
- PyTorch Optimizer (`torch.optim`)
- Jupyter Notebook

## 🔄 Implementation Workflow

1. **Import Libraries:** Import PyTorch and its neural network modules.
2. **Build the Model:** Create a neural network class by inheriting from `nn.Module`.
3. **Prepare Dataset:** Define the XOR input and output tensors.
4. **Initialize Training Components:** Configure the model, MSE loss function, and SGD optimizer.
5. **Train the Model:** Perform forward propagation, calculate loss, clear gradients, execute backpropagation, and update model parameters.
6. **Evaluate the Model:** Switch to evaluation mode and generate predictions using `torch.no_grad()`.

## 📉 Training Configuration

| Parameter | Value |
|---|---|
| Input Features | 2 |
| Hidden Neurons | 4 |
| Output Neurons | 1 |
| Activation Function | ReLU |
| Loss Function | Mean Squared Error (MSE) |
| Optimizer | Stochastic Gradient Descent (SGD) |
| Learning Rate | 0.1 |
| Training Epochs | 200 |

## 📈 Training Results

The training loss decreased during the 200 training epochs.

The notebook's final recorded loss was:

**0.0065**

The model produced the following predictions for the XOR inputs:

| Input | Expected Output | Predicted Output |
|---|---:|---:|
| [0, 0] | 0 | 0.0334 |
| [0, 1] | 1 | 0.9202 |
| [1, 0] | 1 | 0.9153 |
| [1, 1] | 0 | 0.1054 |

These predictions are continuous values rather than exact binary outputs. They are close to the expected XOR values.

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Neural-Network-using-PyTorch.git
```

### 2. Navigate to the project directory

```bash
cd Neural-Network-using-PyTorch
```

### 3. Install dependencies

```bash
pip install torch notebook
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

Open `Neural_Network_using_pytorch.ipynb` and run the cells sequentially.

## 📚 Key Concepts Learned

- Neural network implementation using PyTorch.
- Object-oriented programming with `nn.Module`.
- Fully connected layers using `nn.Linear`.
- Forward propagation.
- ReLU activation function.
- Mean Squared Error loss.
- Stochastic Gradient Descent optimization.
- Gradient clearing using `optimizer.zero_grad()`.
- Backpropagation using `loss.backward()`.
- Parameter updates using `optimizer.step()`.
- Model training and evaluation using `model.train()` and `model.eval()`.
- Prediction without gradient tracking using `torch.no_grad()`.

## 🎯 Learning Objective

The main objective of this project is to develop a practical understanding of how neural networks learn from data, calculate prediction errors, propagate gradients backward, and update their weights to improve predictions.

This project is part of my ongoing journey into **Deep Learning, Artificial Intelligence, and Machine Learning using PyTorch**.

---

**Author:** Your Name

**Project:** Neural Network using PyTorch – XOR Gate
