#  Fresh and Rotten Fruit Classification & Detection Using CNN

## 📌 Project Overview

This project is a Deep Learning-based image classification system that identifies whether a fruit is **Fresh or Rotten** using a Convolutional Neural Network (CNN).

The system is designed to classify three types of fruits:

- Apples
- Bananas
- Oranges

It identifies six different categories by distinguishing between fresh and rotten fruits.

The model is trained using a fruit image dataset and can predict the condition of a fruit from a newly uploaded image.

## 🎯 Objectives

- To understand the fundamentals of Deep Learning and Computer Vision.
- To implement a Convolutional Neural Network (CNN).
- To classify fruits based on their freshness.
- To distinguish between fresh and rotten fruits.
- To preprocess and normalize image datasets.
- To evaluate model performance using accuracy and loss.
- To predict fruit conditions using uploaded images.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Platform:** Google Colab
- **Deep Learning Framework:** TensorFlow / Keras
- **Image Processing:** Keras Image Utilities
- **Libraries:** NumPy, Matplotlib, Scikit-learn
- **Model Architecture:** Convolutional Neural Network (CNN)

## 📊 Dataset Description

This project uses the **Fruits Fresh and Rotten for Classification** dataset from Kaggle.

Dataset: [Fruits Fresh and Rotten for Classification](https://www.kaggle.com/datasets/sriramr/fruits-fresh-and-rotten-for-classification)

The dataset contains approximately 13,599 images belonging to six classes.

### Fruit Categories

1. Fresh Apples
2. Rotten Apples
3. Fresh Bananas
4. Rotten Bananas
5. Fresh Oranges
6. Rotten Oranges

The dataset is divided into training and testing folders to train and evaluate the CNN model.

## 📂 Project Structure

```text
ML-DL/
│
├── Fresh_Rotten_Fruit_CNN.ipynb
│
├── fruit_classification_model.keras
│
├── README.md
│
└── requirements.txt
```

## ⚙️ Project Implementation

### Step 1: Import Required Libraries

Import the necessary Python libraries for image processing, data handling, visualization, and deep learning.

### Step 2: Load the Dataset

Download and load the Fresh and Rotten Fruit dataset from Kaggle.

The dataset contains images of fresh and rotten apples, bananas, and oranges.

### Step 3: Image Preprocessing

Prepare the images before training the model.

- Resize images to a consistent dimension.
- Convert images into numerical arrays.
- Normalize pixel values between 0 and 1.
- Load images in batches for efficient processing.

### Step 4: Build the CNN Model

Develop a Convolutional Neural Network using TensorFlow and Keras.

The CNN architecture uses:

- Convolutional layers for feature extraction.
- ReLU activation functions.
- Max Pooling layers for dimensionality reduction.
- Flatten layer to convert feature maps into vectors.
- Dense layers for classification.
- Softmax activation for six-class prediction.

### Step 5: Train the Model

Train the CNN model using the training dataset.

The model learns the visual characteristics of fresh and rotten fruits through multiple training epochs.

### Step 6: Model Evaluation

Evaluate the trained model using the test dataset.

The project includes:

- Training accuracy.
- Validation accuracy.
- Training loss.
- Validation loss.
- Accuracy and loss graphs.

### Step 7: Save the Trained Model

Save the trained CNN model in Keras format.

```python
model.save("fruit_classification_model.keras")
```

### Step 8: Upload an Image and Predict

Upload a new fruit image using Google Colab.

The uploaded image is preprocessed and passed to the trained CNN model to identify its category.

### Step 9: Display Prediction Results

The system displays the predicted fruit category and its prediction confidence.

Possible predictions:

- Fresh Apple
- Rotten Apple
- Fresh Banana
- Rotten Banana
- Fresh Orange
- Rotten Orange

## 💻 How to Run the Project

### Using Google Colab

1. Open Google Colab.
2. Upload `Fresh_Rotten_Fruit_CNN.ipynb`.
3. Download or upload the required dataset.
4. Execute the notebook cells sequentially.
5. Train the CNN model.
6. Evaluate the model using accuracy and loss graphs.
7. Upload a new fruit image.
8. View the predicted fruit category and confidence score.

## 📈 Model Performance Visualization

The project uses graphical visualizations to understand the training performance.

### Accuracy Graph

Displays the training and validation accuracy across epochs.

### Loss Graph

Displays the training and validation loss across epochs.

These graphs help understand how the model learns during training.

## 🚀 Applications

- Fruit freshness detection.
- Smart agriculture.
- Food quality monitoring.
- Automated fruit sorting.
- Food processing industries.
- Computer Vision applications.
- Agricultural automation.

## 📚 Learning Outcomes

Through this project, I learned:

- Fundamentals of Deep Learning.
- CNN architecture and implementation.
- Image preprocessing and normalization.
- Loading and handling image datasets.
- Multi-class image classification.
- Model training and evaluation.
- Accuracy and loss visualization.
- Saving and loading trained models.
- Making predictions using uploaded images.

## 🔮 Future Enhancements

- Add more fruit categories.
- Improve classification accuracy.
- Develop a real-time fruit freshness detection system.
- Integrate a webcam for live fruit detection.
- Build a web application using Flask or Streamlit.
- Deploy the model for practical applications.

## 👨‍💻 Author

**Aravind Reddy**

GitHub: [AravindReddy-29](https://github.com/AravindReddy-29)

GitHub Repository: [ML-DL](https://github.com/AravindReddy-29/ML-DL)

## ⭐ Acknowledgement

This project was developed as part of my learning journey in Machine Learning and Deep Learning.

I would like to acknowledge Kaggle for providing the fruit image dataset and the open-source Python libraries and frameworks that helped in developing this project.

---

⭐ If you find this project interesting, consider giving this repository a star!
