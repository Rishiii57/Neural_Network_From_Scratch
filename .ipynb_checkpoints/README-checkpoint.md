# Neural Network From Scratch (NumPy)

This project implements a **fully connected neural network from scratch** using only **NumPy**.  
No deep learning frameworks such as TensorFlow, Keras, PyTorch, or scikit-learn are used.

The purpose of this project is to understand neural networks from **first principles** — including forward propagation, backpropagation, and gradient descent.

---

## Model Architecture

**2 → 16 → 1 Multilayer Perceptron (MLP)**

- Input layer: 2 features  
- Hidden layer: 16 perceptrons with **ReLU** activation  
- Output layer: 1 perceptron with **Sigmoid** activation  

This architecture is sufficient to learn non-linear problems such as XOR.

---

## Features Implemented

- Forward Propagation
- Backpropagation using Chain Rule
- Binary Cross Entropy Loss
- Gradient Descent Optimization
- Vectorized NumPy implementation (no loops over neurons)
- Prediction and Accuracy Evaluation
- XOR Dataset Training

---

## Training Process

Each training epoch consists of:

1. Forward propagation  
2. Loss computation  
3. Backpropagation  
4. Weight and bias updates using Gradient Descent  

This process is repeated for multiple epochs until convergence.

---

## Testing & Results

- Model trained on the **XOR dataset**
- Training loss decreases consistently
- Achieves **100% accuracy** on XOR
- Predictions generated using probability thresholding (`>= 0.5`)

---

## Technologies Used

- Python
- NumPy
- Matplotlib (for loss visualization)

---

## How to Run

```bash
pip install -r requirements.txt
python examples/test_xor.py

---

## Author

Rishi57

