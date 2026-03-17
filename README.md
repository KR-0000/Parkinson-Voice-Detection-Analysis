# Parkinson-Voice-Detection-Analysis

My goal with this project was too see how to detect Parkinson’s disease from voice measurements. The dataset comes from the UCI repository and includes biomedical voice features such as jitter, shimmer, and frequency-based metrics.


The workflow includes:
data preprocessing and feature selection
training multiple models (Logistic Regression, SVM, Random Forest)
evaluating performance using accuracy, ROC AUC, and confusion matrices

Setup directions: 
# clone the repo
git clone https://github.com/KR-0000/Parkinson-Voice-Detection-Analysis.git

cd Parkinson-Voice-Detection-Analysis

# create virtual environment
python -m venv venv

# activate it (for Windows)
venv\Scripts\activate

# install dependencies
pip install -r requirements.txt

# launch notebook
jupyter notebook

