# Multimodal Fake News Detection Using RoBERTa and Vision Transformer

## 📌 Project Overview

Fake news spreads rapidly through social media and online platforms. It may contain misleading text, unrelated images, or false information. Detecting fake news using only textual information may not always be sufficient.

This project focuses on **Multimodal Fake News Detection** by combining textual and visual information. It uses **RoBERTa** to extract contextual features from news headlines and **Vision Transformer (ViT)** to extract visual features from corresponding images.

The extracted text and image features are combined using **Early Fusion (Feature Concatenation)** and passed to a classifier to predict whether the news is FAKE or REAL.

## 🎯 Objectives

- Detect fake news using both text and image information.
- Extract contextual text features using RoBERTa.
- Extract visual features using Vision Transformer.
- Combine text and image features through early fusion.
- Compare multimodal performance with text-only and image-only approaches.
- Develop an interactive dashboard to test new news content.

## 📂 Dataset

**Dataset:** Fakeddit

The project uses the processed Fakeddit dataset for binary fake news classification.

| Dataset Details | Description |
|---|---|
| Total Samples | 19,742 |
| Training Samples | 13,216 |
| Validation Samples | 3,242 |
| Testing Samples | 3,284 |
| Text Input | `clean_title` |
| Image Format | JPG |
| Target Column | `2_way_label` |
| Number of Classes | 2 (FAKE / REAL) |

### Data Preprocessing

- Selected the required text, image, and label columns.
- Processed news headlines for text feature extraction.
- Validated image files and their corresponding records.
- Divided the dataset into training, validation, and testing sets.
- Prepared text and image inputs for transformer-based feature extraction.

## 🧠 Model Architecture

The proposed system uses two pretrained transformer models to extract features from different modalities.

### 1. Text Feature Extraction – RoBERTa

- Model: `roberta-base`
- Extracts contextual information from news headlines.
- Maximum sequence length: 128
- Output feature dimension: 768

### 2. Image Feature Extraction – Vision Transformer

- Model: `google/vit-base-patch16-224`
- Processes news images resized to 224 × 224.
- Extracts visual representations from images.
- Output feature dimension: 768

### 3. Feature Fusion – Early Fusion

The text and image feature vectors are concatenated into a single representation.

- Text features: 768 dimensions
- Image features: 768 dimensions
- Combined features: 1,536 dimensions

The fused features are normalized using the mean and standard deviation calculated from the training data.

### 4. Classification

The fused representation is passed to a Multi-Layer Perceptron (MLP) classifier to predict the news category.

**Output Classes:**
- FAKE
- REAL

## ⚙️ Project Workflow

1. Load and preprocess the Fakeddit dataset.
2. Extract text features using RoBERTa.
3. Extract image features using Vision Transformer.
4. Combine both feature representations using early fusion.
5. Normalize the fused features.
6. Train the classifier.
7. Evaluate the model using classification metrics.
8. Test new inputs through the interactive prediction dashboard.

## 📊 Results and Performance

The project report presents the following accuracy results on a test dataset containing 3,284 samples.

| Model | Accuracy |
|---|---:|
| Text-Only | 74.82% |
| Image-Only | 72.47% |
| Multimodal RoBERTa + ViT + MLP | **81.49%** |

The multimodal approach achieved the highest reported accuracy among the three approaches, showing the potential benefit of combining textual and visual information.

*Note: These are the results reported in the project report.*

## 🖥️ Interactive Prediction Dashboard

An interactive prediction interface was developed using **ipywidgets in Google Colab**. It allows users to test the fake news detection system with new text and image inputs.

### Dashboard Features

- Enter a news headline or text.
- Upload the corresponding news image.
- Predict whether the news is FAKE or REAL.
- View the predicted category.
- Display the confidence score.
- View class-wise prediction probabilities.

### How the Dashboard Works

1. Enter the news headline in the text input field.
2. Upload the corresponding image.
3. The system extracts textual features using RoBERTa.
4. It extracts visual features using Vision Transformer.
5. Both feature representations are combined.
6. The classifier generates the prediction.
7. The dashboard displays the predicted category and confidence information.

This interface provides a way to test new news content rather than evaluating only the existing dataset samples.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Platform | Google Colab |
| Deep Learning Framework | PyTorch |
| Natural Language Processing | RoBERTa, Transformers |
| Computer Vision | Vision Transformer (ViT) |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Interactive Dashboard | ipywidgets |

## 📁 Project Structure

```text
Multimodal-Fake-News-Detection/
│
├── Transformer_project.ipynb
├── README.md
│
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/
│
└── results/
    ├── evaluation_metrics/
    └── model_outputs/
```

*This is a suggested repository structure. Update it according to the files included in your GitHub repository.*

## 🚀 Future Enhancements

- Fine-tune pretrained transformer models using the dataset.
- Explore advanced multimodal fusion techniques.
- Improve text–image consistency analysis.
- Integrate explainable AI techniques such as SHAP and LIME.
- Evaluate the system using larger and more diverse datasets.
- Deploy the prediction interface as a standalone web application.

## 📚 References

1. **Fakeddit Dataset** – A multimodal dataset for fake news detection.
2. *Text–image multimodal fusion model for enhanced fake news detection*, Science Progress (2024). [Research Paper](https://doi.org/10.1177/00368504241292685)

## 🤝 Let's Connect


- **LinkedIn:** [Manashika](https://www.linkedin.com/in/manashika)
- **GitHub:** [manashika](https://github.com/manashika)

---

**Project Focus:** Multimodal Learning | Fake News Detection | Natural Language Processing | Computer Vision | Transformer Models
