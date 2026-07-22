# Neural Network Image Classification with TensorFlow

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3F4F75?logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white)

Two TensorFlow/Keras notebooks that build, train, and evaluate neural networks for image classification, done as part of a Principles of Artificial Intelligence coursework lab.

## Notebooks

### `mnsit_tf.ipynb` — MNIST Digit Classification
A short introduction to neural networks with `tf.keras`:
- Loads the MNIST handwritten digit dataset
- Builds a sequential neural network model
- Trains and evaluates the model, reaching ~98% test accuracy
- Wraps the trained model with a softmax layer to output prediction probabilities

### `Fashion_MNIST.ipynb` — Clothing Image Classification
A complete walkthrough of classifying images of clothing:
- Loads the Fashion MNIST dataset (70,000 grayscale images across 10 clothing categories)
- Preprocesses and visualizes the training data
- Builds, trains, and evaluates a neural network classifier
- Makes predictions on individual images and batches of images

## Tech Stack
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib

## Running the Notebooks
Both notebooks can be run directly in [Google Colab](https://colab.research.google.com/) or locally with Jupyter:

```bash
pip install tensorflow numpy matplotlib
jupyter notebook
```
