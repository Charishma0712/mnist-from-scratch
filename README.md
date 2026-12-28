# MNIST from Scratch

A neural network that recognises handwritten digits, written in NumPy.
TensorFlow is used only to download the dataset.

## Network
784 inputs → 64 hidden (ReLU) → 10 outputs (softmax)

## Training
Cross-entropy loss, mini-batch gradient descent
(learning rate 0.1, batch size 64, 10 epochs)

## Result
97.08% accuracy on 10,000 test images

## How to run
Open `mnist.ipynb` in Google Colab and run all cells.
