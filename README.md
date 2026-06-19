# Medical-Call-Transcript-Sentiment-Analysis-Summarization-using-Deep-Learning
This project presents an end-to-end Natural Language Processing (NLP) pipeline for analyzing medical call transcripts. The system processes large-scale JSON transcript data, performs advanced text preprocessing, classifies patient sentiment, and generates concise summaries of long medical conversations.
# Medical Call Transcript Sentiment Analysis & Summarization using Deep Learning


## Features

* Large-scale processing of 95,944 medical call transcript files
* Robust JSON extraction with error handling and validation
* Memory-efficient data streaming and CSV generation
* Advanced NLP preprocessing and text cleaning
* Sentiment classification using VADER sentiment analysis
* Dataset balancing to handle severe class imbalance
* Exploratory Data Analysis (EDA) and visualization
* Deep Learning model design using CNN, LSTM, and Transformer-based approaches
* Automated medical call transcript summarization
* Comparison of multiple Transformer summarization models

---

## Data Processing Pipeline

```
JSON Medical Transcripts
            |
            v
Data Extraction & Validation
            |
            v
Text Cleaning & Normalization
            |
            v
Sentiment Classification (VADER)
            |
            v
Dataset Balancing
            |
            v
Exploratory Data Analysis
            |
            v
Deep Learning Model Training
            |
            v
Transcript Summarization
```

---

## Technologies Used

* Python
* Deep Learning
* TensorFlow / Keras
* Natural Language Processing (NLP)
* NLTK VADER Sentiment Analyzer
* Transformer Models
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Deep Learning Architecture

The project explores multiple neural network architectures for sentiment analysis:

### CNN-LSTM Hybrid Model

* Embedding layer for word vector representation
* Conv1D layer for extracting local text features
* Max pooling layer for dimensionality reduction
* LSTM layer for capturing long-range dependencies
* Softmax output layer for multi-class sentiment prediction

### Transformer-Based Models

The summarization module evaluates multiple state-of-the-art transformer models:

* FLAN-T5
* T5
* BART
* PEGASUS

---

## Dataset Statistics

### Original Dataset

* Total transcripts: 95,935
* Positive sentiment: 95,474
* Negative sentiment: 450
* Neutral sentiment: 20

### Balanced Training Dataset

* Positive samples: 500
* Negative samples: 450
* Neutral samples: 20
* Total samples: 970

---

## Performance & Scalability

* Successfully processed 95,935 transcripts
* Processing time: approximately 16 minutes
* Processing speed: approximately 100 files per second
* Memory usage remained under 2 GB
* Implemented a streaming approach to handle large datasets efficiently

---

## Project Structure

```
deep-learning-project.ipynb
│
├── Data Extraction
├── Data Validation & Error Handling
├── Text Preprocessing
├── Sentiment Analysis
├── Dataset Balancing
├── Exploratory Data Analysis (EDA)
├── Deep Learning Model Design
└── Transcript Summarization
```

---

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/medical-call-sentiment-analysis.git
```

2. Install required Python libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Run the notebook cells sequentially to execute the complete pipeline.

---

## Future Improvements

* Fine-tuning medical-specific models such as BioBERT
* Improving class imbalance using advanced augmentation techniques
* Training larger Transformer-based sentiment models
* Deploying the system as a web-based application

---

## Authors

Developed as a Deep Learning course project.

* Gehad Elsamadisy
* Jana Amr
* Fatma Yasser
