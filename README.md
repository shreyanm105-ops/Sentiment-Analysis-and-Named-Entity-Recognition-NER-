# Week 3 – NLP Mini Projects: Sentiment Analysis and Named Entity Recognition

## Project Overview

This repository contains two Natural Language Processing (NLP) mini-projects developed as part of my Week 3 internship training.

The project focuses on implementing two important NLP applications:

1. **Twitter Sentiment Analysis** – Classifying tweets into Positive and Negative sentiments using VADER and TF-IDF with Linear Support Vector Machine (SVM).
2. **Named Entity Recognition (NER)** – Identifying people, organizations, locations, and miscellaneous entities from text using a fine-tuned DistilBERT model.

Both projects demonstrate practical applications of text preprocessing, feature extraction, machine learning, deep learning, and model evaluation.

## Project 1: Twitter Sentiment Analysis

### Objective
To analyze Twitter-style text and classify user opinions as Positive or Negative.

### Dataset
- Training records: 149,985
- Testing records: 61,998
- Sentiment labels:
  - 0 – Negative
  - 1 – Positive

### Data Preprocessing
- Converted text to lowercase.
- Removed URLs and user mentions.
- Removed hashtag symbols while retaining hashtag words.
- Removed unnecessary special characters.
- Normalized extra whitespace.
- Preserved important negation words such as not, no, and never.

### Models Implemented

**1. VADER Sentiment Analysis**
- Used NLTK VADER sentiment analyzer.
- Generated positive, negative, neutral, and compound scores.
- Converted compound scores into binary sentiment predictions.

**2. TF-IDF + Linear SVM**
- Extracted text features using TF-IDF.
- Used unigrams and bigrams.
- Trained a Linear Support Vector Classifier.
- Evaluated predictions on the test dataset.

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Project 2: Named Entity Recognition (NER)

### Objective
To identify and classify named entities from textual data.

### Dataset
CoNLL-2003 Named Entity Recognition dataset.

### Entity Categories
- PER – Person
- ORG – Organization
- LOC – Location
- MISC – Miscellaneous

### Model Used
**DistilBERT – Token Classification**

### Implementation
- Loaded and explored the CoNLL-2003 dataset.
- Prepared BIO-annotated token sequences.
- Tokenized text using the DistilBERT tokenizer.
- Aligned word-level labels with subword tokens.
- Fine-tuned DistilBERT for token classification.
- Extracted named entities from new text using the Hugging Face NER pipeline.

Due to CPU runtime limitations, model training used 2,000 training samples and 500 validation samples. Final evaluation was performed on the original test split.

### NER Evaluation Results

| Metric | Result |
|---|---:|
| Precision | 77.20% |
| Recall | 78.54% |
| F1-score | 77.87% |
| Token Accuracy | 96.10% |

## Tools and Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK (VADER)
- Scikit-learn
- Hugging Face Datasets
- Hugging Face Transformers
- DistilBERT
- PyTorch
- Seqeval
- Regular Expressions

## Project Structure

```text
Week3-NLP-Projects/
│
├── Week3_NLP_Projects.ipynb
├── README.md
│
├── Report/
│   └── Week3_NLP_Project_Report.docx
│
├── Results/
│   ├── Sentiment_Results.csv
│   ├── NER_Results.csv
│   └── NER_Evaluation_Metrics.csv
│
└── Screenshots/
    ├── Sentiment_Analysis/
    └── Named_Entity_Recognition/
```

## Key Learnings

- Understanding practical Natural Language Processing workflows.
- Cleaning and preprocessing unstructured text data.
- Applying lexicon-based sentiment analysis.
- Extracting numerical features using TF-IDF.
- Training and evaluating machine learning classifiers.
- Understanding token classification and BIO tagging.
- Fine-tuning transformer-based models.
- Evaluating NLP models using accuracy, precision, recall, and F1-score.

## Challenges Faced

- Handling dataset loading compatibility issues.
- Cleaning noisy social-media text.
- Managing token and label alignment in NER.
- Training transformer models with CPU-only resources.
- Evaluating entity-level predictions.

## Future Improvements

- Train DistilBERT on the complete training dataset using GPU resources.
- Experiment with additional machine learning and transformer models.
- Improve sentiment classification with neutral sentiment support.
- Perform detailed error analysis.
- Develop a web application for real-time sentiment analysis and entity extraction.

## Conclusion

This project provided practical experience in implementing two major NLP tasks: Sentiment Analysis and Named Entity Recognition.

By using VADER, TF-IDF, Linear SVM, and DistilBERT, I gained hands-on experience in text preprocessing, feature extraction, model training, prediction, and evaluation.

The project strengthened my understanding of both traditional machine learning and transformer-based NLP techniques.
