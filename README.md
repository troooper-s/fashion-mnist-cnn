# Fashion-MNIST Image Classification using CNN

A hands-on Deep Learning project where I built a Convolutional Neural Network (CNN) to classify clothing images using the Fashion-MNIST dataset.

The project focuses on understanding CNN fundamentals and implementing an image classification workflow from scratch.

## Dataset

Fashion-MNIST contains 70,000 grayscale images of clothing items across 10 classes.

- 60,000 training images
- 10,000 test images
- Image dimensions: 28 × 28 pixels
- 10 clothing categories

## Model Architecture

- Conv2D (32 filters, 3×3 kernel)
- MaxPooling2D
- Conv2D (64 filters, 3×3 kernel)
- MaxPooling2D
- Flatten
- Dense (128 neurons, ReLU)
- Output layer (10 neurons, Softmax)

## Results

- Test Accuracy: 91.52%
- Test Loss: 0.2548

## Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Key Learnings

- Understanding convolution and pooling operations
- Extracting image features using CNN filters
- Building and training a CNN for multiclass classification
- Evaluating model performance using accuracy and loss
- Analyzing predictions using confusion matrices and classification reports
- Understanding how CNNs learn visual patterns from images

## Project Status

Completed as a hands-on learning project to strengthen my understanding of Convolutional Neural Networks and image classification.

---

Built while learning Deep Learning.
