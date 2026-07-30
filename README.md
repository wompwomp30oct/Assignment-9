# Assignment 9: Image Classification Using CNN

## Objective
Build a Convolutional Neural Network (CNN) to classify pet images into Cats and Dogs using the Cats vs Dogs dataset.

## Dataset Link
- Kaggle dataset: https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset

> The dataset is not included in this repository. Download it from Kaggle and extract it locally into a folder named `dataset/` before running the notebook.

## Libraries Used
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn
- Pillow

## Methodology
1. Loaded the dataset from a local `dataset/` folder.
2. Displayed the folder structure and sample images.
3. Resized images to 128 × 128 pixels.
4. Normalized pixel values to the 0–1 range.
5. Split the dataset into 80% training and 20% testing using TensorFlow/Keras data generators.
6. Built and trained a CNN for 10 epochs.
7. Evaluated the model using accuracy, precision, recall, F1-score, confusion matrix, and training curves.

## CNN Architecture
- Conv2D: 32 filters, 3 × 3 kernel, ReLU
- MaxPooling2D: 2 × 2
- Conv2D: 64 filters, 3 × 3 kernel, ReLU
- MaxPooling2D: 2 × 2
- Conv2D: 128 filters, 3 × 3 kernel, ReLU
- MaxPooling2D: 2 × 2
- Flatten
- Dense: 128 neurons, ReLU
- Output Dense: 1 neuron, Sigmoid

## Results
The notebook reports:
- Test Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Accuracy vs Epoch graph
- Loss vs Epoch graph

## Conclusion
CNNs are well suited for image classification because they learn spatial features automatically through convolution and pooling. For this task, the model can distinguish between Cats and Dogs by extracting shapes, textures, and higher-level patterns. Compared with a standard ANN, a CNN performs better on images because it preserves local structure. A limitation is that CNNs can be computationally expensive and may need more labeled data to achieve strong generalization.
# Assignment-9
