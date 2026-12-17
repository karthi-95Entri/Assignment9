# Flower Image Classification Using CNN

## Project Overview

This project explores **image classification using a Convolutional Neural Network (CNN)** built with TensorFlow and Keras. The notebook downloads the flower photos dataset, prepares training and validation datasets, builds a CNN, trains the model, evaluates it, and plots accuracy and loss curves.

This is a beginner-level deep learning project completed as part of my learning journey as an **Aspiring Data Scientist**.

## Objectives

- Load an image dataset from a public source.
- Resize images to a consistent size and normalize pixel values.
- Split the data into training and validation sets.
- Build a CNN using convolution, ReLU activation, max pooling, flattening, and dense layers.
- Compile and train the model.
- Evaluate model performance using validation loss and accuracy.
- Visualize training and validation performance.

## Dataset

- **Dataset:** TensorFlow flower photos
- **Source:** [Flower Photos dataset](https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz)
- **Input image size:** 180 × 180 pixels
- **Batch size:** 32
- **Training split:** 80%
- **Validation split:** 20%
- **Random seed:** 123

The dataset is intended to contain five flower categories: daisy, dandelion, roses, sunflowers, and tulips.

> **Dataset verification note:** The saved notebook output currently reports 3,670 images belonging to **1 class** (2,936 training images and 734 validation images). This is not the expected five-class setup. Please verify the extracted folder structure and `train_ds.class_names` before treating this as a five-class classifier or reporting final model performance.

## Technologies and Libraries

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

## Project Workflow

### 1. Data loading and preprocessing

The notebook downloads and extracts the dataset using `tf.keras.utils.get_file()` and loads it with `image_dataset_from_directory()`.

Images are resized to 180 × 180 pixels. A `Rescaling(1.0 / 255)` layer maps pixel values from the 0–255 range to the 0–1 range.

### 2. CNN model architecture

The Sequential CNN contains:

1. Input layer for 180 × 180 RGB images.
2. Convolutional layer with 32 filters, followed by ReLU activation and max pooling.
3. Convolutional layer with 64 filters, followed by ReLU activation and max pooling.
4. Convolutional layer with 128 filters, followed by ReLU activation and max pooling.
5. Flatten layer.
6. Dense layer with 128 neurons and ReLU activation.
7. Output dense layer with softmax activation.

The output layer size is set dynamically using the number of class names detected from the training dataset.

### 3. Model compilation and training

- **Optimizer:** Adam
- **Loss function:** Sparse categorical cross-entropy
- **Evaluation metric:** Accuracy
- **Training duration configured in notebook:** 10 epochs

### 4. Model evaluation

The notebook evaluates the model on the validation dataset and prints validation loss and validation accuracy.

### 5. Performance visualization

The notebook plots:
- Training accuracy versus validation accuracy.
- Training loss versus validation loss.

These curves can help identify learning progress and possible overfitting or underfitting.

## Repository Contents

| File | Description |
|---|---|
| `Assignment9.ipynb` | Google Colab/Jupyter Notebook containing the project code |
| `README.md` | Project overview, workflow, tools, and notes |

## How to Run

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `Assignment9.ipynb` or open it from your GitHub repository.
3. Select a runtime (GPU is optional but may speed up training).
4. Run the notebook cells from top to bottom.
5. Check `train_ds.class_names` and confirm that all expected flower categories are detected.
6. Review the validation metrics and training/validation plots after training completes.

## Current Results and Limitations

The notebook's saved output shows:
- 3,670 image files detected.
- 2,936 images assigned to training.
- 734 images assigned to validation.
- 1 class detected by the dataset loader.

The saved notebook does not contain a complete training history or final validation metrics, so no final accuracy score is reported here. The one-class detection must be investigated before drawing conclusions about multi-class flower classification.

The Task 4 heading mentions testing sample images, but the current notebook code evaluates the validation dataset; it does not yet show a separate single-image prediction example.

## Possible Improvements

- Correct and verify the dataset directory structure so all intended classes are detected.
- Add a separate sample-image prediction section.
- Use data augmentation such as random flipping, rotation, and zoom.
- Add dropout or regularization to help reduce overfitting.
- Compare the baseline CNN with a transfer-learning model such as MobileNetV2.
- Track additional metrics, such as a confusion matrix and per-class precision and recall, once the multi-class dataset is loaded correctly.

## Learning Outcome

Through this project, I practised the end-to-end deep learning workflow: loading image data, preprocessing, designing a CNN, training a model, evaluating performance, and interpreting learning curves.

---

**Author:** Karthikeyan P.  
**Role:** Aspiring Data Scientist  
**Project:** Flower Image Classification using CNN
