# ML Model Deployment with FastAPI

**RESTful Machine Learning Inference API using FastAPI**

This repository demonstrates how to serve a serialised machine learning model with a REST API built using **FastAPI**.  
It loads a trained model from disk and exposes a `/predict` endpoint that accepts JSON input and returns model predictions.

---

## 🔍 Project Overview

Many ML models live only inside Jupyter notebooks —  
But to be useful, they must be *served* so other apps or clients can get predictions. FastAPI makes building inference APIs easy, with automatic validation, documentation, and high performance.:contentReference[oaicite:0]{index=0}

This project shows how to:

✔️ Load a trained ML model from disk (pickle / joblib)  
✔ Create a FastAPI app that serves predictions  
✔ Validate input using Pydantic schemas  
✔ Run the API locally  
✔ Generate predictions in JSON format

---

## 📁 Repository Structure

```

├── app/
│   ├── main.py          # FastAPI application
│   ├── model.pkl        # Serialized trained model
│   ├── schema.py        # Pydantic input model
│
├── requirements.txt     # Project dependencies
├── README.md            # This file

````

---

## 🚀 How It Works

1. **Model loading**  
   The FastAPI app loads the serialised model (pickle / joblib) on startup.

2. **Input validation**  
   A Pydantic schema defines the expected data format for `/predict` requests.

3. **Prediction endpoint**  
   A POST request to `/predict` returns a predicted value based on the input JSON.

4. **Docs and testing**  
   FastAPI exposes interactive API docs at `/docs`.

---

## 🛠️ Setup Instructions

### 1. Clone repository
```bash
git clone https://github.com/srvmann/ML-Model-Deployment-with-FastAPI.git
cd ML-Model-Deployment-with-FastAPI
````

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the API

```bash
uvicorn main:app --reload
```

The app will be available at:
**[http://127.0.0.1:8000](http://127.0.0.1:8000)**

---

## 📬 Example Request

You can test the prediction endpoint (assuming the model expects JSON with correct feature keys):

```bash
curl -X POST "http://127.0.0.1:8000/predict" \
     -H "Content-Type: application/json" \
     -d '{
           "feature1": 12.5,
           "feature2": 3.8,
           "feature3": 7.1
         }'
```

Response:

```json
{"prediction": 45.32}
```

---

## 📄 API Documentation (Swagger)

FastAPI automatically generates interactive docs:

🔗 **[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)**

Use this page to test the API without writing manual client code.

---

## 📌 Notes

* This project currently runs **locally** — no hosting or deployment service.
* To make this service production-ready, consider:

  * Containerizing with **Docker**
  * Deploying to **Cloud** (Heroku / AWS / Fly.io / Render)
  * Adding **unit tests** and CI/CD workflows
  * Adding **input validation & error handling**

---

## 📚 Learn More

* **FastAPI** — modern, fast (high-performance) web framework for building APIs in Python
* **Pydantic** — data validation and settings management using Python type annotations
* **Uvicorn** — lightning-fast ASGI server for serving FastAPI apps

---

## 🧠 What You’ll Learn

✔️ How to serve ML models as API endpoints
✔️ How to use FastAPI + Pydantic
✔️ How to serialize & deserialize models for inference

---

## 👤 Author

**Saurav Kumar**
Data Scientist | Analytics | ML Deployment

---

## 🚀 Next Steps

Feel free to open issues or pull requests!
Your feedback and improvements are welcome. ❤️

```
