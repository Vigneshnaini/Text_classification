# Sentiment Analysis Text Classification (FastAI + FastAPI)

A lightweight **NLP sentiment classifier** built using **FastAI ULMFiT (AWD-LSTM)**, trained on a custom labeled dataset to classify text into:

- **Positive**
- **Negative**
- **Neutral**

The trained model is exported and hosted using a **FastAPI inference endpoint**, enabling sentiment classification on new external payloads via API requests.

---

##  Features
- Transfer learning using **ULMFiT (AWD-LSTM)**
- Custom sentiment dataset used for training
- Model exported as `.pkl` for inference
- **FastAPI endpoint (`POST /analyze`)** for real-time sentiment predictions
- CPU-optimized and low-memory friendly for stable execution
- Supports **external payload classification via public API (ngrok for demo)**

---

# Key Features
- **Transfer learning** using ULMFiT (AWD-LSTM)
- **Custom CSV sentiment dataset** for training
- **Model export** for inference
- **FastAPI inference endpoint (`POST /analyze`)**
- CPU-friendly and low-RAM optimized
- Supports **external API payload sentiment classification**
- Temporary **public deployment demo using ngrok**
