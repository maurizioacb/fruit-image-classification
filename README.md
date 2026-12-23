# Fruit Image Classification using Deep Learning

An academic Computer Vision project developed at Warsaw University of Technology as part of the **Computer Vision and Audio** course.

The project explores multi-class fruit image classification using Deep Learning and Transfer Learning techniques. It uses image datasets to train and compare different pretrained Convolutional Neural Network (CNN) architectures.

## Project Overview

The objective was to investigate how pretrained deep learning models can be adapted to recognize and classify different types of fruit from images.

The project uses two image datasets:

- **Fruits-262**
- **Fruits-360**

Selected fruit categories were used to build and evaluate multi-class classification models.

## Technologies & Tools

- **Programming:** Python
- **Deep Learning:** TensorFlow, Keras
- **Machine Learning:** Scikit-learn
- **Data Processing:** NumPy
- **Visualization:** Matplotlib
- **Environment:** Jupyter Notebook

## Models Implemented

The project explores four pretrained CNN architectures using Transfer Learning:

| Architecture | Approach |
|---|---|
| InceptionResNetV2 | Transfer Learning |
| ResNet50V2 | Transfer Learning |
| Xception | Transfer Learning |
| DenseNet121 | Transfer Learning |

The pretrained models were adapted with custom classification layers for the selected fruit categories.

## Methodology

The project follows an image classification workflow:

1. **Dataset Preparation:** Loading and selecting image categories from Fruits-262 and Fruits-360.
2. **Image Preprocessing:** Resizing images to 256 × 256 pixels and normalizing pixel values.
3. **Data Augmentation:** Applying transformations such as zooming, horizontal flipping, and vertical flipping.
4. **Model Development:** Adapting pretrained CNN architectures with custom classification heads.
5. **Model Evaluation:** Assessing classification performance using accuracy, classification reports, and confusion matrices.

## Repository Structure

```text
fruit-image-classification/
│
├── fruit_image_classification.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/maurizioacb/fruit-image-classification.git
   ```

2. Install the required dependencies:

   ```bash
   pip install tensorflow scikit-learn numpy matplotlib pillow
   ```

3. Download the Fruits-262 and Fruits-360 datasets and configure the dataset paths in the notebook.

4. Open and execute the notebook using Jupyter Notebook or Google Colab.

**Note:** Dataset files are not included in this repository.

## Academic Context

**Institution:** Warsaw University of Technology  
**Course:** Computer Vision and Audio  
**Project Type:** Academic team project

This project provided practical experience in Computer Vision, Deep Learning, image preprocessing, Transfer Learning, and model evaluation.
