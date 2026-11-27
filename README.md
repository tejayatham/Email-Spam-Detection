# Email Spam Detection Using Machine Learning with Suspicious Link and Keyword Analysis

## Project Overview

This project implements an Email Spam Detection system using Machine Learning and Natural Language Processing (NLP). It classifies email messages into **SPAM** and **NOT SPAM (HAM)** categories using a TF-IDF vectorizer and a Multinomial Naive Bayes classifier.

In addition to spam classification, the application identifies HTTP/HTTPS links and predefined suspicious keywords in email messages. A Gradio interface allows users to enter an email and view the prediction, confidence score, detected URLs, suspicious keywords, and security warnings.

## Objectives

- Develop a machine learning model to classify spam and legitimate emails.
- Apply text preprocessing and TF-IDF feature extraction.
- Train and evaluate a Multinomial Naive Bayes classifier.
- Extract URLs and identify predefined suspicious keywords.
- Develop an interactive interface using Gradio.

## Technologies Used

- **Programming Language:** Python
- **Environment:** Google Colab, Jupyter Notebook
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Feature Extraction:** TF-IDF Vectorizer
- **Classification Algorithm:** Multinomial Naive Bayes
- **Interface:** Gradio
- **Model Saving:** Joblib
- **Additional Processing:** Regular Expressions (Regex)

## Dataset

The project uses the **Enron Email Dataset**, containing labeled spam and legitimate email messages.

Dataset preprocessing includes:
- Combining email subjects and message bodies.
- Handling missing values.
- Removing empty email messages.
- Removing duplicate emails.
- Retaining valid SPAM and HAM labels.

After preprocessing, the dataset contains **30,462 unique, non-empty emails**.

The notebook downloads the dataset automatically, so the dataset does not need to be uploaded separately.

## Methodology

1. **Dataset Collection:** Download the Enron email dataset.
2. **Data Preprocessing:** Clean the email text, handle missing values, and remove duplicates.
3. **Feature Extraction:** Convert email text into numerical features using TF-IDF with a maximum of 10,000 features.
4. **Train-Test Split:** Split the dataset into 80% training data and 20% testing data using stratified sampling.
5. **Model Training:** Train a Multinomial Naive Bayes classifier.
6. **Model Evaluation:** Evaluate the classifier using accuracy, precision, recall, F1-score, and a confusion matrix.
7. **Suspicious Content Analysis:** Extract HTTP/HTTPS URLs and identify predefined suspicious keywords.
8. **User Interface:** Use Gradio to display the classification result and additional email analysis.

## Model Performance

The trained model achieved the following test results:

| Metric | Result |
|---|---:|
| Test Accuracy | 98.42% |
| Training Emails | 24,369 |
| Testing Emails | 6,093 |
| TF-IDF Maximum Features | 10,000 |
| Classification Algorithm | Multinomial Naive Bayes |

The model evaluation also includes a classification report and confusion matrix.

## Suspicious Link and Keyword Analysis

The application checks email messages for HTTP/HTTPS links and the following predefined suspicious phrases:

- urgent
- winner
- prize
- free money
- claim now
- verify account
- lottery
- cash reward
- click here
- account blocked

Based on the detected content, the application displays appropriate warning messages.

**Note:** URL extraction and keyword matching are separate rule-based checks. They do not change the machine learning model's prediction or verify whether a URL is actually malicious.

## Gradio Interface

The interactive interface accepts an email message and displays five outputs:

1. Spam Detection Result
2. Model Confidence
3. Detected URLs
4. Suspicious Keywords
5. Security Warning

## How to Run the Project

### Option 1: Google Colab (Recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `Email_Spam_Detection_Final_(2).ipynb`.
3. Open the notebook.
4. Run the notebook cells sequentially.
5. Allow the notebook to download and preprocess the dataset.
6. Wait for model training and evaluation to complete.
7. Launch the Gradio interface.
8. Enter an email message to test the application.

### Option 2: Local Environment

Install the required libraries:

```bash
pip install pandas numpy scikit-learn gradio joblib requests
```

Open the notebook using Jupyter Notebook or JupyterLab and execute the cells sequentially.

**Note:** The final notebook includes Google Drive integration for saving the trained model, vectorizer, and cleaned dataset. This section is designed for Google Colab and may need adjustment when running locally.

## Project Structure

```text
Email-Spam-Detection/
│
├── Email_Spam_Detection_Final_(2).ipynb
├── README.md
└── requirements.txt
```

## Limitations

- The model is trained on the Enron dataset, which may not represent all modern spam patterns.
- The URL extraction checks visible HTTP/HTTPS links only.
- Suspicious keyword matching uses a predefined list.
- The application does not verify URL reputation or scan email attachments.
- Model confidence should not be interpreted as a calibrated security risk score.
- The Gradio share link is temporary when launched through a Colab session.

## Future Enhancements

- Compare Multinomial Naive Bayes with Logistic Regression and Support Vector Machines.
- Explore advanced NLP models such as BERT.
- Improve suspicious URL analysis using threat intelligence sources.
- Expand the dataset with more recent email samples.
- Deploy the application on a permanent hosting platform.

## Author

**Y. Teja**  
M.Tech – Data Science  
SRM University–AP

## Disclaimer

This project is developed for academic and educational purposes. It is a demonstration of machine learning-based email classification and basic suspicious-content analysis. It should not be used as a standalone email security solution.
