# 🧠 Emotion Prediction Using Deep Learning (BiGRU)

## 📌 Project Overview

Emotion Prediction is a Deep Learning-based Natural Language Processing (NLP) application that identifies human emotions from text input.

The project uses a Bidirectional Gated Recurrent Unit (BiGRU) neural network to analyze text and classify it into one of six emotion categories.

The application provides an interactive web interface where users can enter a sentence and receive the predicted emotion along with its confidence score and probability distribution.

## 🎯 Project Objectives

- Develop a Deep Learning model for text-based emotion classification.
- Apply Natural Language Processing techniques for text preprocessing.
- Implement a BiGRU architecture to understand sequential text data.
- Build REST APIs using FastAPI.
- Deploy the application for real-time emotion prediction.

## 🛠️ Technologies Used

**Programming Language**
- Python

**Deep Learning & NLP**
- TensorFlow
- Keras
- BiGRU (Bidirectional Gated Recurrent Unit)
- Tokenization
- Sequence Padding
- Text Preprocessing

**Backend & API**
- FastAPI
- Pydantic
- Uvicorn

**Other Libraries**
- NumPy
- Pickle
- Regular Expressions (re)

**Deployment**
- Render

## 😊 Emotion Categories

The model classifies text into six emotion categories:

1. Sadness 😢
2. Joy 😄
3. Love ❤️
4. Anger 😠
5. Fear 😨
6. Surprise 😲

## ⚙️ Project Workflow

1. User enters a text sentence.
2. Text preprocessing is performed:
   - Convert text to lowercase.
   - Remove apostrophes.
   - Remove special characters and punctuation.
   - Remove extra spaces.
3. Tokenization converts words into numerical sequences.
4. Sequence padding ensures a fixed input length.
5. The preprocessed sequence is passed to the trained BiGRU model.
6. The model generates probabilities for all six emotion categories.
7. The application returns the predicted emotion and confidence score.

## 🧠 Model Architecture

The project uses a Bidirectional Gated Recurrent Unit (BiGRU).

BiGRU processes text sequences in both forward and backward directions, helping the model learn contextual information from both sides of a sentence.

**Model Components:**
- Trained BiGRU neural network
- Keras Tokenizer
- Sequence Padding
- Six-class Softmax Classification

## ✨ Key Features

- Text-based emotion detection.
- Six emotion categories.
- NLP-based text preprocessing.
- Deep Learning-based BiGRU classification.
- Confidence score for predictions.
- Probability distribution for all emotion categories.
- REST API integration using FastAPI.
- Interactive web interface.
- Health-check API endpoint.

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Opens the web interface |
| GET | `/health` | Checks server and model status |
| POST | `/predict` | Predicts emotion from text |

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/deepakshet-tech/emotionprediction.git
cd emotionprediction
```

### 2. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the environment:

Windows:
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
uvicorn main:app --reload
```

Open your browser:

```text
http://127.0.0.1:8000
```

## ☁️ Deployment

The application is deployed on Render, making the emotion prediction system accessible through a web interface.

## 📚 Key Learning Outcomes

- Understanding Natural Language Processing (NLP).
- Implementing BiGRU neural networks.
- Text preprocessing and tokenization.
- Converting text into numerical sequences.
- Sequence padding for Deep Learning models.
- Building REST APIs using FastAPI.
- Integrating trained Deep Learning models with backend applications.
- Deploying Python applications using Render.

## 👨‍💻 Author

**Deepak Shet**

GitHub: https://github.com/deepakshet-tech

Project Repository: https://github.com/deepakshet-tech/emotionprediction

live link : https://emotionprediction-bxjy.onrender.com
