🖥 Neural Network — MNIST Digit Classification

 Project Overview
 
This project demonstrates a Deep Learning classification workflow using a feed-forward neural network built with TensorFlow/Keras.

The objective is to classify handwritten digit images from the MNIST dataset into one of ten classes

0 1 2 3 4 5 6 7 8 9

The project covers the complete workflow from image preprocessing to neural network training, evaluation, visualization, and hyperparameter experimentation.
---

Check out the Project :- https://colab.research.google.com/drive/1oduo0DJyU65tsb_0r3kxqjeOxWN2wq4Q?usp=sharing
 Project Objective
 
The goal is to build a neural network capable of recognizing handwritten digits from 28 × 28 pixel grayscale images.
The workflow is:

MNIST Dataset      ↓Data Exploration      ↓Image Visualization      ↓Pixel Normalization      ↓Neural Network Architecture      ↓Model Compilation      ↓Model Training

↓Accuracy & Loss Evaluation      ↓Predictions      ↓Confusion Matrix      ↓Hyperparameter Tuning      ↓Model Comparison

---
 Technologies Used
- Python- Google Colab- TensorFlow- Keras- NumPy- Pandas- Matplotlib- Scikit-learn
---
 Dataset
The project uses the MNIST handwritten digit dataset, which is available directly through TensorFlow/Keras.
The dataset contains:
- 60,000 training images- 10,000 testing images- 10 digit classes- 28 × 28 pixel grayscale images
Each image contains a handwritten digit between 0 and 9.
---
 Data Exploration
The project explores:
- Dataset dimensions- Unique digit labels- Pixel value ranges- Image dimensions- Sample handwritten digit images
Example image structure:
28 × 28 pixels      ↓   784 pixels
---
 Image Visualization
 
Sample MNIST images are visualized using Matplotlib to understand what the neural network is learning from.

The visualization displays handwritten digits together with their corresponding labels.

---
 Data Preprocessing
 
Pixel Normalization

The original pixel values range from:

0 → 255

These values are normalized to:

0 → 1

using:

X_train = X_train.astype("float32") / 255.0X_test = X_test.astype("float32") / 255.0

Normalization helps neural networks train more efficiently.

---
 Neural Network Architecture
 
A feed-forward neural network is built using TensorFlow/Keras.

The architecture consists of:

Input Image    ↓Flatten    ↓Dense Layer — 128 neurons    ↓Dense Layer — 64 neurons    ↓Output Layer — 10 neurons

Flatten Layer

The original image has dimensions:

28 × 28

The Flatten layer converts it into:

784

input values.

Dense Layers

Dense layers learn patterns and relationships between the input pixels.

ReLU Activation

ReLU is used in the hidden layers to introduce non-linearity.

Softmax Activation

The output layer contains 10 neurons representing digits:

0 → 9

Softmax converts the outputs into class probabilities.
---

 Model Compilation
 
The model is compiled using:

model.compile(    optimizer="adam",    loss="sparse_categorical_crossentropy",    metrics=["accuracy"])

Optimizer
Adam is used to update the neural network weights during training.
Loss Function
Sparse Categorical Crossentropy measures the difference between the actual digit and the predicted digit.
Evaluation Metric
Accuracy measures the percentage of correctly classified images.
---
 Model Training
The neural network is trained using:
- Training data- Multiple epochs- Mini-batches- Validation data
During training, the neural network learns by adjusting its weights using backpropagation and optimization.
---
 Accuracy Curve
Training and validation accuracy are plotted across epochs.
This helps analyze:
- Model learning- Training performance- Validation performance- Potential overfitting
A well-performing model should generally show increasing accuracy while maintaining similar validation performance.
---
 Loss Curve
 
Training and validation loss are also visualized.

The goal is generally to reduce the loss during training.

Loss ↓Accuracy ↑

The curves provide insight into how the model learns over time.

---

 Model Predictions
 
The trained model is used to predict unseen MNIST test images.

The model outputs probabilities for all ten digit classes.

The class with the highest probability becomes the final prediction.

Example:

Predicted probabilities:

0 → 0.011 → 0.012 → 0.023 → 0.014 → 0.015 → 0.026 → 0.017 → 0.898 → 0.019 → 0.01

Prediction → 7

---
 Confusion Matrix
 
A confusion matrix is used to analyze the model's classification performance across all ten digit classes.

It helps identify which digits are classified correctly and which digits are occasionally confused with each other.

For example, visually similar handwritten digits may sometimes be confused by the model.
---

 Hyperparameter Tuning
A second neural network architecture is tested to investigate whether changing the model configuration can improve performance.
The project experiments with parameters such as:
- Number of neurons- Number of hidden layers- Batch size- Learning rate
Example comparison:
Model 1
Dense(128)Dense(64)Batch Size = 32
Model 2
Dense(256)Dense(128)Batch Size = 64Learning Rate = 0.001
The models are evaluated using test accuracy and test loss.
---
 Model Comparison
 
The final comparison evaluates the different neural network configurations.

Model| Test Accuracy| Test LossNeural Network 1| Calculated in notebook| Calculated in notebookNeural Network 2| Calculated in notebook| Calculated in notebook

The model with the stronger evaluation performance can be selected as the preferred configuration.

---
 Real-World Applications
Image classification using neural networks has applications in:
- Handwriting recognition- Document processing- Optical Character Recognition (OCR)- Postal address recognition- Automated form processing- Image classification- Computer vision systems
---
 Key Learning Outcomes
Through this project, I practiced:
- Understanding neural networks- Loading image datasets- Image visualization- Pixel normalization- Building neural networks using Keras- Dense layers- ReLU activation- Softmax activation- Model compilation- Backpropagation- Model training- Batch processing- Accuracy evaluation- Loss evaluation- Accuracy and loss curves- Making predictions- Confusion matrix analysis- Hyperparameter tuning- Comparing neural network architectures
---
 Project Structure
 
neural-network-mnist-classification/│├── Neural_Network_MNIST_Classification.ipynb├── README.md└── requirements.txt

---
 How to Run
Google Colab
1. Open the notebook using Google Colab.2. Run the cells sequentially.3. TensorFlow/Keras automatically downloads the MNIST dataset.4. Train the neural network.5. Evaluate the model.6. Review the accuracy and loss curves.7. Analyze predictions and the confusion matrix.
Local Environment
Clone the repository:
git clone YOUR_REPOSITORY_URL
Install dependencies:
pip install -r requirements.txt
Then open the notebook using Jupyter Notebook or JupyterLab.
---
 Requirements
 
tensorflowkerasnumpypandasmatplotlibscikit-learn

---
 Future Improvements
Future versions of this project could include:
- Convolutional Neural Networks (CNN)- Data augmentation- Dropout regularization- Early stopping- Learning-rate scheduling- Hyperparameter optimization- Real-world image datasets- Transfer learning- Deploying the model as a web application- Building an interactive digit recognition application
---
 Author
Arya Marale
This project is part of my practical learning journey in Data Analysis, Machine Learning, Deep Learning, and Artificial Intelligence.
