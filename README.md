# Liver Cirrhosis Detection with Deep Learning

Classifies liver images into 5 classes using transfer learning, and compares several pretrained CNNs to find the best one.

## What's inside

- `DLPrj_(1).ipynb`: main experiments and model comparison
- `DLPrj (2).ipynb`: additional run

## Approach

- Images read with OpenCV and split into train and test sets
- Pretrained backbones: VGG16, ResNet50, DenseNet121, EfficientNet, InceptionV3, Xception
- Custom classification head, Adam optimizer, early stopping
- Evaluation with accuracy, classification report and confusion matrix

## Results

Best model: **InceptionV3 with about 90% accuracy** on the 950-image test set.

## Tech stack

Python, TensorFlow/Keras, OpenCV, scikit-learn, NumPy, Matplotlib

## Run

Open the notebook in Google Colab, mount your Drive with the dataset, and run all cells.

## Related

Classical ML version: [liver-cirrhosis-ML](https://github.com/ShadenEssam/liver-cirrhosis-ML)

## Author

Shaden Essam
