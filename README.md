# Galaxy Morphology Classification Using CNN

A deep learning image classification project for classifying galaxy morphology using a Convolutional Neural Network (CNN) built with TensorFlow and Keras.

This project classifies galaxy images into four morphology categories:

- Smooth Elliptical
- Spiral
- Edge-on
- Interacting / Merger

The model was trained on the Galaxy10 DECaLS dataset and exported into multiple deployment formats, including TensorFlow SavedModel, TensorFlow Lite, and TensorFlow.js.

---

## Overview

Galaxy morphology classification is an important task in astronomy for identifying and categorizing galaxies based on their visual appearance. Galaxy structures such as smooth elliptical shapes, spiral arms, edge-on disks, and merging forms can provide useful information about galaxy evolution and physical properties.

This project applies a CNN-based image classification approach to recognize galaxy morphology from image data. The workflow includes dataset preparation, preprocessing, model training, evaluation, model conversion, and inference testing.

---

## Dataset

The dataset used in this project is:

- **Galaxy10 DECaLS**

Galaxy10 DECaLS contains galaxy images categorized into multiple morphology classes. In this project, the original labels are mapped into four final classes to simplify and standardize the classification task.

---

## Classes

The final classes used in this project are:

| Class | Description |
|---|---|
| `Smooth_Elliptical` | Galaxies with smooth or elliptical visual structures |
| `Spiral` | Galaxies with visible spiral patterns |
| `Edge_on` | Disk galaxies viewed from the side |
| `Interacting_Merger` | Interacting, disturbed, or merging galaxies |

---

## Project Workflow

The project workflow consists of the following steps:

1. Load the Galaxy10 DECaLS dataset
2. Map the original labels into four final morphology classes
3. Split the dataset into training, validation, and testing sets
4. Build a CNN model using TensorFlow/Keras
5. Train the model using GPU acceleration on Kaggle
6. Evaluate the model using accuracy, loss, confusion matrix, and classification report
7. Convert the trained model into SavedModel, TensorFlow Lite, and TensorFlow.js formats
8. Perform inference using the exported model

---

## Model Architecture

The model is implemented using the TensorFlow Keras `Sequential` API.

The CNN architecture includes:

- Input layer
- Image rescaling layer
- Data augmentation layers
- Convolutional layers using `Conv2D`
- Pooling layers
- Batch normalization layers
- Dropout layers
- Dense layers
- Softmax output layer

The convolutional and pooling layers are used to extract spatial features from galaxy images, while the dense layers are used for final classification.

---

## Training Strategy

The model was trained using categorical classification with four output classes.

The following callbacks were used during training:

- `ModelCheckpoint`
- `EarlyStopping`
- `ReduceLROnPlateau`

These callbacks help save the best model, prevent unnecessary training, and improve learning rate adjustment during training.

---

## Evaluation

The model was evaluated using:

- Training accuracy
- Validation accuracy
- Testing accuracy
- Training loss
- Validation loss
- Confusion matrix
- Classification report

The training history was visualized using accuracy and loss plots.

---

## Results

| Metric | Result |
|---|---|
| Training Accuracy | `<fill from notebook>` |
| Validation Accuracy | `<fill from notebook>` |
| Testing Accuracy | `<fill from notebook>` |

---

## Visualizations

### Accuracy and Loss

![Accuracy and Loss](assets/accuracy_loss.png)

### Confusion Matrix

![Confusion Matrix](assets/confusion_matrix.png)

### Inference Result

![Inference Result](assets/inference_result.png)

---

## Model Export

The trained model was exported into three formats:

### TensorFlow SavedModel

SavedModel is the standard TensorFlow format for model serving and deployment.

### TensorFlow Lite

TensorFlow Lite is used for mobile and embedded deployment.

The exported TensorFlow Lite files are stored in:

```text
models/tflite/
├── model.tflite
└── label.txt
```

### TensorFlow.js

TensorFlow.js is used for browser-based or JavaScript-based deployment.

The exported TensorFlow.js files are stored in:

```text
models/tfjs_model/
├── model.json
└── group1-shard1of1.bin
```

---

## Inference

An inference test was performed using the exported model to verify that the trained model can be used for prediction after conversion.

The inference output includes:

- Input image
- Predicted class
- Confidence score
- Class probability output

---

## Project Structure

```text
galaxy-morphology-classification/
├── assets/
│   ├── accuracy_loss.png
│   ├── confusion_matrix.png
│   └── inference_result.png
├── models/
│   ├── tflite/
│   │   ├── label.txt
│   │   └── model.tflite
│   └── tfjs_model/
│       ├── group1-shard1of1.bin
│       └── model.json
├── .gitignore
├── README.md
├── kernel-metadata.json
├── notebook.ipynb
└── requirements.txt
```

---

## Requirements

The main libraries used in this project are:

- Python
- TensorFlow
- Keras
- TensorFlow Lite
- TensorFlow.js
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Pillow

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## How to Run

Open the notebook:

```text
notebook.ipynb
```

Then run all cells from top to bottom.

The notebook includes:

- Dataset loading
- Preprocessing
- Model training
- Model evaluation
- Model conversion
- Inference testing

---

## Deployment Formats

The trained model is available in the following formats:

| Format | Location |
|---|---|
| TensorFlow Lite | `models/tflite/model.tflite` |
| TensorFlow.js | `models/tfjs_model/model.json` |
| Label file | `models/tflite/label.txt` |

---

## Technologies Used

- Python
- TensorFlow
- Keras
- TensorFlow Lite
- TensorFlow.js
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Pillow
- Kaggle Notebook
- VS Code

---

## Author

**Ulivia Embun**

---

## Dataset Attribution

This project uses the Galaxy10 DECaLS dataset for educational and research purposes. Dataset ownership, licensing, and citation requirements remain with the original dataset provider.
