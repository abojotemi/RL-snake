# Amazon Sentiment Analysis

This project performs sentiment analysis on Amazon reviews using various machine learning models. It features an interactive Streamlit web application that allows users to input text and receive sentiment predictions from multiple ensemble learning models.

## Features

- **Multi-Model Analysis**: Utilizes several powerful machine learning algorithms for sentiment classification:
  - Random Forest
  - Gradient Boosting
  - XGBoost
  - CatBoost
  - AdaBoost
  - Bagging
- **Text Preprocessing**: Includes robust text cleaning, tokenization, stop word removal, and lemmatization using NLTK.
- **Interactive UI**: A user-friendly web interface built with Streamlit.
- **Real-time Predictions**: Get instant sentiment feedback (Positive/Negative) with confidence scores.

## Installation

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone <repository-url>
   cd Amazon-Sentiment-Analysis
   ```

2. **Install dependencies**:
   It is recommended to use a virtual environment.
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Run the Streamlit application**:
   ```bash
   streamlit run sentiment_analysis_app.py
   ```

2. **Interact with the App**:
   - Open your web browser to the URL provided in the terminal (usually `http://localhost:8501`).
   - Enter a review or text snippet in the input box.
   - Click the "Analyze Sentiment" button.
   - View the predictions from different models and the overall consensus.

## Project Structure

- `sentiment_analysis_app.py`: The main Streamlit application file containing the UI and inference logic.
- `Sentiment_analysis.ipynb`: Jupyter Notebook used for exploratory data analysis (EDA), data preprocessing, and training the machine learning models.
- `models/`: Directory containing the trained model files (`.pkl`) and preprocessing objects (vectorizer, label encoder).
- `requirements.txt`: List of Python packages required to run the project.

## Models

The project uses a collection of ensemble methods to ensure robust predictions. The models are trained on Amazon review data and can classify text as either **Positive** or **Negative**.

## Dependencies

Key dependencies include:
- `streamlit`
- `nltk`
- `scikit-learn`
- `pandas`
- `numpy`
- `xgboost`
- `catboost`
- `matplotlib`
- `seaborn`
