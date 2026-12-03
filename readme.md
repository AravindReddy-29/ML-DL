# Apple vs Tomato Classification Using CNN 

## 📌 Project Overview

This project is a Deep Learning-based Fruit Classification System that identifies whether an uploaded fruit image is an **Apple** or a **Tomato** using a Convolutional Neural Network (CNN).

The model is trained using a fruit image dataset and predicts the fruit category from a new input image. It also displays the prediction confidence as a percentage.

This project demonstrates the practical application of Deep Learning and Computer Vision in image classification.

## 🎯 Objectives

- To understand the fundamentals of Deep Learning.
- To implement a Convolutional Neural Network (CNN).
- To classify fruit images into Apple and Tomato categories.
- To preprocess and normalize image data.
- To predict fruit categories using a trained model.
- To display prediction results with confidence scores.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Platform:** Google Colab
- **Deep Learning:** TensorFlow / Keras
- **Image Processing:** Keras Image Utilities
- **Libraries:** NumPy, Matplotlib
- **Model:** Convolutional Neural Network (CNN)

## 📂 Project Structure

```text
ML-DL/
│
├── Fruit_Dataset/
│   ├── train/
│   │   ├── apples/
│   │   └── tomatoes/
│   │
│   └── test/
│       ├── apples/
│       └── tomatoes/
│
├── Fruit_Classification.ipynb
│
├── README.md
│
└── requirements.txt
```

## 📊 Dataset Description

The dataset contains images of two different fruit categories:

1. **Apples**
2. **Tomatoes**

The dataset is organized into two main folders:

- **Train:** Used to train the CNN model.
- **Test:** Used to evaluate the model's performance.

The images are resized to 128 × 128 pixels before being provided to the model.

## ⚙️ Project Implementation

### Step 1: Import Required Libraries

Import the required Python libraries for data processing, image handling, and model development.

### Step 2: Load the Dataset

Load the fruit image dataset containing apple and tomato images.

### Step 3: Image Preprocessing

- Resize images to 128 × 128 pixels.
- Convert images into numerical arrays.
- Normalize pixel values between 0 and 1.
- Prepare images for CNN training.

### Step 4: Build the CNN Model

A Convolutional Neural Network is used to learn important image features.

The CNN model uses convolution and pooling operations to extract features and classify fruit images.

### Step 5: Train the Model

Train the CNN model using the training dataset so that it can recognize the visual differences between apples and tomatoes.

### Step 6: Make Predictions

Upload a new fruit image and provide it as input to the trained model.

The model predicts whether the uploaded image belongs to the Apple or Tomato category.

### Step 7: Display Results

The system displays:

- Predicted fruit category.
- Prediction confidence.
- Probability scores for each class.

## 💻 How to Run the Project

### Using Google Colab

1. Open Google Colab.
2. Upload the `Fruit_Classification.ipynb` notebook.
3. Upload or mount the fruit dataset.
4. Execute the notebook cells sequentially.
5. Train the CNN model.
6. Upload an apple or tomato image for testing.
7. View the predicted fruit category and confidence score.

## 📷 Sample Predictions

The following are examples of predictions obtained during testing:

| Input Image | Predicted Class | Confidence |
|---|---|---|
| Apple Image | Apple | 96.35% |
| Tomato Image | Tomato | Model prediction |

*Note: Prediction confidence depends on the input image and the trained model.*

## 🔍 Example Prediction Output

```text
1/1 ━━━━━━━━━━━━━━━━━━━━ 0s 111ms/step

Predicted Fruit: apples
Confidence: 96.35%
```

Example probability output:

```text
Apple Probability: 96.39%
Tomato Probability: 3.61%
```

## 🚀 Applications

- Automated fruit identification.
- Smart agriculture.
- Food classification systems.
- Fruit quality inspection.
- Computer Vision applications.
- Agricultural automation.

## 📚 Learning Outcomes

Through this project, I learned:

- Basics of Deep Learning.
- Fundamentals of CNN architecture.
- Image preprocessing and normalization.
- Dataset organization and loading.
- Model training and prediction.
- Image classification using TensorFlow and Keras.
- Implementing a Deep Learning project using Google Colab.

## 🔮 Future Enhancements

- Add more fruit categories such as bananas, oranges, and grapes.
- Improve model accuracy using a larger dataset.
- Implement a web-based fruit classification application.
- Deploy the trained model using Flask or Streamlit.
- Develop a real-time fruit recognition system using a camera.

## 👨‍💻 Author

**Aravind Reddy**

GitHub: [AravindReddy-29](https://github.com/AravindReddy-29)

## ⭐ Acknowledgement

This project was developed as part of my learning journey in Machine Learning and Deep Learning.

I would like to acknowledge the learning resources and open-source tools that helped me understand and implement CNN-based image classification.

---

⭐ If you find this project interesting, consider giving this repository a star!
