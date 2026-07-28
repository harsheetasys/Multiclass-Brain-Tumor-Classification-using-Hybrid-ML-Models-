# Multiclass-Brain-Tumor-Classification-using-Hybrid-ML-Models-

## Overview
This project provides an end-to-end medical image classification pipeline designed to identify and classify brain tumors from Magnetic Resonance Imaging (MRI) scans into multiple categories. By leveraging hybrid machine learning architectures—combining deep learning representations for feature extraction with classical machine learning classifiers—the pipeline aims to enhance classification reliability across complex tissue structures. The workflow encompasses automated image preprocessing, feature extraction, hybrid model training, and quantitative performance evaluation.

## Features
- **Multiclass MRI Classification**: Categorizes brain MRI scans across multiple distinct pathological classes (e.g., Glioma, Meningioma, Pituitary, and No Tumor).
- **Hybrid Architecture**: Combines deep neural network feature representations (e.g., CNN backbones) with machine learning classifiers (e.g., SVM, Random Forest, XGBoost) for enhanced decision boundaries.
- **Image Preprocessing Pipeline**: Includes image resizing, intensity normalization, contrast adjustments, and noise reduction tailored for MRI slices.
- **Performance Evaluation**: Provides evaluation routines including classification metrics, confusion matrices, and precision-recall analysis.

## Tech Stack
- **Language**: Python 3.8+
- **Frameworks/Libraries**: TensorFlow / Keras, PyTorch, Scikit-learn
- **Data/Storage & Computer Vision**: OpenCV, NumPy, Pandas, Pillow (PIL)
- **Other Tools**: Matplotlib, Seaborn, Jupyter Notebook

## Project Structure
```text
Multiclass-Brain-Tumor-Classification-using-Hybrid-ML-Models-/
├── data/                  # Directory for organizing raw and processed MRI image datasets
├── models/                # Saved model weights, serialised feature extractors, and metrics
├── notebooks/             # Jupyter notebooks for exploratory data analysis and model training
├── src/                   # Source code modules
│   ├── preprocessing.py   # Data loading, image cleaning, and spatial transformation scripts
│   ├── feature_extraction.py # Deep learning feature extraction logic
│   ├── train.py           # Model training and hyperparameter optimization scripts
│   └── evaluate.py        # Evaluation metrics, confusion matrix generation, and plotting
├── requirements.txt       # Python dependencies required to run the project
└── README.md              # Project documentation
```

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/harsheetasys/Multiclass-Brain-Tumor-Classification-using-Hybrid-ML-Models-.git
   ```

2. Navigate into the project directory:
   ```bash
   cd Multiclass-Brain-Tumor-Classification-using-Hybrid-ML-Models-
   ```

3. Create and activate a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

4. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage
1. **Data Preparation**: Place your structured MRI image dataset into the designated subfolders within the `data/` directory (e.g., `data/train` and `data/test`).

2. **Preprocess and Train**:
   Execute the main training script to extract features and train the hybrid classifiers:
   ```bash
   python src/train.py
   ```

3. **Evaluate Model**:
   Run the evaluation script to calculate performance metrics on the test dataset:
   ```bash
   python src/evaluate.py
   ```

4. **Interactive Development**:
   Explore experiments and visualization step-by-step using Jupyter Notebooks:
   ```bash
   jupyter notebook
   ```

## Future Improvements
- Integrate Explainable AI (XAI) mechanisms, such as Grad-CAM or SHAP, to highlight region-of-interest heatmaps on MRI scans for clinical interpretability.
- Expand support for 3D volumetric MRI datasets (e.g., NIfTI/DICOM formats) alongside standard 2D slice processing.
- Deploy the hybrid classification model as an interactive web API using FastAPI or Streamlit for live diagnostic demonstrations.

## License
No license specified.